---
tags:
  - information-security/crypto/encryption
  - cloud-infrastructure/architecture
aliases:
  - SSE
  - CMEK
  - Customer-Managed Encryption Keys
  - SSE-KMS
source: "Google Cloud Storage Server-Side Encryption Documentation"
source-type: documentation
vendor: "Google Cloud"
url: "https://cloud.google.com/storage/docs/encryption"
created: 2026-11-27
---
**Server-Side Encryption (SSE)** encrypts data *after* it arrives over TLS at a cloud storage service, using keys managed by or delegated to the storage backend. The storage service encrypts bytes before writing to disk and decrypts them transparently before returning objects to authorized readers—requiring zero client-side cryptographic code or startup key configuration.

> [!IMPORTANT]
> On Google Cloud Storage, **even Customer-Managed Encryption Keys (CMEK) are server-side encryption**: the **GCS service agent**—not the end user or CI runner—holds `roles/cloudkms.cryptoKeyEncrypterDecrypter`. Consequently, any identity with bucket read permission (`roles/storage.objectViewer` or inherited `roles/viewer`) receives **plaintext** automatically on read. For caller-scoped separation of duties, use [[Client-Side Encryption]].

## Trust Boundary & Server-Side Read/Write Path

```mermaid
%%{init: {"theme": "base", "themeCSS": "svg { background-color: #09090B !important; border-radius: 8px; }", "themeVariables": {"darkMode": true, "background": "#09090B", "mainBkg": "#18181B", "textColor": "#F4F4F5", "primaryColor": "#18181B", "primaryTextColor": "#F4F4F5", "primaryBorderColor": "#7C3AED", "lineColor": "#A855F7", "secondaryColor": "#16141F", "tertiaryColor": "#0F0F14", "edgeLabelBackground": "#18181B", "clusterBkg": "#0F0F14", "clusterBorder": "#52525B", "titleColor": "#D8B4FE", "fontFamily": "Inter, ui-sans-serif, system-ui, -apple-system, sans-serif", "fontSize": "13px"}, "flowchart": {"curve": "basis", "nodeSpacing": 42, "rankSpacing": 56, "padding": 14}}}%%
flowchart TB
    subgraph CallerZone["1. Callers (Zero Local Crypto)"]
        Writer(["Authorized Writer\nstorage.objectUser\nSends Plaintext Over TLS"])
        BroadReader(["Over-Scoped Viewer\nInherited roles/viewer\nNo KMS Role Required"])
    end

    subgraph StoragePlane["2. Cloud Storage Service Plane"]
        Agent["Storage Service Agent\nEncrypts and Decrypts Transparently\nHolds KMS Role on Bucket Behalf"]
        KMS{"Cloud KMS / Provider KMS\nCMEK or Provider-Managed Key\nAudit Shows Storage Service Agent"}
        Disk[("Encrypted Object Store\nCiphertext on Physical Disk\nPlaintext Returned to Readers")]
    end

    Writer ==>|"TLS · Plaintext Payload"| Agent
    BroadReader ==>|"Read Object · Gets Plaintext"| Agent
    Agent <-->|"Wrap / Unwrap DEK\nVia Service Agent IAM"| KMS
    Agent ==>|"AES-256 Encrypted at Rest"| Disk

    classDef core fill:#2E1065,stroke:#A855F7,stroke-width:2px,color:#F5F3FF
    classDef service fill:#18181B,stroke:#7C3AED,stroke-width:1.5px,color:#F4F4F5
    classDef store fill:#09090B,stroke:#C084FC,stroke-width:1.5px,color:#EDE9FE
    classDef external fill:#27272A,stroke:#71717A,stroke-width:1.5px,color:#E4E4E7
    classDef guard fill:#3B0764,stroke:#E879F9,stroke-width:2px,stroke-dasharray:5 3,color:#FAF5FF

    class Agent core
    class Writer,BroadReader external
    class KMS guard
    class Disk store

    style CallerZone fill:#18181B,stroke:#52525B,stroke-width:1.25px,stroke-dasharray:5 4,color:#A1A1AA
    style StoragePlane fill:#0F0F14,stroke:#52525B,stroke-width:1.5px,color:#D8B4FE
```

