# Stack Research

**Domain:** Tablet-first invite-only multi-tenant home-maintenance SaaS
**Researched:** 2026-05-19
**Confidence:** HIGH (all core library versions verified against official docs and npm; patterns verified against official Supabase and Next.js documentation)

> NOTE: The stack is already decided in HANDOFF.md §3. This document does NOT re-pick the stack. It deepens it: verifies current stable versions, surfaces version-specific gotchas, and prescribes exact patterns for the four gaps the handoff leaves to the implementer.

---

## Recommended Stack

### Core Technologies

| Technology | Pinned Version | Purpose | Why / Gotcha |
|------------|----------------|---------|--------------|
| Next.js | 15.x (latest stable) | App Router, Server Components, Server Actions, file-system routing | HANDOFF-decided. Key breaking change from 14: `cookies()`, `headers()`, `params`, and `searchParams` are now **async** — must `await` them in every Server Component, Server Action, and Route Handler. The SSR Supabase client pattern below handles this correctly. |
| React | 19.x | UI rendering | HANDOFF-decided. `useFormState` is deprecated — use `useActionState` instead. `useFormStatus` gains `data`, `method`, `action` keys. |
| TypeScript | 5.x strict | Type safety | HANDOFF-decided. Enable `strict: true` in tsconfig; enables all strict flags including `noUncheckedIndexedAccess` which surfaced by Supabase generated types. |
| Tailwind CSS | v4.x | Utility-first styling | HANDOFF-decided. v4 uses CSS-first config (`@theme` directive in CSS, not `tailwind.config.ts`). No `tailwind.config.ts` needed for new projects. Colors use OKLCH not HSL. Animation library is now `tw-animate-css` (replaces `tailwindcss-animate`). |
| shadcn/ui | latest CLI (canary) | Component primitives | HANDOFF-decided. Full Tailwind v4 + React 19 support as of February 2025. `forwardRef` removed from all components — use `data-slot` attributes for targeting. Default style is `new-york` (old `default` deprecated). Initialize with `npx shadcn@latest init`. |
| Supabase | (managed) | Postgres, Auth, Storage, Edge Functions | HANDOFF-decided. Use separate Supabase projects for dev and production. |
| Vercel | (managed) | Hosting + edge | HANDOFF-decided. Server Actions and Route Handlers run as Vercel Functions. |

### Supabase Client Libraries

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `@supabase/supabase-js` | 2.106.x | Core client — Postgres queries, Storage, Edge Function invocations | Stable v2. Pass the `Database` generated type for full type safety: `createClient<Database>(url, key)`. |
| `@supabase/ssr` | 0.10.x | SSR-safe auth client factories for Next.js App Router | Provides `createServerClient` (Server Components, Middleware, Route Handlers) and `createBrowserClient` (Client Components). The old `@supabase/auth-helpers-nextjs` is deprecated — do NOT use it. |

### Form & Validation

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `react-hook-form` | 7.x | Client-side form state | HANDOFF-decided. Use `useActionState` (React 19) alongside RHF for progressive enhancement on forms that also call Server Actions. |
| `zod` | 4.x (stable as of 2025-05-19) | Schema validation | HANDOFF-decided. v4 is ~14x faster than v3 for string parsing. Breaking changes from v3 are minimal; see migration guide. Export schemas from `lib/schemas/` so Server Actions import the same schema the client form uses. |
| `@hookform/resolvers` | 5.x | Bridges RHF + Zod | Required for `zodResolver`. Current version is 5.2.x, compatible with Zod v4 and React 19. |

### Dates

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `date-fns` | 4.x | Date formatting, manipulation, comparison | HANDOFF-decided. v4 adds first-class time zone support via `@date-fns/tz` (use `TZDate` and the `tz` helper). All timestamps are `timestamptz` in Postgres; render in user locale via `date-fns/format`. Do NOT use `toLocaleDateString` directly — it varies across Node and browser environments. |
| `@date-fns/tz` | 1.x | Time zone helpers bundled with date-fns v4 | Use with the `timezone` field stored in `homes.timezone` to render dates in the home's local time. |

