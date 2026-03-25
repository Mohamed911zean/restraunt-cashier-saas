# 🍽️ Restaurant SaaS — Full Project Plan

> **Stack:** Next.js 15 (App Router) · TypeScript (strict) · Tailwind CSS v4 · Supabase · Vercel  
> **Goal:** Multi-tenant restaurant management SaaS — global market, EN + AR  
> **Timeline:** Phase 0–2 during exams (light) → Phase 3–7 after exams (full speed)

---

## 📐 Core Rules (never break these)

- Every table has `tenant_id` — no exceptions
- RLS handles all data isolation — zero tenant filtering in React/Next code
- One repo — landing page + dashboard in the same Next.js project
- TypeScript strict mode — no `any`, no shortcuts
- Mobile first — every page works on phone before desktop
- No payments integration needed in v1 — manual billing via InstaPay / bank transfer

---

## 🗂️ Folder Structure

```
restaurant-saas/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── signup/
│   │       └── page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── menu/
│   │   │   └── page.tsx
│   │   ├── orders/
│   │   │   ├── page.tsx
│   │   │   ├── new/
│   │   │   │   └── page.tsx
│   │   │   └── [invoice]/
│   │   │       └── page.tsx
│   │   └── employees/
│   │       └── page.tsx
│   ├── (landing)/
│   │   └── page.tsx
│   ├── super-admin/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── ui/                    ← shadcn components
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   └── SignupForm.tsx
│   ├── dashboard/
│   │   ├── StatsCards.tsx
│   │   ├── SalesChart.tsx
│   │   └── CashierTable.tsx
│   ├── menu/
│   │   ├── MenuTabs.tsx
│   │   ├── ItemCard.tsx
│   │   ├── AddItemDialog.tsx
│   │   └── AddCategoryDialog.tsx
│   ├── orders/
│   │   ├── OrdersTable.tsx
│   │   ├── OrdersFilter.tsx
│   │   ├── NewOrderCart.tsx
│   │   └── OrderDetails.tsx
│   ├── employees/
│   │   ├── EmployeesTable.tsx
│   │   ├── AddEmployeeDialog.tsx
│   │   └── DeleteEmployeeDialog.tsx
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   └── ThemeSwitcher.tsx
│   └── landing/
│       ├── Hero.tsx
│       ├── Features.tsx
│       ├── Pricing.tsx
│       └── Footer.tsx
├── lib/
│   ├── supabase/
│   │   ├── client.ts          ← browser client
│   │   ├── server.ts          ← server client (RSC)
│   │   └── middleware.ts      ← middleware client
│   ├── queries/
│   │   ├── menu.ts
│   │   ├── orders.ts
│   │   ├── employees.ts
│   │   └── dashboard.ts
│   └── utils.ts
├── hooks/
│   ├── useAuth.ts
│   ├── usePlan.ts
│   ├── useOrdersRealtime.ts
│   └── useTheme.ts
├── types/
│   ├── database.ts            ← generated from Supabase
│   ├── tenant.ts
│   └── index.ts
├── supabase/
│   ├── migrations/
│   │   ├── 001_tenants.sql
│   │   ├── 002_profiles.sql
│   │   ├── 003_menu.sql
│   │   ├── 004_orders.sql
│   │   └── 005_rls.sql
│   └── functions/
│       ├── create-tenant/
│       │   └── index.ts
│       ├── create-employee/
│       │   └── index.ts
│       ├── delete-user/
│       │   └── index.ts
│       ├── update-user/
│       │   └── index.ts
│       ├── get-dashboard-stats/
│       │   └── index.ts
│       └── send-notification/
│           └── index.ts
├── messages/
│   ├── en.json
│   └── ar.json
├── middleware.ts
├── next.config.ts
├── tailwind.config.ts
└── .env.local
```

---

## 🗄️ Database Schema

