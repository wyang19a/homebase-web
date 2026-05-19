<!-- GSD:project-start source:PROJECT.md -->
## Project

**HomeBase**

HomeBase is an invite-only, multi-tenant web app for tracking home maintenance projects, schedules, photos, and household costs. It is tablet-first (iPad / Android), responsive down to phone and up to desktop, and built for homeowners and renters who want one place that answers "what's the state of my home right now."

**Core Value:** A household can see the true current state of their home — every project with its photos, status, due date, and cost — in one place, instead of scattered across Camera Roll, email, and people's heads.

### Constraints

- **Tech stack**: Next.js 15 (App Router), React 19, TypeScript strict, Tailwind v4, shadcn/ui, Supabase (Postgres/Auth/Storage/Edge Functions), Vercel — decided in HANDOFF.md §3, not open for revisiting in v1
- **Architecture**: Every mutation is a Server Action in `app/_actions/` that authenticates, validates with a shared Zod schema, checks role, mutates, `revalidatePath`s, and returns `{ok}` / `{ok:false,error}` — never throws across the action boundary except for unexpected errors
- **Security**: RLS mandatory on every table via SQL migrations (not dashboard); storage bucket RLS mirrors table RLS; non-member must get zero rows, asserted by automated test
- **Data**: All tables have `id uuid pk`, `created_at`, trigger-maintained `updated_at`; TS types generated via `supabase gen types typescript` and committed; timestamps `timestamptz`, rendered in user locale with `date-fns`
- **Quality bar**: Lighthouse ≥90 Performance and Accessibility on dashboard and project-detail pages on a throttled mid-tier tablet profile; no horizontal scroll or layout break on iPad in either orientation
- **Testing**: Vitest unit + one Playwright happy-path E2E only — do not over-invest in tests for v1
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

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
## Four Gap Patterns (Handoff §12 Open Questions)
### 1. Supabase Auth in Next.js 15 App Router
### 2. Browser Signed-URL Upload + Server-Recorded Attachment Row
### 3. Thumbnail Generation: Supabase Storage Transformations (Recommended)
- Storage transformations are on-demand and cached by CDN — no compute overhead per request after the first.
- No Edge Function code to write, deploy, or maintain.
- The plan constraint is real: transformations require **Pro plan or above**. The free tier does NOT include them. Budget for Pro ($25/month) from day one.
- Edge Function approach with `magick-wasm` is an option but adds ~5 MB bundle weight, has a 5 MB image input limit before hitting resource errors, and requires a Deno Edge Function to be deployed and maintained. Only use if the project must stay on the Free plan permanently.
### 4. TypeScript Types Generation Workflow
# In package.json scripts:
# Run after every migration:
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
## Installation
# Core (Next.js 15 + React 19 + TypeScript)
# Supabase client libraries
# shadcn/ui (Tailwind v4 + React 19 mode)
# Forms + validation
# Date handling
# Drag-and-drop (stable packages only)
# Charting
# Animation (Tailwind v4 shadcn replacement)
# Dev dependencies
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
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