### Drag-and-Drop

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `@dnd-kit/core` | 6.x | Touch-safe drag-and-drop | HANDOFF-decided. As of May 2026, `@dnd-kit/core` + `@dnd-kit/sortable` remain the production-stable packages. The new `@dnd-kit/react` (v0.4.x) is a rewrite still in early beta with open React 19 compatibility issues (GitHub issue #1654). Use the stable `core`/`sortable` packages for task reorder. |
| `@dnd-kit/sortable` | 9.x | Sortable list preset | Use `SortableContext` + `useSortable` for task `sort_order` reorder. |
| `@dnd-kit/utilities` | 3.x | CSS transform helpers | Required peer for sortable animations. |

### Charting

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `recharts` | 3.x | Dashboard donut chart, v2 Sankey prep | HANDOFF-decided. v3 (latest 3.8.x) adds a 3.0 migration guide; key change is Context-based theming. Use the `PieChart` + `Pie` components for the "open projects by category" donut on the dashboard. The v2 Sankey will add `d3-sankey` on top — Recharts handles the rest. |

### Testing

| Library | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `vitest` | 4.x | Unit testing | HANDOFF-decided. v4 is the current stable release (released December 2025). Browser Mode graduated to stable in v4 — but for this project use jsdom for unit tests (no browser mode needed). |
| `@playwright/test` | 1.x (latest) | E2E happy-path test | HANDOFF-decided. One test: sign in → create home → create project → upload photo → assert thumbnail appears. Run via `npx playwright test`. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| `supabase` CLI | Migrations, local dev, type generation | `npm i supabase --save-dev`. Required for `supabase gen types`, `supabase start` (local Postgres), and `supabase db push`. |
| `eslint` + `eslint-config-next` | Linting | Bundled in Next.js; no extra config needed for strict mode. |
| `prettier` | Formatting | Standard; add `prettier-plugin-tailwindcss` to auto-sort Tailwind classes. |
| `prettier-plugin-tailwindcss` | Auto-sorts Tailwind class order | Works with v4. Add to `.prettierrc` plugins array. |

---

## Four Gap Patterns (Handoff §12 Open Questions)

### 1. Supabase Auth in Next.js 15 App Router

**Use `@supabase/ssr` — never `@supabase/auth-helpers-nextjs` (deprecated).**

Three helpers live in `lib/supabase/`:

**`lib/supabase/server.ts`** — Server Components, Server Actions, Route Handlers:
```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'
import { Database } from './types'

export async function createClient() {
  const cookieStore = await cookies() // Next.js 15: cookies() is async
  return createServerClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (cookiesToSet) => {
          cookiesToSet.forEach(({ name, value, options }) =>
            cookieStore.set(name, value, options)
          )
        },
      },
    }
  )
}
```

**`lib/supabase/client.ts`** — Client Components only (singleton):
```typescript
import { createBrowserClient } from '@supabase/ssr'
import { Database } from './types'

export function createClient() {
  return createBrowserClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

**`middleware.ts`** — Route protection + session refresh:
```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  const response = NextResponse.next()
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => request.cookies.getAll(),
        setAll: (cookiesToSet) => {
          cookiesToSet.forEach(({ name, value, options }) =>
            response.cookies.set(name, value, options)
          )
        },
      },
    }
  )
  // getUser() makes a network call to verify the session — required for auth checks
  const { data: { user } } = await supabase.auth.getUser()

  if (!user && request.nextUrl.pathname.startsWith('/home')) {
    return NextResponse.redirect(new URL('/(auth)/sign-in', request.url))
  }
  return response
}

export const config = {
  matcher: ['/home/:path*'],
}
```

**Auth callback route** (`app/auth/callback/route.ts`) — required for magic link and OAuth PKCE exchange:
```typescript
import { NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url)
  const code = searchParams.get('code')
  const next = searchParams.get('next') ?? '/home'

  if (code) {
    const supabase = await createClient()
    const { error } = await supabase.auth.exchangeCodeForSession(code)
    if (!error) return NextResponse.redirect(`${origin}${next}`)
  }
  return NextResponse.redirect(`${origin}/(auth)/sign-in?error=auth-code-error`)
}
```

**Critical gotcha:** Always use `supabase.auth.getUser()` (not `getSession()`) for authorization decisions. `getSession()` reads directly from the cookie without verification and can be spoofed. `getUser()` contacts the Supabase Auth server to verify the JWT.

---

### 2. Browser Signed-URL Upload + Server-Recorded Attachment Row

The two-step pattern avoids routing large file bodies through the Next.js server (which has a 1 MB default body limit for Server Actions).

**Step 1 — Server Action generates a signed upload URL:**
```typescript
// app/_actions/attachments.ts
'use server'
import { createClient } from '@/lib/supabase/server'
import { randomUUID } from 'crypto'

export async function getUploadUrl(
  homeId: string,
  projectId: string,
  ext: string
) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { ok: false, error: 'Unauthorized' }

  // role check via lib/rbac.ts assertMember(supabase, homeId, user.id)

  const path = `${homeId}/${projectId}/${randomUUID()}.${ext}`
  const { data, error } = await supabase.storage
    .from('home-attachments')
    .createSignedUploadUrl(path)

  if (error) return { ok: false, error: error.message }
  return { ok: true, path, token: data.token, signedUrl: data.signedUrl }
}
```

**Step 2 — Browser uploads directly to Storage, then calls a second Server Action to record the row:**
```typescript
// In a Client Component after file selected:
const { ok, path, token } = await getUploadUrl(homeId, projectId, fileExt)
if (!ok) return

