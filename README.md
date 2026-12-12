# Awesome-Cloud-Object-Block-Storage
# Awesome-Cloud-Object-Block-Storage

<div align="center">

<!-- Animated SVG Banner -->
<img src="assets/banner.svg" alt="Awesome Cloud Object & Block Storage Banner" width="100%" />

# 🗄️ Awesome Cloud Object & Block Storage 🚀

[![Awesome](https://awesome.re)](https://awesome.re)
[![Discord](https://shields.io)](https://discord.com)
[![GitHub Followers](https://shields.io)](https://github.com)

**A curated directory of open-source S3-compatible object stores, cloud-native distributed block storage engines, software-defined storage (SDS) platforms, and enterprise SaaS cloud storage providers.**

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

> **🌟 Sorted by GitHub Stars:** All open-source projects below are ordered in descending order by GitHub star count within each category. Click any badge to explore its stargazers.

### 🪣 S3-Compatible Object Storage Engines

- **[MinIO](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-performance, Kubernetes-native S3-compatible object storage server engineered for AI/ML workloads, data lakes, and multi-cloud private infrastructure.
- **[SeaweedFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Fast distributed storage system for blobs, objects, files, and data lakes with O(1) disk seek latency, S3 API compatibility, and cloud tiering.
- **[RustFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-performance distributed object storage system written in Rust featuring full S3 protocol compatibility, memory safety, and Apache 2.0 licensing.
- **[Garage](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Lightweight, geo-distributed S3-compatible object store written in Rust tailored for self-hosting across heterogeneous commodity hardware and unreliable networks.
- **[VersityGW](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-speed S3 translation gateway written in Go that exposes existing POSIX file systems and high-performance parallel storage clusters via the S3 protocol.
- **[Zenko CloudServer](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Open-source Amazon S3-compatible object storage server by Scality enabling multi-cloud data routing and local S3 API emulation.
- **[Ceph Object Gateway (RGW)](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Multi-site, enterprise-grade S3 and OpenStack Swift compatible object storage interface built atop the RADOS distributed storage cluster.
- **[LeoFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Highly available, distributed, eventually consistent S3-compatible object and blob storage system built in Erlang.
- **[Swift (OpenStack)](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Distributed, eventually consistent object and blob storage engine designed to scale horizontally across standard commodity servers.

---

### 🧱 Cloud-Native & Kubernetes Block Storage

- **[Longhorn](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — CNCF-incubating, lightweight, reliable distributed block storage system for Kubernetes featuring incremental snapshots, cross-cluster disaster recovery, and an intuitive UI.
- **[OpenEBS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Leading open-source Container Attached Storage (CAS) platform turning local NVMe disks and replicated pools into dynamic Kubernetes block volumes via Mayastor.
- **[Rook](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — CNCF-graduated cloud-native storage orchestrator for Kubernetes that automates deployment, scaling, and healing of Ceph block, object, and file storage.
- **[LINSTOR](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-performance software-defined block storage orchestrator leveraging DRBD kernel replication and NVMe-oF for ultra-low-latency Linux and Kubernetes volumes.
- **[TopoLVM](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Capacity-aware CSI plugin for Kubernetes that dynamically provisions raw block and filesystem persistent volumes directly atop Linux LVM2 volume groups.
- **[Curve](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Cloud-native distributed block and file storage system developed by NetEase supporting high-IOPS cloud disks and S3 object storage backends.
- **[Vitastor](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Fast, lightweight software-defined distributed block storage engine engineered for low-latency NVMe virtualization and Kubernetes CSI workloads.
- **[Cinder (OpenStack)](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Open-source block storage service providing self-service provisioning, snapshots, and volume cloning across dozens of enterprise storage backends.

---

### 🏗️ Unified Distributed Storage & SDS Platforms

- **[Ceph](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Industry-standard unified distributed storage system delivering block (RBD), S3/Swift object (RGW), and POSIX file (CephFS) storage with zero single points of failure.
- **[GlusterFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Scalable, distributed network filesystem aggregating disk and memory resources from multiple servers into a single global namespace.
- **[JuiceFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-performance POSIX-compatible distributed filesystem built atop Redis/PostgreSQL metadata engines and S3-compatible object storage backends.
- **[CubeFS](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — CNCF-graduated cloud-native storage platform providing simultaneous S3-compatible object storage, POSIX file storage, and HDFS interfaces for big data and AI.
