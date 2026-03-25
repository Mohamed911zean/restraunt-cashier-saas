# 🍽️ Restaurant SaaS — Architecture & Phase 0-1 Kickoff Plan

## Project Overview

A **multi-tenant restaurant management SaaS** targeting the global market (EN + AR). Each restaurant signs up and gets an isolated workspace to manage menus, orders, and employees.

![Plan Roadmap](C:\Users\elkon\.gemini\antigravity\brain\24b025de-6d14-44ac-a542-4123d71c94d2\plan_roadmap.png)

---

## Basic Architecture

```mermaid
graph TB
    subgraph Client["🌐 Client Layer"]
        LP["Landing Page<br/>(public)"]
        AUTH["Auth Pages<br/>(login/signup)"]
        DASH["Dashboard<br/>(protected)"]
        SA["Super Admin<br/>(super_admin only)"]
    end

    subgraph NextJS["⚡ Next.js 15 App Router"]
        MW["middleware.ts<br/>Auth guard + redirects"]
        RSC["Server Components<br/>Data fetching via server.ts"]
        CC["Client Components<br/>Interactivity via client.ts"]
        SA_ACTIONS["Server Actions<br/>Mutations + revalidation"]
    end

    subgraph Supabase["🟢 Supabase Backend"]
        AUTH_SVC["Auth Service<br/>Email/password, JWT"]
        DB["PostgreSQL<br/>RLS-protected tables"]
        RLS["Row Level Security<br/>tenant_id isolation"]
        STORAGE["Storage<br/>avatars, item-images"]
        EDGE["Edge Functions<br/>create-tenant, CRUD users"]
        RT["Realtime<br/>Order subscriptions"]
    end

    subgraph External["📡 External"]
        OS["OneSignal<br/>Push notifications"]
        VERCEL["Vercel<br/>Hosting + CDN"]
    end

    LP --> NextJS
    AUTH --> MW
    DASH --> MW
    SA --> MW
    MW --> AUTH_SVC
    RSC --> DB
    CC --> DB
    SA_ACTIONS --> DB
    EDGE --> DB
    EDGE --> AUTH_SVC
    RT --> CC
    EDGE --> OS
    NextJS --> VERCEL
    DB --> RLS
```

### Key Architecture Decisions

| Decision | Choice | Why |
|---|---|---|
| **Multi-tenancy** | Shared DB + RLS | Zero app-level filtering, Supabase-native, costs $0 |
| **Auth** | Supabase Auth | Same platform as DB, built-in JWT, free tier |
| **Data isolation** | `tenant_id` + `my_tenant_id()` | One SQL function, all policies reuse it |
| **Rendering** | Server Components by default | Faster loads, no client bundle bloat |
| **Mutations** | Server Actions | Type-safe, no API routes needed |
| **Admin ops** | Edge Functions (Deno) | Service role key stays server-side |
| **Styling** | Tailwind v4 + shadcn/ui | Rapid dev, consistent design system |
| **i18n** | next-intl | SSR-compatible, EN + AR with RTL support |

---

## Database Schema Overview

```mermaid
erDiagram
    TENANTS ||--o{ PROFILES : "has employees"
    TENANTS ||--o{ CATEGORIES : "has"
    TENANTS ||--o{ ITEMS : "has"
    TENANTS ||--o{ ORDERS : "has"
    CATEGORIES ||--o{ ITEMS : "contains"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ITEMS ||--o{ ORDER_ITEMS : "referenced by"

    TENANTS {
        uuid id PK
        text name
        text plan "free | pro | enterprise"
        text plan_status "active | suspended"
        int max_employees "default 3"
        int max_items "default 30"
        uuid owner_id FK
    }

    PROFILES {
        uuid id PK
        uuid tenant_id FK
        text role "owner | admin | cashier"
        text full_name
        text email
    }

    CATEGORIES {
        uuid id PK
        uuid tenant_id FK
        text name
        text slug
    }

    ITEMS {
        uuid id PK
        uuid tenant_id FK
        uuid category_id FK
        text name
        numeric price
        int stock_quantity
    }

    ORDERS {
        uuid id PK
        uuid tenant_id FK
        int invoice "auto-increment"
        numeric total_price
        text status "delivery | completed | cancelled | returned"
        text payment_method "cash | card | online"
    }

    ORDER_ITEMS {
        uuid id PK
        uuid tenant_id FK
        uuid order_id FK
        uuid item_id FK
        int quantity
        numeric unit_price
    }
```

