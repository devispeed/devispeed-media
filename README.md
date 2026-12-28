# DeviSpeed Media Distribution Layer (DMDL)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Active](https://img.shields.io/badge/Status-Active-green.svg)](#)

## 🌐 Overview

The **DeviSpeed Media Distribution Layer (DMDL)** is a high-performance, edge-optimized media distribution engine designed for multi-tenant micro-store architectures. This repository serves as the **Public Edge-Delivery Layer**, providing low-latency access to static assets via global CDNs (Content Delivery Networks) such as jsDelivr.

## 🏗️ Architecture & Data Integrity

To ensure maximum uptime and absolute data integrity, the DMDL operates on a decoupled architecture. It is critical to understand the distinction between the **Distribution Layer** and the **Primary Storage Layer**:

### 1. Public Distribution Layer (This Repository)
* **Purpose:** High-speed, global delivery of processed assets to client frontends.
* **Optimization:** Assets are optimized for rapid edge-caching and minimal Time-to-First-Byte (TTFB).
* **Scope:** Contains only the "active-serving" version of media assets.

### 2. Primary Immutable Storage (Private Pipeline)
* **Security:** Master assets and original high-resolution media are **not** stored in this public repository.
* **Redundancy:** All primary data is managed through a separate, private, and encrypted-at-rest backup pipeline.
* **Disaster Recovery:** In the event of a regional outage or distribution layer failure, the system is designed to re-sync from the **Private Immutable Vault**, ensuring zero data loss and continuous service availability.

## 🚀 Key Features

- **Multi-Tenant Isolation:** Logical separation of media assets via structured pathing.
- **Edge-Optimized:** Designed specifically for integration with Cloudflare Workers and global CDN edge nodes.
- **High Availability (HA):** Decoupled distribution ensures that frontend delivery remains unaffected by backend maintenance cycles.
- **Zero-Trust Integrity:** Distributed architecture prevents single-point-of-failure (SPOF) scenarios.

## 🛠️ Integration

This layer is consumed programmatically by the `devispeed-api` and integrated into client-side environments via:
`https://cdn.jsdelivr.net/gh/devispeed/devispeed-media@main/{tenant_id}/{asset_path}`

---

## ⚖️ Disclaimer

This repository is a component of the DeviSpeed ecosystem. Unauthorized modification of the distribution paths may lead to service disruption for connected tenants.

---
*Developed by [Devi Speed](https://github.com/devispeed) — Engineering High-Availability Micro-Services.*
