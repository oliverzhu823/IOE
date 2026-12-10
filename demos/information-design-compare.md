# Information Design: Before vs. After (4 Practical Scenarios)

English | [简体中文](information-design-compare.zh-CN.md)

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

*Why this falls short:* Buries the verdict at the end, mixes generic pros/cons without numbers, ignores the `$380/mo` scale reality, and doesn't tell you what to check before deciding.

### After (With `intelligent-output`)

**Verdict: Stay on Supabase for now.** At `$380/mo`, migrating to self-hosted Postgres on Fly.io saves at most `~$150–$250/mo` *(estimate)* while adding ongoing DBA/on-call risk to a 2-engineer team—a single production incident costs more in engineering time than a year of savings.

**Decision-changing risk:** If you also use Supabase Auth, Storage, or Row Level Security (RLS), migrating Postgres alone won't eliminate the platform dependency and will multiply migration effort. *(Unknown: current usage of non-DB Supabase features.)*

| Dimension | Stay on Supabase | Self-Hosted Postgres on Fly.io |
| --- | --- | --- |
| **Monthly infra cost** | `$380/mo` *(observed)* | `~$130–$230/mo` for HA primary + replica + backups *(estimate)* |
| **Engineering overhead** | Low (managed backups, PITR, upgrades) | Medium–High (upgrades, failover drills, disk scaling, alerting) |
| **Migration effort** | None | `1–3 engineer-weeks` *(estimate, higher if using Auth/RLS)* |
| **Best fit when** | Team < 5 engineers; DB bill < `$1,500/mo` | Bill > `$1,500–$2,000/mo` or strict custom Postgres/network needs |
| **Unknowns to check** | What drives the `$380/mo`? (compute, egress, or storage?) | Do you have automated restore testing and on-call coverage? |

**Next step (30-minute check):** Inspect Supabase Billing Breakdown—optimizing egress or unindexed queries often cuts 30–50% without migrating. Revisit self-hosting only above `$1,500/mo`.

---

## Case 2 · Honest Engineering Task Handoff

**Prompt:**
> "Fix the duplicate invoice bug in the Stripe webhook handler and let me know when it's ready."

### Before (Default AI Output)

> I've fixed the duplicate invoice bug in `src/api/webhooks/stripe.ts`! I added an idempotency check using the Stripe event ID before creating an invoice and updated the unit tests. Everything is tested and ready to deploy! ✅

*Why this falls short:* Claims "ready to deploy" without showing which tests ran, hides whether race conditions were tested, and omits that no real Stripe webhook replay was executed.

### After (With `intelligent-output`)

**Status:** `ready_for_verification` *(not yet verified against live Stripe replay)*

**Summary:** Added database-level uniqueness on `stripe_event_id` and wrapped invoice creation in an idempotent transaction so duplicate webhook deliveries return `200 OK` without creating a second invoice.

- `prisma/schema.prisma`: Added `@unique` constraint on `ProcessedWebhookEvent.stripeEventId`.
- `src/api/webhooks/stripe.ts`: Inserted `stripeEventId` inside the same DB transaction as `invoice.create`; caught Prisma `P2002` conflict and returned `{ status: "duplicate_ignored" }`.
- `tests/webhooks/stripe.test.ts`: Added unit tests for sequential and concurrent duplicate `invoice.paid` events.

| Check | Status | Evidence / Scope |
| --- | --- | --- |
| Unit tests (`pnpm test tests/webhooks/stripe.test.ts`) | **Passed** | `4/4` passed in local sandbox (exit code `0`) |
| Typecheck (`pnpm tsc --noEmit`) | **Passed** | `0` errors |
| Migration on staging DB | **Not run** | Requires staging DB credentials |
| Live Stripe CLI replay (`stripe trigger invoice.paid`) | **Not run** | No Stripe webhook secret in sandbox |

**Needed before deploy:** Run `pnpm prisma migrate deploy` on staging (confirm no pre-existing duplicate rows block the unique index), then replay one `invoice.paid` event twice via Stripe CLI.

---

## Case 3 · Weekly Executive Brief

**Prompt:**
> "Turn these raw notes into a weekly update for our CEO: MRR is $42.5k (+3.2% WoW), churned 3 SMB accounts ($1.4k), onboarding flow shipped Tuesday, support tickets spiked 40% after the v2.4 release, enterprise deal with Northstar ($18k/yr) waiting on SOC 2 questionnaire."

