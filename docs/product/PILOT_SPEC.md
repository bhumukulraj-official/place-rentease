# Pilot specification — RentEase

Status: **Proposed for client confirmation**. Price: **₹33,500**. Buyer: Property Manager. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Landlords with 10+ flats chase rent on WhatsApp. The buyer is a property manager/landlord with up to 20 properties. The buyer pays the studio **₹33,500**; tax treatment is unconfirmed. The client pays hosting/storage and other fees directly.

### Current workflow and cost baseline

Today the manager tracks dues in a ledger or spreadsheet, chases rent on calls/WhatsApp, issues manual receipts, coordinates maintenance in chat and stores signed leases in files or drives. Cost sits in collection and reconciliation time, late follow-up, maintenance coordination and document retrieval. Before M1, confirm units, monthly collection/admin minutes, current software/payment fees and receipt/lease volumes; no collection uplift or legal-validity claim is made.

### Jobs to be done

1. Track up to 20 properties and tenants.
2. Generate monthly rent dues and receipt records with manual payment reconciliation.
3. Log maintenance requests with assignment/status.
4. Upload and control access to already-signed lease PDFs.

### Client-showable outcome

The client can show a property/tenant register, monthly dues and receipts, maintenance status and a private signed lease for each tenancy. No recurring mandate is executed, no legal eSign is claimed, and no Aadhaar data is stored.

### Constraints and assumptions

- One business, property-manager and tenant roles, up to 20 properties, manual dues/receipts, one production environment. No production recurring mandates, legal advice, legal eSign certification or unlimited properties.
- The request's “UPI AutoPay, e-rent agreement” wording is explicitly re-scoped to manual dues/receipts and upload of an already-signed lease, subject to client sign-off (RE-07). AutoPay and agreement-generation/eSign are later priced phases.
- F4 is mandatory signed-lease upload/access control, not an optional provider sandbox. The client supplies rent/late-fee/receipt rules, property limit, maintenance statuses/assignment, tenant role, lease access/retention and the AutoPay/eSign phase decision.
- Success means F1–F4 pass, dues/receipts reconcile, tenant access is separated, lease files are private and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Property manager/operator:** manages properties/tenants, dues/receipts, maintenance assignment/status and signed lease uploads/access.
- **Tenant:** views own dues/receipts/maintenance requests and own signed lease; may create maintenance requests and upload a signed lease if allowed. Cannot see other tenants/properties or change dues/receipts.
- **Worker/service:** generates scheduled dues and renders receipts; cannot mark payment received, change rent rules or access leases without authorization.
- **Anonymous/public:** no access to properties, tenants, dues, maintenance or leases.

### F1 — Track up to 20 properties and tenants

- **Actor:** Property manager.
- **Input:** property label/address, tenant contact, lease start/end, monthly rent/due day and active status.
- **Output:** saved property/tenancy with a tenant-scoped record.
- **Validation:** required fields/lengths, at most 20 active properties, valid dates/rent in minor units and one active tenancy per property unless approved.
- **Empty state:** no properties shows a create action and no dues.
- **Error state:** invalid dates/rent/duplicate active tenancy preserves safe values and shows field errors.
- **Permission failure:** tenant cannot create/edit property or view another tenant; anonymous/cross-business access is denied.

### F2 — Generate monthly dues and receipt records

- **Actor:** worker generates dues; property manager records/reconciles manual payment and issues receipt.
- **Input:** active tenancy, rent/due day, approved late-fee rule, period and manual payment reference/amount/date.
- **Output:** `RentDue` in `due`, then `paid_or_overdue`/`reconciled`, and a `Receipt` with number/amount/period.
- **Validation:** one due per tenancy + period; money in minor units with approved rounding; receipt amount matches the approved allocation; duplicate payment references are rejected.
- **Empty state:** no active tenancies means no dues and a clear empty state.
- **Error state:** duplicate due/receipt or invalid payment leaves the prior state unchanged and shows a retryable error.
- **Permission failure:** worker cannot mark paid/reconcile; tenant cannot create/alter dues/receipts; cross-tenant access is denied.

### F3 — Log maintenance requests with status

- **Actor:** Tenant creates; property manager assigns/updates; worker records reminders if approved.
- **Input:** property/tenancy, category, description, optional photo and status/assignment/notes.
- **Output:** `MaintenanceRequest` with status history and assignee.
- **Validation:** category/description/photo limits; status transitions follow the approved set; tenant can only use own tenancy.
- **Empty state:** no requests shows an empty list and a create action for the tenant.
- **Error state:** invalid photo/status or failed save preserves safe fields and shows a retryable error.
- **Permission failure:** tenant cannot assign/close or view another tenant's requests; cross-business access is denied.

### F4 — Upload and control signed lease PDFs

- **Actor:** Property manager or permitted tenant uploads; property manager controls access.
- **Input:** tenancy, signed lease PDF, optional label/version and access action.
- **Output:** private `LeaseDocument` with file metadata, uploader/timestamp and authorized tenant/manager access.
- **Validation:** PDF-only type/size/page limits, tenancy scope and malware/file checks as approved; no Aadhaar or identity-document fields are requested.
- **Empty state:** no lease shows an upload action and no public link.
- **Error state:** invalid/oversize/failed upload leaves no partial document and shows a retryable error.
- **Permission failure:** anonymous/other tenant/cross-business access is denied; worker cannot publish or share the lease publicly.

### State and action rules

`due → reminded → paid_or_overdue → reconciled`

- Scheduled due generation: creates `due` once per tenancy + period; a duplicate period does not create another due.
- Approved reminder event: `due → reminded`; reminder failure leaves `due` and visible retry state.
- Manual payment recording: `due|reminded → paid_or_overdue`; overdue is derived from due date and approved rule, not a fake payment.
- Operator reconciliation: `paid_or_overdue → reconciled` with receipt and actor/timestamp; corrections use a reversal/adjustment, not deletion.
- Lease upload/access is independent of rent state; no lease action marks rent paid or creates an eSign claim.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| RE-01 | Rent/due day/late-fee/receipt numbering and manual reconciliation/adjustment rules | Client property manager | **Open — blocker** | Blocks F2 and M1 |
| RE-02 | Property/tenancy limits, lease dates and tenant role/permissions | Client property manager | **Open — blocker** | Blocks F1/F2/F3 |
| RE-03 | Maintenance categories, assignment, statuses and photo limits | Client property manager | **Open — blocker** | Blocks F3 |
| RE-04 | Signed-lease PDF type/size/page limits, access, retention and who may upload | Client property manager | **Open — blocker** | Blocks F4 |
| RE-05 | Reminder channel/schedule/approval, if any, and overdue wording | Client property manager | **Open — blocker** | Blocks F2 reminder behavior |
| RE-06 | Aadhaar prohibition and other identity-data handling | Client property manager | **Resolved for this pilot** | No Aadhaar/identity-document storage; written in PRD/SCOPE/architecture |
| RE-07 | Request wording re-scoped from UPI AutoPay/e-rent agreement to manual dues/receipts + signed-lease upload at ₹33,500 | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Written in PRD/SCOPE/request; AutoPay/eSign later |
| RE-08 | Named acceptance signatory and representative property/tenant/lease fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| RE-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved rent, tenancy, maintenance, lease, reminder and acceptance-owner items must be closed before a development prompt is treated as build-ready.
