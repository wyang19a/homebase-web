# Pitfalls Research

**Domain:** Invite-only multi-tenant home-maintenance SaaS (Next.js 15 App Router + Supabase)
**Researched:** 2026-05-19
**Confidence:** HIGH (security pitfalls verified against Supabase official docs and GitHub discussions; touch/tablet pitfalls verified against dnd-kit issue tracker and WCAG)

---

## Critical Pitfalls

### Pitfall 1: Recursive RLS Policies via home_members Self-Reference

**What goes wrong:**
Any policy on `projects`, `project_tasks`, `project_notes`, `project_attachments`, `finance_transactions`, etc. must JOIN to `home_members` to check membership. If the policy on `home_members` itself also joins back to another RLS-protected table, Postgres enters infinite recursion and returns a 500: "infinite recursion detected in policy."

Even without true mutual recursion, a policy written as:

```sql
-- WRONG — correlated subquery re-evaluates per row
using (
  auth.uid() in (
    select user_id from home_members
    where home_members.home_id = projects.home_id
  )
)
```

causes Postgres to run the subquery against the RLS-protected `home_members` table for every row in `projects`, which can trigger recursion if `home_members` has its own policy referencing a table that feeds back.

**Why it happens:**
Developers write "natural" SQL joins in policies without realizing RLS is applied to every table in every subquery. The policy on `home_members` is itself evaluated whenever a subquery selects from `home_members`, creating a cycle.

**How to avoid:**
Create a `SECURITY DEFINER` helper function in a non-API schema (e.g., `private`) that returns the set of home IDs the current user belongs to. Mark it `STABLE` so Postgres can cache the result within a statement. All other policies call this function rather than querying `home_members` directly.

```sql
create schema if not exists private;

create or replace function private.get_home_ids_for_user()
returns setof uuid
language sql
security definer
stable
as $$
  select home_id from home_members where user_id = auth.uid()
$$;

-- Correct pattern for projects
create policy "member can select projects"
on projects for select
using (home_id in (select private.get_home_ids_for_user()));
```

The `select private.get_home_ids_for_user()` wrapper causes an `initPlan` — Postgres evaluates it once per statement, not once per row.

**Warning signs:**
- Postgres error "infinite recursion detected in policy for relation" during migration or at runtime
- Queries hanging indefinitely on tables with subquery-based policies
- Supabase Studio showing 500 errors when browsing membership-related tables

**Phase to address:**
Build step 2 (Schema + RLS). The helper function must be in the first RLS migration. Every subsequent policy migration uses it. Do not write a single policy that directly queries `home_members` without the wrapper.

---

### Pitfall 2: Missing Per-Operation RLS Policies (Silent Data Loss)

**What goes wrong:**
RLS in Postgres requires a separate policy per operation (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). A `FOR ALL` policy is not equivalent to four separate policies in all situations. Critically: an `UPDATE` silently returns zero rows updated if no `SELECT` policy exists, because Postgres internally does a SELECT to find target rows before applying the UPDATE. The mutation appears to succeed (no error) but nothing changes.

A `FOR ALL` policy used for membership-gated writes also means that a user with `viewer` role can mutate data if the policy only checks `home_id` membership without checking role.

**Why it happens:**
Developers assume one policy covers all operations. The Supabase dashboard's "Add policy" UI can create `FOR ALL` policies that appear correct but hide the SELECT/UPDATE coupling requirement.

**How to avoid:**
Write explicit separate policies for every operation on every table. Each policy additionally checks role where relevant:

```sql
-- SELECT: any home member
create policy "member can select projects"
on projects for select
using (home_id in (select private.get_home_ids_for_user()));

-- INSERT: member or owner only
create policy "member can insert projects"
on projects for insert
with check (
  home_id in (
    select home_id from home_members
    where user_id = auth.uid()
    and role in ('owner', 'member')
  )
);

-- UPDATE: member or owner only (needs both SELECT + UPDATE policy)
create policy "member can update projects"
on projects for update
using (home_id in (select private.get_home_ids_for_user()))
with check (
  home_id in (
    select home_id from home_members
    where user_id = auth.uid()
    and role in ('owner', 'member')
  )
);

-- DELETE: owner only
create policy "owner can delete projects"
on projects for delete
using (
  home_id in (
    select home_id from home_members
    where user_id = auth.uid()
    and role = 'owner'
  )
);
```

