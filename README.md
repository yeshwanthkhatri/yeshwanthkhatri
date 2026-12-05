<div align="center">

# Hi, I'm Yashwanth Khatri 👋

### Full-Stack & Cross-Platform Product Engineer
**Engineering complete product ecosystems - from silicon to screen.**

[![Availability](https://img.shields.io/badge/Status-Open%20to%20Senior%20Product%20Engineering%20Roles-059669?style=for-the-badge)](https://linkedin.com/in/yashwanth-khatr)
[![Notice Period](https://img.shields.io/badge/Notice%20Period-30%20Days-0284C7?style=for-the-badge)](#recruiter-fast-track)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yashwanth--khatr-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yashwanth-khatr)
[![Email](https://img.shields.io/badge/Email-yeshwanth.khatri123%40gmail.com-4F46E5?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yeshwanth.khatri123@gmail.com)

`React.js` • `Next.js` • `React Native (iOS & Android)` • `Node.js` • `TypeScript` • `BLE Hardware SDK` • `Figma Design Tokens`

</div>

---

## ⚡ At a Glance

Product-minded **Full-Stack & Cross-Platform Engineer** with **4+ years** of production experience architecting end-to-end web storefronts, enterprise ERPs, real-time BLE hardware systems, and cross-platform iOS & Android ecosystems from ground zero.

| Metric | Impact | Focus Area |
| :--- | :--- | :--- |
| **4+ Years** | Production Experience | Zero-to-one product delivery |
| **50+ Apps** | Shipped to Production | iOS, Android, Next.js & Enterprise ERP |
| **5 Native** | React Native Ecosystems | BLE hardware, GPS geofencing & offline sync |
| **< 200ms** | API & SSR Latency | 95+ Lighthouse Core Web Vitals |

---

## 🛠️ Core Technical Stack

- **Frontend & Design Systems:** React.js, Next.js (SSR / ISR / SEO), TypeScript, JavaScript (ES6+), Tailwind CSS, HTML5, CSS3, Redux Toolkit, Figma, Semantic Design Tokens
- **Mobile Engineering:** React Native (iOS & Android), Bluetooth Low Energy (BLE) Hardware SDKs, Offline SQLite Sync, 100m Haversine GPS Geofencing, Firebase Cloud Messaging (FCM), Android App Links
- **Backend & Databases:** Node.js, Express.js, RESTful APIs, MVC Architecture, MongoDB, Mongoose, PostgreSQL / SQL Fundamentals, JWT & Role-Based Access Control (RBAC)

---

## 🚀 Flagship Ecosystems & Shipped Products

### 1. Brickbucket Buyer App & Storefront
> **Live Production** • `React Native (Android / iOS)` • `Next.js SSR` • `Redux Toolkit` • `App Links`

End-to-end quick-commerce mobile app and SEO-optimized Next.js storefront for 1-hour and scheduled construction material delivery. Features guest-to-user cart merging, Brick Points loyalty rewards, dynamic multi-filter sorting, and Android App Links.
- 📱 **Mobile App:** [Google Play Store (`com.brickbucket.buyer`)](https://play.google.com/store/apps/details?id=com.brickbucket.buyer)
- 🌐 **Web Storefront:** [brickbucket.in](https://brickbucket.in)

---

### 2. Measurit — BLE Spatial Measurement App
> **Enterprise / Hardware Suite** • `React Native` • `GLM BLE SDK` • `GPS Validation` • `Node.js API`

React Native app integrated with **GLM Bluetooth Low Energy (BLE) laser rangefinder** hardware & SDK. Captures live distance streams, auto-calculates room/project surface areas, validates GPS coordinates, and generates instant client quotations.

```
[GLM BLE Rangefinder] ──(GATT)──▶ [Native SDK Stream Parser] ──▶ [Geometric Area Engine] ──▶ [Offline Sync / REST API]
```

---

### 3. Delivery Partner App & Dispatch Web
> **Live Web Portal • Partner Auth** • `React Native` • `Google Maps API` • `100m Geofencing`

Cross-platform React Native app and dispatch web portal for live shipment routing, Google Maps polylines, 100m Haversine geofencing verification, multipart proof-of-delivery photo uploads, and OTP handoffs.
- 🌐 **Live Portal:** [brickbucket.in/delivery](https://brickbucket.in/delivery)

---

### 4. Krafto Tiles Brand & E-Catalogue Platform
> **Live Production** • `React.js` • `Tailwind CSS` • `HTML5 / CSS3`

High-craft responsive brand website and interactive tile e-catalogue engineered for fast load performance and Core Web Vitals.
- 🌐 **Live Site:** [kraftotiles.com](https://kraftotiles.com/)

---

### 5. Enterprise Operations Suite (Supplier, Field, Marketing & ERP)
- **Brickbucket Supplier App** (`React Native`, `FCM Alerts`, `Live RFQ`) — Merchant console for real-time order acceptance, inventory pricing, dispatch scheduling, and settlement tracking.
- **Field Associate & Marketing Associate Apps** (`Offline Persistence`, `GPS Check-ins`, `Camera Pipeline`, `Lead CRM`) — Two dedicated React Native field operations apps with offline-first local storage, tamper-proof GPS check-ins, and document pipelines.
- **Brickbucket ERP & Internal Admin Console** (`React.js`, `Node.js / Express`, `RBAC & JWT`, `MongoDB`) — Centralized web operations dashboard managing catalog SKUs, RFQ negotiation workflows, multi-tier RBAC, returns/case management, and logistics dispatch.

---

## 🧠 Deep-Dive Engineering Case Studies
*Built for edge cases, not just happy paths.*

<details>
<summary><strong>01. Hardware Telemetry & Spatial Engine (Measurit)</strong> — Live GATT streaming & geometric area solver</summary>

- **BLE SDK Lifecycle & Unmount Cleanup:** Dedicated React Native native-bridge hooks managing Bluetooth peripheral discovery, automatic reconnection, and strict event-listener teardown on unmount to eliminate memory leaks.
- **Debounce Filtering & Hex Stream Parsing:** Decoded raw hexadecimal GATT characteristic packets into calibrated metric/imperial readings with debounce guards to prevent duplicate trigger captures.
- **Geometric Area Solver & Instant Quote Sync:** Automated perimeter, deduction, and surface-area solvers mapped directly to SKU material quantities with offline-ready PDF estimates.
- **Outcome:** Zero-error live hardware capture and instant on-site client estimates, cutting manual measurement turnaround by **over 80%**.

</details>

<details>
<summary><strong>02. Multi-Sided Quick-Commerce Ecosystem (Brickbucket)</strong> — Synchronizing 5+ apps & Next.js SSR</summary>

- **Shared Design Tokens:** Standardized spacing, typography, and semantic color tokens across Customer, Supplier, Field, Marketing, and Delivery apps for cross-platform UI parity.
- **Next.js SSR Storefront & Guest-to-User Cart Merge:** SEO-friendly dynamic category/location pages with server-side rendering and atomic cart merging when anonymous shoppers authenticate via OTP.
- **Node.js / Express MVC APIs & Killed-State FCM Deep Linking:** RBAC-secured REST endpoints (`<200ms` latency) and Firebase Cloud Messaging data payloads that route urgent RFQ alerts directly into active screens even from a killed app state.
- **Outcome:** Unified real-time order lifecycle across web and mobile surfaces with **95+ Lighthouse scores**.

</details>

<details>
<summary><strong>03. Last-Mile Geofencing & Offline Field Resilience</strong> — 100m Haversine & zero-data-loss queues</summary>

- **100m Haversine Geofencing Validation:** Real-time coordinate distance checks inside the Delivery Partner app, unlocking final handoff actions only within the verified 100-meter site radius.
- **Optimistic Local State Queues:** Persisted field inspections, GPS timestamps, and lead forms in local SQLite/storage queues that automatically reconcile with Node.js APIs when connectivity resumes.
- **Multipart Photo Proof Before OTP Release:** Enforced compressed camera proof-of-delivery uploads prior to customer OTP verification for an auditable chain of custody.
- **Outcome:** Verifiable proof of delivery on every trip and zero data loss in low-network zones.

</details>

---

## 🎨 Design-to-Engineering Workflow

1. **01 • Product R&D & Schema** — Turning rough business concepts without PRDs into normalized data models, entity relationships, and clear API contracts.
2. **02 • Figma UI/UX & Tokens** — Defining semantic color variables, 8pt spacing grids, and responsive typography ramps for cross-platform visual parity.
3. **03 • Modular Component Build** — Shipping clean, reusable component primitives across React, Next.js, React Native, and MVC Node.js/Express services.
4. **04 • Production Hardening** — Enforcing error boundaries, token-refresh interceptors, Core Web Vitals optimization, and crash-free store releases.

---

## 💼 Experience & Education

- **Full-Stack & React Native Product Engineer** — *Premitus Software Solutions / Brickbucket* (`4+ Years Experience`)
- **B.Tech in Electrical & Electronics Engineering** — *Andhra Loyola Institute of Engineering & Technology* (`2017 – 2021`)

---

## 📬 Recruiter Fast-Track

- **Location:** Vijayawada *(Open to Bengaluru, Noida, Hyderabad & Remote)*
- **Notice Period:** 30 Days
- **Email:** [yeshwanth.khatri123@gmail.com](mailto:yeshwanth.khatri123@gmail.com)
- **Phone / WhatsApp:** `+91 9908023400`
- **LinkedIn:** [linkedin.com/in/yashwanth-khatr](https://linkedin.com/in/yashwanth-khatr)
