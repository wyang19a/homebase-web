# Roadmap: HomeBase

## Overview

HomeBase ships in eight phases that exactly mirror the HANDOFF §9 build order: scaffold the app and lock down auth first, harden multi-tenant security before any user data exists, build the home and member management that every other screen depends on, then deliver Projects CRUD, the rich Project Detail tabs, the Dashboard and Calendar views, a polish pass to meet Lighthouse and tablet UX bars, and finally the E2E test and production deployment. Every v1 requirement maps to exactly one phase; security pitfalls are addressed at the schema layer before application code can be written against it.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Skeleton + Auth** - Next.js scaffold, Supabase client, sign-in with magic link and Google OAuth, auth callback, session security guard-rails
- [ ] **Phase 2: Schema + RLS** - All Postgres tables, SECURITY DEFINER RLS helper, per-operation policies, storage bucket RLS, finance tables, write-through trigger, generated TypeScript types, pgTAP non-member isolation test
- [ ] **Phase 3: Homes + Members** - Create/edit/delete home, multi-home picker, invite creation, atomic accept-invite RPC, member management, role enforcement
- [ ] **Phase 4: Projects CRUD** - Projects list with filters and sort, create/edit/archive project, card view and table view toggle, lib/rbac.ts stable
- [ ] **Phase 5: Project Detail Tabs** - Tasks with touch drag-reorder, Notes, Photos with signed-URL upload and orphan rollback, Storage Transformations thumbnail, lightbox, Documents, Activity log
- [ ] **Phase 6: Dashboard + Calendar** - Dashboard counts, recent activity feed, Recharts donut chart, empty state, month-view calendar with project and task due date chips
- [ ] **Phase 7: Polish** - Empty states on all list views, loading skeletons, dark mode QA, hover-free touch affordances, tablet QA, Lighthouse ≥90 on throttled tablet profile
- [ ] **Phase 8: E2E + Production** - Playwright happy-path E2E, Vercel production deploy with custom domain, separate Supabase production project, README

## Phase Details

### Phase 1: Skeleton + Auth
**Goal**: A developer can run the app locally, sign in with magic link or Google OAuth, and be redirected to a protected route; the Supabase server client always uses `getUser()` and is initialized per-request.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05
**Success Criteria** (what must be TRUE):
  1. User can sign in via email magic link and land on a protected page without seeing a blank or error screen
  2. User can sign in via Google OAuth and land on the same protected page
  3. A user who has not been invited cannot create an account via public signup; attempting the URL returns an error or redirect
  4. Refreshing the browser does not log the user out; the session is verified server-side on every protected route using `getUser()`, never `getSession()`
  5. The auth callback route completes the PKCE code exchange for both magic link and Google OAuth without errors
**Plans**: TBD
**UI hint**: yes

### Phase 2: Schema + RLS
**Goal**: All Postgres tables exist as SQL migrations, RLS is enabled on every table with a SECURITY DEFINER helper that prevents recursion, per-operation policies enforce roles, storage bucket RLS mirrors table RLS, the finance write-through Postgres trigger is installed, TypeScript types are generated and committed, and an automated pgTAP isolation test passes asserting a non-member gets zero rows.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: SEC-01, SEC-02, SEC-03, SEC-04, FIN-01, FIN-02, OPS-01
**Success Criteria** (what must be TRUE):
  1. Running `supabase test db` passes all non-member isolation assertions — an outsider user sees zero rows from `projects`, `project_tasks`, `project_notes`, `project_attachments`, and `finance_transactions`
  2. A Viewer-role user attempting a mutation (INSERT/UPDATE/DELETE) on projects is silently rejected by RLS (zero rows affected, no error), confirmed by the test migration
  3. The `project_cost_to_finance` Postgres trigger fires atomically on project UPDATE when `actual_cost_cents` changes, inserting a `finance_transactions` row in the same database transaction
  4. Fetching a signed URL for a storage path belonging to a different home returns a 403 for an authenticated non-member
  5. TypeScript types file (`lib/supabase/types.ts`) is committed and reflects the full schema
**Plans**: TBD

### Phase 3: Homes + Members
**Goal**: A user can create a Home, be taken to a picker when they belong to multiple Homes, invite someone by email with a role, and have the invite accepted atomically (no double-accept); an Owner can manage members and delete the home; role enforcement is observable at the UI level.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: HOME-01, HOME-02, HOME-03, HOME-04, HOME-05, MEMB-01, MEMB-02, MEMB-03, MEMB-04, MEMB-05, MEMB-06
**Success Criteria** (what must be TRUE):
  1. User can create a Home with name, address, and timezone and be immediately taken into that Home
  2. A user belonging to two or more Homes sees a Home picker on login; a user with exactly one Home skips it and lands in their Home directly
  3. An Owner can send an invite, the invited user can open the accept-invite page, and after accepting they appear in the member list with the invited role; double-tapping accept or submitting twice does not create a duplicate membership
  4. An Owner can edit Home name/address/timezone, remove a member, and delete the Home from Settings
  5. A Viewer attempting to create, edit, or delete a project sees a permission error; a Member cannot access member-management actions
**Plans**: TBD
**UI hint**: yes