**Warning signs:**
- `UPDATE` or `DELETE` returns `0 rows affected` with no error, even when the row exists
- Viewer-role users can mutate data
- Integration tests pass in happy-path but no negative-role tests exist

**Phase to address:**
Build step 2 (Schema + RLS). The RLS migration must have explicit SELECT/INSERT/UPDATE/DELETE policies on every table. The non-member-zero-rows test (step 2 requirement) should also include a viewer-cannot-mutate assertion.

---

### Pitfall 3: Storage Bucket RLS Diverges from Table RLS

**What goes wrong:**
The `home-attachments` bucket requires its own RLS on `storage.objects`. If the table policies are updated (e.g., adding a new home, role change) but the storage policies are not, a user can:
- Read table metadata in `project_attachments` but get a 403 when fetching the signed URL
- OR access storage objects for homes they are no longer a member of

The storage policies use `storage.foldername(name)` to extract path segments, which is string-based and completely independent of the `home_members` table joins. A rename of the folder convention without updating both is a silent security hole.

**Why it happens:**
Storage policies live in `storage.objects` and are managed separately from application table policies. Developers write the storage policies once during setup and forget to treat them as part of the same RLS surface as `project_attachments`.

**How to avoid:**
Write storage policies in the same migration file as the `project_attachments` table policies. Keep them adjacent in `db/migrations/`. Use the path convention `{home_id}/{project_id}/{uuid}.{ext}` and validate the first folder segment against membership:

```sql
-- storage.objects SELECT — home member can read
create policy "home member can read attachments"
on storage.objects for select
to authenticated
using (
  bucket_id = 'home-attachments'
  and (storage.foldername(name))[1]::uuid in (
    select private.get_home_ids_for_user()
  )
);

-- storage.objects INSERT — member/owner can upload
create policy "home member can upload attachments"
on storage.objects for insert
to authenticated
with check (
  bucket_id = 'home-attachments'
  and (storage.foldername(name))[1]::uuid in (
    select home_id from home_members
    where user_id = auth.uid()
    and role in ('owner', 'member')
  )
);

-- storage.objects DELETE — member/owner can delete
create policy "home member can delete attachments"
on storage.objects for delete
to authenticated
using (
  bucket_id = 'home-attachments'
  and (storage.foldername(name))[1]::uuid in (
    select home_id from home_members
    where user_id = auth.uid()
    and role in ('owner', 'member')
  )
);
```

Add a comment at the top of the storage policy migration: `-- MUST stay in sync with project_attachments table policies and path convention in HANDOFF §5`.

**Warning signs:**
- 403 errors when displaying photos for legitimate home members
- A removed member can still load image URLs directly
- Storage migration exists but is in a different file from the `project_attachments` migration

**Phase to address:**
Build step 2 (Schema + RLS) for policy creation; build step 5 (Project detail tabs / Photos) for the upload path — verify storage policies are tested when the photo upload flow is built.

---

### Pitfall 4: getSession() Used Instead of getUser() in Server Code

**What goes wrong:**
`supabase.auth.getSession()` returns the session from the cookie without revalidating the JWT signature against the Supabase Auth server. A crafted or replayed cookie can spoof a user identity. Any Server Action or Server Component that uses `getSession()` for authorization decisions can be bypassed.

Additionally, if a Supabase client is initialized at module scope (outside a request handler), Vercel's warm-instance reuse can cause one user's session to persist into another user's request.

**Why it happens:**
`getSession()` is ergonomically simpler and doesn't require a network round-trip. Many tutorials and older Supabase examples use it. The security implication is not obvious from the function name.

**How to avoid:**
- Always use `supabase.auth.getUser()` in Server Components and Server Actions (makes a round-trip to Auth server to validate the JWT).
- Initialize the Supabase server client inside the request handler, never at module scope. In `lib/supabase/server.ts`, the factory function must call `cookies()` from `next/headers` at invocation time, not at import time.
- In Next.js 15, `cookies()` is async — `await cookies()` is required. Failing to await causes the `cookies() should be awaited` error seen in Next.js 15.3.x.

```typescript
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()  // must await in Next.js 15
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { getAll: () => cookieStore.getAll(), setAll: ... } }
  )
}
```

Every Server Action in `app/_actions/` must start with `const supabase = await createClient()` followed immediately by `const { data: { user } } = await supabase.auth.getUser()`.

