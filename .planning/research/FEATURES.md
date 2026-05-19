# Feature Research

**Domain:** Home maintenance / household project tracking SaaS (tablet-first, invite-only, multi-tenant)
**Researched:** 2026-05-19
**Confidence:** MEDIUM — competitor analysis from live apps; no primary user interviews

---

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete or broken.

| Feature | Why Expected | Complexity | HANDOFF v1 | Notes |
|---------|--------------|------------|------------|-------|
| Project CRUD (title, status, category, due date) | Every tracker has this; it is the unit of work | LOW | COVERED §4 | status enum, priority, category all present |
| Task checklist per project | Sub-tasks are universal in any project/to-do product | LOW | COVERED §4/§6 | `project_tasks` table, drag-reorder via dnd-kit |
| Photo attachment to a project | Homeowners rely on photos to remember what was done; "before/after" is core to the domain | MEDIUM | COVERED §5/§6 | signed-URL upload, 1024px thumbnail, lightbox |
| Notes / free-text log on a project | Capture contractor names, paint codes, observations; users expect a place to write stuff down | LOW | COVERED §4/§6 | `project_notes` table |
| Calendar view of deadlines | Every maintenance app surfaces due dates on a calendar; users plan home tasks seasonally | MEDIUM | COVERED §6 | month view with chips per day |
| Dashboard summary (counts + recents) | Any management surface needs a glanceable overview on first load | MEDIUM | COVERED §6 | open/overdue/upcoming counts + activity feed |
| Multi-user / household sharing | Home maintenance is shared across spouses/household; single-user apps feel like a personal notebook, not a home system | MEDIUM | COVERED §2 | Owner/Member/Viewer roles |
| Invite / access control | Users need to bring in a partner or family member without exposing personal data to the public | MEDIUM | COVERED §2 | `home_invites` token flow |
| Cost/budget tracking per project | Homeowners track spend; it affects tax deductions, resale value documentation, and future budgeting | LOW | COVERED §4 | `estimated_cost_cents` + `actual_cost_cents` fields |
| Filter / sort on projects list | Once a home has 20+ projects, unfiltered lists are unusable | LOW | COVERED §6 | filter by status, category, priority + default sort |
| Activity log per project | "Who changed what, when" is basic accountability for shared spaces | LOW | COVERED §6 | Activity tab on project detail |
| Settings: home name, address, members | Every SaaS with shared workspaces exposes settings for workspace metadata and membership | LOW | COVERED §7 | Settings screen |
| Light/dark mode | Expected UI hygiene on any tablet-first app; OLED tablets especially | LOW | COVERED §6 | Tailwind + system default toggle |
| Empty states on every list | Without them the app looks broken on first use; signals product quality | LOW | COVERED §6 | explicit requirement in handoff |
| Loading skeletons | Spinners feel slow; skeleton loaders are table stakes on any modern web app | LOW | COVERED §6 | explicit requirement in handoff |

**Table-stakes coverage verdict: HANDOFF v1 covers all 15 table-stakes features identified.**

### Gaps / Risks Against Table Stakes

The following are **expected in the category** but either not in v1 or only partially covered. These are not blockers for launch but are worth flagging for requirements definition:

| Gap | Category Expectation | HANDOFF v1 Status | Risk Level | Recommendation |
|-----|---------------------|-------------------|------------|----------------|
| Recurring / scheduled maintenance tasks | Every home maintenance app (HomeZada, HomeBeacon, Centriq) centers on recurring reminders: change HVAC filter every 90 days, clean gutters twice a year. HomeBase tracks projects (which are one-off or longer-arc work) but has no first-class recurring task primitive. | NOT IN v1. HANDOFF §1 says "log Projects…attach photos, notes, costs, status, due dates." `finance_transactions` supports `recurring_rule` (RRULE) but no project/task equivalent. | MEDIUM — users expecting a maintenance "reminder" app will notice this absence. Users expecting a project tracker will not. | Scope the v1 explicitly as a *project tracker* (not a recurring maintenance scheduler). Label it clearly so users self-select. Stub a `recurrence_rule text` column on `project_tasks` in v1 migrations; add UI in v2. |
| Notifications / email digest | Overdue-project email digest or push notification is a near-universal feature in maintenance apps. Without it, users must remember to open the app. | HANDOFF §12 mentions "email digest of overdue projects — out of scope for v1 but worth a one-line stub." So the gap is acknowledged and intentionally deferred. | LOW for v1, MEDIUM for retention past month 2 | One-line stub in v1 (a cron-ready Edge Function shell); build email digest in v1.x |
| Document/warranty storage | Storing warranty PDFs, receipts, permit documents, manuals alongside a project is consistently mentioned in reviews as expected in the domain. `project_attachments` has `kind enum('photo','document')` in the schema. | PARTIALLY COVERED — schema supports documents but the HANDOFF UI spec focuses on photos only ("Photos tab is the killer feature"). Document upload is not mentioned as a distinct UI flow. | LOW — schema allows it; expanding the upload flow is a small lift. | In requirements definition, confirm whether the Photos tab upload accepts PDFs/docs too, or whether a separate "Documents" section is needed. The schema already handles it. |
| Search across projects | All filter+sort is in-list (category, status, priority). No full-text search across project titles, notes, or costs. | NOT IN v1. | LOW for small households; MEDIUM once homes accumulate 50+ projects | Add a global search to v1.x; not needed for launch validation. |