---

## Data Flow: Multi-Tenant Isolation

```mermaid
sequenceDiagram
    participant User as 👤 Cashier
    participant Next as Next.js
    participant MW as Middleware
    participant Supa as Supabase
    participant RLS as RLS Policy

    User->>Next: GET /dashboard/orders
    Next->>MW: Check session
    MW->>Supa: auth.getUser(JWT)
    Supa-->>MW: ✅ User authenticated
    MW-->>Next: Allow request
    Next->>Supa: SELECT * FROM orders
    Supa->>RLS: my_tenant_id() = profile.tenant_id
    RLS-->>Supa: Filter rows to tenant
    Supa-->>Next: Only this tenant's orders
    Next-->>User: Render orders page
```

---

## 🎯 Phase 0 + 1: What We Build First

These are the **foundation phases** — no UI, just the skeleton and the database. Everything else builds on top of this.

### Phase 0 — Project Setup (1 session)

| # | Task | Details |
|---|---|---|
| 1 | **Init Next.js** | `npx create-next-app@latest restaurant-saas --typescript --tailwind --app` |
| 2 | **shadcn/ui** | `npx shadcn@latest init` — install Button, Dialog, Input, Table |
| 3 | **Supabase project** | Create project on [supabase.com](https://supabase.com), copy URL + keys to `.env.local` |
| 4 | **Install deps** | `@supabase/supabase-js`, `@supabase/ssr`, `next-intl`, `react-onesignal`, `@tanstack/react-query`, `react-hook-form`, `zod`, `recharts`, `sonner`, `lucide-react` |
| 5 | **Folder structure** | Create all directories: `components/`, `lib/`, `hooks/`, `types/`, `supabase/` |
| 6 | **Supabase clients** | Write `lib/supabase/client.ts`, `server.ts`, `middleware.ts` |
| 7 | **Deploy** | Push to GitHub → connect Vercel → confirm empty deploy works |

### Phase 1 — Database Schema (1–2 sessions)

| # | Task | Details |
|---|---|---|
| 1 | **001_tenants.sql** | Create `tenants` table with plan, plan_status, max limits |
| 2 | **002_profiles.sql** | Create `profiles` table + auto-create trigger on signup |
| 3 | **003_menu.sql** | Create `categories` + `items` tables |
| 4 | **004_orders.sql** | Create `orders` + `order_items` tables |
| 5 | **005_rls.sql** | `my_tenant_id()` function + all RLS policies |
| 6 | **Storage buckets** | Create `avatars` (public) + `item-images` (public) |
| 7 | **Generate types** | `supabase gen types typescript` → `types/database.ts` |

---

## Verification Plan

Since Phase 0–1 is **setup + database only**, verification is straightforward:

### Phase 0 Verification
- Run `npm run dev` — confirm the Next.js app starts without errors
- Visit the deployed Vercel URL — confirm it shows the default Next.js page
- Verify `.env.local` has all 3 Supabase keys populated
- Verify folder structure matches the plan

### Phase 1 Verification
- In Supabase Dashboard → Table Editor: confirm all 6 tables exist with correct columns
- In Supabase SQL Editor: run `SELECT * FROM pg_policies` to confirm all RLS policies are active
- Test RLS manually:
  1. Create a test tenant + profile via SQL
  2. Query items as that user → should return only tenant-scoped data
  3. Query items without auth → should return 0 rows
- Verify storage buckets exist in Supabase Dashboard → Storage
- Verify `types/database.ts` is generated and contains type definitions for all tables

> [!IMPORTANT]
> Phase 0–1 requires a **Supabase project** to be created first. You'll need to provide the project URL and keys before we can proceed.

---

## What Comes After (Quick Preview)

| Phase | What | When |
|---|---|---|
| Phase 2 | Auth + Signup/Login + create-tenant Edge Function | Exam period |
| Phase 3 | Full Dashboard — menu, orders, employees | After exams |
| Phase 4 | i18n (EN + AR) + RTL support | After exams |
| Phase 5 | Push notifications + realtime orders | After exams |
| Phase 6 | Super admin panel + manual billing | After exams |
| Phase 7 | Public landing page | After exams |