**Warning signs:**
- `getSession()` appears anywhere in server-side code
- A single exported `supabase` const at module scope in `lib/supabase/server.ts`
- Missing `await` before `cookies()` call (manifests as runtime warning in Next.js 15)

**Phase to address:**
Build step 1 (Skeleton). Establish `lib/supabase/server.ts` with the correct `createClient` factory as the first deliverable. Never let `getSession()` exist in server code — lint rule or code review checklist.

---

### Pitfall 5: Signed-URL Upload Creates Orphaned Storage Objects

**What goes wrong:**
The photo upload flow in HANDOFF §5 is:
1. Browser calls Server Action to get a signed upload URL
2. Browser uploads directly to Supabase Storage using the signed URL
3. Browser calls Server Action to record the `project_attachments` row

If step 3 fails (network drop, Server Action throws, Zod validation error, Supabase insert error), the file is now in storage with no database record. The `project_attachments` RLS will prevent reads, but the storage object exists indefinitely and accumulates cost. There is no built-in Supabase garbage collection for this case.

**Why it happens:**
The upload is intentionally split across a browser-side upload and a server-side record. There is no two-phase commit across the storage API and the Postgres insert.

**How to avoid:**
The Server Action that records the `project_attachments` row must delete the orphan from storage if the insert fails:

```typescript
// app/_actions/attachments.ts
export async function recordAttachment(input: AttachmentInput) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  // ... validate, check role ...

  const { error } = await supabase
    .from('project_attachments')
    .insert({ storage_path: input.storagePath, ... })

  if (error) {
    // Rollback: remove the orphan
    await supabase.storage
      .from('home-attachments')
      .remove([input.storagePath])
    return { ok: false, error: { code: 'db_insert_failed', message: error.message } }
  }
  revalidatePath(...)
  return { ok: true }
}
```

Additionally, consider a daily Edge Function or cron that scans `storage.objects` for paths with no matching `project_attachments` row older than 1 hour and removes them. This is a defensive backstop, not the primary fix.

**Warning signs:**
- No storage cleanup in the `recordAttachment` error path
- Storage bucket growing without corresponding `project_attachments` row count growth
- No test that simulates a DB insert failure after storage upload

**Phase to address:**
Build step 5 (Project detail tabs / Photos). The orphan-rollback pattern must be in the initial implementation of `app/_actions/attachments.ts`, not added later.

---

### Pitfall 6: Automated Non-Member-Zero-Rows Test Not Written (or Not Enforced)

**What goes wrong:**
RLS policies are written but never tested in an automated way. The HANDOFF §4 and §11 mandate an automated test asserting a non-member gets zero rows. Without this test, policy mistakes (wrong column reference, typo in home_id join, missing operation) go undetected until a user reports a data leak or a manual audit catches it.

RLS failures are silent: `SELECT` returns empty instead of an error; `UPDATE`/`DELETE` return 0 rows affected with no error. No exception will fire in application code.

**Why it happens:**
Developers write RLS policies in migrations and assume they work. The Supabase dashboard "Table Editor" view hides RLS by default (it uses the service role), giving a false impression of correctness.

**How to avoid:**
Write a pgTap test migration in `db/migrations/` that:
1. Creates two test users (member, outsider)
2. Creates a home with the member added
3. Creates one row in each RLS-protected table belonging to that home
4. Authenticates as the outsider (`SET LOCAL request.jwt.claims = ...`)
5. Asserts `is_empty(SELECT * FROM projects)`, `is_empty(SELECT * FROM project_tasks)`, etc.

Use `supabase test db` to run it in CI. The pgTap helper library `supabase-test-helpers` provides `tests.authenticate_as()` and `tests.create_supabase_user()`.

```sql
-- db/migrations/99_rls_isolation_test.sql (run via supabase test db)
BEGIN;
SELECT plan(5);

SELECT tests.create_supabase_user('member_user');
SELECT tests.create_supabase_user('outsider_user');

-- insert home + project as member
...

-- switch to outsider
SELECT tests.authenticate_as('outsider_user');

SELECT is_empty($$ SELECT * FROM projects $$, 'outsider sees no projects');
SELECT is_empty($$ SELECT * FROM project_tasks $$, 'outsider sees no tasks');
SELECT is_empty($$ SELECT * FROM project_notes $$, 'outsider sees no notes');
SELECT is_empty($$ SELECT * FROM project_attachments $$, 'outsider sees no attachments');
SELECT is_empty($$ SELECT * FROM finance_transactions $$, 'outsider sees no transactions');

SELECT * FROM finish();
ROLLBACK;
```

