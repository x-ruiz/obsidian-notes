---
tags:
  - cloud-infrastructure/iac/opentofu
  - cloud-infrastructure/services/gcp
  - information-security/crypto/encryption
aliases:
  - OpenTofu State Encryption
  - OpenTofu gcp_kms Encryption
source: "OpenTofu Client-Side State and Plan Encryption Documentation"
source-type: documentation
vendor: "OpenTofu"
url: "https://opentofu.org/docs/language/state/encryption/"
created: 2026-11-27
---
**OpenTofu Client-Side State Encryption** (`>= 1.7`) implements native [[Client-Side Encryption]] (envelope encryption) directly inside the OpenTofu CLI via the `terraform { encryption { ... } }` block. Both remote state (`*.tfstate`) and saved plan files (`*.tfplan`) are encrypted locally with `AES-256-GCM` using a KMS key provider (`gcp_kms`, `aws_kms`, `openbao`, or `pbkdf2`) before touching object storage—closing the [[Server-Side Encryption]] GCS IAM gap described in [[Terraform Remote State Encryption]].

> [!IMPORTANT]
> Because OpenTofu encrypts and decrypts locally using **the caller's IAM credentials**, an identity with `roles/storage.objectViewer` or project-wide `roles/viewer` sees only opaque ciphertext in GCS. Decrypting state requires **both** bucket read access **and** explicit `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the target KMS key.

## Runtime Architecture (OpenTofu + Cloud KMS + GCS)

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart TB
    subgraph CallerZone["1. Operator / Keyless CI Runner"]
        Input["Startup Config\nvar.state_kms_key_id\nterraform.tfvars or TF_VAR_*"]
        Tofu["OpenTofu Runtime\ngcp_kms + aes_gcm\nstate & plan enforced = true"]
        Rogue(["Unauthorized Bucket Reader\nstorage.objectViewer Only\nNo KMS Role"])
    end

    subgraph SeedZone["2. GCP Org Seed Project"]
        KMS{"Cloud KMS CryptoKey\n90d Rotation · prevent_destroy\nCaller IAM + Audit Logged"}
        GCS[("GCS Remote State Bucket\nUBLA · PAP · Versioned\nCiphertext State + .tflock")]
    end

    Input -->|"Evaluated Before State Read"| Tofu
    Tofu <-->|"Wrap / Unwrap 32-Byte DEK\nCaller ADC / WIF Token"| KMS
    Tofu ==>|"Read / Write Ciphertext\nAES-256-GCM Encrypted"| GCS
    Rogue -.->|"gcloud storage cat\nSees Ciphertext Only"| GCS

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class Tofu core
    class Input service
    class Rogue external
    class KMS guard
    class GCS store

    style CallerZone fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
    style SeedZone fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
```

- **Fail-Closed Enforcement:** Setting `enforced = true` on both `state` and `plan` blocks prevents OpenTofu from silently reading or writing plaintext state if encryption config is misconfigured or omitted.
- **Per-Caller KMS Audit Trail:** Every `tofu plan` or `tofu apply` generates a Cloud KMS audit event attributed directly to the human Org Admin or folder-scoped Plan/Apply Service Account.

## Enforced `encryption.tf` Configuration

```hcl
# encryption.tf — Enforced client-side state & plan encryption via Cloud KMS
terraform {
  encryption {
    key_provider "gcp_kms" "state" {
      kms_encryption_key = var.state_kms_key_id
      key_length         = 32
    }

    method "aes_gcm" "state" {
      keys = key_provider.gcp_kms.state
    }

    state {
      method   = method.aes_gcm.state
      enforced = true
    }

    plan {
      method   = method.aes_gcm.state
      enforced = true
    }
  }
}
```

## The Startup Chicken-and-Egg Rule (`state_kms_key_id`)

Unlike server-side GCS encryption in [[Terraform Remote State Encryption]], OpenTofu must know the KMS key resource ID **before** it can decrypt the remote state—so it cannot read `google_kms_crypto_key.state.id` from state itself.

OpenTofu evaluates input variables for `terraform { encryption { ... } }` from both `terraform.tfvars` and `TF_VAR_*` environment variables prior to state decryption:

| Execution Context | Recommended Delivery Mechanism | Senior Note |
| :--- | :--- | :--- |
| **Local Operator (Bootstrap)** | Set `state_kms_key_id = "projects/.../cryptoKeys/tofu-state-key"` once inside gitignored `terraform.tfvars` | Avoids re-exporting `TF_VAR_state_kms_key_id` in every shell; a KMS key resource URI is not a secret. |
| **GitHub Actions CI/CD** | Inject `TF_VAR_state_kms_key_id: ${{ vars.<PREFIX>_STATE_KMS_KEY_ID }}` from org-synced repo variables | Keeps repo code environment-agnostic while matching keyless WIF service account permissions. |

## Two-Phase Bootstrap & Zero-Downtime Migration

When bootstrapping a brand-new GCP Organization (where the state bucket and KMS key do not exist yet) or migrating an existing plaintext state file, use a temporary `unencrypted` fallback:

1. **Initial Apply (Bootstrap Only):** Create the Seed project, GCS bucket, and KMS CryptoKey with local state first, then grant the operator `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the key.
2. **Enable Temporary Fallback:** Add `method "unencrypted" "migrate" {}` and attach a `fallback` block inside `state {}` with `enforced = false`:

