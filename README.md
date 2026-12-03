![Awesome Unstructured Data & File Governance](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗂️ Awesome-Unstructured-Data-File-Governance

## 🚀 Top Unstructured Data & File Governance Tools Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global unstructured data management and solutions market is estimated at **$8.9B–$35B+** (2025–2026, growing at ~15%–16% CAGR), driven by the fact that 70%–90% of enterprise data is unstructured and increasingly critical for AI/RAG pipelines. The sector is **hybrid—concentrated at the infrastructure layer** among hyperscalers (AWS, Microsoft, Google) and major data platforms, while **moderately fragmented at the tooling layer** across specialized governance, DSPM, and zero-egress storage vendors, with ongoing consolidation toward unified platforms.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Storage](https://google.com)** | Managed object storage with Autoclass lifecycle governance, retention policies, Dataplex metadata discovery, and IAM/ACLs. | $0.020/GB/month (Standard, US regions) | Always Free: 5 GB-months Standard storage/month (US regions) | ~$402.8B annual revenue (Alphabet, FY2025) |
| **[Azure Blob Storage](https://microsoft.com)** | Scalable cloud object store offering immutable storage policies, Microsoft Purview data governance, and hierarchical namespace ACLs. | $0.018/GB/month (Hot tier, East US LRS) | Free Account: 5 GB LRS Blob storage for 12 months | $331.8B annual revenue (Microsoft, FY2026) |
| **[Amazon S3](https://amazon.com)** | Industry-standard cloud object storage featuring S3 Access Grants, Object Lock (WORM), Macie PII discovery, and fine-grained IAM policies. | $0.023/GB/month (Standard, first 50 TB, US East) | $200 in AWS Free Tier credits for 6 months + 100 GB/month free data transfer out | $128.73B annual revenue (AWS, FY2025) |
| **[Databricks Unity Catalog Volumes](https://databricks.com)** | Governed logical volumes inside Unity Catalog providing centralized RBAC, lineage, auditing, and access management for non-tabular files. | Included with Premium tier (compute billed in DBUs) | 14-day free trial with $400 in trial credits (underlying cloud infra billed separately) | $7B+ revenue run-rate / $190B valuation (Aug 2026) |
| **[Snowflake Stages](https://snowflake.com)** | Managed internal and external cloud storage locations governed via Snowflake RBAC, directory tables, and unstructured data file URLs. | $23.00/TB/month on-demand storage + $2.00/credit (Standard) | 30-day free trial with $400 in free credits | $4.68B annual revenue (FY2026) |
| **[Cloudflare R2](https://cloudflare.com)** | Zero-egress-fee S3-compatible object storage with fine-grained API tokens, bucket-level lifecycle rules, and edge worker integration. | $0.015/GB/month (Standard); $0 egress fees | Always Free: 10 GB-month storage, 1M Class A & 10M Class B ops/month | $2.17B annual revenue (FY2025; $3B+ run-rate Q3 2026) |
| **[Wasabi](https://wasabi.com)** | Hot cloud object storage with S3 compatibility, object immutability, multi-user access control, and compliance lock features. | $7.99/TB/month (1 TB & 90-day minimums; $0 egress/API fees) | 30-day free trial up to 1 TB storage (no credit card required for business domains) | $1.8B valuation (Jan 2026 Series E) |
| **[BigID](https://bigid.com)** | Enterprise data intelligence platform for discovering, classifying, and governing sensitive unstructured files across cloud buckets and file shares. | Express, Business & Enterprise tiers (scoped by data volume & modules) | Free Data Risk Assessment / scoped PoC evaluation (no self-serve sandbox) | $1B–$1.25B valuation (~$100M+ ARR) |
| **[Tigris](https://tigrisdata.com)** | Globally distributed, S3-compatible object storage service designed for low-latency AI/ML workloads with automatic caching and access controls. | $0.015–$0.020/GB/month (Standard); $0 egress fees | Always Free: 5 GB/month storage + monthly Class A/B request allowances | $350M acquisition valuation (Dropbox, Nov 2026) |
| **[Backblaze B2](https://backblaze.com)** | S3-compatible cloud object storage offering Object Lock, bucket-level encryption, lifecycle rules, and granular application keys. | $6.95/TB/month (free egress up to 3x stored volume) | Always Free: 10 GB/month storage | $145.8M annual revenue (FY2025; ~$178M FY2026 guidance) |





## 💻 Open-Source GitHub Projects

- **[MinIO](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, S3-compatible object storage server featuring built-in IAM policies, bucket versioning, Object Lock (WORM), and audit logging.

- **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** [![GitHub stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers)  
  Fast distributed storage system for blobs, objects, files, and data lakes with S3 API compatibility, filer governance, and O(1) disk seek.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Open-source version control system for ML datasets and large unstructured files backed by S3, GCS, Azure, or local storage.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform for data discovery, end-to-end lineage, data quality, and governance across structured and unstructured stores.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata platform enabling data discovery, lineage tracking, and fine-grained governance across modern data lakes and object stores.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware, pluggable PII detection and anonymization engine for unstructured text, documents, and images.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open table format enabling ACID transactions, schema evolution, time travel, and file-level manifest governance for massive data lakes.

- **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source data version control system providing Git-like branching, commits, rollbacks, and CI/CD governance hooks over object storage.

- **[Oxen](https://github.com/Oxen-AI/Oxen)** [![GitHub stars](https://img.shields.io/github/stars/Oxen-AI/Oxen?style=social&color=white)](https://github.com/Oxen-AI/Oxen/stargazers)  
  Fast, Git-like data version control tool written in Rust, built specifically for large unstructured ML datasets (images, audio, video, text).

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Framework to enable, monitor, and manage comprehensive data security, RBAC/ABAC policies, and auditing across Hadoop and cloud object stores.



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


## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Unstructured-Data-File-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Unstructured-Data-File-Governance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Unstructured-Data-File-Governance**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering and AI/ML community

☕ You can also support my open-source work by buying me a coffee via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).
