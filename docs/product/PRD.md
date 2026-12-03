# Product requirements — RentEase

Status: approved for build. Budget envelope: ₹26,000.

## Business problem
Landlords with 10+ flats chase rent on WhatsApp. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Property Manager; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Track up to 20 properties and tenants.
2. **F2:** Generate monthly rent dues and receipt records.
3. **F3:** Log maintenance requests with status.
4. **F4:** Upload signed lease PDFs with optional provider sandbox demonstration.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `due → reminded → paid_or_overdue → reconciled`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- UPI AutoPay and legal eSign need separate provider approval.
- Initial MVP uses manual records.
- Avoid storing Aadhaar data.

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens where a web UI is included. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
Confirm actual client, user roles, permission matrix, sample inputs, provider eligibility, allowed data processing region, consent/retention policy, expected volume and acceptance signatory. Confirm whether original claims deferred by SCOPE.md need a separately priced phase.
