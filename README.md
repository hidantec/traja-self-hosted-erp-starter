# TRAJA — Self-Hosted Distribution ERP, Accounting & GPS Field Sales Suite

> **Stop paying $20–$40/user/month for fragmented accounting & field sales SaaS.** Own the full production-tested monorepo (`Fastify + PostgreSQL/PostGIS + Next.js 16 + Expo React Native`) and run it on your own server with **$0/seat recurring fees**.

[![TRAJA Landing Page & ROI Calculator](https://img.shields.io/badge/Live_Overview_%26_ROI-hidantec.github.io%2Ftraja-0B6E65?style=for-the-badge)](https://hidantec.github.io/traja/)
[![Get Full Source Kit](https://img.shields.io/badge/Buy_on_Gumroad-$99_USD-F0552A?style=for-the-badge)](https://hidantec.gumroad.com/l/traja-erp)
[![Tests Passing](https://img.shields.io/badge/Automated_Tests-1%2C174%2B_Passing-1E9E5A?style=for-the-badge)](#verified-engineering-metrics)

---

## Architecture Overview

TRAJA unifies **Field Sales Force Automation (SFA)** with **Double-Entry Accounting, Tax & Multi-Warehouse Inventory** in one cohesive, white-label-ready codebase:

```text
┌─────────────────────────────┐      ┌──────────────────────────────────┐
│  apps/field (Expo / PWA)    │      │  apps/dashboard (Next.js 16)     │
│  • PostGIS GPS Check-In     │      │  • 65 Static & Dynamic Routes    │
│  • Local Face Verification  │◄────►│  • Live Tracking Map (Leaflet)   │
│  • Offline Sales Order Queue│      │  • Accounting, Stock & WhiteLabel│
└──────────────┬──────────────┘      └────────────────┬─────────────────┘
               │              REST + RLS              │
               └──────────────────┬───────────────────┘
                                  ▼
               ┌──────────────────────────────────────┐
               │  apps/api (Fastify 5 + Node.js 22)   │
               │  • 94 PostgreSQL + PostGIS Migrations│
               │  • Row-Level Security (Multi-Branch) │
               │  • AES-256-GCM Media & TOTP 2FA      │
               └──────────────────────────────────────┘
```

---

## Verified Engineering Metrics

| Layer | Stack | Verification Status |
| :--- | :--- | :--- |
| **Database** | PostgreSQL 16 + PostGIS 3.5 | **94 SQL migrations** (`001`–`094`), strict tenant RLS (`traja_tenant_visible`) |
| **Backend API** | Fastify 5 + `sharp` + `exceljs` | **671 / 671 tests passing** across 114 test suites (`0` failures) |
| **Web Portal** | Next.js 16 (Turbopack) + React 19 + Leaflet | **407 / 407 tests passing** + `next build` **65 / 65 routes** compiled cleanly |
| **Mobile Field** | Expo React Native + Expo Router + Web PWA | **96 / 96 tests passing** + `expo export --platform web` (`880` modules) |

---

## Core Modules Included in Full Commercial Kit

### 1. Anti-Fake GPS Field Sales Automation
- **PostGIS Geofencing & Mock-GPS Detection:** Enforces branch/customer check-in radius and flags anomalous GPS jumps.
- **Local Biometric Face Verification + Device Binding:** Built with `sharp` pixel-descriptor cosine similarity (`$0` external AI API cost!).
- **AES-256-GCM Visit Evidence:** Automatically strips device EXIF/GPS metadata and encrypts evidence photos at rest.
- **Offline-First Sales Orders:** Field reps can check in and record orders even in zero-signal areas; syncs automatically when online.

### 2. Double-Entry Accounting, Tax & Multi-Warehouse Inventory
- **Inventory & Supply Chain:** Multi-warehouse stock cards, stock-take (`opname`), inter-branch transfers, serial/batch & expiry tracking, landed cost, and RMA returns.
- **Accounting & Finance:** Sales deposits (DP), withholding tax (`PPh 23`), cheques/giro, CSV bank reconciliation, fixed assets with monthly depreciation, multi-currency FX revaluation, and project cost centers.
- **Governance & White-Label:** Custom company logo/brand/color directly from Settings, granular multi-branch RBAC, TOTP 2FA, scheduled DB backups, and 14-day pilot & rollback checklists.

---

## What's in This Repository vs. Full Commercial Kit

This public showcase repository provides the **production Docker orchestration (`docker-compose.prod.yml`)**, environment specification (`.env.example`), and full deployment checklist (`PUBLISH-CHECKLIST.md`).

To obtain the **complete commercial monorepo (`apps/api`, `apps/dashboard`, `apps/field`)** with 10-minute Docker setup & unlimited agency white-label deployment rights:

- 🌐 **Landing Page, Posters & ROI Calculator:** **[https://hidantec.github.io/traja/?lang=en](https://hidantec.github.io/traja/?lang=en)**
- 🌍 **Global USD Instant Checkout (Gumroad — $99 Early Bird):** **[https://hidantec.gumroad.com/l/traja-erp](https://hidantec.gumroad.com/l/traja-erp)**
- 🛒 **Indonesia Instant Checkout (Lynk.id — IDR 799,000):** **[https://lynk.id/tecers/ppxwx50kgxwq](https://lynk.id/tecers/ppxwx50kgxwq)**
- 💬 **White-Label Setup / Enterprise Inquiries:** Email `hidan.tecers@gmail.com` or WhatsApp **[+62 812-2190-0326](https://wa.me/6281221900326)**
