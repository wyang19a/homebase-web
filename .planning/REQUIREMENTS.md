# Requirements: HomeBase

**Defined:** 2026-05-19
**Core Value:** A household can see the true current state of their home — every project with its photos, status, due date, and cost — in one place.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases. Derived from HANDOFF.md and validated against domain research (`.planning/research/`).

### Authentication

- [ ] **AUTH-01**: User can sign in with an email magic link
- [ ] **AUTH-02**: User can sign in with Google OAuth
- [ ] **AUTH-03**: Sign-up is gated — a user can only create an account via a valid invite token or an Owner-set email allowlist; there is no public signup
- [ ] **AUTH-04**: User session persists across browser refresh and is verified server-side (`getUser()`, never `getSession()`) on every protected route and action
- [ ] **AUTH-05**: Auth callback route completes the PKCE code exchange for both magic link and Google OAuth

### Homes

- [ ] **HOME-01**: User can create a Home with name, address, and timezone
- [ ] **HOME-02**: User who belongs to multiple Homes sees a Home picker; the default Home is the most recently opened
- [ ] **HOME-03**: User who belongs to exactly one Home skips the picker and lands in that Home
- [ ] **HOME-04**: Owner can edit Home name, address, and timezone in Settings
- [ ] **HOME-05**: Owner can delete a Home

### Members & Invites

- [ ] **MEMB-01**: A Home enforces three roles — Owner (manage members, delete home), Member (full read/write), Viewer (read-only)
- [ ] **MEMB-02**: Owner can create an invite for a target email with a role and an expiry token
- [ ] **MEMB-03**: Invited user can accept an invite via an accept-invite page and is added to the Home with the invited role
- [ ] **MEMB-04**: An invite can be accepted only once (atomic test-and-set; double-accept is rejected)
- [ ] **MEMB-05**: Owner can view members and pending invites and remove a member
- [ ] **MEMB-06**: Viewer is blocked from all mutations; Member is blocked from member management and home deletion

### Projects

- [ ] **PROJ-01**: User (Owner/Member) can create a project with title, description, status, priority, category, due date, estimated cost, and actual cost
- [ ] **PROJ-02**: User can edit a project's fields
- [ ] **PROJ-03**: User can archive a project
- [ ] **PROJ-04**: User can view a projects list filtered by status, category, and priority, default-sorted priority desc then due date asc
- [ ] **PROJ-05**: User can toggle between card view and table view on the projects list

### Project Detail

- [ ] **DETL-01**: User can add, edit, complete, and delete tasks on a project
- [ ] **DETL-02**: User can reorder tasks via drag-and-drop that works with touch on a tablet
- [ ] **DETL-03**: User can add and view free-text notes on a project
- [ ] **DETL-04**: User can upload a photo to a project via browser signed-URL upload; the server records the attachment row after upload, rolling back the storage object(s) (original and thumbnail) if the row write fails
- [ ] **DETL-05**: User can upload a document (PDF/receipt/warranty, `kind='document'`) to a project through the same attachment flow
- [ ] **DETL-06**: User sees photo thumbnails in a gallery — thumbnails are generated client-side to ~1024px WebP at upload time and stored alongside the original as `{path}.thumb.webp` (no Supabase Pro / Storage Transformations; restores HANDOFF §5 design) — and can tap to open a full-resolution lightbox and swipe between photos
- [ ] **DETL-07**: User can view an activity log of changes on the project

### Dashboard

- [ ] **DASH-01**: User sees above-the-fold counts: open projects, overdue, upcoming this week
- [ ] **DASH-02**: User sees a recent activity feed
- [ ] **DASH-03**: User sees an "open projects by category" donut chart (Recharts)
- [ ] **DASH-04**: Empty dashboard shows an inviting, non-corporate empty state with one clear primary action

### Calendar

- [ ] **CAL-01**: User sees a month-view calendar with project due dates and task due dates rendered as chips
- [ ] **CAL-02**: User can tap a day to see what is due that day

### Security & Tenancy

- [ ] **SEC-01**: RLS is enabled on every table via SQL migrations; a row is visible only if the user has a `home_members` row for that `home_id`, using a `SECURITY DEFINER` helper to avoid recursive policies
- [ ] **SEC-02**: Mutation policies additionally enforce role (Viewer cannot write; Member cannot manage members/delete home)
- [ ] **SEC-03**: Storage bucket RLS mirrors table RLS — only `home_members` can read/write paths under their `home_id`
- [ ] **SEC-04**: An automated pgTAP test asserts a user in a different Home gets zero rows and cannot write the first Home's data; this gates the schema phase

### Experience

- [ ] **UX-01**: Layout is two-pane (left rail nav + main + optional detail) at ≥1024px and single-pane with a bottom tab bar below 1024px, with no horizontal scroll or layout break on iPad in either orientation
- [ ] **UX-02**: All tap targets are ≥44px and there are no hover-only affordances
- [ ] **UX-03**: Light/dark mode follows system default with a manual toggle
- [ ] **UX-04**: Every list view has a hand-drawn-feeling empty state with one clear primary action and skeleton loaders (not spinners)
- [ ] **UX-05**: Dashboard and project-detail pages score ≥90 on Lighthouse Performance and Accessibility on a throttled mid-tier tablet profile

