# AGENTS.md — Restaurant SaaS

> This file tells any AI agent (Claude, Cursor, Copilot, etc.) exactly how this project works,
> what the rules are, and how to contribute without breaking anything.

---

## What this project is

A multi-tenant restaurant management SaaS built with Next.js 15, TypeScript, Tailwind CSS v4,
and Supabase. Each restaurant that signs up gets its own isolated workspace (tenant). The owner
can manage their menu, employees, and orders. Admins and cashiers have limited access based on
their role.

---

## Tech Stack

| Layer | Tool | Version |
|---|---|---|
| Framework | Next.js App Router | 15.x |
| Language | TypeScript | 5.x strict |
| Styling | Tailwind CSS | v4 |
| UI Components | shadcn/ui | latest |
| Database | Supabase (PostgreSQL) | latest |
| Auth | Supabase Auth | latest |
| Storage | Supabase Storage | latest |
| Edge Functions | Supabase Edge Functions (Deno) | latest |
| Realtime | Supabase Realtime | latest |
| Hosting | Vercel | latest |
| Push Notifications | OneSignal | latest |
| i18n | next-intl | 3.x |
| Forms | react-hook-form + zod | latest |
| Data fetching | TanStack Query v5 | latest |
| Charts | Recharts | 2.x |
| Toasts | Sonner | latest |

---

## Core Rules — never violate these

### 1. Multi-tenancy is sacred
Every database table (except `tenants` itself) has a `tenant_id` column.
**Never** query a table without RLS being enabled. Never add tenant filtering
in application code — RLS handles it at the database level automatically.

```typescript
// WRONG — manually filtering by tenant
const { data } = await supabase.from('items').select('*').eq('tenant_id', tenantId)

// RIGHT — RLS does this automatically based on the logged-in user
const { data } = await supabase.from('items').select('*')
```

### 2. TypeScript strict — no shortcuts
- No `any` type anywhere
- No `@ts-ignore` comments
- No `as unknown as X` casts unless absolutely necessary with a comment explaining why
- All Supabase queries must use the generated types from `types/database.ts`

```typescript
// WRONG
const data: any = await fetchSomething()

// RIGHT
import type { Database } from '@/types/database'
type Item = Database['public']['Tables']['items']['Row']
```

### 3. Server vs Client components
- Default to Server Components (no `'use client'`)
- Only add `'use client'` when you need: useState, useEffect, event handlers, browser APIs
- Data fetching in Server Components uses `lib/supabase/server.ts`
- Data fetching in Client Components uses `lib/supabase/client.ts`

```typescript
// Server Component — no 'use client' needed
import { createClient } from '@/lib/supabase/server'

export default async function MenuPage() {
  const supabase = await createClient()
  const { data: items } = await supabase.from('items').select('*')
  return <ItemList items={items ?? []} />
}
```

### 4. Route groups structure
```
app/
├── (auth)/        ← login, signup — no sidebar, no auth required
├── (dashboard)/   ← all protected routes — needs valid session + tenant
├── (landing)/     ← public landing page
└── super-admin/   ← needs super_admin = true on profile
```

### 5. Mobile first
Write Tailwind classes mobile-first. Desktop styles use `md:` and `lg:` prefixes.
```tsx
// WRONG
<div className="hidden md:flex">

// RIGHT (if something should be hidden on mobile)
<div className="hidden md:flex">  ← acceptable only if mobile has alternative UI
```

---

## File Conventions

### Naming
- **Components:** PascalCase — `ItemCard.tsx`, `AddEmployeeDialog.tsx`
- **Hooks:** camelCase with `use` prefix — `useAuth.ts`, `usePlan.ts`
- **Utilities:** camelCase — `formatCurrency.ts`
- **Pages:** always `page.tsx` (Next.js convention)
- **Types:** PascalCase interfaces — `interface TenantProfile`

### Component structure
```tsx
// 1. imports
import { useState } from 'react'
import { Button } from '@/components/ui/button'

// 2. types (local to file)
interface Props {
  tenantId: string
  onSuccess: () => void
}

// 3. component
export default function MyComponent({ tenantId, onSuccess }: Props) {
  // 4. hooks first
  const [loading, setLoading] = useState(false)

  // 5. handlers
  const handleSubmit = async () => { ... }

  // 6. render
  return ( ... )
}
```

---

## Supabase Clients — which one to use when

```
lib/supabase/
├── client.ts     ← use in 'use client' components and hooks
├── server.ts     ← use in Server Components, Server Actions, Route Handlers
└── middleware.ts ← use ONLY in middleware.ts
```

```typescript
// client.ts
import { createBrowserClient } from '@supabase/ssr'
export const createClient = () => createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'
export const createClient = async () => {
  const cookieStore = await cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { getAll: () => cookieStore.getAll(), setAll: (c) => c.forEach(({ name, value, options }) => cookieStore.set(name, value, options)) } }
  )
}
```

---

## Auth + Roles

### Roles
| Role | Access |
|---|---|
| `owner` | Full access — everything including employee management |
| `admin` | Menu, orders, employees (cannot manage other admins/owner) |
| `cashier` | Make order, view own orders only |
| `super_admin` | Special flag on profiles — access to super-admin panel only |

