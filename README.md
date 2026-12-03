# Awesome-Unstructured-Data-File-Governance

# Awesome-Unstructured-Data-File-Governance

# Top Unstructured Data & File Governance Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Object Storage Governance, File Lineage, Access Control, Data Catalogs & Unstructured Data Versioning*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unstructured Data & File Governance**. These tools manage, catalog, secure, version, and govern raw files, documents, images, audio, video, and lakehouse volumes across cloud and on-premise object stores.

**Examples** include Databricks Volumes, Amazon S3, Google Cloud Storage, Azure Blob Storage, Cloudflare R2, MinIO, Wasabi, Backblaze B2, Tigris, and Snowflake Stages (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted S3-compatible object storage, Git-like data versioning, unified data catalogs, fine-grained access control, and PII/compliance scanning — ideal for data engineers, AI/ML teams, and platform architects building governed data lakes.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Unity Catalog Volumes](https://databricks.com)**  
  Governed logical volumes inside Unity Catalog providing centralized RBAC, lineage, auditing, and access management for non-tabular files.

- **[Amazon S3](https://amazon.com)**  
  Industry-standard cloud object storage featuring S3 Access Grants, Object Lock (WORM), Macie PII discovery, and fine-grained IAM policies.

- **[Google Cloud Storage](https://google.com)**  
  Managed object storage with Autoclass lifecycle governance, retention policies, Dataplex metadata discovery, and IAM/ACLs.

- **[Azure Blob Storage](https://microsoft.com)**  
  Scalable cloud object store offering immutable storage policies, Microsoft Purview data governance, and hierarchical namespace ACLs.

- **[Cloudflare R2](https://cloudflare.com)**  
  Zero-egress-fee S3-compatible object storage with fine-grained API tokens, bucket-level lifecycle rules, and edge worker integration.

- **[Wasabi](https://wasabi.com)**  
  Hot cloud object storage with S3 compatibility, object immutability, multi-user access control, and compliance lock features.

- **[Backblaze B2](https://backblaze.com)**  
  S3-compatible cloud object storage offering Object Lock, bucket-level encryption, lifecycle rules, and granular application keys.

- **[Tigris](https://tigrisdata.com)**  
  Globally distributed, S3-compatible object storage service designed for low-latency AI/ML workloads with automatic caching and access controls.

- **[Snowflake Stages](https://snowflake.com)**  
  Managed internal and external cloud storage locations governed via Snowflake RBAC, directory tables, and unstructured data file URLs.

- **[BigID](https://bigid.com)**  
  Enterprise data intelligence platform for discovering, classifying, and governing sensitive unstructured files across cloud buckets and file shares.


## Open-Source GitHub Projects

- **[MinIO](https://github.com)**  
  High-performance, S3-compatible object storage server featuring built-in IAM policies, bucket versioning, Object Lock (WORM), and audit logging.

- **[lakeFS](https://github.com)**  
  Open-source data version control system providing Git-like branching, commits, rollbacks, and CI/CD governance hooks over object storage.

- **[DVC (Data Version Control)](https://github.com)**  
  Open-source version control system for ML datasets and large unstructured files backed by S3, GCS, Azure, or local storage.

- **[Apache Iceberg](https://github.com)**  
  Open table format enabling ACID transactions, schema evolution, time travel, and file-level manifest governance for massive data lakes.

- **[Delta Lake](https://github.com)**  
  Open-source storage framework bringing ACID transactions, scalable metadata handling, and unified audit history to cloud object stores.

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open-source, multi-modal catalog for governing tables, unstructured file volumes, functions, and AI models across compute engines.

- **[Apache Polaris](https://github.com)**  
  Open-source catalog implementation for Apache Iceberg offering centralized cross-engine governance, RBAC, and credential vending.

- **[Apache Gravitino](https://github.com)**  
  High-performance, geo-distributed federated metadata lake managing relational tables, unstructured filesets, and unified access control.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for data lakes providing branching, tagging, and cross-table atomic commits over object storage.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata platform for data discovery, lineage, quality profiling, and governance across storage buckets and warehouses.

- **[DataHub](https://github.com)**  
  Extensible metadata and governance platform supporting S3/GCS bucket lineage, automated PII tagging, and access policy workflows.

- **[Amundsen](https://github.com)**  
  Open-source data discovery and metadata engine originally developed at Lyft for indexing datasets, files, and ownership records.

- **[Apache Ranger](https://github.com)**  
  Centralized security framework providing fine-grained authorization, dynamic masking, and audit logging across Hadoop, S3, and object stores.

- **[Open Policy Agent (OPA)](https://github.com)**  
  General-purpose policy engine used to enforce declarative Rego access rules over object storage gateways, APIs, and file pipelines.

- **[SeaweedFS](https://github.com)**  
  Fast distributed storage system for billions of unstructured files and blobs with S3 API compatibility, TTL expiration, and IAM support.

- **[Garage](https://github.com)**  
  Lightweight, self-hosted, geo-distributed S3-compatible object store built in Rust for resilient multi-site unstructured data hosting.

- **[Ceph (RADOS Gateway)](https://github.com)**  
  Enterprise-grade distributed storage system providing S3/Swift object interfaces, bucket policies, encryption, and multi-tenancy.

- **[Microsoft Presidio](https://github.com)**  
  Open-source context-aware PII detection and anonymization SDK for governing sensitive text and images inside unstructured files.

- **[Oxen](https://github.com)**  
  Fast, Rust-based unstructured data version control tool optimized for large repositories of images, audio, video, and Parquet files.

- **[Pachyderm](https://github.com)**  
  Data-centric pipeline and versioning platform offering immutable file commits and end-to-end lineage for unstructured ML datasets.

### Additional Strong Open-Source Options

- **[Rclone](https://github.com)** for syncing, encrypting, and auditing files across 70+ cloud and S3-compatible object stores.
- **[JuiceFS](https://github.com)** for mounting object storage as a POSIX-compliant distributed file system with metadata governance.
- **[Alluxio](https://github.com)** for unified data orchestration and caching across disparate object stores and file systems.
- **[Unstructured](https://github.com)** for ingesting, partitioning, and extracting metadata from raw PDFs, images, and docs.
- **[OpenLineage](https://github.com)** for standardized collection and analysis of file and dataset lineage metadata across pipelines.

**Frameworks for building custom systems**: Combine **MinIO** or **SeaweedFS** (storage), **lakeFS** (Git-like branching), **Apache Gravitino** or **Unity Catalog OSS** (unified metadata & RBAC), and **Microsoft Presidio** (PII scanning) for end-to-end open-source unstructured file governance.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Unstructured data governance must comply with applicable privacy and retention regulations (GDPR, HIPAA, SOC 2, SEC 17a-4, etc.).
- Self-hosted open-source storage and catalog solutions require proper IAM hardening, encryption at rest/in transit, and backup policies.

---

**Made for data engineers, AI/ML practitioners, platform architects, and data governance teams.**  
Let's make unstructured data management more open, auditable, and secure.