---

### Differentiators (Competitive Advantage)

Features that set this product apart — not universally expected, but add distinctive value.

| Feature | Value Proposition | Complexity | HANDOFF v1 Status | Notes |
|---------|-------------------|------------|-------------------|-------|
| Photo-centric project detail (big thumbnails, lightbox, swipe) | Most competitors show photos as small icons or file links. HomeBase's "Photos tab is the killer feature" — full gallery experience on a tablet screen is genuinely differentiated. | HIGH (signed-URL upload + thumbnail generation + lightbox + swipe gesture) | COVERED §5/§6 — first-class feature, explicit killer | Supabase Storage + Edge Function thumbnail; TanStack Query for photo gallery state |
| Tablet-first two-pane layout | Most home maintenance apps are mobile-native; a tablet-optimized web app with a persistent left rail + main content is a distinct UX. Competitors like HomeZada are responsive but not tablet-first. | MEDIUM | COVERED §6 — explicit breakpoints and layout spec | `≥1024px` two-pane; `<1024px` bottom tabs |
| Calendar as a cross-cutting view (projects + tasks) | Most apps show maintenance reminders in a calendar; showing both project due dates AND individual task due dates in one month view is more useful for households managing parallel workstreams. | MEDIUM | COVERED §6 — explicit chip-per-day calendar | Month view with chips; tap day for detail |
| Role-based household access (not just sharing) | Most home apps offer "share" with no granularity. Owner/Member/Viewer with proper RLS is genuinely enterprise-grade for a household product. | MEDIUM | COVERED §2 — three roles with RLS | Viewer role is uncommon in consumer home apps |
| Multi-home support | A user can belong to multiple Homes and switch between them. Useful for families with rental properties, vacation homes, or shared family homes. Most consumer apps are single-property. | LOW (data model supports it) | COVERED §2 | Home picker screen handles multi-home |
| v2-ready finance tables accumulating from day 1 | Expense tracking that auto-populates finance ledger on `actual_cost_cents` save. Users never have to "import" cost history — it just accumulates. | LOW (write-through on save; no UI cost) | COVERED §10 — explicit forward-compat obligation | Recharts donut on dashboard introduces charting infra |

---

### Anti-Features (Explicitly Excluded — HANDOFF §13)

Features the handoff explicitly excludes, with the reasoning preserved here to prevent re-addition.

| Feature | Surface Appeal | Why Excluded (HANDOFF Rationale) | What to Do Instead |
|---------|----------------|-----------------------------------|-------------------|
| Mobile native app (iOS/Android) | Reach more users; push notification support | Tablet web is the target; native apps add a full parallel build, App Store overhead, and TestFlight/review cycles unjustified at v1 scale. Web PWA is sufficient. | Ship tablet-first web; if retention data later demands native, evaluate then. |
| Public signup / marketing homepage | Lower acquisition friction | Product is invite-only by design; public signup dilutes the controlled household use case and adds abuse-prevention surface area (captcha, email verification flows, etc.). | Owner creates a Home, sends invite link. No self-serve signup. |
| Contractor portal | Useful for sharing project status with a plumber or handyman | Adds a third user archetype (contractor vs. homeowner) with different permissions, views, and trust model. That is a different product, not an extension of v1. | Viewer role + share-by-link is sufficient for read-only contractor access. |
| Offline mode | Work without internet | Adds sync complexity (conflict resolution, local-first data model, service worker caching) disproportionate to v1 value. Most home tracking happens at home, where WiFi is present. | Ensure fast Supabase reads and Server Component streaming to minimize perceived latency. |
| AI features / chat / smart suggestions | "Smart" reminders, auto-categorization, AI cost estimates | Explicitly excluded to keep v1 focused. AI adds cost, latency, and prompt engineering surface area. | Build the clean data model that would enable AI later (structured status, category, cost fields). |
| ORM (Prisma) / tRPC / GraphQL / Redux | Abstraction layers familiar from other stacks | Each layer adds indirection and a learning curve for a solo founder. Supabase typed client + Server Actions covers 100% of v1 mutations cleanly. | Use `supabase gen types typescript` + Zod schemas directly. |
| Recurring maintenance scheduler (v1) | Every "home maintenance" search result leads users to expect this | Out of scope for v1 as a project tracker; recurring tasks belong to a different interaction model (checklist-driven vs. project-driven). Schema can stub it. | Communicate product positioning as "home project tracker" to set user expectations correctly. |

