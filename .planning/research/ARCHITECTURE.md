# Architecture Research

**Domain:** Multi-tenant home-maintenance SaaS (Next.js 15 App Router + Supabase)
**Researched:** 2026-05-19
**Confidence:** HIGH — patterns derived from HANDOFF.md spec + Supabase official docs + verified community patterns

---

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│  BROWSER (Client Components only)                                    │
│  ┌──────────────┐  ┌─────────────────┐  ┌────────────────────────┐  │
│  │  HomeContext  │  │  React Hook Form│  │  TanStack Query        │  │
│  │  (tenant id, │  │  + Zod schema   │  │  (calendar, gallery    │  │
│  │   role)      │  │  (client-side   │  │   only — not default)  │  │
│  └──────┬───────┘  │   validation)   │  └────────────────────────┘  │
│         │          └────────┬────────┘                               │
├─────────┼───────────────────┼─────────────────────────────────────── │
│  NEXT.JS SERVER (Server Components + Server Actions)                 │
│  ┌──────────────┐  ┌────────┴────────┐  ┌────────────────────────┐  │
│  │  home/[homeId│  │  app/_actions/  │  │  lib/rbac.ts           │  │
│  │  /layout.tsx │  │  projects.ts    │  │  requireRole()         │  │
│  │  (loads home,│  │  tasks.ts       │  │  getHomeRole()         │  │
│  │  members,    │  │  invites.ts     │  └────────────────────────┘  │
│  │  passes ctx) │  │  attachments.ts │                               │
│  └──────┬───────┘  └────────┬────────┘  ┌────────────────────────┐  │
│         │                   │           │  lib/schemas/           │  │
│         │                   │           │  (Zod, shared with      │  │
│         │                   │           │   client forms)         │  │
│         │                   │           └────────────────────────┘  │
├─────────┼───────────────────┼─────────────────────────────────────── │
│  SUPABASE                                                             │
│  ┌──────┴───────┐  ┌────────┴────────┐  ┌────────────────────────┐  │
│  │  Postgres    │  │  Auth (JWT)     │  │  Storage               │  │
│  │  + RLS on    │  │  magic link +   │  │  home-attachments      │  │
│  │  every table │  │  Google OAuth   │  │  bucket (RLS mirrored) │  │
│  └──────────────┘  └─────────────────┘  └────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Communicates With |
|-----------|----------------|-------------------|
| `lib/supabase/server.ts` | Creates per-request Supabase client for Server Components and Actions using `@supabase/ssr` cookies | Called from every layout, page, action |
| `lib/supabase/client.ts` | Creates browser singleton Supabase client for Client Components | TanStack Query hooks, real-time subscriptions |
| `lib/rbac.ts` | `getHomeRole(homeId)` → role or null; `requireRole(homeId, minRole)` → throws/redirects | Called by every Server Action before mutation |
| `lib/schemas/` | Zod schema exports reused on both server (action validation) and client (React Hook Form) | Actions + form components |
| `home/[homeId]/layout.tsx` | Server Component: fetches home row + member role for current user; renders HomeProvider; 404s if no membership | All `home/[homeId]/**` pages |
| `components/shared/HomeProvider.tsx` | `'use client'` Context Provider; receives home + role from layout server props; exposes `useHome()` hook | Any Client Component needing homeId or role |
| `app/_actions/projects.ts` | authenticate → validate (Zod) → requireRole → mutate → optional write-through → revalidatePath → return result | Called from form submit handlers |
| `app/_actions/attachments.ts` | Creates signed upload URL (server-side); records `project_attachments` row after client confirms upload | Photo upload flow |
| `db/migrations/` | Numbered SQL files: schema, RLS policies, test migration | Applied via `supabase db push` |
| `middleware.ts` | Route-level auth guard: redirects unauthenticated users to `/sign-in` | Runs before every request |

---

## Recommended Project Structure

```
app/
├── (auth)/
│   ├── sign-in/page.tsx              # magic link + Google OAuth card
│   └── accept-invite/[token]/page.tsx # validates token, signs in, redirects
├── home/
│   └── [homeId]/
│       ├── layout.tsx                 # loads home + member row; renders HomeProvider
│       ├── page.tsx                   # dashboard (Server Component, streams)
│       ├── projects/
│       │   ├── page.tsx               # projects list
│       │   └── [id]/page.tsx          # project detail tabs
│       ├── calendar/page.tsx
│       └── settings/page.tsx
└── _actions/
    ├── projects.ts
    ├── tasks.ts
    ├── invites.ts
    └── attachments.ts

components/
├── ui/                                # shadcn primitives (do not edit)
├── shared/
│   ├── HomeProvider.tsx               # 'use client' context provider
│   ├── TwoPaneLayout.tsx              # responsive shell (CSS only, no JS breakpoint)
│   ├── BottomTabBar.tsx               # <1024px nav
│   └── Skeleton.tsx                   # base skeleton wrapper
├── projects/
│   ├── ProjectCard.tsx
│   ├── ProjectForm.tsx                # React Hook Form, imports schema
│   ├── TaskList.tsx                   # dnd-kit drag reorder
│   ├── PhotoGallery.tsx               # thumbnail grid + lightbox
│   └── ActivityFeed.tsx
└── calendar/
    └── MonthGrid.tsx                  # TanStack Query for calendar data

lib/
├── supabase/
│   ├── server.ts                      # createServerClient (cookies, @supabase/ssr)
│   ├── client.ts                      # createBrowserClient (singleton)
│   └── types.ts                       # generated — do not edit
├── auth.ts                            # getUser() wrapper; used in layout + actions
├── rbac.ts                            # getHomeRole / requireRole helpers
└── schemas/
    ├── projects.ts                    # ProjectSchema, CreateProjectInput
    ├── tasks.ts
    ├── invites.ts
    └── attachments.ts

db/
├── migrations/
│   ├── 001_schema.sql                 # all tables
│   ├── 002_rls.sql                    # all policies
│   ├── 003_storage_rls.sql            # storage.objects policies
│   ├── 004_finance_stubs.sql          # finance_accounts + finance_transactions
│   └── 005_rls_test.sql               # asserts non-member gets 0 rows
└── seed.sql

tests/
├── e2e/happy-path.spec.ts
└── unit/rbac.test.ts
```

### Structure Rationale

- **`app/_actions/` (not `app/api/`):** Server Actions avoid a separate HTTP layer; same auth context as the Server Component that triggers them. No CORS, no API route auth duplication.
- **`lib/rbac.ts` separate from actions:** Role checks are query-heavy and identical across actions. Single file means a single fix if the `home_members` schema changes.
- **`lib/schemas/` shared:** Same Zod schema runs on the server (input validation inside the action) and the client (React Hook Form `resolver`). One source of truth; no drift between client and server validation.
- **`home/[homeId]/layout.tsx` as auth+tenant gate:** Every page under this path needs both the user session and the home membership row. Doing it once in the layout avoids N redundant fetches per page and creates a natural 403/404 boundary.
- **`components/shared/HomeProvider.tsx` as context bridge:** Server Components can't pass React context directly to deeply nested Client Components, but they can render a `'use client'` provider with serialized props. This is the Next.js-blessed pattern.

---

## Architectural Patterns

### Pattern 1: Tenant-Gated RLS via `home_members` EXISTS Subquery

**What:** Every table that belongs to a home uses an RLS policy that checks `home_members` via a correlated EXISTS or IN subquery, not a JOIN. The `(select auth.uid())` wrapper caches the result once per statement rather than per row.

**When to use:** All tables with a `home_id` column: `homes`, `projects`, `project_tasks`, `project_notes`, `project_attachments`, `finance_accounts`, `finance_transactions`.

**Why this form:** Supabase docs explicitly recommend rewriting `auth.uid() IN (SELECT ... JOIN ...)` to `table.home_id IN (SELECT home_id FROM home_members WHERE user_id = (select auth.uid()))` — PostgreSQL optimises an IN subquery to a hash join; the correlated form gets executed per row.

```sql
-- SELECT: any home_members row is sufficient
create policy "projects_select"
  on public.projects
  for select
  to authenticated
  using (
    home_id in (
      select home_id
      from public.home_members
      where user_id = (select auth.uid())
    )
  );

-- INSERT: member or owner only (viewer cannot write)
create policy "projects_insert"
  on public.projects
  for insert
  to authenticated
  with check (
    home_id in (
      select home_id
      from public.home_members
      where user_id = (select auth.uid())
        and role in ('owner', 'member')
    )
  );

-- UPDATE / DELETE: same role filter
create policy "projects_update"
  on public.projects
  for update
  to authenticated
  using (
    home_id in (
      select home_id
      from public.home_members
      where user_id = (select auth.uid())
        and role in ('owner', 'member')
    )
  );

create policy "projects_delete"
  on public.projects
  for delete
  to authenticated
  using (
    home_id in (
      select home_id
      from public.home_members
      where user_id = (select auth.uid())
        and role in ('owner', 'member')
    )
  );
```

**Child tables** (e.g., `project_tasks`, `project_notes`, `project_attachments`) cannot filter directly on `home_id` — they join through `projects`. Use an EXISTS subquery rather than a two-level join:

```sql
create policy "project_tasks_select"
  on public.project_tasks
  for select
  to authenticated
  using (
    exists (
      select 1
      from public.projects p
      join public.home_members hm on hm.home_id = p.home_id
      where p.id = project_tasks.project_id
        and hm.user_id = (select auth.uid())
    )
  );
```

**Index requirements** (add in `002_rls.sql`):
```sql
create index if not exists home_members_user_id_idx on public.home_members(user_id);
create index if not exists home_members_home_id_idx on public.home_members(home_id);
create index if not exists projects_home_id_idx      on public.projects(home_id);
```

---

### Pattern 2: `lib/rbac.ts` — Role Helper Shape

**What:** Two functions that encapsulate the `home_members` lookup: a query helper (`getHomeRole`) and an assertion helper (`requireRole`). Both are server-only; never call from Client Components.

**When to use:** At the top of every Server Action that mutates data, after `getUser()` and before the mutation.

```typescript
// lib/rbac.ts
import { createClient } from '@/lib/supabase/server'

export type HomeRole = 'owner' | 'member' | 'viewer'

const ROLE_RANK: Record<HomeRole, number> = {
  owner: 3,
  member: 2,
  viewer: 1,
}

/**
 * Returns the calling user's role in the given home, or null if not a member.
 * Always re-fetches from DB — never trust a client-supplied role.
 */
export async function getHomeRole(homeId: string): Promise<HomeRole | null> {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return null

  const { data } = await supabase
    .from('home_members')
    .select('role')
    .eq('home_id', homeId)
    .eq('user_id', user.id)
    .maybeSingle()

  return (data?.role as HomeRole) ?? null
}

/**
 * Throws an Error with a structured code if the user does not have
 * at least `minRole` in the given home.
 * Call at the top of every Server Action after validation.
 */
export async function requireRole(
  homeId: string,
  minRole: HomeRole,
): Promise<HomeRole> {
  const role = await getHomeRole(homeId)
  if (!role) {
    throw new Error('NOT_MEMBER')
  }
  if (ROLE_RANK[role] < ROLE_RANK[minRole]) {
    throw new Error('INSUFFICIENT_ROLE')
  }
  return role
}
```

**Usage in a Server Action:**

```typescript
// app/_actions/projects.ts
'use server'
import { requireRole } from '@/lib/rbac'
import { CreateProjectSchema } from '@/lib/schemas/projects'
import { createClient } from '@/lib/supabase/server'
import { revalidatePath } from 'next/cache'

export async function createProject(input: unknown) {
  // 1. Validate
  const parsed = CreateProjectSchema.safeParse(input)
  if (!parsed.success) {
    return { ok: false, error: { code: 'VALIDATION', fieldErrors: parsed.error.flatten().fieldErrors } }
  }

  // 2. Role check (throws on failure — caught below)
  try {
    await requireRole(parsed.data.home_id, 'member')
  } catch (e: unknown) {
    const code = e instanceof Error ? e.message : 'UNKNOWN'
    return { ok: false, error: { code } }
  }

  // 3. Mutate
  const supabase = await createClient()
  const { data, error } = await supabase
    .from('projects')
    .insert(parsed.data)
    .select('id')
    .single()

  if (error) return { ok: false, error: { code: 'DB_ERROR', message: error.message } }

  // 4. Revalidate
  revalidatePath(`/home/${parsed.data.home_id}/projects`)

  return { ok: true, data }
}
```

---

### Pattern 3: Server Action Result Contract

**What:** Every action returns `ActionResult<T>` — never throws at the boundary. Callers check `result.ok` and handle both branches.

**When to use:** All `app/_actions/*.ts` functions.

```typescript
// lib/types.ts (shared)
export type ActionResult<T = void> =
  | { ok: true; data: T }
  | { ok: false; error: ActionError }

export type ActionError = {
  code: string          // machine-readable: 'VALIDATION' | 'NOT_MEMBER' | 'INSUFFICIENT_ROLE' | 'DB_ERROR' | ...
  message?: string      // human-readable, optional
  fieldErrors?: Record<string, string[]>  // Zod field-level errors
}
```

**Client-side consumption:**

```typescript
const result = await createProject(formData)
if (!result.ok) {
  if (result.error.fieldErrors) {
    // set form errors via React Hook Form setError()
  } else {
    toast.error(result.error.message ?? result.error.code)
  }
  return
}
// optimistic update or rely on revalidatePath re-render
```

**Important:** `requireRole` throws (an unexpected-for-client scenario). The action wraps it in a try/catch and converts to a structured `ActionResult`. Unexpected DB errors also convert rather than propagate.

---

### Pattern 4: v2 Finance Write-Through (no v2 UI)

**What:** When `updateProject` saves a non-null `actual_cost_cents`, it atomically ensures a "Projects" expense account exists for the home (upsert on unique name+home), then upserts a `finance_transactions` row keyed on `(project_id, account_id)`. The double upsert is idempotent — re-saving the same cost overwrites the same transaction row rather than duplicating it.

**Where it hooks in:** Inside `app/_actions/projects.ts`, in the `updateProject` action, after the `projects` table write succeeds.

**Build phase:** Schema + RLS (step 2 of build order) creates `finance_accounts` and `finance_transactions` with RLS policies. The write-through logic goes into `updateProject` in step 4 (Projects CRUD) — it is not a separate step.

```typescript
// Inside updateProject action, after successful project row update:
async function writeFinanceTransaction(
  supabase: SupabaseClient,
  homeId: string,
  projectId: string,
  actualCostCents: number,
): Promise<void> {
  // 1. Ensure the "Projects" expense account exists (idempotent)
  const { data: account, error: acctError } = await supabase
    .from('finance_accounts')
    .upsert(
      { home_id: homeId, name: 'Projects', kind: 'expense' },
      { onConflict: 'home_id,name', ignoreDuplicates: false },
    )
    .select('id')
    .single()

  if (acctError || !account) return // silent: v2 UI does not exist yet

  // 2. Upsert the transaction for this project (idempotent on project_id+account_id)
  await supabase
    .from('finance_transactions')
    .upsert(
      {
        home_id: homeId,
        account_id: account.id,
        amount_cents: actualCostCents,
        occurred_on: new Date().toISOString().slice(0, 10),
        // store project_id in a metadata column or as a unique constraint anchor
        // Requires: unique constraint on (project_id) in finance_transactions for upsert to work
      },
      { onConflict: 'project_id' },  // requires unique index on project_id in finance_transactions
    )
}
```

**Schema addition required** (in `004_finance_stubs.sql`): add `project_id uuid null references projects(id)` and a `unique(project_id)` partial index on `finance_transactions` so the upsert has a conflict target. This is forward-compatible — v2 rows with no project will not match.

**If `actual_cost_cents` is nulled out:** Delete the corresponding transaction row. The `updateProject` action checks old vs. new value and issues a delete when the field transitions to null.

---

### Pattern 5: Storage Bucket RLS (path-mirroring table RLS)

**What:** `storage.objects` policies use `(storage.foldername(name))[1]` to extract the `home_id` from the path `{home_id}/{project_id}/{uuid}.{ext}`, then verify the calling user is in `home_members`.

**When to use:** `003_storage_rls.sql` migration.

```sql
-- SELECT: any home member can read files in their home's folder
create policy "home_attachments_select"
  on storage.objects
  for select
  to authenticated
  using (
    bucket_id = 'home-attachments'
    and (storage.foldername(name))[1] in (
      select home_id::text
      from public.home_members
      where user_id = (select auth.uid())
    )
  );

-- INSERT: member or owner only
create policy "home_attachments_insert"
  on storage.objects
  for insert
  to authenticated
  with check (
    bucket_id = 'home-attachments'
    and (storage.foldername(name))[1] in (
      select home_id::text
      from public.home_members
      where user_id = (select auth.uid())
        and role in ('owner', 'member')
    )
  );

-- DELETE: same
create policy "home_attachments_delete"
  on storage.objects
  for delete
  to authenticated
  using (
    bucket_id = 'home-attachments'
    and (storage.foldername(name))[1] in (
      select home_id::text
      from public.home_members
      where user_id = (select auth.uid())
        and role in ('owner', 'member')
    )
  );
```

**Signed URL upload flow:**

1. Client requests a signed upload URL: calls `app/_actions/attachments.ts` `createSignedUploadUrl(homeId, projectId, filename)`.
2. Action verifies role, calls `supabase.storage.from('home-attachments').createSignedUploadUrl(path)`, returns `{ ok: true, data: { signedUrl, path } }`.
3. Client uploads file directly to Supabase storage using the signed URL (no Next.js server in the upload path — bypasses 4MB body limit).
4. On upload success, client calls `app/_actions/attachments.ts` `recordAttachment(projectId, path, kind, caption)` to write the `project_attachments` row.

---

### Pattern 6: Two-Pane vs. Single-Pane Responsive Layout

**What:** Layout shell is a Server Component. Breakpoint switching is CSS-only (Tailwind `lg:` prefix), no JavaScript `useWindowSize`. The two-pane structure at ≥1024px (left rail + main) and single-pane + bottom tabs at <1024px is driven entirely by Tailwind classes.

**Why CSS-only:** Server Components stream HTML before JavaScript hydrates. A JS-based breakpoint check would cause hydration mismatch or require `'use client'`. CSS-only avoids both, is instant, and handles orientation changes without re-renders.

```tsx
// components/shared/TwoPaneLayout.tsx
// This is a Server Component (no 'use client' needed)
export function TwoPaneLayout({
  rail,
  children,
}: {
  rail: React.ReactNode
  children: React.ReactNode
}) {
  return (
    <div className="flex min-h-screen">
      {/* Left rail: hidden below lg, shown above */}
      <aside className="hidden lg:flex lg:w-64 lg:flex-col border-r shrink-0">
        {rail}
      </aside>
      {/* Main pane: full width on mobile, remainder on desktop */}
      <main className="flex-1 min-w-0 pb-20 lg:pb-0">
        {children}
      </main>
      {/* Bottom tab bar: visible below lg only */}
      <BottomTabBar className="lg:hidden" />
    </div>
  )
}
```

**Right detail pane** (project detail at ≥1024px): handled inside the project detail page itself — not in the global layout. The projects list page at `≥1024px` renders a two-column flex: left = list, right = `<Outlet>`-style slot populated by a selected project's summary. This keeps the global layout simple and the detail pane scoped to the projects route.

---

## Data Flow

### Mutation Flow (Server Action)

```
User submits form (Client Component)
    ↓
React Hook Form validates client-side (Zod schema from lib/schemas/)
    ↓
form.handleSubmit → calls Server Action with FormData or typed object
    ↓
Server Action (app/_actions/projects.ts)
    ├─ 1. Zod.safeParse(input)               → returns fieldErrors if invalid
    ├─ 2. supabase.auth.getUser()            → returns null if session expired
    ├─ 3. requireRole(homeId, 'member')      → queries home_members, throws on deny
    ├─ 4. supabase.from('projects').insert() → RLS double-checks (defense in depth)
    ├─ 5. writeFinanceTransaction()          → if actual_cost_cents present
    ├─ 6. revalidatePath('/home/[homeId]/projects')
    └─ 7. return { ok: true, data } | { ok: false, error }
    ↓
Client Component checks result.ok
    ├─ ok: true  → UI updates via revalidation re-render
    └─ ok: false → toast or field error display
```

### Auth + Tenant Context Flow

```
Request hits middleware.ts
    ↓
middleware calls supabase.auth.getClaims() (validates JWT signature)
    ├─ No session → redirect to /sign-in
    └─ Session OK → pass request through
    ↓
home/[homeId]/layout.tsx (Server Component, runs on server)
    ├─ createClient() — per-request Supabase server client
    ├─ supabase.auth.getUser() — authoritative user fetch
    ├─ supabase.from('home_members').select().eq('home_id', homeId).eq('user_id', user.id)
    ├─ No row found → redirect /home (home picker) or 404
    └─ Row found → render <HomeProvider home={home} role={role}>{children}</HomeProvider>
    ↓
HomeProvider ('use client') stores {homeId, role} in React Context
    ↓
Any Client Component calls useHome() to get homeId + role without prop-drilling
    (role used for UI gating only — server always re-checks via requireRole)
```

### Photo Upload Flow

```
User selects file in PhotoGallery (Client Component)
    ↓
Calls createSignedUploadUrl Server Action
    ├─ requireRole(homeId, 'member')
    ├─ supabase.storage.createSignedUploadUrl('{homeId}/{projectId}/{uuid}.{ext}')
    └─ returns { ok: true, data: { signedUrl, path } }
    ↓
Client uploads directly to Supabase storage via signedUrl (browser → Supabase, not → Next.js)
    ↓
On upload success, calls recordAttachment Server Action
    ├─ requireRole(homeId, 'member')
    ├─ supabase.from('project_attachments').insert({ project_id, storage_path, kind })
    └─ returns { ok: true, data: { id } }
    ↓
revalidatePath('/home/[homeId]/projects/[projectId]') triggers photo gallery re-render
```

---

## Build Order (Dependency-Ordered Components)

This maps HANDOFF §9 steps to the specific components and files that must exist before the next step can begin. The rule "don't merge N+1 until N deployed" means each row below is a merge gate.

| Step | HANDOFF §9 | Files / Components | Gate (what must work) |
|------|------------|--------------------|-----------------------|
| 1 | Skeleton | `middleware.ts`, `lib/supabase/server.ts`, `lib/supabase/client.ts`, `(auth)/sign-in/page.tsx`, Tailwind + shadcn init | Sign-in page loads; Supabase auth flow completes; env vars wired |
| 2 | Schema + RLS | `db/migrations/001_schema.sql`, `002_rls.sql`, `003_storage_rls.sql`, `004_finance_stubs.sql`, `005_rls_test.sql`, `lib/supabase/types.ts` (generated), `db/seed.sql` | `supabase test db` passes; seed creates demo home; non-member gets 0 rows (migration 005 asserts) |
| 3 | Homes + members | `lib/auth.ts`, **`lib/rbac.ts`**, `home/[homeId]/layout.tsx`, `HomeProvider.tsx`, `app/_actions/invites.ts`, `(auth)/accept-invite/[token]/page.tsx`, `lib/schemas/invites.ts` | Create home, invite by token, accept invite, land in correct home; layout redirects on no membership |
| 4 | Projects CRUD | `app/_actions/projects.ts` (+ **writeFinanceTransaction** helper), `lib/schemas/projects.ts`, `components/projects/ProjectCard.tsx`, `components/projects/ProjectForm.tsx`, `home/[homeId]/projects/page.tsx`, `home/[homeId]/projects/[id]/page.tsx` (header only) | Create/edit/archive project; `actual_cost_cents` save writes `finance_transactions` row; Viewer cannot mutate (tested by `requireRole`) |
| 5 | Project detail tabs | `app/_actions/tasks.ts`, `app/_actions/attachments.ts`, `components/projects/TaskList.tsx` (dnd-kit), `components/projects/PhotoGallery.tsx`, `components/projects/ActivityFeed.tsx`, `lib/schemas/tasks.ts`, `lib/schemas/attachments.ts` | Tasks reorder; photo upload via signed URL; thumbnail stored at `{path}.thumb.webp`; lightbox opens |
| 6 | Dashboard + calendar | `home/[homeId]/page.tsx` (Recharts donut), `home/[homeId]/calendar/page.tsx`, `components/calendar/MonthGrid.tsx` (TanStack Query) | Dashboard shows counts + donut; calendar shows chips; no mutations at this step |
| 7 | Polish | `components/shared/Skeleton.tsx`, empty-state components, dark-mode tokens, `TwoPaneLayout` tablet QA | Lighthouse ≥90 on throttled tablet; both orientations without horizontal scroll |
| 8 | E2E | `tests/e2e/happy-path.spec.ts` | Playwright: sign in → create home → create project → upload photo → assert appears |

**Critical path observations:**
- `lib/rbac.ts` is a step-3 deliverable but is called by every subsequent Server Action. It must be stable before step 4 begins.
- `lib/schemas/` files are created per feature step (invites in 3, projects in 4, etc.) — do not front-load all schemas in step 2.
- The v2 write-through (`writeFinanceTransaction`) lives inside the step-4 `updateProject` action. The tables exist from step 2. No separate v2 step is needed.
- `HomeProvider` is a step-3 deliverable. Steps 4+ assume `useHome()` is available in Client Components.

---

## Anti-Patterns

### Anti-Pattern 1: Checking Role from Client-Supplied Data

**What people do:** Pass `role` from the URL, a cookie, or a context value into the Server Action and trust it for the mutation gate.

**Why it's wrong:** The client can forge any value. The server must independently query `home_members` for every mutation. `requireRole` always re-fetches.

**Do this instead:** Call `requireRole(homeId, 'member')` inside the Server Action using the `homeId` parsed from validated input — never from a request header or client-sent role claim.

---

### Anti-Pattern 2: Using `getSession()` Instead of `getUser()` in Server Code

**What people do:** Call `supabase.auth.getSession()` inside Server Components or Actions to get the current user.

**Why it's wrong:** `getSession()` reads from the cookie without validating the JWT signature against Supabase's public key. A tampered or replayed session cookie passes. `getUser()` (or `getClaims()` in the latest `@supabase/ssr`) makes a network call to validate the JWT server-side.

**Do this instead:** Always use `supabase.auth.getUser()` in server code. Accept the small latency cost — it's the only safe option.

---

### Anti-Pattern 3: Joining Through `home_members` in RLS Without an Index

**What people do:** Write the correct `IN (SELECT home_id FROM home_members WHERE user_id = ...)` policy but forget to add indexes on `home_members(user_id)` and `projects(home_id)`.

**Why it's wrong:** The policy runs a subquery for every row evaluated by the query. Without indexes, this is a full-table scan on `home_members` multiplied by the number of rows in the target table — reported as 2x–11x slowdowns in production.

**Do this instead:** Add `create index` statements in `002_rls.sql` immediately below the policy definitions. Index every foreign key that appears in an RLS `WHERE` clause.

---

### Anti-Pattern 4: TanStack Query for Every Data Fetch

**What people do:** Because TanStack Query is in the stack, wrap all data fetches — including simple server-rendered lists — in `useQuery`.

**Why it's wrong:** TanStack Query requires `'use client'`, disables streaming, and adds a client-side loading state where the Server Component could have returned HTML already.

**Do this instead:** Server Components fetch directly from Supabase. Use TanStack Query only where client-side caching adds real UX value: the calendar (navigating months without a round-trip) and the photo gallery (preventing re-fetch while the lightbox is open). The projects list, dashboard, and settings are all Server Components.

---

### Anti-Pattern 5: Storing Role in JWT Claims for Mutation Gates

**What people do:** Add `home_id` and `role` to Supabase custom JWT claims via an Auth Hook, then read them in Server Actions to skip the `home_members` query.

**Why it's wrong:** JWT claims are stale between token refreshes (up to 1 hour). If an Owner removes a Member, that Member's JWT still claims `member` role until their token expires. For a home-maintenance app this is a moderate risk; for anything financial it's unacceptable.

**Do this instead:** Keep role reads in `lib/rbac.ts` as a live DB query. JWT claims can be used for very coarse guards (is the user authenticated at all?) but not for row-level authorization decisions.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Supabase Auth | `@supabase/ssr` `createServerClient` per request in server code; `createBrowserClient` singleton in client | Never mix; server client reads cookies, browser client reads localStorage |
| Supabase Storage | Server Action creates signed upload URL; browser uploads directly; action records row after | Keeps large files off the Next.js server; avoids 4MB body limit |
| Supabase Edge Functions | Thumbnail generation (`{path}.thumb.webp`) triggered on storage insert event | Only Edge Function in v1; keep it stateless and idempotent |
| Vercel | Automatic deploy previews per branch; `NEXT_PUBLIC_SUPABASE_URL` and key per env | Use separate Supabase projects for dev vs. production |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Server Component → Client Component | Props (serializable only); `HomeProvider` wraps tenant data in context | No functions, no class instances across the boundary |
| Client Component → Server Action | Direct function call (Next.js handles serialization); returns `ActionResult<T>` | Import the action file; do not call via fetch |
| Server Action → Supabase | `createClient()` from `lib/supabase/server.ts`; typed client from generated types | Never use the anon client directly in an action |
| `lib/rbac.ts` → Supabase | Always creates a fresh server client; never caches the membership row across requests | Caching risks serving stale membership data after a remove-member operation |

---

## Sources

- [Supabase Row Level Security Docs](https://supabase.com/docs/guides/database/postgres/row-level-security) — official RLS policy syntax and performance patterns (HIGH confidence)
- [Supabase Storage Access Control Docs](https://supabase.com/docs/guides/storage/security/access-control) — `storage.foldername()` helper, path-based policies (HIGH confidence)
- [Supabase SSR for Next.js Docs](https://supabase.com/docs/guides/auth/server-side/nextjs) — `@supabase/ssr` createServerClient, getClaims vs getSession distinction (HIGH confidence)
- [Makerkit RLS Best Practices](https://makerkit.dev/blog/tutorials/supabase-rls-best-practices) — `has_role_on_account` security definer pattern, index requirements, privilege escalation prevention (MEDIUM confidence — third party, verified against official docs)
- [Makerkit RBAC for Next.js + Supabase](https://makerkit.dev/docs/next-supabase-turbo/development/permissions-and-roles) — TypeScript role helper shape, requirePermission pattern (MEDIUM confidence)
- [Marmelab: Transactions and RLS in Supabase Edge Functions](https://marmelab.com/blog/2025/12/08/supabase-edge-function-transaction-rls.html) — atomic multi-write patterns via RPC and direct Postgres connection (MEDIUM confidence)
- HANDOFF.md §4–§10 — primary spec; all patterns above implement or extend its prescriptions (HIGH confidence — source of truth)

---

*Architecture research for: multi-tenant home-maintenance SaaS (Next.js 15 + Supabase)*
*Researched: 2026-05-19*