### Checking role in Server Components
```typescript
const supabase = await createClient()
const { data: { user } } = await supabase.auth.getUser()
const { data: profile } = await supabase
  .from('profiles')
  .select('role, tenant_id')
  .eq('id', user.id)
  .single()

if (profile?.role !== 'owner' && profile?.role !== 'admin') {
  redirect('/dashboard/orders') // cashiers go straight to orders
}
```

### Middleware protection
```typescript
// middleware.ts — protects all /dashboard routes
export async function middleware(request: NextRequest) {
  const supabase = createClient(request, response)
  const { data: { user } } = await supabase.auth.getUser()

  if (!user && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
}
```

---

## Database Patterns

### Always use the generated types
```bash
# Regenerate after any schema change
npx supabase gen types typescript --project-id your-project-id > types/database.ts
```

### Query pattern
```typescript
// lib/queries/menu.ts
import { createClient } from '@/lib/supabase/server'
import type { Database } from '@/types/database'

type Item = Database['public']['Tables']['items']['Row']

export async function getItems(): Promise<Item[]> {
  const supabase = await createClient()
  const { data, error } = await supabase
    .from('items')
    .select('*')
    .order('created_at', { ascending: false })

  if (error) throw new Error(error.message)
  return data
}
```

### Mutations — use Server Actions
```typescript
'use server'
import { createClient } from '@/lib/supabase/server'
import { revalidatePath } from 'next/cache'

export async function deleteItem(id: string) {
  const supabase = await createClient()
  const { error } = await supabase.from('items').delete().eq('id', id)
  if (error) throw new Error(error.message)
  revalidatePath('/dashboard/menu')
}
```

---

## Edge Functions

All Edge Functions live in `supabase/functions/`. Each function:
1. Verifies the caller's JWT
2. Checks the caller's role from `profiles`
3. Gets `tenant_id` from caller's profile
4. Performs the action scoped to that tenant

### Function template
```typescript
// supabase/functions/my-function/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: corsHeaders })

  try {
    const supabaseAdmin = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
    )

    // Verify caller
    const authHeader = req.headers.get('Authorization')
    if (!authHeader) throw new Error('Missing auth header')

    const { data: { user }, error: authError } = await supabaseAdmin.auth.getUser(
      authHeader.replace('Bearer ', '')
    )
    if (authError || !user) throw new Error('Unauthorized')

    // Get caller profile + tenant
    const { data: profile } = await supabaseAdmin
      .from('profiles')
      .select('role, tenant_id')
      .eq('id', user.id)
      .single()

    if (!profile || !['owner', 'admin'].includes(profile.role)) {
      throw new Error('Not allowed')
    }

    // Your logic here — always scope to profile.tenant_id
    const body = await req.json()
    // ...

    return new Response(JSON.stringify({ success: true }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      status: 200,
    })

  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      status: 400,
    })
  }
})
```

---

## i18n Rules

- All user-facing strings go in `messages/en.json` and `messages/ar.json`
- Never hardcode English or Arabic text in components
- Use `useTranslations` hook in client components
- Use `getTranslations` in server components

```typescript
// Client component
'use client'
import { useTranslations } from 'next-intl'

export function AddItemButton() {
  const t = useTranslations('menu')
  return <Button>{t('addItem')}</Button>
}

// Server component
import { getTranslations } from 'next-intl/server'

export default async function MenuPage() {
  const t = await getTranslations('menu')
  return <h1>{t('title')}</h1>
}
```

---

## usePlan Hook

```typescript
// hooks/usePlan.ts
const PLAN_LIMITS = {
  free:       { maxEmployees: 3,   maxItems: 30,  hasAnalytics: false, hasPush: false },
  pro:        { maxEmployees: 999, maxItems: 999, hasAnalytics: true,  hasPush: true  },
  enterprise: { maxEmployees: 999, maxItems: 999, hasAnalytics: true,  hasPush: true  },
}

// Usage in any component
const { plan, isFree, maxEmployees, hasAnalytics } = usePlan()

if (isFree && employees.length >= maxEmployees) {
  return <UpgradePrompt />
}
```

---

## What NOT to do

```typescript
// ❌ Never use the service role key on the client
const supabase = createClient(url, SERVICE_ROLE_KEY) // NEVER in browser

// ❌ Never filter by tenant_id manually
.eq('tenant_id', user.tenant_id) // RLS does this

// ❌ Never use 'any'
const data: any = response // No

// ❌ Never put secrets in client components
process.env.SUPABASE_SERVICE_ROLE_KEY // Only in server/edge functions

// ❌ Never skip error handling
const { data } = await supabase.from('items').select() // Always destructure error too

// ✅ Always
const { data, error } = await supabase.from('items').select()
if (error) throw new Error(error.message)
```

---

## Environment Variables

```env
# Public — safe to use in browser
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_ONESIGNAL_APP_ID=

# Private — server only, never expose to client
SUPABASE_SERVICE_ROLE_KEY=
```

---

## Git Commit Convention

```
feat: add employee delete dialog
fix: RLS policy not filtering by tenant
chore: update dependencies
refactor: extract menu queries to lib/queries/menu.ts
types: regenerate database types after schema change
```

---

*Any agent reading this: follow these rules exactly. Do not introduce patterns not described here without updating this file first.*