---

## Feature Dependencies

```
Auth (magic link + Google OAuth)
    └──required by──> Homes (a Home has an owner_id)
                          └──required by──> home_members (membership requires a Home)
                                                └──required by──> RLS policies (every table policy joins home_members)
                                                                      └──required by──> Projects CRUD (safe to build)
                                                                      └──required by──> Invites (invite targets a home)
                          └──required by──> Invites (invite is for a home)
                                                └──required by──> Accept-invite page

Projects CRUD
    └──required by──> Project detail tabs (Tasks, Notes, Photos, Activity)
                          └──required by──> Photos (upload requires project_id for storage path)
                                                └──required by──> Thumbnail (Edge Function runs after upload)
                          └──required by──> Tasks (drag-reorder requires dnd-kit; touch events)
    └──feeds──> Dashboard (counts + activity feed read from projects table)
    └──feeds──> Calendar (chips derive from projects.due_date + project_tasks.due_date)

actual_cost_cents (on Projects)
    └──writes-through──> finance_transactions (v2 forward-compat write; no UI)
                              └──feeds──> v2 Sankey / cash-flow view (future)

Settings
    └──requires──> home_members (member list display + role management)
    └──requires──> home_invites (pending invite list display)
```

### Dependency Notes

- **RLS requires home_members first:** Every table policy checks `home_members`. Schema + RLS migration (Step 2 in build order) must land before any application logic reads or writes data.
- **Photos require Projects:** The storage path is `{home_id}/{project_id}/{uuid}.ext`. Project must exist before upload can be constructed.
- **Thumbnail Edge Function requires Storage:** Thumbnail generation triggers after upload completes in Supabase Storage. This must be set up before the Photos tab UI is shipped, or the UI must handle missing `.thumb.webp` gracefully (fall back to original).
- **Calendar requires Projects + Tasks:** Chips on the calendar are a join of `projects.due_date` and `project_tasks.due_date`. Both must exist.
- **Dashboard requires Projects:** All counts and the activity feed derive from the projects and project_tasks tables. Can be built once Projects CRUD exists.
- **Invites depend on Auth being invite-gated:** The invite token check must be wired into the Auth callback before any non-Owner user can complete signup. If Auth lands first without invite gating, public signup is accidentally possible.

---

## MVP Definition

### v1 — Launch Set (per HANDOFF.md, validated against table stakes above)

- [x] Auth (magic link + Google OAuth, invite-gated) — table stakes
- [x] Homes CRUD + Home picker — table stakes
- [x] home_members + roles (Owner/Member/Viewer) — table stakes + differentiator
- [x] Invite flow (token + accept page) — table stakes
- [x] Projects CRUD (title, description, status, priority, category, due date, costs) — table stakes
- [x] Project detail tabs: Tasks (drag-reorder), Notes, Photos (upload + thumbnail + lightbox), Activity — table stakes + differentiator (Photos tab)
- [x] Dashboard (counts, activity feed, donut chart) — table stakes
- [x] Calendar (month view, project + task due-date chips) — table stakes + differentiator
- [x] Settings (home metadata, members, invites) — table stakes
- [x] RLS on every table + automated non-member zero-row test — security/compliance
- [x] Tablet-first responsive layout (two-pane / bottom tabs) — differentiator
- [x] Empty states + loading skeletons — table stakes (polish)
- [x] finance_accounts + finance_transactions tables with write-through on actual_cost_cents — v2 forward compat (no UI)

### v1.x — Add After Validation

- [ ] Email digest of overdue projects — HANDOFF acknowledges this gap; add once users are active and ask "why didn't I get a reminder?"
- [ ] Document/PDF upload in Photos tab — schema supports `kind='document'`; confirm in requirements whether this is v1 or v1.x
- [ ] Global search across project titles and notes — needed once home accumulates 20+ projects

### v2+ — Future Consideration

