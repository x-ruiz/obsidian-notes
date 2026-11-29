---
tags:
  - information-security/crypto/encryption
  - cloud-infrastructure/architecture
aliases:
  - CSE
  - Client-Side Envelope Encryption
  - Envelope Encryption
source: "Google Cloud KMS and Client-Side Encryption Documentation"
source-type: documentation
vendor: "Google Cloud"
url: "https://cloud.google.com/kms/docs/envelope-encryption"
created: 2026-11-27
---
**Client-Side Encryption (CSE)** encrypts data inside the caller's runtime *before* it is transmitted to a storage backend, ensuring the cloud storage service only ever receives, persists, and serves opaque ciphertext. Unlike [[Server-Side Encryption]], confidentiality is decoupled from storage IAM because the storage service cannot decrypt objects on the caller's behalf.

> [!IMPORTANT]
> The defining security property of CSE is **dual-gate separation of duties**: reading plaintext requires **both** object storage read access (`roles/storage.objectViewer`) **and** explicit key decryption permission (`roles/cloudkms.cryptoKeyEncrypterDecrypter` or `kms:Decrypt`). An over-scoped storage admin or inherited `roles/viewer` principal sees only unusable ciphertext.

## Trust Boundary & Envelope Encryption Flow

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart TB
    subgraph ClientZone["1. Caller Runtime (Plaintext Boundary)"]
        Caller(["Authorized Caller\nLocal AES-256-GCM Engine\nHolds Storage + KMS Roles"])
        DEK["Ephemeral 256-Bit DEK\nGenerated Per Object / Write\nNever Stored in Plaintext"]
        Rogue(["Over-Scoped Bucket Reader\nstorage.objectViewer Only\nNo KMS Decrypt Permission"])
    end

    subgraph CloudZone["2. Cloud Control & Storage Plane"]
        KMS{"Cloud KMS / AWS KMS\nKEK + 90d Rotation\nCaller IAM + Audit Logged"}
        Bucket[("Object Storage\nGCS / S3 Bucket\nCiphertext + Wrapped DEK Only")]
    end

    Caller -->|"Generate Random Key"| DEK
    DEK <-->|"Wrap / Unwrap 32-Byte DEK\nCaller Identity Checked"| KMS
    Caller ==>|"Upload / Fetch Ciphertext\n+ Auth Tag + Wrapped DEK"| Bucket
    Rogue -.->|"Read Object · Gets Useless Ciphertext"| Bucket

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class Caller core
    class DEK service
    class Rogue external
    class KMS guard
    class Bucket store

    style ClientZone fill:#16141F,stroke:#6D28D9,stroke-width:1.25px,stroke-dasharray:4 3,color:#C4B5FD
    style CloudZone fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
```

- **Why Envelope Encryption Is Required:** Cloud KMS endpoints enforce small payload limits (64 KiB on Cloud KMS, 4 KiB on AWS KMS) and network round-trips. Clients therefore encrypt bulk data locally with a fast symmetric **Data Encryption Key (DEK)** (`AES-256-GCM`), then ask KMS to wrap only the 32-byte DEK with a **Key Encryption Key (KEK)**.
- **Authenticated Tamper Detection:** Using `AES-GCM` attaches an authentication tag so silent bit-flips or malicious ciphertext modification in storage fail decryption immediately rather than returning corrupted plaintext.
- **Direct Caller Audit Attribution:** Every decryption calls Cloud KMS under the caller's own identity (human or CI workload identity), producing an explicit audit log of *who* read sensitive data instead of hiding reads behind a storage service agent.

## Key Mechanics & Lifecycle

| Concern | Behavior Under Client-Side Encryption | Senior Note |
| :--- | :--- | :--- |
| **Access Control** | Requires **both** storage read IAM and KMS decrypt IAM | Blocks project-wide `roles/viewer` or bucket-level `storage.objectViewer` from reading plaintext. |
| **Startup Dependency** | Caller must know the KMS key URI *before* reading ciphertext | Creates a bootstrap input requirement (e.g., `tfvars`, env var, or app config) absent in [[Server-Side Encryption]]. |
| **KEK Rotation** | New KMS key version wraps new DEKs; older versions stay enabled to unwrap existing objects | Existing ciphertexts remain readable until rewritten or explicitly re-encrypted. |
| **Key Destruction Risk** | Destroying the KEK version permanently renders all wrapped ciphertexts unrecoverable | Enforce `prevent_destroy = true` on KMS keys and tightly restrict `roles/cloudkms.admin`. |
| **Debugging / Inspection** | Raw `gcloud storage cat` or `aws s3 cp` returns unreadable ciphertext | Operators must inspect payloads through the encrypting client CLI or KMS-authenticated tooling. |

## Envelope Encryption Step-by-Step

1. **Write Path:** Generate a random 256-bit DEK locally -> encrypt payload with `AES-256-GCM` -> call KMS `encrypt` on the 32-byte DEK -> write `ciphertext + auth_tag + wrapped_dek` to storage -> zeroize plaintext DEK from memory.
2. **Read Path:** Download `ciphertext + wrapped_dek` from storage -> call KMS `decrypt` on the wrapped DEK using caller credentials -> verify GCM auth tag and decrypt locally in memory.

```text
Write: Plaintext ──[AES-256-GCM + DEK]──▶ Ciphertext + Auth Tag ──┐
       32B DEK   ──[KMS Wrap (KEK)]────▶ Wrapped DEK            ──┴──▶ Object Storage

Read:  Object Storage ──▶ Wrapped DEK ──[KMS Unwrap (Caller IAM)]──▶ 32B DEK
                      ──▶ Ciphertext  ──[AES-256-GCM + DEK]────────▶ Plaintext
```

## Infrastructure-as-Code & Platform Applications

- **IaC Remote State & Plans:** [[OpenTofu Client-Side State Encryption]] applies `gcp_kms` + `aes_gcm` client-side envelope encryption natively to both `*.tfstate` and `*.tfplan` with `enforced = true`, eliminating plaintext exposure on shared state buckets.
- **Contrast with Backend-Only Encryption:** Compare with [[Server-Side Encryption]] and [[Terraform Remote State Encryption]] when evaluating storage-agent decryption vs. caller-scoped KMS access.

## When Not to Use
- **Server-side processing on stored bytes:** Analytics and managed storage features (BigQuery external tables, GCS Compose, S3 Select, server-side transcoding/indexing) require the cloud service to read plaintext and cannot process client-encrypted blobs.
- **Public or low-sensitivity assets:** Static or non-sensitive data where [[Server-Side Encryption]] already satisfies compliance without adding KMS call latency and client key configuration.
- **Weak KMS lifecycle governance:** Environments lacking `prevent_destroy` guards, IAM recovery paths, or break-glass admin procedures risk permanent self-lockout if a KMS key is accidentally scheduled for destruction.

## Related Notes
- [[Server-Side Encryption]]
- [[OpenTofu Client-Side State Encryption]]
- [[Terraform Remote State Encryption]]
- [[Cloud Infrastructure]]