- **Storage IAM Is the Single Gate (GCS):** Because the storage service agent handles KMS decryption on GCS, restricting plaintext visibility depends entirely on locking down bucket and project-level storage IAM.
- **Cloud Provider Nuance (GCS CMEK vs. AWS S3 SSE-KMS):** On **AWS S3 with SSE-KMS**, AWS evaluates the *caller's* `kms:Decrypt` permission alongside `s3:GetObject` before returning plaintext—providing tighter IAM separation than GCS CMEK, though S3 still performs encryption/decryption server-side.

## Server-Side Encryption Variants

| Variant | Key Custodian | Caller Needs Key Config? | Primary Threat Mitigated | Senior Note |
| :--- | :--- | :--- | :--- | :--- |
| **Provider-Managed SSE** (GCS Default / AWS SSE-S3) | Cloud provider | No | Physical disk theft and multi-tenant media disposal | Enabled by default on GCS and S3; zero defense against over-broad IAM or accidental public buckets. |
| **Customer-Managed Keys** (GCS CMEK / AWS SSE-KMS) | Customer in Cloud KMS / AWS KMS | No (configured at bucket level) | Regulatory key ownership, custom rotation schedules, cryptographic kill-switch (revocation) | On GCS, the bucket service agent holds KMS decrypt—`roles/viewer` still reads plaintext. |
| **Customer-Supplied Keys** (GCS CSEK / AWS SSE-C) | Customer outside cloud KMS | **Yes** (raw 256-bit key header on every request) | Zero key persistence inside cloud KMS | Fragile in practice: losing the raw key destroys data permanently and breaks most managed services. |

## Why SSE Remains the Default for Most Cloud Storage

- **Zero Client Friction:** Applications, CLIs, and managed pipelines read and write standard objects without managing key URIs or crypto libraries.
- **Compatible with Server-Side Engines:** Managed analytics and storage services (BigQuery external/Iceberg tables, GCS Compose, S3 lifecycle/analytics, Dataproc/Spark) can directly read and process stored files—something [[Client-Side Encryption]] blocks.
- **Cryptographic Revocation with CMEK:** Disabling or destroying a CMEK key in Cloud KMS immediately renders the bucket's data unreadable across replicas, satisfying compliance requirements for verifiable crypto-shredding.

## Infrastructure-as-Code & Platform Applications

- **HashiCorp Terraform Remote State:** [[Terraform Remote State Encryption]] relies on backend SSE (GCS default/CMEK or S3 SSE-KMS), making dedicated state projects and strict bucket IAM mandatory to prevent plaintext exposure via `roles/viewer`.
- **When Stronger Isolation Is Needed:** Compare with [[Client-Side Encryption]] and [[OpenTofu Client-Side State Encryption]] when sensitive state files or saved `.tfplan` artifacts must stay unreadable even to storage viewers.

## When Not to Use Server-Side-Only Encryption
- **High-value secret stores on shared GCS projects:** When `roles/viewer` or `roles/storage.objectViewer` could leak plaintext secrets (such as IaC remote state containing credentials), layer [[Client-Side Encryption]] on top.
- **Zero-trust / per-caller KMS audit requirements:** When compliance mandates that Cloud KMS audit logs attribute every decryption to the exact end user or workload identity rather than the storage service agent.
- **Protecting offline/local artifacts:** SSE only protects data inside the remote bucket; downloaded artifacts (like local `.tfplan` files) remain plaintext unless encrypted client-side.

## Related Notes
- [[Client-Side Encryption]]
- [[Terraform Remote State Encryption]]
- [[OpenTofu Client-Side State Encryption]]
- [[Cloud Infrastructure]]