- [ ] Recurring/scheduled maintenance tasks (RRULE on tasks) — stub column in v1, UI deferred
- [ ] Household cash-flow Sankey — v2 explicit in HANDOFF; finance tables accumulate from v1
- [ ] Contractor portal or external share link — different user archetype; evaluate if retention data demands it
- [ ] Mobile native app — only if web PWA retention data justifies native investment

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Auth + invite-gated signup | HIGH | MEDIUM | P1 |
| Homes + members + roles | HIGH | MEDIUM | P1 |
| Projects CRUD | HIGH | LOW | P1 |
| Project detail tabs (Tasks, Notes, Photos) | HIGH | HIGH | P1 |
| Photo upload + thumbnail + lightbox | HIGH | HIGH | P1 — killer feature |
| Dashboard | HIGH | MEDIUM | P1 |
| Calendar | HIGH | MEDIUM | P1 |
| RLS + security test | HIGH | MEDIUM | P1 — non-negotiable |
| Settings | MEDIUM | LOW | P1 |
| Tablet-first layout + responsiveness | HIGH | MEDIUM | P1 |
| Empty states + skeletons | MEDIUM | LOW | P1 — polish pass |
| finance tables (no UI) | LOW (now) / HIGH (v2) | LOW | P1 — forward compat |
| Email digest / notifications | HIGH | MEDIUM | P2 — v1.x |
| Document upload | MEDIUM | LOW | P2 — schema ready |
| Global search | MEDIUM | MEDIUM | P2 — v1.x |
| Recurring tasks | HIGH for maintenance segment | HIGH | P3 — v2 |
| Sankey cash-flow UI | MEDIUM | HIGH | P3 — v2 |

---

## Competitor Feature Analysis

| Feature | HomeZada | HomeBeacon | Notion (DIY) | HomeBase v1 |
|---------|----------|------------|--------------|-------------|
| Project CRUD | Yes | No (tasks only) | Yes (manual) | Yes |
| Photo gallery / lightbox | Basic (file-link style) | No | No | Yes — killer feature |
| Calendar view | Yes | Yes | Manual | Yes |
| Multi-user / household | Yes (paid) | No | Yes | Yes |
| Role-based access | No | No | Limited | Yes (3 roles + RLS) |
| Recurring maintenance tasks | Yes — core feature | Yes — core feature | Manual | No (v2 stub) |
| Document / warranty storage | Yes | No | Yes | Schema-ready (v1.x) |
| Notifications / reminders | Yes (email) | Yes (push) | No | Stubbed (v1.x) |
| Cost / budget tracking | Yes (complex) | No | Manual | Yes (simple) |
| Contractor portal | No | No | No | No (anti-feature) |
| AI features | Yes (HomeZada AI) | No | No | No (anti-feature) |
| Mobile native | Yes | Yes | Yes | No (tablet web) |
| Invite-only / access control | No (open signup) | No (open signup) | Workspace invite | Yes — by design |
| Tablet-first web UX | No | No | Partial | Yes — by design |

**Key takeaway:** No competitor offers the combination of (a) photo-gallery-as-first-class-feature, (b) role-based household access with RLS, and (c) tablet-optimized web UX. HomeBase's gap versus the category is recurring maintenance scheduling — which is intentional for v1 and requires clear positioning to avoid user confusion.

---

## Sources

- [HomeZada — Home Management App](https://www.homezada.com/)
- [HomeZada Alternatives — HomeBeacon](https://homebeacon.app/alternatives/homezada-alternatives)
- [Best Apps for Tracking Home Maintenance and Repairs — Productivity Parents](https://productivityparents.com/best-apps-for-tracking-home-maintenance-and-repairs/)
- [9 Best Home Maintenance Apps — Select Home Warranty](https://www.selecthomewarranty.com/blog/best-home-maintenance-apps/)
- [Track Home Repairs: Why Document Everything — HomeLedger](https://www.homeledger.app/resources/what-did-that-contractor-even-do-why-you-need-to-track-every-repair-and-upgrade)
- [HomeZada Review — Smart Home Admin](https://www.smarthomeadmin.com/reviews/homezada-review)
- [HomeZada Review — FixThePhoto](https://fixthephoto.com/homezada-digital-home-management-review.html)
- [The Daily DIY — Best Home Maintenance App](https://thedailydiy.net/best-home-maintenance-app/)
- [Homefolio AI — Best Apps for Home Maintenance Reminders](https://homefolio.ai/blog/best-apps-home-maintenance-reminders/)

---
*Feature research for: home maintenance / household project tracking SaaS (tablet-first, invite-only, multi-tenant)*
*Researched: 2026-05-19*
