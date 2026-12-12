# Awesome-Cloud-Object-Block-Storage

<div align="center">

<!-- Animated SVG Banner -->
<img src="assets/banner.svg" alt="Awesome Cloud Object & Block Storage Banner" width="100%" />

# 🗄️ Awesome Cloud Object & Block Storage 🚀

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**A curated directory of open-source S3-compatible object stores, cloud-native Kubernetes block storage engines, software-defined storage (SDS) platforms, S3 clients/gateways, and enterprise SaaS cloud storage providers.**

*Star this repository if you find it useful! 🌟*

</div>

---

## 📖 Table of Contents

- [🌐 Sector & Market Overview](#-sector--market-overview)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
  - [🪣 S3-Compatible Object Storage Engines](#-s3-compatible-object-storage-engines)
  - [🧱 Cloud-Native & Kubernetes Block Storage](#-cloud-native--kubernetes-block-storage)
  - [🏗️ Unified Distributed Storage & SDS Platforms](#️-unified-distributed-storage--sds-platforms)
  - [🛠️ Storage Gateways, S3 Clients & Sync Tools](#️-storage-gateways-s3-clients--sync-tools)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Cloud Platforms](#️-saas--hosted-cloud-platforms)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)

---

## 🌐 Sector & Market Overview

Modern cloud infrastructure relies on two foundational storage primitives: **S3-compatible object storage** for unstructured data lakes, AI/ML training datasets, and backups, and **high-IOPS NVMe block storage** for stateful databases and Kubernetes persistent volumes.

While hyperscalers and specialized cloud providers offer managed durability, **egress fees and proprietary API lock-in** have driven massive enterprise adoption of open-source software-defined storage (SDS) platforms. Self-hosted object and block engines now deliver **bare-metal NVMe performance**, erasure-coded resilience, and seamless multi-cloud portability.

---

## 💻 Open-Source GitHub Projects

> **🌟 Sorted by GitHub_Stars:** All open-source projects below are ordered in descending order by GitHub Stars_Count within each category. Click any Stars_Badge to explore its stargazers.

### 🪣 S3-Compatible Object Storage Engines

- **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) — High-performance, Kubernetes-native S3-compatible object storage server engineered for AI/ML workloads, data lakes, and multi-cloud private infrastructure.
- **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** [![GitHub_Stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers) — Fast distributed storage system for blobs, objects, files, and data lakes with O(1) disk seek latency, S3 API compatibility, and cloud tiering.
- **[RustFS](https://github.com/rustfs/rustfs)** [![GitHub_Stars](https://img.shields.io/github/stars/rustfs/rustfs?style=social&color=white)](https://github.com/rustfs/rustfs/stargazers) — High-performance distributed object storage system written in Rust featuring full S3 protocol compatibility, memory safety, and Apache 2.0 licensing.
- **[OpenStack Swift](https://github.com/openstack/swift)** [![GitHub_Stars](https://img.shields.io/github/stars/openstack/swift?style=social&color=white)](https://github.com/openstack/swift/stargazers) — Distributed, eventually consistent object and blob storage engine designed to scale horizontally across standard commodity servers.
- **[Zenko CloudServer](https://github.com/scality/cloudserver)** [![GitHub_Stars](https://img.shields.io/github/stars/scality/cloudserver?style=social&color=white)](https://github.com/scality/cloudserver/stargazers) — Open-source Amazon S3-compatible object storage server by Scality enabling multi-cloud data routing and local S3 API emulation.
- **[Garage](https://github.com/deuxfleurs/garage)** [![GitHub_Stars](https://img.shields.io/github/stars/deuxfleurs/garage?style=social&color=white)](https://github.com/deuxfleurs/garage/stargazers) — Lightweight, geo-distributed S3-compatible object store written in Rust tailored for self-hosting across heterogeneous commodity hardware and unreliable networks.
- **[VersityGW](https://github.com/versity/versitygw)** [![GitHub_Stars](https://img.shields.io/github/stars/versity/versitygw?style=social&color=white)](https://github.com/versity/versitygw/stargazers) — High-speed S3 translation gateway written in Go that exposes existing POSIX file systems and high-performance parallel storage clusters via the S3 protocol.
- **[LeoFS](https://github.com/leo-project/leofs)** [![GitHub_Stars](https://img.shields.io/github/stars/leo-project/leofs?style=social&color=white)](https://github.com/leo-project/leofs/stargazers) — Highly available, distributed, eventually consistent S3-compatible object and blob storage system built in Erlang.

---

### 🧱 Cloud-Native & Kubernetes Block Storage

- **[Rook](https://github.com/rook/rook)** [![GitHub_Stars](https://img.shields.io/github/stars/rook/rook?style=social&color=white)](https://github.com/rook/rook/stargazers) — CNCF-graduated cloud-native storage orchestrator for Kubernetes that automates deployment, scaling, and healing of Ceph block, object, and file storage.
- **[Longhorn](https://github.com/longhorn/longhorn)** [![GitHub_Stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers) — CNCF-incubating, lightweight, reliable distributed block storage system for Kubernetes featuring incremental snapshots, cross-cluster disaster recovery, and an intuitive UI.
- **[OpenEBS](https://github.com/openebs/openebs)** [![GitHub_Stars](https://img.shields.io/github/stars/openebs/openebs?style=social&color=white)](https://github.com/openebs/openebs/stargazers) — Leading open-source Container Attached Storage (CAS) platform turning local NVMe disks and replicated pools into dynamic Kubernetes block volumes via Mayastor.
- **[OpenStack Cinder](https://github.com/openstack/cinder)** [![GitHub_Stars](https://img.shields.io/github/stars/openstack/cinder?style=social&color=white)](https://github.com/openstack/cinder/stargazers) — Open-source block storage service providing self-service provisioning, snapshots, and volume cloning across dozens of enterprise storage backends.
- **[Curve](https://github.com/opencurve/curve)** [![GitHub_Stars](https://img.shields.io/github/stars/opencurve/curve?style=social&color=white)](https://github.com/opencurve/curve/stargazers) — Cloud-native distributed block and file storage system developed by NetEase supporting high-IOPS cloud disks and S3 object storage backends.
- **[TopoLVM](https://github.com/topolvm/topolvm)** [![GitHub_Stars](https://img.shields.io/github/stars/topolvm/topolvm?style=social&color=white)](https://github.com/topolvm/topolvm/stargazers) — Capacity-aware CSI plugin for Kubernetes that dynamically provisions raw block and filesystem persistent volumes directly atop Linux LVM2 volume groups.
- **[LINSTOR](https://github.com/LINBIT/linstor-server)** [![GitHub_Stars](https://img.shields.io/github/stars/LINBIT/linstor-server?style=social&color=white)](https://github.com/LINBIT/linstor-server/stargazers) — High-performance software-defined block storage orchestrator leveraging DRBD kernel replication and NVMe-oF for ultra-low-latency Linux and Kubernetes volumes.
- **[Vitastor](https://github.com/vitastor/vitastor)** [![GitHub_Stars](https://img.shields.io/github/stars/vitastor/vitastor?style=social&color=white)](https://github.com/vitastor/vitastor/stargazers) — Fast, lightweight software-defined distributed block storage engine engineered for low-latency NVMe virtualization and Kubernetes CSI workloads.

---

### 🏗️ Unified Distributed Storage & SDS Platforms

- **[Ceph](https://github.com/ceph/ceph)** [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers) — Industry-standard unified distributed storage system delivering block (RBD), S3/Swift object (RGW), and POSIX file (CephFS) storage with zero single points of failure.
- **[JuiceFS](https://github.com/juicedata/juicefs)** [![GitHub_Stars](https://img.shields.io/github/stars/juicedata/juicefs?style=social&color=white)](https://github.com/juicedata/juicefs/stargazers) — High-performance POSIX-compatible distributed filesystem built atop Redis/PostgreSQL metadata engines and S3-compatible object storage backends.
- **[GlusterFS](https://github.com/gluster/glusterfs)** [![GitHub_Stars](https://img.shields.io/github/stars/gluster/glusterfs?style=social&color=white)](https://github.com/gluster/glusterfs/stargazers) — Scalable, distributed network filesystem aggregating disk and memory resources from multiple servers into a single global namespace.
- **[CubeFS](https://github.com/cubefs/cubefs)** [![GitHub_Stars](https://img.shields.io/github/stars/cubefs/cubefs?style=social&color=white)](https://github.com/cubefs/cubefs/stargazers) — CNCF-graduated cloud-native storage platform providing simultaneous S3-compatible object storage, POSIX file storage, and HDFS interfaces for big data and AI.
- **[MooseFS](https://github.com/moosefs/moosefs)** [![GitHub_Stars](https://img.shields.io/github/stars/moosefs/moosefs?style=social&color=white)](https://github.com/moosefs/moosefs/stargazers) — Fault-tolerant, network-distributed file and storage system spreading data across commodity nodes with transparent snapshots and trash retention.
- **[Sheepdog](https://github.com/sheepdog/sheepdog)** [![GitHub_Stars](https://img.shields.io/github/stars/sheepdog/sheepdog?style=social&color=white)](https://github.com/sheepdog/sheepdog/stargazers) — Distributed block storage system for QEMU/KVM virtualization providing volume management, snapshots, and cloning without central metadata bottlenecks.

---

### 🛠️ Storage Gateways, S3 Clients & Sync Tools

- **[LocalStack](https://github.com/localstack/localstack)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers) — Fully functional local AWS cloud stack enabling offline emulation and integration testing of Amazon S3 buckets, events, and EBS workflows.
- **[Rclone](https://github.com/rclone/rclone)** [![GitHub_Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers) — The "Swiss army knife of cloud storage" supporting bidirectional sync, encryption, mounting, and transfer across 70+ object and cloud storage providers.
- **[s3fs-fuse](https://github.com/s3fs-fuse/s3fs-fuse)** [![GitHub_Stars](https://img.shields.io/github/stars/s3fs-fuse/s3fs-fuse?style=social&color=white)](https://github.com/s3fs-fuse/s3fs-fuse/stargazers) — FUSE-based filesystem allowing Linux and macOS systems to mount Amazon S3 and S3-compatible buckets as local POSIX directories.
- **[Mountpoint for Amazon S3](https://github.com/awslabs/mountpoint-s3)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/mountpoint-s3?style=social&color=white)](https://github.com/awslabs/mountpoint-s3/stargazers) — High-throughput Rust-based file client from AWS translating local file operations into parallel S3 GET/PUT requests for AI/ML training workloads.
- **[s5cmd](https://github.com/peak/s5cmd)** [![GitHub_Stars](https://img.shields.io/github/stars/peak/s5cmd?style=social&color=white)](https://github.com/peak/s5cmd/stargazers) — Parallel S3 and local filesystem execution tool written in Go delivering up to 12x faster bulk upload, download, and sync speeds than standard CLIs.
- **[s3cmd](https://github.com/s3tools/s3cmd)** [![GitHub_Stars](https://img.shields.io/github/stars/s3tools/s3cmd?style=social&color=white)](https://github.com/s3tools/s3cmd/stargazers) — Classic command-line tool for managing data in Amazon S3 and S3-compatible object storage services.
- **[MinIO Client (mc)](https://github.com/minio/mc)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/mc?style=social&color=white)](https://github.com/minio/mc/stargazers) — Modern alternative to UNIX commands (`ls`, `cp`, `mirror`, `diff`) for S3-compatible object storage and local filesystems.
- **[Goofys](https://github.com/kahing/goofys)** [![GitHub_Stars](https://img.shields.io/github/stars/kahing/goofys?style=social&color=white)](https://github.com/kahing/goofys/stargazers) — High-performance, POSIX-ish Amazon S3 file system written in Go prioritizing throughput over strict POSIX compliance.

---

## 📊 Sector Overview & Market Dynamics

The global cloud object and block storage market is estimated at **$110B–$130B+ annually** (projected to exceed $200B by 2028) driven by AI/ML data lakes, cloud-native Kubernetes workloads, and enterprise backup modernization. The sector is **moderately concentrated (oligopolistic at the top)**—hyperscalers (AWS, Microsoft Azure, Google Cloud) capture the majority of enterprise spend, while specialized zero-egress challengers (Cloudflare R2, Backblaze B2, Wasabi) and open-source SDS platforms compete aggressively on price-performance and data portability.

---

## ☁️ SaaS & Hosted Cloud Platforms

> **🏢 Sorted by Company Size:** Commercial platforms below are ordered in descending order by parent company market capitalization / annual revenue.

| Platform | Company / Parent | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier Limits | Key Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Microsoft Azure Blob & Managed Disks** | Microsoft (`MSFT`) | ~$3.1T Market Cap / ~$245B Annual Revenue | **$0.018/GB/month** (Blob Hot LRS); **$0.04/GB/month** (Standard SSD Managed Disk) | **12-month Free Tier:** 5 GB LRS Blob Storage + 64 GB Managed Disk (P6/S6) | Tiered object storage (Hot, Cool, Cold, Archive) and Ultra Disk block volumes |
| **Amazon S3 & Amazon EBS** | Amazon (`AMZN`) | ~$2.3T Market Cap / ~$620B Annual Revenue | **$0.023/GB/month** (S3 Standard); **$0.08/GB/month** (EBS gp3) | **12-month Free Tier:** 5 GB S3 Standard (20K GET, 2K PUT) + 30 GB EBS | Industry-standard S3 object storage and high-IOPS NVMe EBS block volumes |
| **Google Cloud Storage & Persistent Disk** | Alphabet (`GOOGL`) | ~$2.1T Market Cap / ~$340B Annual Revenue | **$0.020/GB/month** (Standard Regional); **$0.04/GB/month** (Standard PD) | **Always Free:** 5 GB-months Regional Storage (US) + 30 GB-months Standard PD | Global multi-region object buckets and Hyperdisk/Persistent Disk block storage |
| **Oracle Cloud Infrastructure (OCI) Storage** | Oracle (`ORCL`) | ~$480B Market Cap / ~$54B Annual Revenue | **$0.0255/GB/month** (Object Standard); **$0.0255/GB/month** (Block Volume) | **Always Free:** 20 GB Object Storage + 200 GB Block Volume + 10 TB/month egress | S3-compatible Object Storage, $0.0026/GB Archive, and generous free egress |
| **Cloudflare R2** | Cloudflare (`NET`) | ~$38B Market Cap / ~$1.6B Annual Revenue | **$0.015/GB/month** (Standard Storage, $0.00 egress) | **Always Free:** 10 GB/month storage + 1M Class A ops + 10M Class B ops | S3-compatible distributed object storage with zero egress fees |
| **Pure Storage Cloud Block Store** | Pure Storage (`PSTG`) | ~$20B Market Cap / ~$3.1B Annual Revenue | **$0.12/GB/month** (AWS Marketplace starting estimate) | **30-day Free Trial** (via AWS/Azure Marketplace evaluation) | Enterprise FlashArray block storage, Purity deduplication, Portworx K8s storage |
| **DigitalOcean Spaces & Volumes** | DigitalOcean (`DOCN`) | ~$3.5B Market Cap / ~$780M Annual Revenue | **$5.00/month** (Spaces: 250 GB + 1 TB egress); **$0.10/GB/month** (Volumes) | **60-day Free Trial** ($200 promotional credit for new accounts) | S3-compatible object storage with built-in CDN and NVMe block volumes |
| **Backblaze B2 Cloud Storage** | Backblaze (`BLZE`) | ~$350M Market Cap / ~$125M Annual Revenue | **$6.00/TB/month** ($0.006/GB/month, free egress up to 3x stored) | **Always Free:** 10 GB storage + 1 GB/day download | Cost-effective S3-compatible object storage with predictable pricing |
| **Wasabi Hot Cloud Storage** | Wasabi Technologies | Private (~$1.1B Valuation) | **$6.99/TB/month** ($0.0069/GB/month, $0.00 egress & API fees) | **30-day Free Trial** (up to 1 TB storage, no credit card required) | High-speed S3-compatible object storage with zero egress or API request charges |
| **MinIO AIStor (Enterprise)** | MinIO | Private (~$1B Valuation) | **$0.02/GB/month** (Enterprise license starting estimate) | **30-day Free Trial** (full enterprise feature evaluation) | Exabyte-scale bare-metal S3 performance, global federation, KMS integration |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Object-Block-Storage&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Object-Block-Storage&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines when adding tools:
1. **Open-Source Projects:** Include the official GitHub URL, a concise single-sentence description, and the GitHub_Stars_Badge (`https://img.shields.io/github/stars/{owner}/{repo}?style=social&color=white`) linking to the stargazers page. Maintain descending star-count order within each section.
2. **SaaS / Hosted Platforms:** Keep commercial entries strictly separate from open-source tools and include verified pricing, company size, and free-tier details.
3. Submit a Pull Request with clear commit messages.

---

## 💖 Support

Thank you for exploring **Awesome Cloud Object & Block Storage**! 🙏 If this curated directory saved you time or helped you architect a resilient cloud storage stack:

- ⭐ **Star** this repository to help others discover it!
- 🍴 **Fork** it to customize your own infrastructure reference.
- 📢 **Share** it with your DevOps, SRE, and Cloud Architecture teams.
- 👤 **Follow** [@ishandutta2007](https://github.com/ishandutta2007) on GitHub for more curated open-source directories.
- ☕ **Buy a coffee / Sponsor** ongoing open-source curation via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).
