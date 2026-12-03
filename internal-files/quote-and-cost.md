# Cost — RentEase

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹33,500
- Total in paise for payment APIs: 3350000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,700 | 670000 |
| Implement the approved pilot workflow | ₹18,425 | 1842500 |
| Acceptance tests and defect corrections | ₹5,025 | 502500 |
| Deployment instructions and handover | ₹3,350 | 335000 |
| **Total** | **₹33,500** | **3350000** |

## Payment schedule
- Advance, on accepted quote: ₹16,750 (1675000 paise)
- Final, on the agreed review gate: ₹16,750 (1675000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Production recurring mandates, legal advice, legal eSign certification, unlimited properties. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| RE-01 rent/due day/late fee/receipt numbering/manual reconciliation | Client property manager | Open — blocker | M1; blocks dues/receipts |
| RE-02 property/tenancy limits/lease dates/tenant permissions | Client property manager | Open — blocker | M1; blocks access |
| RE-03 maintenance categories/assignment/statuses/photo limits | Client property manager | Open — blocker | M1; blocks maintenance |
| RE-04 signed-lease PDF limits/access/retention/uploader | Client property manager | Open — blocker | M1; blocks lease access |
| RE-05 reminder channel/schedule/approval/overdue wording | Client property manager | Open — blocker | M1; blocks reminder behavior |
| RE-08 acceptance signatory and property/tenant/lease fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| RE-06 Aadhaar prohibition and other identity-data handling | Client property manager | Resolved for this pilot | No Aadhaar/identity-document storage; written in PRD/SCOPE/architecture |
| RE-07 request wording re-scoped from UPI AutoPay/e-rent agreement to manual dues/receipts + signed-lease upload at ₹33,500 | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Written in PRD/SCOPE/request; AutoPay/eSign later |
| RE-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