### Finance Forward-Compat (no UI)

- [ ] **FIN-01**: `finance_accounts` and `finance_transactions` tables exist with RLS from day one
- [ ] **FIN-02**: Saving a project's `actual_cost_cents` atomically writes a corresponding `finance_transactions` row into a per-Home auto-created "Projects" expense account (Postgres trigger, not sequential JS calls), with no v2 UI built

### Operations

- [ ] **OPS-01**: TypeScript types are generated from the schema via `supabase gen types typescript` and committed
- [ ] **OPS-02**: App is deployed to Vercel with a custom domain; a separate Supabase production project exists, distinct from dev
- [ ] **OPS-03**: README documents local setup, env vars, how to run migrations, how to create the first invite by hand, and the recorded deviations from HANDOFF (finance write-through via Postgres trigger instead of sequential JS; magic link + Google both enabled) and the Supabase Free-tier operating notes (2-project cap covering dev+prod, 1 GB storage / 500 MB DB limits, ~7-day inactivity pause)
- [ ] **OPS-04**: One Playwright happy-path E2E passes: sign in → create home → create project → upload photo → assert it appears

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Notifications

- **NOTF-01**: Email digest of overdue projects (v1 ships a cron-ready Edge Function shell only)

### Discovery

- **SRCH-01**: Global full-text search across project titles and notes

### Maintenance Scheduler

- **RECR-01**: Recurring/scheduled maintenance tasks (RRULE); v1 stubs a `recurrence_rule` column on `project_tasks`, no UI

### Finance

- **FNUI-01**: Household cash-flow Sankey / monthly-annual view rendering the accumulated finance tables

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Mobile native app (iOS/Android) | Tablet web is the target; native adds a full parallel build and store overhead unjustified at v1 scale |
| Public signup / marketing homepage | Invite-only by design; public signup dilutes the controlled household use case and adds abuse surface |
| Contractor portal | A different user archetype and trust model — a different product, not a v1 extension; Viewer + share covers read-only access |
| Offline mode | Sync/conflict complexity disproportionate to v1 value; home tracking happens on home WiFi |
| AI features / chat / smart suggestions | Explicitly excluded to keep v1 focused; clean data model preserves the option later |
| ORM (Prisma) / tRPC / GraphQL / Redux / separate API service | Supabase typed client + Server Actions covers all v1 mutations; extra layers add indirection |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| AUTH-05 | Phase 1 | Pending |
| SEC-01 | Phase 2 | Pending |
| SEC-02 | Phase 2 | Pending |
| SEC-03 | Phase 2 | Pending |
| SEC-04 | Phase 2 | Pending |
| FIN-01 | Phase 2 | Pending |
| FIN-02 | Phase 2 | Pending |
| OPS-01 | Phase 2 | Pending |
| HOME-01 | Phase 3 | Pending |
| HOME-02 | Phase 3 | Pending |
| HOME-03 | Phase 3 | Pending |
| HOME-04 | Phase 3 | Pending |
| HOME-05 | Phase 3 | Pending |
| MEMB-01 | Phase 3 | Pending |
| MEMB-02 | Phase 3 | Pending |
| MEMB-03 | Phase 3 | Pending |
| MEMB-04 | Phase 3 | Pending |
| MEMB-05 | Phase 3 | Pending |
| MEMB-06 | Phase 3 | Pending |
| PROJ-01 | Phase 4 | Pending |
| PROJ-02 | Phase 4 | Pending |
| PROJ-03 | Phase 4 | Pending |
| PROJ-04 | Phase 4 | Pending |
| PROJ-05 | Phase 4 | Pending |
| DETL-01 | Phase 5 | Pending |
| DETL-02 | Phase 5 | Pending |
| DETL-03 | Phase 5 | Pending |
| DETL-04 | Phase 5 | Pending |
| DETL-05 | Phase 5 | Pending |
| DETL-06 | Phase 5 | Pending |
| DETL-07 | Phase 5 | Pending |
| DASH-01 | Phase 6 | Pending |
| DASH-02 | Phase 6 | Pending |
| DASH-03 | Phase 6 | Pending |
| DASH-04 | Phase 6 | Pending |
| CAL-01 | Phase 6 | Pending |
| CAL-02 | Phase 6 | Pending |
| UX-01 | Phase 7 | Pending |
| UX-02 | Phase 7 | Pending |
| UX-03 | Phase 7 | Pending |
| UX-04 | Phase 7 | Pending |
| UX-05 | Phase 7 | Pending |
| OPS-02 | Phase 8 | Pending |
| OPS-03 | Phase 8 | Pending |
| OPS-04 | Phase 8 | Pending |

**Coverage:**
- v1 requirements: 49 total (note: REQUIREMENTS.md header previously stated 48; actual count by line-item is 49 — DETL-01 through DETL-07 account for 7 items which was one more than the prior estimate)
- Mapped to phases: 49
- Unmapped: 0 ✓

---
*Requirements defined: 2026-05-19*
*Last updated: 2026-05-19 after roadmap creation — full traceability populated*
