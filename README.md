# Root2Route — Digital Agrarian B2B Platform (Frontend) 🌾

[![Angular](https://img.shields.io/badge/Angular-21.2-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.1-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.5-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Vitest](https://img.shields.io/badge/Vitest-4.0-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-Private-grey?style=for-the-badge)](#)

> Modern, multi-tenant B2B agricultural trading, logistics management, real-time auctioning, and AI-driven plant disease diagnostics platform built with **Angular 21** and modern reactive design patterns.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [🏢 Organization Portal (B2B Sellers & Buyers)](#-organization-portal-b2b-sellers--buyers)
  - [🛡️ Super Admin Control Plane](#️-super-admin-control-plane)
  - [👤 User & Team Workspace](#-user--team-workspace)
  - [🤖 AI Plant Diagnostics & Knowledge Base](#-ai-plant-diagnostics--knowledge-base)
  - [💳 Financials, Wallet & PayTabs Gateway](#-financials-wallet--paytabs-gateway)
- [System Architecture](#-system-architecture)
  - [Architecture Flow Diagram](#architecture-flow-diagram)
  - [Core Architectural Decisions](#core-architectural-decisions)
- [Project Directory Structure](#-project-directory-structure)
- [Authentication & Role-Based Access Control (RBAC)](#-authentication--role-based-access-control-rbac)
  - [JWT Token Claims Structure](#jwt-token-claims-structure)
  - [Route Guard Pipeline](#route-guard-pipeline)
  - [HTTP Interceptors](#http-interceptors)
- [API Integration Overview](#-api-integration-overview)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Development Server](#development-server)
  - [Production Build](#production-build)
  - [Running Unit Tests](#running-unit-tests)
- [Configuration & Deployment](#-configuration--deployment)
  - [Backend Endpoints](#backend-endpoints)
  - [Vercel Deployment Configuration](#vercel-deployment-configuration)
- [Engineering Standards & Best Practices](#-engineering-standards--best-practices)
- [Implementation Status](#-implementation-status)

---

## 📖 Overview

**Root2Route** is an enterprise-grade digital agriculture ecosystem designed to bridge the gap between agricultural producers, agribusinesses, and commercial buyers. The platform provides end-to-end management for commodity cataloging, real-time auction bidding, order processing, freight shipment tracking, organization-level financial wallets, and computer vision-based plant pathology.

The frontend is architected as a high-performance **Single Page Application (SPA)** using **Angular 21 Standalone Components**, eliminating legacy `NgModules` in favor of declarative imports, fine-grained **Angular Signals** for reactive state, and the modern `inject()` dependency injection paradigm.

---

## ✨ Key Features

### 🏢 Organization Portal (B2B Sellers & Buyers)

- **Executive Analytics Dashboard:** Real-time KPI summaries (revenue, pending orders, active auctions, conversion trends) with Chart.js time-series visualizations.
- **Product & Inventory Management:** Multi-status product catalog (Draft, Approved, Pending Review, Rejected) with multipart/form-data media uploads, SKU tracking, and stock counters.
- **Dynamic B2B Auctions:** Create and manage commercial produce auctions with starting prices, minimum increments, reserve thresholds, and live bid tracking.
- **Order Pipeline & Fulfillment:** Process received wholesale orders through lifecycle states (`Pending`, `Confirmed`, `In Preparation`, `Shipped`, `Delivered`, `Cancelled`).
- **Shipment & Logistics Tracker:** Dispatch orders with carrier information, live tracking numbers, driver phone contacts, and multi-stage delivery statuses.
- **Real-Time B2B Negotiation Chat:** In-app messaging rooms with smart polling (`RxJS switchMap + timer`), unread counts, and an interactive direct offer mechanism (accept/reject custom quotes).
- **Organization Settings & Branding:** Update organization metadata, contact information, business address, and dynamic logo assets.
- **Reporting & Data Export:** One-click automated export of orders, products, and financial ledgers into downloadable **CSV** and **PDF** formats.
- **Reviews & Ratings:** Aggregated buyer satisfaction scoring and feedback moderation.

### 🛡️ Super Admin Control Plane

- **Platform-Wide Governance:** Centralized command center monitoring gross platform revenue, collected platform commission fees, and incoming organization approval requests.
- **Organization Verification:** Review, approve, or reject business registrations with custom review notes and audit history.
- **User Moderation & Access Control:** Searchable directory of all platform users with instant account status toggles (`Active` vs. `Blocked`).
- **Product Catalog Moderation:** Supervise and verify agricultural listings across organizations before public market visibility.
- **Botanical Plant Encyclopedia:** Curate botanical species catalogs, scientific classifications, optimal planting seasons, and step-by-step agricultural cultivation guides.
- **Financial Ledger & Withdrawal Processing:** Review pending organization withdrawal disbursements with approval/rejection notes and transaction tracing.
- **Commission Fee Management:** Dynamically configure platform transaction fees and commission percentages.
- **System-Wide Audit Logs:** Searchable compliance log capturing system events (`Create`, `Update`, `Delete`) across all core entities with detailed payload inspection.

### 👤 User & Team Workspace

- **Multi-Tenant Organization Switching:** Instant organization context switching with header injection (`X-Organization-Id`) and session token refresh.
- **Team Invitations & Member Onboarding:** Invite colleagues via email with pre-assigned roles; manage outgoing invites and user acceptance flows.
- **Custom Role & Permission Matrix:** Create bespoke organization roles and assign fine-grained permission sets grouped by domain.
- **User Account Management:** Self-service password updates, active organization memberships, and account deletion protocols.

### 🤖 AI Plant Diagnostics & Knowledge Base

- **AI Disease Detection:** Integrated computer vision service (`/api/v1/model-analysis/analyze`) allowing farmers to upload leaf photography for instant disease identification, confidence scoring, and tailored agronomic remediation advice.
- **Cultivation Knowledge Base:** Super Admin-managed plant guides detailing soil preparation, irrigation schedules, and harvest milestones.

### 💳 Financials, Wallet & PayTabs Gateway

- **Organization Wallet:** Balance overview, earnings history, and self-service payout/withdrawal requests.
- **PayTabs Payment Gateway Integration:** Seamless hosted payment initiation and automated transaction status verification (`/api/v1/payment/paytabs/verify/{tranRef}`).
- **Transaction Analytics:** Super Admin and Organization-level transaction breakdowns with gross volume and platform fee metrics.

---

## 🏗️ System Architecture

Root2Route Frontend employs a modular, domain-driven architecture organized around **Core**, **Features**, **Layouts**, and **Shared** design boundaries.

### Architecture Flow Diagram

```mermaid
flowchart TD
    subgraph Client["Angular 21 Client Application"]
        UI["Standalone Components & Pages"]
        Signals["Angular Signals & Computed State"]
        Router["Angular Router (Lazy Routes & Guards)"]
        
        subgraph Interceptors["HTTP Interceptor Pipeline"]
            AuthInt["authInterceptor\n(Bearer JWT + Error Handling)"]
            OrgInt["orgContextInterceptor\n(X-Organization-Id Header)"]
        end

        subgraph Guards["Guard Layer"]
            AuthG["authGuard / noAuthGuard"]
            RoleG["roleGuard (SuperAdmin vs Org)"]
            PermG["permissionGuard (Granular RBAC)"]
        end
    end

    subgraph Backend["Root2Route REST API (ASP.NET Core)"]
        AuthAPI["/api/v1/auth/*"]
        OrgAPI["/api/v1/organizations/* & /dashboard/org/*"]
        SuperAPI["/api/v1/dashboard/superadmin/* & /admin/*"]
        CommerceAPI["/api/v1/product/* & /api/v1/auctions/* & /api/v1/Order/*"]
        MLAPI["/api/v1/model-analysis/* & /api/v1/plant-info/*"]
        PayAPI["/api/v1/payment/paytabs/* & /api/v1/withdrawals/*"]
    end

    UI --> Signals
    UI --> Router
    Router --> Guards
    UI --> Interceptors
    AuthInt --> OrgInt
    OrgInt --> Backend
```

### Core Architectural Decisions

1. **Signals-First Reactivity:** Application state is managed via Angular `signal()`, `computed()`, and `effect()`, avoiding manual subscription tracking and legacy change detection cycles.
2. **Modular Standalone Architecture:** 100% standalone components, directives, and pipes. Zero `NgModules`.
3. **Strict Dependency Injection:** Exclusively utilizes modern `inject(Service)` syntax over traditional constructor parameter injection.
4. **Context-Aware API Communication:** The `orgContextInterceptor` automatically injects the currently selected organization ID (`X-Organization-Id`) into all outgoing HTTP requests.
5. **Unified Error & Notification System:** Global HTTP error interception maps status codes (`401`, `403`, `404`, `500+`) to non-blocking UI notifications powered by `@kareem_elawamy/ultra-alert`.

---

## 📁 Project Directory Structure

```text
root2route-frontend/
├── public/                               # Static public assets & favicons
│   ├── favicon.ico
│   └── image.png
├── src/
│   ├── assets/
│   │   └── images/                       # Application backgrounds & branding assets
│   ├── app/
│   │   ├── core/                         # Singleton services, guards, interceptors & models
│   │   │   ├── guards/
│   │   │   │   ├── auth.guard.ts         # Protects authenticated routes
│   │   │   │   ├── no-auth.guard.ts      # Redirects authenticated users from login
│   │   │   │   ├── role.guard.ts         # Directs users to Super Admin vs Org Portal
│   │   │   │   ├── super-admin.guard.ts  # Restricts control plane to Super Admins
│   │   │   │   └── permission.guard.ts   # Evaluates specific JWT permissions
│   │   │   ├── interceptors/
│   │   │   │   ├── auth.interceptor.ts   # Attaches Bearer token & handles HTTP errors
│   │   │   │   └── org-context.interceptor.ts # Injects X-Organization-Id header
│   │   │   ├── model/                    # TypeScript interfaces & DTOs
│   │   │   │   ├── Organization/         # Org overview, bids, orders, product models
│   │   │   │   ├── auth/                 # AuthUser, LoginData, LoginResponse models
│   │   │   │   └── response/             # Standard API envelope ResponseData<T>
│   │   │   └── services/                 # Cross-cutting core services
│   │   │       ├── auth.service.ts       # Authentication, JWT decoding & session
│   │   │       ├── org-context.service.ts# Multi-tenant state & organization switcher
│   │   │       ├── payment.service.ts    # Admin payment transactions service
│   │   │       ├── paytabs.service.ts    # PayTabs checkout & verification
│   │   │       ├── plant-analysis.service.ts # AI plant disease inference client
│   │   │       ├── buyer-auction.service.ts  # Buyer-side auction actions
│   │   │       ├── buyer-order.service.ts    # Buyer-side order creation
│   │   │       ├── withdrawal.service.ts # Payout request & approval service
│   │   │       ├── notification.service.ts   # Notification center service
│   │   │       ├── fcm.service.ts        # Firebase cloud messaging token service
│   │   │       ├── audit-log.service.ts  # Super Admin audit log client
│   │   │       ├── admin-user.service.ts # Super Admin user moderation client
│   │   │       ├── toast.service.ts      # UltraAlert toast wrapper
│   │   │       ├── alert.service.ts      # UltraAlert notification modal wrapper
│   │   │       └── confirm-dialog.service.ts # UltraAlert confirmation dialogs
│   │   ├── features/                     # Feature modules (pages & feature services)
│   │   │   ├── auth/                     # Authentication pages (Login, Forgot, Reset, OTP)
│   │   │   ├── organization/             # Organization Dashboard & sub-pages
│   │   │   │   ├── pages/
│   │   │   │   │   ├── overview-component/ # Main metrics dashboard
│   │   │   │   │   ├── products-component/ # Catalog & product management
│   │   │   │   │   ├── auctions/           # Produce auction management
│   │   │   │   │   ├── orders/             # Order fulfillment & status updates
│   │   │   │   │   ├── shipments/          # Logistics, dispatch & tracking
│   │   │   │   │   ├── chat/               # B2B real-time chat & offers
│   │   │   │   │   ├── members/            # Team members & invitations
│   │   │   │   │   ├── roles/              # Custom RBAC role & permission manager
│   │   │   │   │   ├── reviews/            # Customer ratings & reviews
│   │   │   │   │   ├── wallet/             # Organization wallet & financials
│   │   │   │   │   ├── plant-analysis/     # AI plant leaf disease analyzer
│   │   │   │   │   └── settings/           # Organization profile & branding
│   │   │   │   ├── chat.service.ts
│   │   │   │   ├── dashboard.service.ts
│   │   │   │   ├── members.service.ts
│   │   │   │   ├── order.service.ts
│   │   │   │   ├── report.service.ts
│   │   │   │   ├── reviews.service.ts
│   │   │   │   ├── shipments.service.ts
│   │   │   │   └── organization.routes.ts
│   │   │   ├── super-admin/              # Super Admin Control Plane
│   │   │   │   ├── dashboard/            # Platform revenue & health metrics
│   │   │   │   ├── organizations/        # Organization approval & management
│   │   │   │   ├── users/                # User accounts & access suspension
│   │   │   │   ├── products/             # Global product moderation
│   │   │   │   ├── auctions/             # Global auction supervision
│   │   │   │   ├── plants/               # Botanical catalog & care guides
│   │   │   │   ├── transactions/         # Global payment ledger & PayTabs analytics
│   │   │   │   ├── withdrawals/          # Payout request approval pipeline
│   │   │   │   ├── reports/              # Printable platform summary reports
│   │   │   │   ├── settings/             # Platform commission fee configuration
│   │   │   │   ├── audit-log/            # System audit event explorer
│   │   │   │   └── super-admin.routes.ts
│   │   │   ├── user/                     # Individual user self-service area
│   │   │   │   ├── pages/
│   │   │   │   │   ├── my-invitations/   # Received organization invitations
│   │   │   │   │   ├── change-password/  # Password update form
│   │   │   │   │   └── account-settings/ # Security & account termination
│   │   │   │   └── user.routes.ts
│   │   │   └── payment-result/           # PayTabs redirect landing & verification
│   │   ├── layouts/                      # App shell layouts with navigation
│   │   │   ├── org-layout-component/     # Organization sidebar & header shell
│   │   │   └── super-admin-layout/       # Super Admin dark control plane shell
│   │   ├── shared/                       # Reusable UI components & utilities
│   │   │   └── components/
│   │   │       ├── pagination/           # Reusable data table pagination
│   │   │       ├── skeleton/             # Animated skeleton loaders
│   │   │       ├── stat-chart/           # Chart.js reusable stat card/canvas
│   │   │       ├── not-found/            # 404 error page
│   │   │       └── unauthorized/         # 403 unauthorized page
│   │   ├── app.config.ts                 # Application providers, router & HTTP config
│   │   ├── app.routes.ts                 # Root routing table
│   │   └── app.ts                        # Root component
│   ├── index.html                        # Application entry HTML (Fonts & CDN links)
│   ├── main.ts                           # Client bootstrap entry
│   └── styles.css                        # Tailwind v4 `@theme` design tokens
├── angular.json                          # Angular workspace configuration
├── package.json                          # Project dependencies & scripts
├── tsconfig.json                         # TypeScript configuration
└── vercel.json                           # Production deployment rewrite rules
```

---

## 🔐 Authentication & Role-Based Access Control (RBAC)

Root2Route enforces a multi-layered security and access control model combining standard JSON Web Tokens (JWT), organizational roles, and fine-grained permission claims.

### JWT Token Claims Structure

When a user logs in or switches organizations, the backend issues an access token containing the following verified claims:

| Claim Key | Description | Example / Mapped Value |
| :--- | :--- | :--- |
| `sub` | User unique identifier (GUID) | `"a1b2c3d4-..."` |
| `emailaddress` | User email address | `"farmer@agri-corp.com"` |
| `role` / `Role` | System-level identity role | `"SuperAdmin"`, `"User"` |
| `organizationId` | Active tenant organization GUID | `"f47ac10b-..."` |
| `organizationRole` | Role within the active organization | `"Owner"`, `"Admin"`, `"Manager"` |
| `permission` / `Permission` | Array of granular access strings | `["Permissions.Market.ViewProducts", ...]` |

### Route Guard Pipeline

Routing access is strictly validated across multiple guard layers:

- **`roleGuard` (`/`):** Evaluates authentication state on root route access; automatically redirects unauthenticated users to `/auth/login`, Super Admins to `/admin-dashboard`, and organization users to `/company-dashboard`.
- **`authGuard`:** Protects private feature routes against unauthenticated requests.
- **`noAuthGuard`:** Prevents authenticated users from accessing login and registration pages.
- **`superAdminGuard`:** Restricts `/admin-dashboard/*` strictly to users with the `SuperAdmin` role claim.
- **`permissionGuard(requiredPermission)`:** Evaluates whether the current active user possesses specific permissions (e.g., `Permissions.Auctions.View`, `Permissions.Organization.ManageSettings`). Organization Owners and Super Admins bypass individual permission gates automatically.

### HTTP Interceptors

1. **`authInterceptor`:** Clones outgoing requests and attaches the `Authorization: Bearer <token>` header. Intercepts HTTP error responses:
   - `401 Unauthorized`: Triggers a session expiration toast, clears local storage, and routes to `/auth/login`.
   - `403 Forbidden`: Displays an authorization error toast.
   - `500+ Server Error`: Displays a graceful server error notification.
2. **`orgContextInterceptor`:** Reads the currently selected organization ID from `OrgContextService` and attaches the `X-Organization-Id: <id>` header to API requests.

---

## 🔌 API Integration Overview

All HTTP requests communicate with the Root2Route ASP.NET Core Web API backend (`https://root2route.runasp.net/api/v1/`). Key service groups include:

| API Group | Base Route | Key Operations |
| :--- | :--- | :--- |
| **Authentication** | `/api/v1/auth` | `/login`, `/refresh-token`, `/forget-password`, `/reset-password`, `/verify-otp`, `/change-password` |
| **Organization Context** | `/api/v1/organizations` | `/my` (list memberships), `/{id}` (CRUD), `/{id}/change-owner`, `/{id}/statistics` |
| **Org Analytics** | `/api/v1/dashboard/org/{orgId}` | `/overview`, `/activity-chart`, `/live-bids`, `/latest-orders`, `/export/*` |
| **Products** | `/api/v1/product` | `/GetAll`, `/Organization/{id}`, `/Add`, `/Update`, `/ChangeStatus`, `/Delete/{id}` |
| **Auctions** | `/api/v1/auctions` | `/GetActive`, `/GetAll`, `/create`, `/{id}/bid`, `/{id}/checkout`, `/my-won` |
| **Orders** | `/api/v1/Order` | `/Create`, `/MyOrders`, `/Received/{orgId}`, `/ChangeStatus`, `/CancelOrder/{id}` |
| **Logistics & Shipments**| `/api/v1/shipments` | `/addresses`, `/dispatch`, `/status/{id}` |
| **B2B Chat & Offers** | `/api/v1/chat` | `/my-rooms`, `/{roomId}/history`, `/send`, `/accept-offer`, `/reject-offer`, `/start` |
| **Members & Roles** | `/api/v1/organization-members` | `/by-organization/{id}`, `/remove`, `/role`, `/organization-roles/*`, `/organization-invitations/*` |
| **Plant AI & Botany** | `/api/v1/model-analysis`, `/plant-info` | `/analyze` (disease inference), `/all`, `/create`, `/edit`, `/plant-guide-step/*` |
| **Payments & Payouts** | `/api/v1/payment`, `/withdrawals` | `/paytabs/create/{orderId}`, `/paytabs/verify/{tranRef}`, `/request`, `/approve`, `/reject` |
| **Super Admin Control** | `/api/v1/dashboard/superadmin` | `/overview-stats`, `/financials`, `/ml/*`, `/admin/users`, `/admin/audit-logs`, `/settings/platform-fee` |

---

## 💻 Technology Stack

| Category | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Angular | `21.2.7` | Core Single Page Application framework (Standalone components) |
| **Language** | TypeScript | `~5.9.2` | Strongly typed application code |
| **Reactivity** | Angular Signals & RxJS | `~7.8.0` | Reactive state management, computed values, smart polling |
| **Styling** | Tailwind CSS | `^4.1.12` | Utility-first CSS engine with custom `@theme` agrarian design tokens |
| **CSS Components** | Bootstrap & Bootstrap Icons | `^5.3.8` / `^1.13.1` | Base utilities and vector iconography |
| **Charts** | Chart.js & ng2-charts | `^4.5.1` / `^10.0.0` | High-performance interactive data visualizations |
| **UI Feedback** | UltraAlert | `^1.1.2` | Premium toasts, alert modals, and confirmation dialogs |
| **Build Tooling** | `@angular/build` (Vite/esbuild) | `^21.2.7` | Next-generation Angular application builder |
| **Testing** | Vitest & JSDOM | `^4.0.8` / `^27.1.0` | Fast unit testing and DOM simulation |
| **Deployment** | Vercel | — | Serverless SPA hosting with client-side route rewrites |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js**: `v18.19.0` or higher (Node `v20+` recommended)
- **Package Manager**: `npm` (v10+ or v11+)
- **Angular CLI**: Optional global install (`npm install -g @angular/cli@21`)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kareem-elawamy/Root2Route.git
   cd root2route-frontend
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```
   *(If peer dependency conflicts occur on strict package managers, run `npm install --legacy-peer-deps`)*

### Development Server

Start the local development server:

```bash
npm start
```
*or via Angular CLI:*
```bash
ng serve
```

Navigate to `http://localhost:4200/` in your browser. The application will automatically reload whenever source files are modified.

### Production Build

Compile the optimized production bundle:

```bash
npm run build
```
*or via Angular CLI:*
```bash
ng build --configuration=production
```

Build outputs with hashed bundles and optimized assets will be generated in the `dist/FrontEnd/browser/` directory.

### Running Unit Tests

Execute unit test suites using the integrated Vitest test runner:

```bash
npm test
```

---

## ⚙️ Configuration & Deployment

### Backend Endpoints

The frontend connects to the live Root2Route ASP.NET Core API server by default:

```typescript
// Live REST Backend
BaseUrl = "https://root2route.runasp.net/api/v1"
```

### Vercel Deployment Configuration

The repository includes a ready-to-deploy [`vercel.json`](file:///e:/root2route-frontend/vercel.json) configuration:

```json
{
  "installCommand": "npm install --legacy-peer-deps",
  "buildCommand": "ng build",
  "outputDirectory": "dist/FrontEnd/browser",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 📐 Engineering Standards & Best Practices

- **Zero Legacy NgModules:** All components, directives, and pipes are declared with `standalone: true`.
- **Signals for Local and Shared State:** State mutation uses `signal.set()` and `signal.update()`. Derived state utilizes `computed()`.
- **Smart Polling for Chat & Feeds:** Employs RxJS `switchMap` and `timer()` streams that subscribe only when active chat rooms are open, preventing network congestion when components unmount.
- **Strict UI Feedback Discipline:** Native browser `window.alert()` and `window.confirm()` are prohibited. User actions route through `ToastService` and `ConfirmDialogService` wrapping `UltraAlert`.
- **Responsive Agrarian Design System:** Custom color tokens (`--color-primary: #006c49`, `--color-secondary: #4d6b5c`, `--color-tertiary: #7d5700`) paired with Google's **Manrope** and **Inter** typography.

---

## 📊 Implementation Status

| Feature / Module | Status | Verification Notes |
| :--- | :---: | :--- |
| **JWT Authentication & Refresh Flow** | ✅ Implemented | Complete with local storage persistence & auto token refresh |
| **Multi-Tenant Context Switcher** | ✅ Implemented | Active org switching with `X-Organization-Id` injection |
| **Role & Permission Management (RBAC)** | ✅ Implemented | Matrix permissions editor with custom role assignment |
| **Organization Overview & Analytics** | ✅ Implemented | Live Chart.js analytics, KPI cards, recent orders & bids |
| **Product Marketplace & CRUD** | ✅ Implemented | Multipart form uploads, stock counters, status filters |
| **Auctions & Bidding Engine** | ✅ Implemented | Auction creation, live bidding, checkout won auctions |
| **Order Processing & Status Pipeline** | ✅ Implemented | Full received order status update pipeline |
| **Shipment & Logistics Dispatch** | ✅ Implemented | Address management, carrier dispatch, tracking info |
| **B2B Chat & Real-Time Offers** | ✅ Implemented | Smart polling messaging with offer acceptance/rejection |
| **AI Plant Leaf Disease Diagnostics** | ✅ Implemented | Multipart image upload to `/model-analysis/analyze` |
| **Super Admin Platform Control Plane** | ✅ Implemented | Approvals, user blocking, plant curation, audit logs |
| **PayTabs Payment Gateway** | ✅ Implemented | Transaction creation, callback status verification |
| **Report Export (CSV & PDF)** | ✅ Implemented | Blob downloads for orders, products, and financials |
| **Magic Link Authentication** | ⚠️ Planned / Inactive | Component drafted in codebase but commented out and unrouted |
| **Unit Test Suite** | 🟡 Partial | Unit tests implemented for core services and key components |

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is proprietary and confidential. Unauthorized copying, distribution, or modification of any part of this software is strictly prohibited.
