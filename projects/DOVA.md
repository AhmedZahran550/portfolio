---
title: "DOVA Manufacturing Platform"
description: "A full-stack SaaS platform for manufacturing operations management. Features real-time schedule tracking, work order lifecycle, OEE analytics, and multi-tenant role-based access. Built with NestJS, Next.js, and PostgreSQL."
image: "https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80"
tech: ["Next.js", "NestJS", "PostgreSQL", "TypeORM", "TailwindCSS", "Stripe", "Docker"]
highlights:
  [
    "Multi-tenant SaaS architecture",
    "Real-time schedule & work order tracking",
    "Conditional status rules engine",
    "OEE analytics dashboards",
    "Role-based access (7 roles)",
    "Stripe subscription billing",
  ]
repos:
  - text: "Backend API"
    url: "#"
  - text: "Frontend App"
    url: "#"
demos:
  - text: "Live Demo"
    type: "link"
    url: "https://dovamfg.com/"
seo_keywords:
  [
    "Manufacturing SaaS",
    "Work Order Management",
    "OEE Analytics",
    "Production Schedule",
    "NestJS",
    "Next.js",
    "Multi-Tenant Platform",
  ]
---

# Project Overview: DOVA Manufacturing Platform

## Project Description

**DOVA** is a comprehensive, full-stack SaaS platform designed to power manufacturing operations — from schedule ingestion and work order lifecycle management to real-time production floor monitoring and OEE (Overall Equipment Effectiveness) analytics. The system is architected as a **multi-tenant** application where each Company is a fully isolated tenant with its own Locations, Departments, Operators, Equipment, and Work Orders.

The **backend** is built with **NestJS v11**, following a modular monolith architecture with 19 domain-driven modules, and uses **PostgreSQL** via **TypeORM** for persistence. The **frontend** is a **Next.js 16** application using the App Router with **TailwindCSS v4**, **Radix UI** primitives, **TanStack React Query** for data fetching, and **Zustand** for client state management. Authentication is handled via **JWT** with cookie-based token storage and middleware-level route protection.

The platform connects multiple stakeholder roles — Application Admins, Company Admins, Location Admins, Supervisors, Lead Hands, Operators, and Viewers — through secure RESTful APIs and a responsive, role-aware UI with dedicated dashboards, sidebars, and page-level access control.

## Technologies & Stack

### Backend — Core Framework & Language

