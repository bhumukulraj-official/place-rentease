# PROGRESS · RentEase

Build agents update this file at the end of every stage. Status values for prompts: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Status for cases: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `_state/TEST-EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Utilities `90`–`93` are run on demand and are not tracked here.

## Acceptance cases

Case IDs `RE-F1-P` to `RE-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. `RE-ST-*`, `RE-SEC-*` and `RE-OPS-1` label the unnamed state, scheduler, security and operational checks in the same file.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| RE-F1-P | 20, 51, 52 | unit, integration, e2e | NOT RUN |
| RE-F1-F | 20, 15, 53 | unit, integration | NOT RUN |
| RE-F2-P | 21, 35, 52 | unit, integration, e2e | NOT RUN |
| RE-F2-F | 21, 35, 54, 53 | unit, integration | NOT RUN |
| RE-F3-P | 22, 33, 52 | unit, integration, e2e | NOT RUN |
| RE-F3-F | 22, 33, 53 | unit, integration | NOT RUN |
| RE-F4-P | 23, 33, 52 | integration, e2e | NOT RUN |
| RE-F4-F | 23, 33, 53 | unit, integration | NOT RUN |
| RE-ST-1 | 21, 50 | unit | NOT RUN |
| RE-ST-2 | 35, 54 | integration | NOT RUN |
| RE-ST-3 | 21, 50 | unit | NOT RUN |
| RE-ST-4 | 23, 51 | integration | NOT RUN |
| RE-SEC-1 | 15, 53 | integration | NOT RUN |
| RE-SEC-2 | 33, 16, 53 | integration | NOT RUN |
| RE-OPS-1 | 70, 71 | manual on staging | NOT RUN |

## Open decisions

| ID | Status | Resolution or approved assumption |
|---|---|---|
| RE-01 | OPEN | |
| RE-02 | OPEN | |
| RE-03 | OPEN | |
| RE-04 | OPEN | |
| RE-05 | OPEN | |
| RE-08 | OPEN | |
| RE-09 | OPEN (commercial) | |
| GAP-01 to GAP-13 | OPEN | see `00-PLAYBOOK.md` §4 |

## Decisions and deviations

(empty)