**Warning signs:**
- No `.sql` file in `db/migrations/` with `pgtap` or `tests.authenticate_as`
- `supabase test db` not in the CI workflow
- RLS policies written in Supabase dashboard instead of migration files (dashboard-written policies are not version-controlled and not testable in CI)

**Phase to address:**
Build step 2 (Schema + RLS). This test is a done-criteria gate for that step — the step is not complete until `supabase test db` passes the non-member isolation assertions.

---

### Pitfall 7: dnd-kit Task Reorder Broken on iOS/Android Touch

**What goes wrong:**
The `PointerSensor` used by dnd-kit (the default in most examples) conflicts with native browser scroll gestures on iOS Safari and Android Chrome. Users trying to scroll the task list instead trigger a drag accidentally, or vice versa. On Chrome for iOS (CriOS), the force-touch feature can make dragging near-impossible.

**Why it happens:**
`PointerSensor` activates on any pointer-down, which is indistinguishable from scroll initiation on touch devices. The dnd-kit docs recommend `touch-action: none` but applying it globally prevents scrolling of the surrounding page.

**How to avoid:**
Use a drag handle per task item. Apply `touch-action: none` only to the drag handle element, not the task row. Configure dnd-kit sensors with a minimum drag distance to reduce accidental activations:

```typescript
import { useSensors, useSensor, PointerSensor } from '@dnd-kit/core'

const sensors = useSensors(
  useSensor(PointerSensor, {
    activationConstraint: {
      distance: 8,  // 8px movement required before drag starts
    },
  })
)
```

The drag handle element (the grip icon) gets `touch-action: none` via CSS; the task row itself does not.

**Warning signs:**
- Task list is inside a scrollable container and uses `PointerSensor` without `activationConstraint`
- No drag handle — entire task row is the drag surface
- Only tested on desktop Chrome, not on a real iPad/iPhone

**Phase to address:**
Build step 5 (Project detail tabs / Tasks). Must be verified on a real tablet (HANDOFF §9 mandate: "works on a tablet" before merging each step).

---

### Pitfall 8: Lighthouse Score Fails on Tablet Due to CLS from Unsized Images

**What goes wrong:**
Project photos displayed in the photo gallery and lightbox cause Cumulative Layout Shift (CLS) when they load, because `next/image` cannot reserve space for images without explicit `width`/`height` or the `fill` prop with a sized container. CLS directly penalizes the Lighthouse Performance score. Supabase Storage does not return image dimensions in the upload response; the app must store or derive them.

**Why it happens:**
Developers use `<img src={signedUrl}>` directly, or use `<Image>` from `next/image` without correct sizing props. Thumbnails are resized server-side but their dimensions (1024px wide, variable height) are not stored in `project_attachments`.

**How to avoid:**
- Always use `next/image` with explicit `width` and `height`, or with `fill` inside a container with `position: relative` and a fixed aspect-ratio class.
- For the photo gallery, use a fixed aspect-ratio container (e.g., `aspect-video` or `aspect-square` in Tailwind) so space is reserved before the image loads.
- For above-the-fold images (dashboard avatar, first photo in detail), add the `priority` prop to trigger eager loading.
- Add `placeholder="blur"` with a low-res blurDataURL for perceived performance.

**Warning signs:**
- Any `<img>` tag in gallery or lightbox components instead of `<Image>`
- `<Image>` used without `width`/`height` and without `fill`
- Lighthouse CLS score > 0.1 on dashboard or project-detail page
- Photo gallery visibly "jumps" as images load on a throttled tablet profile

**Phase to address:**
Build step 5 (Photos UI) and step 7 (Polish pass). Lighthouse measurement must use a throttled mid-tier tablet profile (as specified in HANDOFF §11). Run `npx lighthouse` with `--emulated-form-factor=tablet` in the step 7 PR.

---

### Pitfall 9: hover-only UI Affordances Break Tablet UX

**What goes wrong:**
Edit, delete, and action buttons shown only on `:hover` are invisible on tablets and phones where hover does not exist. Touch users discover no way to edit or delete items, making the app appear read-only.

