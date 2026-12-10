# Information Design: Before vs. After

Same prompt. Same model. The only difference is enabling `intelligent-output`.

---

## Case 1 · Architecture Decision (Comparing Options)

**Prompt:**
> "Should we migrate our Next.js SaaS backend from Supabase Postgres to self-hosted Postgres on Fly.io? We have 40k MAU, a $380/mo Supabase bill, and 2 full-stack engineers."

### Before (Default AI Output)

> Migrating from Supabase to self-hosted Postgres on Fly.io is a common decision for growing SaaS teams, and whether you should do it depends on your priorities.
>
> **Pros of Fly.io:** You can potentially save money on your monthly infrastructure bill, have full control over Postgres extensions and tuning, and place read replicas closer to your users.
>
> **Cons of Fly.io:** Self-hosting Postgres requires managing backups, failovers, upgrades, and security patches yourself. With a small team of 2 engineers, operational overhead can slow down product development. Supabase also bundles Auth, Storage, and Realtime, which you would need to replace if you use them.
>
> **Conclusion:** If cost savings are your top priority and your team is comfortable with DevOps, Fly.io is a solid choice. Otherwise, staying on Supabase lets your 2 engineers focus on shipping features.

*Why this falls short:* Buries the verdict at the end, mixes generic pros/cons without numbers, ignores the $380/mo scale reality, and doesn't tell you what to check before deciding.

---

### After (With `intelligent-output`)

**Verdict: Stay on Supabase for now.** At `$380/mo`, migrating to self-hosted Postgres on Fly.io saves at most `~$150–$250/mo` *(estimate)* while adding ongoing DBA/on-call risk to a 2-engineer team—a single production incident costs more in engineering time than a year of savings.

**Decision-changing risk:** If you also use Supabase Auth, Storage, or Row Level Security (RLS), migrating Postgres alone won't eliminate the platform dependency and will multiply migration effort. *(Unknown: current usage of non-DB Supabase features.)*

#### Side-by-Side Comparison

| Dimension | Stay on Supabase | Self-Hosted Postgres on Fly.io |
| --- | --- | --- |
| **Monthly infra cost** | `$380/mo` *(observed)* | `~$130–$230/mo` for HA primary + replica + backups *(estimate)* |
| **Engineering overhead** | Low (managed backups, PITR, upgrades) | Medium–High (upgrades, failover drills, disk scaling, alerting) |
| **Migration effort** | None | `1–3 engineer-weeks` *(estimate, higher if using Auth/RLS)* |
| **Best fit when** | Team < 5 engineers; DB bill < `$1,500/mo` | Bill > `$1,500–$2,000/mo` or strict custom Postgres/network needs |
| **Unknowns to check** | What drives the `$380/mo`? (compute, egress, or storage?) | Do you have automated restore testing and on-call coverage? |

#### Recommended Next Step (30-Minute Check)
1. Open Supabase Billing Breakdown: check whether the `$380/mo` comes from **compute tier**, **bandwidth/egress**, or **unindexed heavy queries**—optimizing queries or caching often cuts 30–50% without migrating.
2. Revisit self-hosting only when monthly DB spend crosses `$1,500/mo` or you hit a hard platform limitation.

---

## Case 2 · Honest Engineering Task Handoff

**Prompt:**
> "Fix the duplicate invoice bug in the Stripe webhook handler and let me know when it's ready."

### Before (Default AI Output)

> I've fixed the duplicate invoice bug in `src/api/webhooks/stripe.ts`! I added an idempotency check using the Stripe event ID before creating an invoice and updated the unit tests. Everything is tested and ready to deploy! ✅

*Why this falls short:* Claims "ready to deploy" without showing which tests ran, hides whether concurrency/race conditions were tested, and omits that no real Stripe webhook replay was executed.

---

### After (With `intelligent-output`)

**Status:** `ready_for_verification` *(not yet verified against live Stripe replay)*

**Summary:** Added database-level uniqueness on `stripe_event_id` and wrapped invoice creation in an idempotent transaction so duplicate webhook deliveries return `200 OK` without creating a second invoice.

#### Key Changes
- `prisma/schema.prisma`: Added `@unique` constraint on `ProcessedWebhookEvent.stripeEventId`.
- `src/api/webhooks/stripe.ts`: Inserted `stripeEventId` inside the same DB transaction as `invoice.create`; caught Prisma `P2002` conflict and returned `{ status: "duplicate_ignored" }`.
- `tests/webhooks/stripe.test.ts`: Added unit tests for sequential and concurrent duplicate `invoice.paid` events.

#### Verification Evidence
| Check | Status | Evidence / Scope |
| --- | --- | --- |
| Unit tests (`pnpm test tests/webhooks/stripe.test.ts`) | **Passed** | `4/4` passed in local sandbox (exit code `0`) |
| Typecheck (`pnpm tsc --noEmit`) | **Passed** | `0` errors |
| Migration on staging DB | **Not run** | Requires staging DB credentials |
| Live Stripe CLI replay (`stripe trigger invoice.paid`) | **Not run** | No Stripe webhook secret in sandbox |

#### Needed Before Production Deploy
1. Run `pnpm prisma migrate deploy` on staging and verify no existing duplicate `stripe_event_id` rows block the unique index.
2. Replay one `invoice.paid` event twice via Stripe CLI on staging and confirm only one invoice row is written.
