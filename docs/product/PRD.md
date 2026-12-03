# Product requirements — RentEase

Status: proposed for client confirmation. Budget envelope: ₹33,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
Landlords with 10+ flats chase rent on WhatsApp. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Property Manager; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Track up to 20 properties and tenants.
2. **F2:** Generate monthly rent dues and receipt records.
3. **F3:** Log maintenance requests with status.
4. **F4:** Upload already-signed lease PDFs with mandatory private, tenant/manager-scoped access control. No eSign or legal-validity claim.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `due → reminded → paid_or_overdue → reconciled`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- UPI AutoPay and legal eSign need separate provider/legal approval and are later priced phases.
- Initial MVP uses manual dues/receipts. F4 uploads an already-signed lease; it does not create or certify a signature.
- Avoid storing Aadhaar or identity-document data.
- The request's “UPI AutoPay, e-rent agreement” wording is explicitly re-scoped to manual dues/receipts plus signed-lease upload, subject to client sign-off.
- The client supplies rent/late-fee/receipt rules, maintenance statuses/assignment, tenant role, lease access/retention and reminder rules (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged manager/tenant access, private lease storage, integer minor-unit money, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. RE-01 through RE-05 and RE-08 are unresolved build/acceptance blockers; RE-09 is a commercial gate. RE-06 records the Aadhaar prohibition and RE-07 records the proposed client re-scope at ₹33,500.