**Why it happens:**
Desktop-first development shows controls on hover for a "clean" look. When developers later add tablet support they add breakpoints but forget to audit hover-dependent patterns.

**How to avoid:**
Every interactive affordance must be visible without hover. Acceptable patterns:
- Always-visible icon buttons in the card/row trailing slot
- A long-press context menu (complex, avoid for v1)
- A "..." overflow menu that is always visible

Tailwind's `@media (hover: hover)` can be used to add hover effects on top of always-visible controls, but the control itself must never require hover to appear. Ban `:hover`-based `opacity-0 → opacity-100` reveal patterns.

**Warning signs:**
- CSS classes like `group-hover:opacity-100` on action buttons without a non-zero baseline opacity
- Edit/delete actions only in a hover dropdown
- No tablet manual test for "can I edit this item from an iPad in portrait mode?"

**Phase to address:**
Build step 4 (Projects CRUD) and step 7 (Polish pass). Any CRUD control introduced must be immediately visible. Step 7 explicitly includes tablet QA on a real iPad.

---

### Pitfall 10: v2 Finance Write-Through Causes Silent Double-Write Failures

**What goes wrong:**
HANDOFF §10 requires that when `actual_cost_cents` is set on a project, a `finance_transactions` row is written. If this write-through is implemented inside the `updateProject` Server Action with two sequential Supabase inserts (project update + transaction insert), a failure on the transaction insert leaves the project updated but no transaction created. The next `updateProject` call may create a duplicate transaction.

**Why it happens:**
Two separate Supabase client calls cannot share a single ACID transaction by default. The Supabase JS client does not expose `BEGIN`/`COMMIT`. Developers write sequential calls and handle errors from the second call without rolling back the first.

**How to avoid:**
Implement the write-through as a Postgres function (or use `supabase_functions.http_request` edge function) that does both writes inside a single transaction. Alternatively, use a Postgres trigger on `projects` that automatically inserts into `finance_transactions` when `actual_cost_cents` changes — this keeps the write-through at the database layer where atomicity is guaranteed:

```sql
create or replace function private.sync_project_cost_to_finance()
returns trigger
language plpgsql
security definer
as $$
begin
  if NEW.actual_cost_cents is distinct from OLD.actual_cost_cents
     and NEW.actual_cost_cents is not null then
    insert into finance_transactions (home_id, account_id, amount_cents, occurred_on)
    values (
      NEW.home_id,
      (select id from finance_accounts where home_id = NEW.home_id and name = 'Projects' limit 1),
      NEW.actual_cost_cents,
      now()
    );
  end if;
  return NEW;
end;
$$;

create trigger project_cost_to_finance
after update on projects
for each row execute function private.sync_project_cost_to_finance();
```

The trigger fires inside the same transaction as the project UPDATE, so both succeed or both fail.

**Warning signs:**
- `updateProject` Server Action has two separate `.from('projects').update(...)` and `.from('finance_transactions').insert(...)` calls without a Postgres function wrapping them
- No test that simulates a finance insert failure and checks project state is also rolled back
- `finance_transactions` row count diverges from project `actual_cost_cents` non-null count over time

**Phase to address:**
Build step 2 (Schema + RLS) for the trigger creation; build step 4 (Projects CRUD) for the Server Action — verify the trigger fires during step 4 testing rather than adding the write-through as application-layer sequential calls.

---

### Pitfall 11: Invite Token Double-Accept Race Condition

**What goes wrong:**
If a user double-taps "Accept Invite" or two concurrent requests hit the accept-invite Server Action simultaneously, both can read the same `home_invites` row (token not yet marked as accepted), pass the validity check, and both succeed in creating a `home_members` row. The second insert either creates a duplicate (if no unique constraint) or silently fails. The `accepted_at` timestamp may be set twice. More critically, an expired or already-accepted invite token can be replayed if the acceptance check is not atomic.

**Why it happens:**
The accept-invite flow reads the invite, validates it, marks it accepted, and inserts the membership in four sequential steps. Between the read and the update, another request can read the same unaccepted row.

**How to avoid:**
Use a Postgres `UPDATE ... SET accepted_at = now() WHERE token = $1 AND accepted_at IS NULL RETURNING *` as the single atomic step. If the UPDATE returns zero rows, the token was already accepted or doesn't exist — return an error immediately. Only insert the `home_members` row if the UPDATE returned a row. The `RETURNING` pattern with `accepted_at IS NULL` predicate is an atomic test-and-set:

