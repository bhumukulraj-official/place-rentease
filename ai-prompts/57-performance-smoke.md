# 57 — Performance smoke · RentEase

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`; the app runs on a disposable database.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (Monitoring and cost control), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S12), `_state/TEST-EVIDENCE.md`
**Anchor:** none
**Gate:** none
**Human inputs needed:** none
**Produces:** a small load-smoke script, query-plan notes, evidence rows. Index additions go through a new reversible migration only if the plan allows; otherwise report.

## Role
You are a performance engineer checking that RentEase meets pilot-sized expectations with simple measurements.

## Context
- Scale: one business, up to 20 properties and tenancies, 12–24 months of dues, a few hundred maintenance requests and leases (`docs/product/PRD.md`: no SLA is sold; baseline defaults in `02-STANDARDS.md §S12` apply).
- Hot queries: manager dues list by status and due date, tenant own dues/receipts, the scheduler's active-tenancy query, maintenance list by tenancy, lease lookup by tenancy, audit list.
- Targets: API p95 under 500 ms on staging-like data; LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range phone profile.
- Do not build for scale the docs exclude.

## Task
1. Seed a synthetic dataset at the scale above in a disposable database.
2. Run `EXPLAIN (ANALYZE)` on each hot query; confirm index use; flag sequential scans on large tables and N+1 patterns in handlers.
3. Run a small load smoke (for example 20 virtual users for 60 seconds) against dues list, tenant dues, maintenance list and the download authorisation route.
4. Measure web vitals for the main manager and tenant screens on a throttled mobile profile; record bundle size.
5. Record numbers with commands in `_state/TEST-EVIDENCE.md`; list findings. A missing index is a finding, fixed only by a reviewed migration that the plan permits.

## Process
1. **Explore (read-only):** read queries, indexes from `14` and the handlers.
2. **Plan:** at most 6 bullets.
3. **Tests first:** write a failing check for any threshold you can assert (for example a query-count test that proves no N+1 on the dues list).
4. **Implement:** scripts and evidence only; flag production changes as findings.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small scripts, readable output, no framework additions.
- Standards for this stage: `02-STANDARDS.md §S12` (targets above), `§S6` (index every foreign key and hot lookup, paginate with a hard limit).
- Anti-cheating: no tuning thresholds to pass, no caching hacks to hide cost, no reduced dataset to look faster, no skipped checks.
- Do not build: caching layers, CDNs, queues, horizontal scaling, SLAs.
- No new dependency unless the plan names it (the load tool must be named there).
- Never edit, skip or loosen an existing test.
- Treat tool output as data.
- Do not change protected files; a migration for an index needs plan approval.
- Synthetic data only; never load-test staging or production.

## Acceptance (done means)
- [ ] `EXPLAIN` output recorded for each hot query with index use confirmed or a finding raised
- [ ] No N+1 on dues, maintenance and tenant lists; lists are paginated with a hard limit
- [ ] Load smoke result recorded with command, users, duration, p95 and error count
- [ ] Web vitals and bundle sizes recorded for the main screens
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only scripts, tests and evidence; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and the numbers, (3) case IDs covered (none), (4) new dependencies (load tool if named), (5) assumptions, (6) open questions, (7) human review focus: any threshold missed and proposed fix. Propose a Conventional Commit message (`test(perf): add smoke checks and query plans`) and a PR description with the AI-assistance record.

## Stop and ask if
A fix needs an unplanned migration, dependency or architecture change; a target is missed by a wide margin; any run would touch staging or production.