- **[NestJS v11](https://nestjs.com/)**: Progressive Node.js framework for efficient, scalable server-side applications.
- **[TypeScript v5.7](https://www.typescriptlang.org/)**: Strongly typed superset of JavaScript.
- **Node.js 20**: Asynchronous event-driven runtime (Alpine-based Docker image).

### Backend — Database & ORM

- **[PostgreSQL 15](https://www.postgresql.org/)**: Advanced open-source relational database.
- **[TypeORM v0.3](https://typeorm.io/)**: ORM with decorators, migrations, and custom naming strategies.
- **Cache Manager**: In-memory caching module with configurable TTL (default 5 minutes).

### Backend — Authentication & Security

- **JWT (JSON Web Tokens)**: Stateless authentication with access and refresh tokens.
- **Passport.js**: Authentication middleware with JWT strategy.
- **Argon2**: Secure password hashing algorithm.
- **Helmet**: HTTP security headers for Express.
- **CASL**: Attribute-based access control (Ability Factory pattern).

### Backend — Integrations & Services

- **Stripe**: Subscription billing, plans management, and webhook event processing.
- **Nodemailer / Resend**: Transactional email delivery with Handlebars templates.
- **XLSX**: Server-side Excel file parsing for schedule data import.
- **Multer**: Multipart file upload handling for schedule files.

### Frontend — Core Framework

- **[Next.js 16](https://nextjs.org/)**: React framework with App Router, Server Components, and middleware.
- **[React 19](https://react.dev/)**: UI library with hooks and concurrent features.
- **[TypeScript 5](https://www.typescriptlang.org/)**: End-to-end type safety.

### Frontend — UI & Styling

- **[TailwindCSS v4](https://tailwindcss.com/)**: Utility-first CSS framework with PostCSS.
- **[Radix UI](https://www.radix-ui.com/)**: 25+ accessible, unstyled UI primitives (Dialog, Select, Tabs, Tooltip, etc.).
- **[Lucide React](https://lucide.dev/)**: Icon library.
- **[Recharts](https://recharts.org/)**: Composable charting library for analytics dashboards.
- **[Nivo Heatmap](https://nivo.rocks/)**: Data visualization for OEE heatmaps.
- **[Sonner](https://sonner.emilkowal.dev/)**: Toast notification system.

### Frontend — State & Data

- **[TanStack React Query v5](https://tanstack.com/query)**: Server state management with custom `useGetList`, `useGetOne`, `useCreate`, `useUpdate`, `useDelete` hooks.
- **[Zustand v5](https://zustand-demo.pmnd.rs/)**: Lightweight client state management (sidebar state, WO mode).
- **[React Hook Form v7](https://react-hook-form.com/)**: Performant form management with Zod v3 validation.
- **[TanStack Table v8](https://tanstack.com/table)**: Headless table with sorting, filtering, and pagination.
- **[dnd-kit](https://dndkit.com/)**: Drag-and-drop toolkit for process step ordering.

### Frontend — Authentication & Middleware

- **Jose**: JWT decoding for middleware-level route protection.
- **js-cookie**: Client-side token storage.
- **Next.js Middleware**: Role-based route guards with onboarding flow enforcement.

### DevOps & Infrastructure

- **Docker**: Multi-stage Dockerfile for production builds.
- **Docker Compose**: Local PostgreSQL and pgAdmin orchestration.
- **Railway**: Backend deployment with health checks and restart policies.
- **Vercel**: Frontend deployment with edge middleware.
- **Playwright**: End-to-end browser testing.
- **Jest**: Unit and integration testing (both backend and frontend).

## Key Features

The application is structured into domain-driven modules across both backend and frontend:

1.  **Schedule Management & Data Import**

    - **Excel/CSV Import**: Upload production schedules via Excel files with automatic column detection.
    - **Column Mapping**: Intelligent soft-match mapping engine that resolves header discrepancies between imported files and system fields.
    - **Schedule Data Grid**: Interactive, filterable, sortable data table with column visibility management, status filter chips, and advanced date filters.
    - **API Connectors**: External data source integration for automated schedule ingestion (SQLite connections).

2.  **Work Order Lifecycle**

    - **Full Lifecycle Management**: Work orders flow through configurable statuses — from import to start, progress tracking, QC updates, and closure.
    - **Process Steps**: Multi-step work order workflows with drag-and-drop ordering, cycle time tracking, and step-level progress indicators.
    - **Conditional Status Rules Engine**: A sophisticated rule evaluation engine supporting nested AND/OR logic, 14+ field operators, relative date conditions (`$today`, `$tomorrow`, `$start_of_week`), column-to-column comparisons, and percentage-based thresholds. Rules are priority-ordered and can be triggered on import or on update.
    - **Status History Timeline**: Full audit trail of status transitions with timestamps and user attribution.
    - **Work Order Mode (WO Mode)**: Dedicated kiosk-style interface that locks operators into their work order workflow, preventing navigation away during active production.

3.  **OEE Analytics & Dashboards**

    - **OEE Dashboard**: Overall Equipment Effectiveness monitoring with Availability, Performance, and Quality metrics.
    - **Production KPI Dashboard**: Key performance indicators with animated counters and trend charts.
    - **Production Floor View**: Real-time department-level production overview.
    - **Location Admin Dashboard**: Comprehensive 47KB+ dashboard with multi-metric visualizations.
    - **TV Dashboard Mode**: Full-screen, auto-refreshing dashboards designed for shop floor display monitors.

4.  **Downtime & Quality Tracking**

    - **Downtime Categories & Reasons**: Hierarchical downtime classification system.
    - **Downtime Logging**: Structured capture of downtime events linked to work orders.
    - **QC Rejections**: Quality control rejection tracking with categorized reasons.
    - **Department-Level Settings**: Per-department configuration for downtime reasons, OEE thresholds, and rejection categories.

5.  **Multi-Tenant Organization Management**

    - **Companies (Tenants)**: Fully isolated data per company with industry classification and onboarding flow.
    - **Locations**: Multi-location support within a company with location-specific settings, statuses, and departments.
    - **Departments**: Department-based production organization with OEE and downtime settings.
    - **Equipment**: Equipment registry per location for tracking availability and utilization.

6.  **User Management & RBAC**

    - **7-Role Hierarchy**: `global_admin` → `company_admin` → `location_admin` → `supervisor` → `lead_hand` → `operator` → `viewer`.
    - **Role-Based Sidebars**: Distinct navigation sidebars for each role (Application Admin, Company Admin, Location Admin, Supervisor, Operator, Viewer).
    - **Invitation System**: Role-scoped invitations with email delivery via Handlebars templates. Each role can only invite roles below it in the hierarchy.
    - **Operator Management**: PIN-based operator login for shop floor kiosks, operator-department assignments, and session tracking.
    - **Email Verification**: Full email verification flow with token generation and validation.

7.  **Subscription & Billing**

    - **Stripe Integration**: Full subscription lifecycle with plan management, checkout sessions, and payment processing.
    - **Webhook Processing**: Stripe webhook event handling for subscription state changes.
    - **Pricing Page**: Public-facing pricing tier comparison page.
    - **Plans & Transactions**: Backend entities for tracking subscription plans, active subscriptions, and financial transactions.

8.  **Part Number & Inventory**

    - **Part Number Management**: Comprehensive part number registry (11KB+ entity with extensive fields).
    - **Product Categories**: Hierarchical categorization of manufactured products.
    - **Product Costing**: Cost history tracking and vendor management per part.
    - **Active Columns & Live Views**: Dynamic column visibility for part number data grids.

9.  **System Administration**

    - **Admin Dashboard**: Global admin overview of all companies and platform metrics.
    - **System Logs**: Activity logging with middleware-based request tracking.
    - **System Configuration**: Platform-wide configuration management entity.
    - **Organization Invitations**: Admin-level organization creation and invitation management.

## Architecture & Patterns

### Backend Architecture

```
src/
├── main.ts                    # Bootstrap, CORS, Swagger, Helmet
├── app.module.ts              # Root module wiring 19 feature modules
├── config/                    # Environment-based config with Zod validation
├── database/
│   ├── database.module.ts     # TypeORM configuration with CustomNamingStrategy
│   ├── entities/              # 52 TypeORM entities
│   └── db.service.ts          # Shared database service (10KB+)
├── common/
│   ├── interceptors/          # Cache, Logging, Metadata, PostAuthorize, Serializer
│   ├── filters/               # DB Exception, General Exception
│   ├── decorators/            # Cache, UUID, Pagination, PostAuthorize
│   ├── mailer/                # Email service configuration
│   └── validators/            # Custom validation rules
├── modules/
│   ├── auth/                  # JWT + Passport + CASL abilities
│   ├── users/                 # User CRUD
│   ├── companies/             # Multi-tenant company management
│   ├── locations/             # Location management with status & shifts
│   ├── departments/           # Department CRUD
│   ├── work-orders/           # WO lifecycle + statuses + conditional rules
│   ├── schedule/              # File upload, parsing, column mapping
│   ├── operators/             # PIN-based operator management
│   ├── equipment/             # Equipment registry
│   ├── part-numbers/          # Part number CRUD
│   ├── process-steps/         # WO step workflows
│   ├── time-segments/         # Time tracking
│   ├── downtime-categories/   # Downtime categorization
│   ├── downtime-reasons/      # Downtime reason management
│   ├── settings/              # Location & company settings
│   ├── invitations/           # Email-based user invitations
│   ├── plans/                 # Subscription plan definitions
│   ├── subscriptions/         # Stripe billing + webhooks
│   └── logs/                  # Activity & system logging
├── swagger/                   # OpenAPI documentation setup
└── templates/                 # Handlebars email templates
```

### Frontend Architecture

```
frontend/
├── app/                       # Next.js App Router
│   ├── (auth)/                # Auth layout group
│   ├── (dashboard)/           # Protected dashboard layout
│   │   ├── admin/             # 24 admin sub-pages
│   │   ├── dashboard/         # Overview, Production Floor, KPI, Users
│   │   ├── schedule/          # Schedule grid with WO detail view
│   │   ├── wo-process/        # Work order process steps
│   │   ├── oee/               # OEE analytics page
│   │   ├── organization/      # Company, Locations, Users management
│   │   ├── settings/          # Billing, Column Mapping, Downtime, Schedule
│   │   ├── operator/          # Operator-specific views
│   │   └── supervisor/        # Supervisor-specific views
│   ├── login/signup/logout/   # Authentication pages
│   ├── onboarding/setup/      # First-time setup flow
│   ├── pricing/               # Public pricing page
│   ├── tv/                    # TV dashboard mode
│   └── wo-mode/               # Kiosk work order mode
├── components/
│   ├── ui/                    # 25 shared UI primitives (Radix-based)
│   ├── dashboards/            # Dashboard composite components
│   ├── schedule/              # Schedule grid components
│   ├── process-steps/         # Step workflow components
│   ├── admin/                 # Admin panel components
│   ├── auth/                  # Auth form components
│   ├── tv-dashboard/          # TV display components
│   └── sidebar-*.tsx          # 6 role-specific sidebar components
├── hooks/
│   ├── api/                   # Generic CRUD hooks (useGetList, useCreate, etc.)
│   ├── useAuth.tsx            # Auth context hook
│   ├── useLoginForm.tsx       # Login form logic
│   ├── useOperatorForm.ts     # Operator form with validation
│   └── ...                    # 20+ domain-specific hooks
├── lib/
│   ├── auth/                  # Auth utilities and context
│   ├── config/                # Environment validation
│   ├── connectors/            # External data connectors
│   ├── roles.ts               # 7-role hierarchy with display names
│   ├── status-engine.ts       # 850-line conditional rule evaluation engine
│   ├── stores/                # Zustand stores (sidebar, WO mode)
│   ├── types/                 # TypeScript type definitions
│   ├── services/              # API service layer
│   └── validation/            # Zod validation schemas
└── middleware.ts              # Route protection, role guards, onboarding redirects
```

## Skills Used in Development

The development of this project demonstrates proficiency in:

- **Full-Stack SaaS Architecture**: Designing a multi-tenant platform with isolated tenants, role-based access, subscription billing, and production-ready deployment to Railway (backend) and Vercel (frontend).
- **Complex State Machines**: Building a conditional status rules engine with nested boolean logic, 14+ comparison operators, relative date expressions, column-to-column comparisons, and percentage thresholds.
- **Database Design**: Modeling 52 entities with complex relationships (Company → Location → Department → WorkOrder → ProcessStep), cascading deletes, custom naming strategies, and decimal column handling.
- **API Development**: Designing 19 RESTful modules with strict DTO validation (class-validator), pagination (nestjs-paginate), Swagger documentation, and standardized error handling via exception filters.
- **Advanced Frontend Architecture**: Implementing a Next.js App Router application with middleware-level auth, 7 role-specific navigation sidebars, kiosk mode (WO Mode), TV dashboard mode, and progressive web app capabilities.
- **Payments Integration**: Full Stripe integration including checkout sessions, subscription lifecycle, webhook verification, and plan management.
- **Data Import Pipeline**: Excel file upload → column mapping with soft-match logic → data transformation → bulk upsert with PostgreSQL ON CONFLICT patterns.
- **Clean Code Principles**: Utilizing Dependency Injection, custom Decorators, Interceptors (Cache, Logging, Metadata, PostAuthorize), Guards, and exception Filters for maintainable, testable code.

## Developer Skills Required

To successfully contribute to this project, a developer should possess:

1.  **Strong TypeScript & Node.js**: Mastery of async/await, generics, discriminated unions, and advanced type patterns across both frontend and backend.
2.  **NestJS Expertise**: Deep understanding of Modules, Services, Controllers, Guards, Pipes, Interceptors, Exception Filters, and custom Decorators.
3.  **Next.js & React Proficiency**: Experience with App Router, Server Components, middleware, React Query, and Zustand state management.
4.  **SQL & ORM Proficiency**: Ability to write efficient queries, design complex entity relationships, and work with TypeORM entities, migrations, and custom naming strategies.
5.  **Backend Security Knowledge**: Understanding of JWT flows (access + refresh tokens), Passport.js strategies, CASL-based authorization, and API security best practices.
6.  **Frontend UI Engineering**: Proficiency with TailwindCSS, Radix UI primitives, accessible component design, and responsive layouts.
7.  **SaaS Billing**: Experience with Stripe APIs, webhook handling, and subscription lifecycle management.
8.  **Containerization & Deployment**: Familiarity with Docker multi-stage builds, Railway deployment, and Vercel edge functions.
9.  **Testing**: Ability to write unit tests (Jest), integration tests, and E2E tests (Playwright) across both backend and frontend.

## Performance Optimization

1.  **Server-Side Caching**:

    - **Impact**: Reduces data retrieval time from **10-100ms** (database disk I/O) to **<1ms** (in-memory).
    - **Implementation**: Global `CacheModule` with 5-minute default TTL, custom `@CacheResponse` decorator for fine-grained control, and a dedicated `CacheInterceptor` that handles cache invalidation on mutations. The custom cache decorator supports multiple configurations (TTL, keys, exclusion patterns).

2.  **Database Indexing & Custom Naming**:

    - **Impact**: Reduces query lookup time from linear **O(n)** to logarithmic **O(log n)**.
    - **Implementation**: Custom `CustomNamingStrategy` ensures consistent snake_case naming across all 52 entities. `@Index` decorators on frequently queried columns (company_id, location_id, wo_number) optimize lookup performance. Decimal columns use a custom `@DecimalColumn` decorator for precision.

3.  **Pagination & Filtering**:

    - **Impact**: Prevents memory overflows when fetching large datasets (thousands of work orders, schedule rows).
    - **Implementation**: Backend uses `nestjs-paginate` for cursor-based pagination. Frontend uses `TanStack Table` with virtual scrolling, advanced column filters, status filter chips, and multi-sort capabilities — keeping memory footprint constant **O(1)** relative to total data size.

4.  **Optimistic Updates & Query Invalidation**:

    - **Impact**: Provides instant UI feedback, reducing perceived latency to **~0ms** for mutations.
    - **Implementation**: TanStack React Query's mutation hooks (`useCreate`, `useUpdate`, `useDelete`) implement automatic query invalidation on success, ensuring the UI stays synchronized without manual refetching. The generic hook architecture (`useGetList`, `useGetOne`) standardizes data fetching patterns across all 19+ resources.

5.  **Middleware-Level Route Protection**:

    - **Impact**: Prevents unauthorized page renders at the **edge**, reducing server load for protected routes.
    - **Implementation**: Next.js middleware decodes JWT payloads (without verification — the backend handles that) to enforce role-based access, onboarding redirects, and WO mode locking — all before a single React component renders.

6.  **Bulk Upsert Pattern**:

    - **Impact**: Reduces schedule import time from **O(n) individual queries** to **O(1) bulk operation**.
    - **Implementation**: PostgreSQL `ON CONFLICT` (upsert) with batch processing via TypeORM for schedule data imports, eliminating N+1 query bottlenecks when processing hundreds of schedule rows simultaneously.

7.  **Asynchronous Architecture**:

    - **Impact**: Increases throughput (requests per second).
    - **Implementation**: Leveraging Node.js's non-blocking I/O model for concurrent request handling, especially for I/O-heavy operations like Stripe webhook processing, email delivery via Resend/Nodemailer, and Excel file parsing — preventing main thread blockage.