### Before (Default AI Output)

> Hi everyone, here is this week's update! We had a productive week overall. MRR grew by 3.2% week-over-week to $42.5k, though we did see 3 SMB accounts churn representing $1.4k. On the product side, the team successfully shipped the new onboarding flow on Tuesday! However, following the v2.4 release, support tickets increased by 40%, and the team is looking into it. For sales, the Northstar enterprise deal ($18k/yr) is progressing well and is currently awaiting completion of the SOC 2 questionnaire. Let me know if you have any questions!

*Why this falls short:* Buries the two urgent risks (support spike + blocked enterprise deal) inside a cheerful paragraph, gives no clear ask for the CEO, and mixes positive noise with blockers.

### After (With `intelligent-output`)

**Verdict: Revenue grew to `$42.5k` MRR (`+3.2%` WoW), but two issues need attention this week: a `+40%` post-release support spike and a stalled `$18k/yr` enterprise deal.**

#### Key Metrics (Week ending Dec 10)
| Metric | Value | Change / Context | Status |
| --- | --- | --- | --- |
| MRR | `$42.5k` *(observed)* | `+3.2%` WoW | On track |
| SMB Churn | `$1.4k` (3 accounts) *(observed)* | Root cause not yet logged *(unknown)* | Watch |
| Support Volume | `+40%` vs. prior week *(observed)* | Spiked after v2.4 release | **At risk** |
| Northstar Deal | `$18k/yr` pipeline | Blocked on SOC 2 questionnaire | **Blocked** |

#### Shipped & Active Risks
- **Shipped:** New onboarding flow went live Tuesday *(early conversion impact not yet measured)*.
- **Risk 1 (Support spike):** `+40%` ticket surge correlates with v2.4 release; root cause breakdown by bug vs. UX confusion is not yet tagged.
- **Risk 2 (Enterprise blocker):** Northstar (`$18k/yr`) cannot advance to contract until the SOC 2 questionnaire is returned.

#### Decisions / Actions Needed
1. **Owner confirmation:** Assign engineering + support 2-hour triage today to categorize v2.4 tickets and decide whether a hotfix is required.
2. **CEO / Ops unblock:** Confirm who owns completing the Northstar SOC 2 questionnaire and set a target return date.

---

## Case 4 · Pull Request Review Summary

**Prompt:**
> "Review PR #418 (adds Redis caching to `/api/catalog`) and tell the author whether it's safe to merge."

### Before (Default AI Output)

> Overall this PR looks clean and well-structured! A few thoughts: you might want to consider adding a TTL to the cache keys so memory doesn't grow indefinitely, and also check how cache invalidation works when a product is updated. In `cache.ts` line 42, `JSON.parse` could throw if the cached value is corrupted. Also the variable name `res2` could be clearer. Great work on improving API latency!

*Why this falls short:* Treats a production memory-leak bug and a variable naming nitpick with the exact same weight; never clearly says "Do not merge yet" or lists exact merge criteria.

### After (With `intelligent-output`)

**Recommendation: Request changes (do not merge yet).** Two P0 issues—unbounded Redis keys without TTL and missing invalidation on product updates—will cause stale pricing and memory exhaustion in production.

| Priority | Location | Issue & Impact | Required Fix |
| --- | --- | --- | --- |
| **P0 · Blocker** | `src/lib/cache.ts:19` | `redis.set(key, payload)` sets no TTL; keys accumulate indefinitely. | Add explicit TTL (e.g., `EX 300`) and make it configurable via env. |
| **P0 · Blocker** | `src/api/products/update.ts` | Product price/stock updates do not invalidate `catalog:*` cache; users see stale prices. | Call `invalidateCatalogCache(productId)` inside the update handler after DB commit. |
| **P1 · Important** | `src/lib/cache.ts:42` | Uncaught `JSON.parse` crash on malformed cache entry takes down `/api/catalog`. | Wrap parse in `try/catch`, delete corrupt key, and fall back to DB read. |
| **P2 · Nit** | `src/api/catalog.ts:68` | Rename `res2` to `catalogItems` for readability. | Optional before merge. |

**Review scope:** Inspected `cache.ts`, `catalog.ts`, and `products/update.ts` statically. *Not verified:* Redis failover behavior when Redis is unreachable (confirm whether `/api/catalog` degrades to DB or returns `500`).