```sql
-- In a Supabase RPC (recommended for atomicity):
create or replace function public.accept_invite(p_token text)
returns void
language plpgsql
security definer
as $$
declare
  v_invite home_invites;
begin
  update home_invites
  set accepted_at = now()
  where token = p_token
    and accepted_at is null
    and expires_at > now()
    and (email is null or email = (select email from auth.users where id = auth.uid()))
  returning * into v_invite;

  if v_invite is null then
    raise exception 'invalid_or_expired_token';
  end if;

  insert into home_members (home_id, user_id, role)
  values (v_invite.home_id, auth.uid(), v_invite.role)
  on conflict do nothing;
end;
$$;
```

**Warning signs:**
- Accept-invite flow uses `SELECT` then `UPDATE` as two separate Supabase client calls
- No unique constraint on `(home_id, user_id)` in `home_members`
- Double-tap on the accept button is not debounced on the client

**Phase to address:**
Build step 3 (Homes + members / Invite flow). The `accept_invite` Postgres RPC must be the implementation, not sequential JS calls in the Server Action.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Writing RLS policies in Supabase dashboard instead of migration files | Faster iteration during dev | Policies not version-controlled, not testable in CI, drift between dev/prod | Never — always write to migration files |
| Using `FOR ALL` RLS policy instead of separate per-operation policies | Less SQL to write | UPDATE silently fails without SELECT policy; viewer role can mutate | Never for production tables |
| `supabase.auth.getSession()` in Server Actions | No network round-trip | JWT can be spoofed; authorization bypass | Never in server-side code |
| Sequential JS double-write for finance write-through | Simpler application code | Partial writes on failure, no rollback | Never — use Postgres trigger or RPC |
| Using `<img>` instead of `next/image` for photos | Avoids sizing constraints | CLS kills Lighthouse score; no optimization | Never once photo count > 0 |
| Hover-only action controls | Clean desktop look | Invisible on touch devices | Only if a non-hover alternative is also always present |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Supabase SSR + Next.js 15 | `cookies()` not awaited; client initialized at module scope | `await cookies()` inside `createClient()` factory; factory called per-request |
| Supabase Storage signed URL upload | Recording `project_attachments` row without rollback on insert failure | Always delete storage object in the error path of the record Server Action |
| Supabase Storage path-based RLS | Using `auth.uid()` as the first folder segment when `home_id` is needed | Use `(storage.foldername(name))[1]::uuid in (select private.get_home_ids_for_user())` |
| dnd-kit on iOS Safari | `PointerSensor` without `activationConstraint`; `touch-action: none` on full row | Drag handle with `touch-action: none`; `distance: 8` activation constraint |
| Next.js 15 CVE-2025-29927 | Running Next.js 15.0–15.2.2 with auth in middleware | Pin to 15.2.3+ which patches the `x-middleware-subrequest` header bypass |
| Recharts on tablet | Large bundle included on all routes | Dynamic import with `ssr: false` on the dashboard chart component only |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| RLS correlated subquery per row (not `initPlan`) | Dashboard queries slow as rows grow; EXPLAIN shows "SubPlan" not "InitPlan" | Wrap `home_members` lookup in `SECURITY DEFINER` function; wrap call in `SELECT fn()` | Noticeable at ~1000 rows; severe at 10K+ |
| Missing index on `home_id` in child tables | Full table scans on every RLS policy check | `CREATE INDEX ON projects(home_id)`, same for all child tables | Noticeable at ~500 rows per table |
| Photo gallery loading full-res on thumbnail grid | 3–5MB per photo loaded for 48px display | Use Supabase Storage image transformations for thumbnails; store `{path}.thumb.webp` | First home with >5 photos |
| No `priority` on above-fold images | LCP metric high; Lighthouse performance fails | Add `priority` prop to dashboard header image/avatar and first project photo | Always — LCP penalty is immediate |
| Streaming not used on project list Server Component | Blank screen while fetching before first byte | Wrap data-fetching in `<Suspense>` with skeleton fallback; use Next.js streaming | Any slow network / large data set |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Policies written on wrong table name or column (typo) | All rows visible to all authenticated users | `supabase test db` non-member isolation test in CI catches this immediately |
| `service_role` key used in client-side code | Full RLS bypass; any user reads all data | `service_role` key must never be in `NEXT_PUBLIC_*` env vars or browser code |
| Viewer role can delete via missing DELETE policy scope | Data loss by low-privilege users | Explicit `WHERE role in ('owner','member')` on all mutating policies |
| Invite token emailed but also exposed in URL query param | Token harvested from browser history or server logs | Accept-invite page reads token from URL but the RPC validates email match; token is single-use |
| Signed upload URL forwarded to unauthorized user | Another user uploads to a home they don't belong to | Signed URL generation Server Action must verify home membership before calling `createSignedUploadUrl` |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Spinner instead of skeleton on project list | Blank flash on every navigation; feels slow | Loading skeletons for every list view (HANDOFF §6 requirement) |
| Bottom tab bar hidden behind iOS Safari bottom chrome | Tabs unreachable on iPhone; bottom 44px eaten by browser UI | Use `safe-area-inset-bottom` CSS env variable; `pb-[env(safe-area-inset-bottom)]` on tab bar container |
| Two-pane layout at exactly 1024px breaking to single-pane mid-iPad-session | Layout jump when rotating iPad | Use `min-width: 1024px` breakpoint to match HANDOFF; test both orientations on iPad |
| Empty states with generic placeholder text | Users don't know what to do | Each empty state has one clear primary action CTA (HANDOFF §6 requirement) |
| Lightbox swipe not working on Android Chrome | Users tap back button to dismiss; no swipe-between photos | Use a swipe-gesture library or `touch-start`/`touch-end` delta for lightbox navigation |