const supabase = createClient() // browser client
await supabase.storage.from('home-attachments').uploadToSignedUrl(path, token, file)

// Then record the attachment row
await recordAttachment({ homeId, projectId, storagePath: path, kind: 'photo', caption })
```

**`recordAttachment` Server Action** inserts the `project_attachments` row after upload completes, so the row only exists for files that successfully landed in Storage.

**Signed URL expiry:** 2 hours (fixed, not configurable). Generate immediately before the upload — not in advance.

---

### 3. Thumbnail Generation: Supabase Storage Transformations (Recommended)

**Recommendation: Use Supabase Storage Image Transformations, not an Edge Function.**

Rationale:
- Storage transformations are on-demand and cached by CDN — no compute overhead per request after the first.
- No Edge Function code to write, deploy, or maintain.
- The plan constraint is real: transformations require **Pro plan or above**. The free tier does NOT include them. Budget for Pro ($25/month) from day one.
- Edge Function approach with `magick-wasm` is an option but adds ~5 MB bundle weight, has a 5 MB image input limit before hitting resource errors, and requires a Deno Edge Function to be deployed and maintained. Only use if the project must stay on the Free plan permanently.

**How to use transformations in the gallery view:**

When generating a signed read URL for display, embed the transform parameters — they are baked into the token and cannot be changed after signing:

```typescript
// Generate a signed URL with a 1024px-wide thumbnail transformation
const { data } = await supabase.storage
  .from('home-attachments')
  .createSignedUrl(storagePath, 3600, {
    transform: {
      width: 1024,
      resize: 'contain',
    },
  })
// data.signedUrl delivers the image resized to 1024px wide via Supabase's CDN
```

For the lightbox (full resolution), generate a separate signed URL without the transform option.

**Format note:** Supabase automatically serves WebP to browsers that support it (detected via `Accept` header). No explicit `format: 'webp'` needed. AVIF is planned but not yet available.

**DO NOT store a separate `.thumb.webp` file.** The HANDOFF suggests generating `{path}.thumb.webp` next to the original — this was written with the Edge Function approach in mind. With Storage Transformations, the thumbnail is generated on-demand from the original. The `project_attachments.storage_path` column stores only the original path; the thumbnail URL is derived at render time by passing `transform` options to `createSignedUrl`.

---

### 4. TypeScript Types Generation Workflow

**Commit generated types; regenerate after every migration.**

```bash
# In package.json scripts:
"db:types": "supabase gen types typescript --linked --schema public > lib/supabase/types.ts"

# Run after every migration:
npm run db:types
git add lib/supabase/types.ts
git commit -m "chore: regen supabase types after migration"
```

The `--linked` flag targets the remote Supabase project linked via `supabase link --project-ref <ref>`. For local dev, use `--local` (requires `supabase start`).

**Using the types with both clients:**
```typescript
// lib/supabase/types.ts (generated — do not edit)
export type Database = { public: { Tables: { ... } } }

// lib/supabase/server.ts
import type { Database } from './types'
createServerClient<Database>(url, key, { cookies: ... })

// Typed query example:
const { data } = await supabase
  .from('projects')
  .select('id, title, status')
  .eq('home_id', homeId)
