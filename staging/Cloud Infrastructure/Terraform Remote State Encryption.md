---
tags:
  - cloud-infrastructure/iac/terraform
  - cloud-infrastructure/services/gcp
  - information-security/crypto/encryption
aliases:
  - Terraform State Security
  - Terraform GCS Backend Encryption
source: "HashiCorp Terraform State Security and GCS Backend Documentation"
source-type: documentation
vendor: "HashiCorp"
url: "https://developer.hashicorp.com/terraform/language/state/sensitive-data"
created: 2026-11-27
---
**HashiCorp Terraform** serializes remote state (`default.tfstate`) and saved execution plans (`*.tfplan`) as **plaintext JSON** and delegates encryption at rest to the remote backend via [[Server-Side Encryption]]. Unlike [[OpenTofu Client-Side State Encryption]] (which implements [[Client-Side Encryption]]), Terraform OSS does not include native client-side state encryption.

> [!IMPORTANT]
> Marking an output or variable `sensitive = true` in Terraform **only redacts CLI stdout/stderr**—it does **not** encrypt or omit that value from `default.tfstate` or saved `.tfplan` artifacts. Treat every Terraform state file as a high-privilege secret store.

## Why Standard Terraform Never Asks for a KMS Key on GCS

When configuring `backend "gcs"`, Terraform reads and writes plaintext JSON over TLS while Google Cloud Storage handles encryption transparently server-side:

1. **Google-Managed Default SSE:** GCS automatically encrypts every object at rest using Google-managed keys. Terraform requires zero KMS configuration.
2. **GCS Bucket CMEK (Still Server-Side):** Even if you attach a Cloud KMS key to the state bucket via `encryption { default_kms_key_name = ... }`, **the GCS service agent** (`service-<project-number>@gs-project-accounts.iam.gserviceaccount.com`) holds `roles/cloudkms.cryptoKeyEncrypterDecrypter`. Terraform still never calls KMS directly.

### The GCS Server-Side IAM Trap

As detailed in [[Server-Side Encryption]], server-side GCS encryption does **not** separate bucket read access from plaintext decryption:

- Any human or CI identity with `roles/storage.objectViewer` on the state bucket—or inherited `roles/viewer` on the host project or parent folder—can run `gcloud storage cat gs://<state-bucket>/<prefix>/default.tfstate` and read the entire state in plaintext.
- On **AWS S3 with SSE-KMS** (`encrypt = true` + `kms_key_id`), IAM is slightly stricter because S3 requires the *caller* to hold `kms:Decrypt` alongside `s3:GetObject`—closer to separation of duties, though AWS still performs encryption server-side and saved local `.tfplan` files remain plaintext.

## Remote Backend Encryption Comparison

| Backend | Encryption Model | Caller Needs KMS Permission? | Protects Saved `.tfplan`? | Senior Note |
| :--- | :--- | :--- | :--- | :--- |
| **GCS (Default SSE)** | Server-side (Google-managed) | No | No | Zero client config; any `storage.objectViewer` or project `viewer` reads plaintext JSON. |
| **GCS (Bucket CMEK)** | Server-side (Customer-managed) | No (GCS service agent holds KMS role) | No | Adds key revocation and compliance control, but does **not** block over-scoped bucket readers. |
| **AWS S3 (`SSE-KMS`)** | Server-side (Customer-managed) | **Yes** (`kms:Decrypt` + `s3:GetObject`) | No | Stronger IAM split than GCS CMEK, though plaintext still transits S3 and lives in local `.tfplan` files. |
| **HCP Terraform / Enterprise** | Server-side (managed platform) | Platform-scoped workspace RBAC | Managed remotely | Avoids raw bucket exposure by gating access through workspace APIs, at the cost of vendor coupling. |
| **OpenTofu `encryption {}`** | **Client-side** (`aes_gcm` + KMS) | **Yes** (caller invokes KMS directly) | **Yes** (`plan { enforced = true }`) | True zero-plaintext backend; see [[OpenTofu Client-Side State Encryption]]. |

## Hardening Terraform Remote State on GCS

When staying on HashiCorp Terraform with `backend "gcs"`, compensate for server-side-only encryption through strict **blast-radius isolation** and **modern secret avoidance**:

```hcl
# GOOD: Dedicated Seed/State project, UBLA + PAP, versioning, and conditional Plan SA locking
terraform {
  backend "gcs" {
    bucket = "org-seed-xxxx-tfstate"
    prefix = "platform/prod"
  }
}

resource "google_storage_bucket" "tfstate" {
  name                        = "${google_project.seed.project_id}-tfstate"
  project                     = google_project.seed.project_id
  location                    = var.region
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
  force_destroy               = false

  versioning {
    enabled = true
  }

  lifecycle {
    prevent_destroy = true
  }
}
```

```hcl
# BAD: Hosting state inside a workload project where app engineers hold roles/viewer
terraform {
  backend "gcs" {
    bucket = "app-prod-shared-assets" # Project viewers can cat default.tfstate in plaintext
    prefix = "terraform/state"
  }
}
```

### Core Defenses for Server-Side State
- **Dedicated Seed / State Project:** Never store state buckets inside workload or environment projects where developers hold `roles/viewer` or `roles/editor`. Isolate state in a locked-down Seed project accessible only to CI identities and break-glass Org Admins.
- **Split Plan vs. Apply Bucket IAM:** Grant the PR Plan Service Account `roles/storage.objectViewer` plus a **conditional** `roles/storage.objectUser` restricted strictly to `resource.name.endsWith(".tflock")` so PR plans can lock state without overwriting `default.tfstate`.
- **Keep Secrets Out of State (`ephemeral` & Write-Only Attributes):** In Terraform `>= 1.10` / `1.11`, prefer `ephemeral` resources and provider write-only attributes (e.g., `*_wo` fields) so short-lived tokens and passwords never persist in state JSON at all.
- **Never Persist Unencrypted `.tfplan` Artifacts Broadly:** If CI uploads `.tfplan` between plan and apply stages, encrypt the artifact or re-run plan on merge rather than leaving plaintext `.tfplan` blobs in shared artifact storage.

## When Not to Use Server-Side-Only State Encryption
- **Strict separation of duties on shared GCS state buckets:** If multiple teams or auditors may gain visibility into the Seed project or bucket, server-side GCS encryption cannot stop them from reading state—use [[OpenTofu Client-Side State Encryption]] instead.
- **Compliance requiring zero-plaintext object storage or encrypted `.tfplan` files:** Switch to OpenTofu's enforced client-side `aes_gcm` + KMS encryption.

## Related Notes
- [[Server-Side Encryption]]
- [[Client-Side Encryption]]
- [[OpenTofu Client-Side State Encryption]]
- [[Cloud Infrastructure]]