---

## "Looks Done But Isn't" Checklist

- [ ] **RLS on every table:** Verify `select count(*) from pg_policies where tablename = 'finance_transactions'` returns > 0 — finance tables often forgotten
- [ ] **Storage RLS:** Verify `storage.objects` has SELECT, INSERT, DELETE policies for `home-attachments` — table RLS being present does not imply storage RLS is present
- [ ] **Non-member-zero-rows test runs in CI:** Verify `supabase test db` is in the GitHub Actions workflow, not just documented
- [ ] **getUser() in all Server Actions:** Grep `app/_actions/` for `getSession` — any hit is a security bug
- [ ] **Touch targets ≥44px:** Verify action buttons in task list, project cards, tab bar items with browser DevTools mobile emulation
- [ ] **Lighthouse tablet run passes ≥90:** Must be measured on throttled tablet profile, not desktop — mobile/tablet Lighthouse scores are typically 20–30 points lower than desktop
- [ ] **Orphan rollback in recordAttachment:** Verify `app/_actions/attachments.ts` calls `storage.remove()` in its error path
- [ ] **Finance trigger exists:** Verify `\dT` in psql shows the `project_cost_to_finance` trigger on the `projects` table
- [ ] **No hover-only action buttons:** Grep for `group-hover:opacity-0` and `hover:opacity-0` base classes — any hit is a touch accessibility bug
- [ ] **bottom tab bar safe-area:** Verify on real iPhone Safari the tab bar is not hidden behind browser chrome

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Recursive RLS discovered in production | HIGH | New migration adding `SECURITY DEFINER` helper function; drop and recreate affected policies; test before deploy |
| Missing RLS on finance tables | HIGH | New migration enabling RLS and adding all four operation policies; run `supabase test db` to verify; no data migration needed |
| Storage RLS diverged (members can access ex-member storage) | HIGH | New migration updating storage policies; signed URLs already issued will expire on their own TTL |
| Orphaned storage objects accumulated | MEDIUM | One-time Edge Function to scan `storage.objects` LEFT JOIN `project_attachments` and delete unmatched objects older than 1 hour |
| CLS breaking Lighthouse score | LOW | Fix `next/image` props in affected components; no data migration needed |
| dnd-kit touch broken discovered after launch | MEDIUM | New drag handle component with `touch-action: none`; update task list to use it; no data migration |
| Finance write-through partial failures | HIGH | Audit `finance_transactions` vs project `actual_cost_cents` non-null rows; backfill missing transactions; add Postgres trigger going forward |