### Phase 4: Projects CRUD
**Goal**: An Owner or Member can create, view, edit, and archive projects against a Home; the list is filterable by status, category, and priority and toggleable between card and table view; `lib/rbac.ts` is complete and stable before any downstream tabs or dashboard reads it.
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: PROJ-01, PROJ-02, PROJ-03, PROJ-04, PROJ-05
**Success Criteria** (what must be TRUE):
  1. User can create a project with all fields (title, description, status, priority, category, due date, estimated cost, actual cost) and it immediately appears in the list
  2. User can edit any project field and see the update reflected without a full page reload
  3. User can archive a project; it disappears from the default list and is accessible via a status filter
  4. Projects list defaults to priority descending then due date ascending; user can filter by status, category, and priority simultaneously
  5. User can switch between card view and table view; both render correctly on a tablet without horizontal scroll
**Plans**: TBD
**UI hint**: yes

### Phase 5: Project Detail Tabs
**Goal**: A user on a project detail page can manage tasks (including touch drag-reorder on a tablet), write notes, upload photos and documents (with orphan rollback on DB failure), view photo thumbnails in a gallery and tap to open a full-resolution lightbox with swipe navigation, and read an activity log of all changes.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: DETL-01, DETL-02, DETL-03, DETL-04, DETL-05, DETL-06, DETL-07
**Success Criteria** (what must be TRUE):
  1. User can add, edit, check off, and delete tasks; dragging a task to reorder it works with a finger on an iPad without accidentally triggering page scroll
  2. User can write and view notes on a project; notes persist across browser refresh
  3. User can upload a photo; it appears as a thumbnail in the gallery and tapping it opens a full-resolution lightbox where swiping moves between photos; if the DB row write fails after upload, the storage object is deleted automatically
  4. User can upload a PDF/receipt/warranty document and it appears in the same attachment list with a document icon distinguishing it from photos
  5. Activity log shows a timestamped history of field changes, task completions, and photo uploads
**Plans**: TBD
**UI hint**: yes

### Phase 6: Dashboard + Calendar
**Goal**: A user's Dashboard shows at-a-glance project health (open/overdue/upcoming counts, recent activity, open-by-category donut chart) and has a welcoming empty state; the Calendar shows a month grid with project and task due dates as chips and lets the user tap a day to see what is due.
**Mode:** mvp
**Depends on**: Phase 5
**Requirements**: DASH-01, DASH-02, DASH-03, DASH-04, CAL-01, CAL-02
**Success Criteria** (what must be TRUE):
  1. Dashboard shows correct counts of open projects, overdue projects, and projects due this week above the fold without requiring scroll
  2. Recent activity feed displays the last N project/task changes with timestamps rendered in the user's locale
  3. Dashboard shows a Recharts donut chart of open projects grouped by category
  4. A new Home with no projects shows the Dashboard empty state with a single clear primary action (create first project); the empty state does not look like a generic placeholder
  5. Calendar month view renders project due dates and task due dates as chips on their respective days; tapping a day opens a list of what is due that day
**Plans**: TBD
**UI hint**: yes

### Phase 7: Polish
**Goal**: Every list view has an empty state with one primary action and skeleton loaders instead of spinners; light/dark mode works correctly in both system-default and manual toggle; all CRUD controls are reachable without hover on a tablet; touch targets are ≥44px everywhere; Lighthouse Performance and Accessibility score ≥90 on dashboard and project-detail pages on a throttled mid-tier tablet profile.
**Mode:** mvp
**Depends on**: Phase 6
**Requirements**: UX-01, UX-02, UX-03, UX-04, UX-05
**Success Criteria** (what must be TRUE):
  1. Two-pane layout (left rail + main) is active at ≥1024px and single-pane with bottom tab bar is active below 1024px; rotating an iPad between portrait and landscape does not cause horizontal scroll or layout breakage
  2. Every edit, delete, and action button is visible and tappable on an iPad without hovering; no `group-hover:opacity-0` pattern exists on interactive controls
  3. Light/dark mode follows the system default and can be toggled manually; both modes are visually correct across all screens
  4. Every list view (projects, tasks, notes, photos, activity, members) shows a skeleton loader while data is loading and a meaningful empty state with one primary CTA when empty
  5. Running Lighthouse with `--emulated-form-factor=tablet` on throttled mid-tier profile scores ≥90 on Performance and Accessibility for both the dashboard and project-detail pages
**Plans**: TBD
**UI hint**: yes

### Phase 8: E2E + Production
**Goal**: One Playwright happy-path E2E test passes end-to-end; the app is deployed to Vercel with a custom domain pointing at a separate Supabase production project; the README enables a new developer to clone, set up, run migrations, and create the first invite without asking questions.
**Mode:** mvp
**Depends on**: Phase 7
**Requirements**: OPS-02, OPS-03, OPS-04
**Success Criteria** (what must be TRUE):
  1. Running `npx playwright test` executes the happy-path flow (sign in → create home → create project → upload photo → assert photo appears) against a live environment and exits green
  2. The production URL (custom domain) loads the sign-in page over HTTPS; the Supabase production project is separate from dev and has all migrations applied
  3. Following the README from a clean checkout, a developer can start the local dev server, run migrations against the local Supabase instance, and create a first invite by hand using documented SQL or CLI commands
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Skeleton + Auth | 0/TBD | Not started | - |
| 2. Schema + RLS | 0/TBD | Not started | - |
| 3. Homes + Members | 0/TBD | Not started | - |
| 4. Projects CRUD | 0/TBD | Not started | - |
| 5. Project Detail Tabs | 0/TBD | Not started | - |
| 6. Dashboard + Calendar | 0/TBD | Not started | - |
| 7. Polish | 0/TBD | Not started | - |
| 8. E2E + Production | 0/TBD | Not started | - |