### tenants
```sql
CREATE TABLE public.tenants (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'enterprise')),
  plan_status     TEXT NOT NULL DEFAULT 'active' CHECK (plan_status IN ('active', 'suspended', 'cancelled')),
  max_employees   INT NOT NULL DEFAULT 3,
  max_items       INT NOT NULL DEFAULT 30,
  owner_id        UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  billing_notes   TEXT,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### profiles
```sql
CREATE TABLE public.profiles (
  id          UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  tenant_id   UUID REFERENCES public.tenants(id) ON DELETE CASCADE,
  full_name   TEXT,
  email       TEXT,
  role        TEXT DEFAULT 'cashier' CHECK (role IN ('owner', 'admin', 'cashier')),
  avatar_url  TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### categories
```sql
CREATE TABLE public.categories (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id   UUID REFERENCES public.tenants(id) ON DELETE CASCADE NOT NULL,
  name        TEXT NOT NULL,
  slug        TEXT NOT NULL,
  description TEXT,
  owner_id    UUID REFERENCES auth.users(id),
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### items
```sql
CREATE TABLE public.items (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id      UUID REFERENCES public.tenants(id) ON DELETE CASCADE NOT NULL,
  category_id    UUID REFERENCES public.categories(id) ON DELETE SET NULL,
  owner_id       UUID REFERENCES auth.users(id),
  name           TEXT NOT NULL,
  description    TEXT,
  price          NUMERIC NOT NULL DEFAULT 0,
  stock_quantity INT NOT NULL DEFAULT 0,
  image_url      TEXT,
  created_at     TIMESTAMPTZ DEFAULT NOW()
);
```

### orders
```sql
CREATE TABLE public.orders (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id      UUID REFERENCES public.tenants(id) ON DELETE CASCADE NOT NULL,
  user_id        UUID REFERENCES auth.users(id),
  invoice        INT GENERATED ALWAYS AS IDENTITY,
  total_price    NUMERIC NOT NULL DEFAULT 0,
  status         TEXT DEFAULT 'delivery' CHECK (status IN ('delivery','completed','cancelled','returned')),
  payment_method TEXT DEFAULT 'cash' CHECK (payment_method IN ('cash','card','online')),
  created_at     TIMESTAMPTZ DEFAULT NOW()
);
```

### order_items
```sql
CREATE TABLE public.order_items (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id   UUID REFERENCES public.tenants(id) ON DELETE CASCADE NOT NULL,
  order_id    UUID REFERENCES public.orders(id) ON DELETE CASCADE,
  item_id     UUID REFERENCES public.items(id) ON DELETE SET NULL,
  name        TEXT,
  image_url   TEXT,
  description TEXT,
  quantity    INT NOT NULL DEFAULT 1,
  unit_price  NUMERIC NOT NULL DEFAULT 0,
  notes       TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 🔐 RLS Policies

```sql
-- Helper function (runs once per query, not per row — very fast)
CREATE OR REPLACE FUNCTION public.my_tenant_id()
RETURNS UUID LANGUAGE SQL STABLE AS $$
  SELECT tenant_id FROM public.profiles WHERE id = auth.uid() LIMIT 1;
$$;

-- profiles
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "profiles: own tenant" ON public.profiles FOR ALL
  USING (tenant_id = public.my_tenant_id());

-- categories
ALTER TABLE public.categories ENABLE ROW LEVEL SECURITY;
CREATE POLICY "categories: own tenant" ON public.categories FOR ALL
  USING (tenant_id = public.my_tenant_id());

-- items
ALTER TABLE public.items ENABLE ROW LEVEL SECURITY;
CREATE POLICY "items: own tenant" ON public.items FOR ALL
  USING (tenant_id = public.my_tenant_id());

-- orders
ALTER TABLE public.orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY "orders: own tenant" ON public.orders FOR ALL
  USING (tenant_id = public.my_tenant_id());

-- order_items
ALTER TABLE public.order_items ENABLE ROW LEVEL SECURITY;
CREATE POLICY "order_items: own tenant" ON public.order_items FOR ALL
  USING (tenant_id = public.my_tenant_id());

-- tenants (owner reads own tenant only)
ALTER TABLE public.tenants ENABLE ROW LEVEL SECURITY;
CREATE POLICY "tenants: own only" ON public.tenants FOR SELECT
  USING (id = public.my_tenant_id());
```

---

## 📋 Plan Tiers

| Feature              | demo     | Pro          |
|----------------------|----------|--------------|
| Employees            | 2 days & everytning close   | Unlimited    |
| Menu items           | 2 days & everytning close   | Unlimited    |
| Orders / month       | 2 days & everytning close  | Unlimited    |
| Analytics dashboard  | 2 days & everytning close   | ✅           |
| Push notifications   | 2 days & everytning close    | ✅           |
| Priority support     | 2 days & everytning close   | ✅           |
| Price                | Free     | $19/mo    & there's no payment in the website i will add members manually   |



---

## 🚀 Phase Breakdown

### Phase 0 — Setup (1 session, do now)
- [ ] `npx create-next-app@latest restaurant-saas --typescript --tailwind --app`
- [ ] Install shadcn/ui: `npx shadcn@latest init`
- [ ] Create Supabase project, copy keys to `.env.local`
- [ ] Install dependencies: `supabase`, `@supabase/ssr`, `next-intl`, `react-onesignal`
- [ ] Create folder structure above
- [ ] Push to GitHub, connect to Vercel
- [ ] Confirm empty deploy works at your-project.vercel.app

### Phase 1 — Database (1-2 sessions, exam period)
- [ ] Run migration 001: tenants table
- [ ] Run migration 002: profiles + trigger
- [ ] Run migration 003: categories + items
- [ ] Run migration 004: orders + order_items
- [ ] Run migration 005: RLS policies
- [ ] Run migration 006: place_new_order RPC function
- [ ] Create storage buckets: `avatars` (public), `item-images` (public)
- [ ] Generate TypeScript types: `supabase gen types typescript`

### Phase 2 — Auth + Onboarding (2 sessions, exam period)
- [ ] `lib/supabase/client.ts` — browser Supabase client
- [ ] `lib/supabase/server.ts` — server Supabase client for RSC
- [ ] `middleware.ts` — protect `/dashboard` routes, redirect to `/login`
- [ ] `app/(auth)/signup/page.tsx` — signup form
- [ ] `app/(auth)/login/page.tsx` — login form
- [ ] Deploy `create-tenant` Edge Function
- [ ] Test: signup → tenant created → profile linked → dashboard loads

### Phase 3 — Core Dashboard (after exams, ~3 weeks)
- [ ] `app/(dashboard)/layout.tsx` — sidebar + header
- [ ] `components/layout/Sidebar.tsx` — role-based nav items
- [ ] `app/(dashboard)/dashboard/page.tsx` — stats page
- [ ] Deploy `get-dashboard-stats` Edge Function
- [ ] `app/(dashboard)/menu/page.tsx` — categories + items tabs
- [ ] `app/(dashboard)/orders/page.tsx` — orders table + filters
- [ ] `app/(dashboard)/orders/new/page.tsx` — new order cart
- [ ] `app/(dashboard)/orders/[invoice]/page.tsx` — order details
- [ ] `app/(dashboard)/employees/page.tsx` — employee management
- [ ] Deploy `create-employee`, `delete-user`, `update-user` Edge Functions

### Phase 4 — i18n + RTL (after exams, ~1 week)
- [ ] Install and configure `next-intl`
- [ ] Create `messages/en.json` and `messages/ar.json`
- [ ] Extract all hardcoded strings to message files
- [ ] Add language switcher component, save to profile
- [ ] Test RTL layout with Tailwind `dir="rtl"`

### Phase 5 — Push Notifications + Realtime (after exams, ~3 days)
- [ ] Create OneSignal app, get App ID
- [ ] Add `NEXT_PUBLIC_ONESIGNAL_APP_ID` to `.env.local`
- [ ] Deploy `send-notification` Edge Function
- [ ] `hooks/useOrdersRealtime.ts` — subscribe to orders table per tenant
- [ ] Test: place order → owner gets push notification

### Phase 6 — Super Admin Panel (after exams, ~1 week)
- [ ] Create `super_admin` boolean column on profiles
- [ ] `app/super-admin/layout.tsx` — gate by super_admin = true
- [ ] `app/super-admin/page.tsx` — all tenants list
- [ ] Activate / suspend tenant actions
- [ ] Manual upgrade plan action
- [ ] Billing log table (paid, unpaid, date, amount)

### Phase 7 — Landing Page (after exams, ~1 week)
- [ ] `app/(landing)/page.tsx` — full landing page
- [ ] Hero section — EN + AR headline, CTA → /signup
- [ ] Features section — 6 key features with icons
- [ ] Pricing section — Free vs Pro cards
- [ ] Screenshots of real dashboard
- [ ] Mobile responsive check

---

## 🔑 Environment Variables

```env
# .env.local
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
NEXT_PUBLIC_ONESIGNAL_APP_ID=your-onesignal-app-id
```

---

## 📦 Dependencies

```json
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "typescript": "^5.0.0",
    "@supabase/supabase-js": "^2.0.0",
    "@supabase/ssr": "^0.5.0",
    "next-intl": "^3.0.0",
    "react-onesignal": "^3.0.0",
    "@tanstack/react-query": "^5.0.0",
    "react-hook-form": "^7.0.0",
    "@hookform/resolvers": "^3.0.0",
    "zod": "^3.0.0",
    "recharts": "^2.0.0",
    "sonner": "^1.0.0",
    "lucide-react": "^0.400.0",
    "browser-image-compression": "^2.0.0",
    "react-dropzone": "^14.0.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.0.0"
  }
}
```

---

## 🛠️ Edge Functions

| Function | Trigger | What it does |
|---|---|---|
| `create-tenant` | Signup form | Creates tenant + links owner profile atomically |
| `create-employee` | Add employee form | Creates user + stamps tenant_id on profile |
| `delete-user` | Delete employee | Deletes auth user + avatar from storage |
| `update-user` | Edit employee | Updates auth + profile with role/name/avatar |
| `get-dashboard-stats` | Dashboard load | Aggregates orders by month per tenant |
| `send-notification` | New order insert | Pushes notification to owner + admins via OneSignal |

---

## 📊 Free Tier Limits (all services)

| Service | Free limit | Your usage |
|---|---|---|
| Supabase DB | 500 MB | Very safe for early stage |
| Supabase Storage | 1 GB | Enough for ~5000 images |
| Supabase Edge Functions | 500K calls/month | Plenty |
| Supabase Realtime | 200 concurrent | Plenty |
| Vercel | Unlimited deploys, 100GB bandwidth | Free forever |
| OneSignal | Unlimited push | Free forever |

**Cost to run this: $0/month until serious scale.**

---

## 🗓️ Realistic Timeline

```
Week 1-2  (now, exam period) → Phase 0 + Phase 1
Week 3-6  (exam period)      → Phase 2 (auth, light work)
─── Exams done ───
Week 7-9                     → Phase 3 (core dashboard)
Week 10                      → Phase 4 (i18n + RTL)
Week 11                      → Phase 5 (notifications + realtime)
Week 12                      → Phase 6 (super admin)
Week 13                      → Phase 7 (landing page)
Week 14                      → Testing, bug fixes, deploy to production
─── v1 ready to sell ───
```

---

*Plan locked. Stack locked. Let's build.*