---

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase (HANDOFF §9 step) | Verification |
|---------|-------------------------------------|--------------|
| Recursive RLS via home_members | Step 2: Schema + RLS | `supabase test db` passes; no "infinite recursion" error on any table query |
| Missing per-operation RLS policies | Step 2: Schema + RLS | Every table has explicit SELECT/INSERT/UPDATE/DELETE policies in migration files |
| Storage RLS diverges from table RLS | Step 2 (policy creation) + Step 5 (photo upload) | Non-member cannot fetch a signed URL for another home's path |
| getSession() in server code | Step 1: Skeleton | `grep -r "getSession" app/` returns zero results |
| Orphaned storage objects | Step 5: Photos | `recordAttachment` error path tested with a forced DB insert failure |
| Non-member-zero-rows test missing | Step 2: Schema + RLS (done-criteria gate) | `supabase test db` runs in CI and passes isolation assertions for all 5 tables |
| dnd-kit touch broken | Step 5: Tasks drag-reorder | Verified on real iPad Safari and iPhone Safari before PR merge |
| Lighthouse CLS from unsized images | Step 5 (Photos UI) + Step 7 (Polish) | `lighthouse --emulated-form-factor=tablet` ≥90 on project-detail page |
| hover-only affordances | Step 4 (Projects CRUD) + Step 7 (Polish) | Manual tablet QA — every edit/delete action is reachable without hover |
| Finance write-through coupling | Step 2 (trigger) + Step 4 (CRUD test) | Trigger verified to fire; transaction row present after project cost update |
| Invite token double-accept | Step 3: Homes + members | `accept_invite` RPC used; double-submission on accept page is debounced |

---

## Sources

- [Supabase: Infinite recursion in RLS policy — GitHub Discussion #3328](https://github.com/orgs/supabase/discussions/3328)
- [Supabase: Infinite recursion in Profiles policy — GitHub Discussion #32579](https://github.com/orgs/supabase/discussions/32579)
- [Supabase: UPDATE RLS requires SELECT policy too — GitHub Issue #28559](https://github.com/supabase/supabase/issues/28559)
- [Supabase: RLS Performance and Best Practices — Official Docs](https://supabase.com/docs/guides/troubleshooting/rls-performance-and-best-practices-Z5Jjwv)
- [Supabase: Storage Access Control — Official Docs](https://supabase.com/docs/guides/storage/security/access-control)
- [Supabase: Storage Helper Functions — Official Docs](https://supabase.com/docs/guides/storage/schema/helper-functions)
- [Supabase: Setting up Server-Side Auth for Next.js — Official Docs](https://supabase.com/docs/guides/auth/server-side/nextjs)
- [Supabase: Creating a Client for SSR — Official Docs](https://supabase.com/docs/guides/auth/server-side/creating-a-client)
- [Supabase: getSession insecure warning — GitHub Discussion #32917](https://github.com/orgs/supabase/discussions/32917)
- [Supabase: Orphaned Objects in Storage — GitHub Issue #601](https://github.com/supabase/storage/issues/601)
- [Supabase: Testing Overview with pgTAP — Official Docs](https://supabase.com/docs/guides/local-development/testing/overview)
- [Basejump: Testing on Supabase with pgTAP — Blog](https://usebasejump.com/blog/testing-on-supabase-with-pgtap)
- [MakerKit: Supabase RLS Best Practices — Blog](https://makerkit.dev/blog/tutorials/supabase-rls-best-practices)
- [MakerKit: One-Time Tokens with Supabase and Postgres — Blog](https://makerkit.dev/blog/tutorials/one-time-tokens-supabase-postgres)
- [dnd-kit: PointerSensor touch issues — GitHub Issue #435](https://github.com/clauderic/dnd-kit/issues/435)
- [dnd-kit: iOS Chrome haptic touch breaks DnD — GitHub Issue #791](https://github.com/clauderic/dnd-kit/issues/791)
- [Next.js: CVE-2025-29927 middleware bypass — Security advisory](https://www.authgear.com/post/nextjs-security-best-practices/)
- [Next.js: cookies() should be awaited in 15.3 — GitHub Discussion #81445](https://github.com/vercel/next.js/discussions/81445)
- [Next.js: Data Security Guide — Official Docs](https://nextjs.org/docs/app/guides/data-security)
- [WCAG 2.5.5: Target Size — W3C](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html)

---
*Pitfalls research for: Invite-only multi-tenant home-maintenance SaaS on Next.js 15 + Supabase*
*Researched: 2026-05-19*
