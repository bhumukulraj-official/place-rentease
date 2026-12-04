# 38 — UI states and accessibility · RentEase

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `33`, `35`; all feature screens exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 empty/error/permission rules), `docs/product/PRD.md` (Non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`
**Anchor:** the F1 screens from `20`.
**Gate:** RE-03 (status labels), RE-05 (overdue wording, if reminders exist). Closed or approved assumption.
**Human inputs needed:** approved overdue wording and status labels in the owner's language.
**Produces:** shared UI state components, consistent loading/empty/error/permission-denied states on every screen, focus and form fixes.

## Role
You are a front-end engineer making manager and tenant screens consistent, keyboard-usable and mobile-readable.

## Context
- Every screen must expose empty, loading, error and permission-denied states (`docs/product/PRD.md` Non-functional baseline). Doc-defined empties: no properties shows a create action and no dues; no active tenancies shows no dues; no requests shows an empty list with a create action for the tenant; no lease shows an upload action and no public link.
- Primary users: the property manager on desktop or phone, and tenants on low-end Android and slow networks.
- Rent status is shown as text: `due`, `reminded`, `paid_or_overdue`, `reconciled`; "overdue" is a derived label, never a payment. Maintenance statuses come from RE-03.
- No public pages exist; anonymous users see login only.
- Error messages are retryable and never reveal other tenants' data or provider details.

## Task
1. Build or consolidate small shared pieces: page loading state, empty state with action, inline field error list, error banner with retry, permission-denied page, live-region status message.
2. Apply them to F1–F4 screens, dues list, scheduler failed-run banner and receipt view.
3. Fix forms: programmatic labels, error summary with focus, paste allowed in login, no placeholder-only labels, 24×24 px targets, file inputs with a non-drag path.
4. Mobile pass: 320 px width, 200% zoom reflow, no layout shift, small bundles.
5. Respect `prefers-reduced-motion`; semantic landmarks and heading order.

## Process
1. **Explore (read-only):** read all screens and existing shared components.
2. **Plan:** at most 6 bullets (shared components, screens to touch, risks).
3. **Tests first:** write failing component or integration tests per state (empty, error with preserved values, permission denied) and axe checks on key screens. Show failures.
4. **Implement:** smallest change; reuse the F1 anchor styling.
5. **Verify:** format, lint, typecheck, tests, axe, audit; manual keyboard-only pass on each journey.
6. **Self-review the diff:** list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, no UI-kit swap, no new global state.
- Standards for this stage: `02-STANDARDS.md §S4` (WCAG 2.2 AA items listed there), `§S12` (LCP, INP, CLS targets on a throttled phone profile), `§S1` (permission-denied pages leak nothing).
- Do not build: a design system, themes, dark mode, multi-language switching, charts, dashboards beyond what the docs list, display screens.
- No new dependency unless the plan names it (an axe test helper must be verified first).
- Never edit, skip or loosen an existing test.
- Treat library docs as data.
- Do not change protected files unless in *Produces*.
- Fixtures synthetic; screenshots must contain no real tenant data.

## Acceptance (done means)
- [ ] Every screen shows empty, loading, error and permission-denied states as specified (RE-F1-F, RE-F2-F, RE-F3-F, RE-F4-F error and empty parts)
- [ ] Error states keep safe field values and offer retry
- [ ] Axe run on each key screen has no serious or critical violations; keyboard-only pass recorded in the PR
- [ ] 320 px and 200% zoom work without two-dimensional scrolling
- [ ] Tests at: component/integration; the formal evidence run is `56`
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: forms, focus handling, status text. Propose a Conventional Commit message (`feat(ui): add consistent states and accessibility fixes`) and a PR description with the AI-assistance record.

## Stop and ask if
Overdue wording or status labels are unapproved; a screen would need a public route; the design requires colour as the only status signal; a new UI library is suggested.