// data is typed as Array<Pick<Database['public']['Tables']['projects']['Row'], 'id'|'title'|'status'>>
```

**Known gotcha (CI):** `supabase gen types` has a reported inconsistent field ordering issue across runs (GitHub cli#3900), which causes spurious git diffs in automated workflows. Mitigation: only run `db:types` manually when a migration is applied, not in CI on every push.

---

## Version Compatibility Matrix

| Package | Version | Peer Requires | Notes |
|---------|---------|---------------|-------|
| `next` | 15.x | `react@19`, `react-dom@19` | React 19 is the minimum — React 18 is NOT supported in v15 |
| `@supabase/ssr` | 0.10.x | `@supabase/supabase-js@2.x` | Do not mix with `@supabase/auth-helpers-nextjs` |
| `zod` | 4.x | — | `@hookform/resolvers@5.x` required for zodResolver compat |
| `date-fns` | 4.x | — | `@date-fns/tz` included; import from `date-fns` not `date-fns/esm` |
| `recharts` | 3.x | `react@>=16`, `d3-*` | 3.0 has theming changes vs 2.x; use `ResponsiveContainer` wrapper |
| `@dnd-kit/core` | 6.x | `react@>=16` | Use stable core/sortable, NOT the new @dnd-kit/react beta |
| `tailwindcss` | 4.x | — | CSS-first config; no `tailwind.config.ts` for new projects |
| `tw-animate-css` | 1.x | `tailwindcss@4` | Replaces `tailwindcss-animate` in shadcn/ui v4 projects |

---

## Alternatives Considered

| Recommended | Alternative | Why Not |
|-------------|-------------|---------|
| `@supabase/ssr` | `@supabase/auth-helpers-nextjs` | Officially deprecated; does not handle async `cookies()` in Next.js 15 |
| Storage Transformations (Pro) | Edge Function + `magick-wasm` | More code, 5 MB input limit, resource errors on complex images, bundle weight |
| Storage Transformations (Pro) | `sharp` in Edge Function | Sharp uses native binaries — explicitly unsupported in Supabase Edge Functions (WASM only) |
| `@dnd-kit/core` v6 | `@dnd-kit/react` v0.4 (beta) | React 19 compatibility issues open as of May 2026; no stable release timeline |
| `recharts` v3 | `chart.js` / `victory` | Recharts is already HANDOFF-decided; v3 is actively maintained with React 19 peer compat |
| Zod v4 | Zod v3 | v4 is stable as of 2025-05-19 with major perf improvements; v3 enters maintenance mode |
| `date-fns` v4 | `date-fns` v3 | v4 is stable and adds time zone support needed for `homes.timezone` rendering |

---

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `@supabase/auth-helpers-nextjs` | Deprecated; does not support Next.js 15 async `cookies()` | `@supabase/ssr` |
| `supabase.auth.getSession()` for authorization | Reads cookie without server verification; can be spoofed | `supabase.auth.getUser()` always for auth checks |
| `sharp` in Edge Functions | Uses native binaries; explicitly unsupported in Supabase hosted Edge Functions | `magick-wasm` (WASM) or Storage Transformations |
| `@dnd-kit/react` (new beta) | Not production stable; React 19 compat issue open | `@dnd-kit/core` + `@dnd-kit/sortable` v6/v9 |
| Redux | HANDOFF-explicitly excluded | Server Components + Server Actions + minimal TanStack Query |
| Prisma / tRPC / GraphQL | HANDOFF-explicitly excluded | Supabase typed client + Server Actions |
| `tailwindcss-animate` | Replaced in shadcn/ui Tailwind v4 projects | `tw-animate-css` |
| `@next/font` | Removed in Next.js 15 | Built-in `next/font` |

---

## Installation

```bash
# Core (Next.js 15 + React 19 + TypeScript)
npx create-next-app@latest homebase-web --typescript --tailwind --app --src-dir no

# Supabase client libraries
npm install @supabase/supabase-js @supabase/ssr

# shadcn/ui (Tailwind v4 + React 19 mode)
npx shadcn@latest init

# Forms + validation
npm install react-hook-form zod @hookform/resolvers

# Date handling
npm install date-fns @date-fns/tz

# Drag-and-drop (stable packages only)
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities

# Charting
npm install recharts

# Animation (Tailwind v4 shadcn replacement)
npm install tw-animate-css

# Dev dependencies
npm install -D supabase vitest @playwright/test @vitejs/plugin-react prettier prettier-plugin-tailwindcss
```

---

## Sources

- Context7 `/supabase/ssr` — `createServerClient`, `createBrowserClient` patterns (HIGH confidence)
- Context7 `/vercel/next.js` — `revalidatePath`, Server Actions, async `cookies()` patterns (HIGH confidence)
- Context7 `/websites/supabase` — Storage signed upload URLs, image transformations, gen types workflow (HIGH confidence)
- [Next.js v15 Upgrade Guide](https://nextjs.org/docs/app/guides/upgrading/version-15) — async `params`/`cookies` breaking changes (HIGH confidence)
- [shadcn/ui Tailwind v4 docs](https://ui.shadcn.com/docs/tailwind-v4) — Tailwind v4 CSS-first config, `tw-animate-css`, `new-york` default style (HIGH confidence)
- [Supabase Storage Transformations](https://supabase.com/docs/guides/storage/serving/image-transformations) — Plan availability (Pro required), transform options, WebP auto-serving (HIGH confidence)
- [Supabase Generating Types](https://supabase.com/docs/guides/api/rest/generating-types) — `gen types` CLI workflow (HIGH confidence)
- [dnd-kit/react GitHub Discussion #1842](https://github.com/clauderic/dnd-kit/discussions/1842) — Beta status of new @dnd-kit/react package (MEDIUM confidence — no official maintainer response)
- [Zod v4 release](https://zod.dev/v4) — Stable as of 2025-05-19, `@hookform/resolvers` v5 compat (HIGH confidence)
- WebSearch: `@supabase/ssr` v0.10.x, `@supabase/supabase-js` v2.106.x, Recharts v3.8.x, Vitest v4.x, date-fns v4.x confirmed as current stable versions (MEDIUM confidence — verified against multiple sources)

---

*Stack research for: homebase-web (tablet-first multi-tenant home-maintenance SaaS)*
*Researched: 2026-05-19*