```hcl
terraform {
  encryption {
    key_provider "gcp_kms" "state" {
      kms_encryption_key = var.state_kms_key_id
      key_length         = 32
    }

    method "aes_gcm" "state" {
      keys = key_provider.gcp_kms.state
    }

    method "unencrypted" "migrate" {}

    state {
      method   = method.aes_gcm.state
      enforced = false
      fallback {
        method = method.unencrypted.migrate
      }
    }
  }
}
```

3. **Migrate & Verify Ciphertext:** Run `tofu init -migrate-state -backend-config="bucket=<state_bucket>"`, then confirm GCS contains encrypted metadata/ciphertext rather than plaintext JSON:

```bash
gcloud storage cat "gs://${STATE_BUCKET}/bootstrap/default.tfstate" | head -c 200
# Expected: {"serial":...,"meta":{"key_provider.gcp_kms.state":...},"encrypted_data":"..."}
```

4. **Lock Down Fail-Closed:** Remove `method "unencrypted" "migrate"` and the `fallback` block, set `enforced = true`, delete any local `terraform.tfstate*` backups, and verify `tofu plan` reports zero diff.

## Least-Privilege IAM Matrix

| Identity | GCS State Bucket Role | Cloud KMS Key Role | Effective Capability |
| :--- | :--- | :--- | :--- |
| **PR Plan SA** | `roles/storage.objectViewer` + conditional `roles/storage.objectUser` (`resource.name.endsWith(".tflock")`) | `roles/cloudkms.cryptoKeyEncrypterDecrypter` | Reads encrypted state and acquires `.tflock` without overwriting `default.tfstate`. |
| **Main Apply SA** | `roles/storage.objectUser` | `roles/cloudkms.cryptoKeyEncrypterDecrypter` | Reads, locks, encrypts, and writes updated remote state on protected branch merges. |
| **Seed Project Viewer** | Inherited `roles/viewer` | **None** | Can download blob bytes only—cannot decrypt state contents. |

## Key Rotation & Key-Provider Migration

- **Routine KMS Version Rotation (90-Day Schedule):** Handled transparently by Cloud KMS. Existing state encrypted with version `N` still decrypts automatically; the next `tofu apply` re-wraps the DEK with the new primary version `N+1`.
- **Migrating to a Different KMS Key:** Declare a second `key_provider` + `method` as the new primary and move the old `method` into `fallback {}` for one apply cycle, then remove the old fallback once state is rewritten.

## When Not to Use
- **HashiCorp Terraform CLI requirement:** `terraform { encryption {} }` is an OpenTofu-specific feature and will fail syntax validation under the HashiCorp `terraform` binary (see [[Terraform Remote State Encryption]]).
- **External raw-JSON state parsers:** Scripts or compliance scanners that download `default.tfstate` directly from GCS/S3 without invoking `tofu show -json` will break once client-side encryption is enabled.
- **Unprotected KMS lifecycle:** Never enable enforced client-side encryption without `prevent_destroy = true` on the KMS CryptoKey—destroying the key permanently bricks the state file.

## Related Notes
- [[Client-Side Encryption]]
- [[Server-Side Encryption]]
- [[Terraform Remote State Encryption]]
- [[Cloud Infrastructure]]
