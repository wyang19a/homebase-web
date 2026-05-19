# HomeBase

## What This Is

HomeBase is an invite-only, multi-tenant web app for tracking home maintenance projects, schedules, photos, and household costs. It is tablet-first (iPad / Android), responsive down to phone and up to desktop, and built for homeowners and renters who want one place that answers "what's the state of my home right now."

## Core Value

A household can see the true current state of their home — every project with its photos, status, due date, and cost — in one place, instead of scattered across Camera Roll, email, and people's heads.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. v1 per HANDOFF.md. -->

- [ ] Invite-only auth: magic link + Google OAuth, no password signup, signup gated by invite token or Owner allowlist
- [ ] Multi-tenant Homes: a user belongs to multiple Homes; a Home has multiple users; default Home is most recently opened
- [ ] Role-based access inside a Home: Owner (manage members, delete home), Member (full read/write), Viewer (read-only)
- [ ] Invite flow: `home_invites` table with token + expiry + target email; accept-invite page
- [ ] Projects CRUD against a Home: title, description, status, priority, category, due date, estimated/actual cost
- [ ] Project detail tabs: Tasks (touch drag-reorder), Notes, Photos (upload → thumbnail → lightbox), Activity
- [ ] Photo storage: single `home-attachments` bucket, browser signed-URL upload, server records attachment row, 1024px thumbnail generated on upload
- [ ] Dashboard: open/overdue/upcoming counts, recent activity feed, one small chart (open projects by category)
- [ ] Calendar: month view with project + task due dates as chips, tap a day to see what's due
- [ ] Settings: home name, address, timezone, members, invites
- [ ] Row Level Security on every table, written as SQL migrations, with a test migration asserting a non-member gets zero rows
- [ ] Tablet-first responsive UI: two-pane ≥1024px, single-pane + bottom tabs <1024px, ≥44px touch targets, light/dark
- [ ] Empty states and loading skeletons for every list view
- [ ] One Playwright happy-path E2E: sign in → create home → create project → upload photo → assert it appears
- [ ] Deployed to Vercel with custom domain; separate Supabase dev and production projects; README with setup, env vars, migrations, first-invite-by-hand

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- v2 cash-flow Sankey UI — deferred to v2; tables stubbed now so data accumulates, but no UI built
- Mobile native apps — tablet web is the target; native is unjustified for v1
- Public signup / marketing homepage — product is invite-only by design
- Contractor portal — not core to the "state of my home" value for v1
- Offline mode — adds sync complexity disproportionate to v1 value
- AI features / chat / smart suggestions — explicitly excluded to keep v1 focused
- ORM (Prisma) / tRPC / GraphQL / Redux / separate API service — Supabase typed client + Server Actions is sufficient

## Context

- **Idea document:** `HANDOFF.md` at the project root is a complete engineering handoff (product summary, tenancy, stack, data model, storage, UI/UX, server-action conventions, folder structure, build order, v2 forward-compat, done criteria). It is the source of truth and was authored before GSD init.
- **v2 forward-compatibility is a v1 obligation:** `finance_accounts` and `finance_transactions` tables exist with RLS from day one; saving a project's `actual_cost_cents` writes a `finance_transactions` row into a per-home auto-created "Projects" expense account, so v2 only has to render accumulated data. A charting library (Recharts) is introduced on the v1 dashboard so the v2 Sankey isn't the first chart.
- **Owner is a solo founder** new to the JS/SaaS ecosystem (Salesforce background); values small, independently verifiable chunks and clear rationale over breadth.
- **Build discipline from the handoff:** ship in branches, each step its own PR with a working Vercel deploy preview; do not merge step N+1 until step N is deployed and verified on a tablet.

## Constraints

- **Tech stack**: Next.js 15 (App Router), React 19, TypeScript strict, Tailwind v4, shadcn/ui, Supabase (Postgres/Auth/Storage/Edge Functions), Vercel — decided in HANDOFF.md §3, not open for revisiting in v1
- **Architecture**: Every mutation is a Server Action in `app/_actions/` that authenticates, validates with a shared Zod schema, checks role, mutates, `revalidatePath`s, and returns `{ok}` / `{ok:false,error}` — never throws across the action boundary except for unexpected errors
- **Security**: RLS mandatory on every table via SQL migrations (not dashboard); storage bucket RLS mirrors table RLS; non-member must get zero rows, asserted by automated test
- **Data**: All tables have `id uuid pk`, `created_at`, trigger-maintained `updated_at`; TS types generated via `supabase gen types typescript` and committed; timestamps `timestamptz`, rendered in user locale with `date-fns`
- **Quality bar**: Lighthouse ≥90 Performance and Accessibility on dashboard and project-detail pages on a throttled mid-tier tablet profile; no horizontal scroll or layout break on iPad in either orientation
- **Testing**: Vitest unit + one Playwright happy-path E2E only — do not over-invest in tests for v1
- **Budget**: Stay on Supabase Free tier for v1 — 2-project cap covers separate dev + prod, 1 GB storage (photos are the bottleneck) and 500 MB DB are the hard limits; free projects pause after ~7 days idle (acceptable for invite-only low-traffic v1, documented in README)

## Key Decisions

<!-- Decisions that constrain future work. -->

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Treat HANDOFF.md as the binding spec; GSD layers planning/execution on top | Doc is already a complete, opinionated PRD; re-deriving scope would add risk | — Pending |
| Build finance tables + project→transaction write-through in v1 (no UI), via a Postgres trigger not sequential JS calls | Lets v2 Sankey render pre-accumulated data; trigger keeps the write atomic with the project update (research finding) | — Pending |
| Photo thumbnails generated client-side to ~1024px WebP and stored as `{path}.thumb.webp` (NOT Supabase Storage Transformations) | Stays on Supabase Free tier (Transformations need Pro/$25mo); restores original HANDOFF §5 design; thumbnails are non-authoritative display assets so client generation is acceptable | — Pending |
| Use both magic link and Google OAuth at first launch | HANDOFF §12 recommends both; lowest friction for invite-only users | — Pending |
| Recharts on v1 dashboard donut | Introduces charting early so v2 Sankey isn't the first chart (d3-sankey on top later) | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-19 after initialization (+ Free-tier thumbnail decision)*
