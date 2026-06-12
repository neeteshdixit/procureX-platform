# ProcureX PRD — Part 2: Requirements, User Stories & Business Rules

---

# 12. Functional Requirements

## FR-01: Authentication & Authorization

| ID       | Requirement                                                                 | Priority |
| -------- | --------------------------------------------------------------------------- | -------- |
| FR-01-01 | System shall allow users to register with email, password, name, and phone  | P0       |
| FR-01-02 | System shall authenticate users via email and password, returning a JWT     | P0       |
| FR-01-03 | JWT shall contain user ID, email, and roles; expire after 24 hours          | P0       |
| FR-01-04 | System shall validate JWT on every protected API request                    | P0       |
| FR-01-05 | System shall enforce role-based access on every endpoint                    | P0       |
| FR-01-06 | System shall return 401 for invalid/expired tokens, 403 for insufficient roles | P0   |
| FR-01-07 | Passwords shall be hashed using BCrypt before storage                       | P0       |

## FR-02: User Management

| ID       | Requirement                                                        | Priority |
| -------- | ------------------------------------------------------------------ | -------- |
| FR-02-01 | Admin shall create users with name, email, password, phone, department | P0   |
| FR-02-02 | Admin shall assign one or more roles to any user                   | P0       |
| FR-02-03 | Admin shall view a paginated list of all users                     | P0       |
| FR-02-04 | Admin shall activate/deactivate user accounts                      | P0       |
| FR-02-05 | Admin shall update user details (name, phone, department, roles)   | P0       |
| FR-02-06 | Users shall update their own profile (name, phone, password)       | P1       |

## FR-03: Vendor Management

| ID       | Requirement                                                              | Priority |
| -------- | ------------------------------------------------------------------------ | -------- |
| FR-03-01 | Procurement Officer shall register vendors with company name, contact person, email, phone, address, category | P0 |
| FR-03-02 | System shall auto-create a VENDOR-role user account for each registered vendor | P0 |
| FR-03-03 | Procurement Officer shall view, search, and filter the vendor list       | P0       |
| FR-03-04 | Procurement Officer shall update vendor details                          | P0       |
| FR-03-05 | Procurement Officer shall deactivate vendors                             | P1       |
| FR-03-06 | Vendors shall view their own profile and update contact information      | P1       |

## FR-04: Purchase Request Management

| ID       | Requirement                                                                         | Priority |
| -------- | ----------------------------------------------------------------------------------- | -------- |
| FR-04-01 | Employee shall create a purchase request with: title, description, category, estimated budget, required date, priority | P0 |
| FR-04-02 | Request shall be created in DRAFT status                                            | P0       |
| FR-04-03 | Employee shall submit a DRAFT request (status → SUBMITTED)                          | P0       |
| FR-04-04 | Employee shall view list of their own requests with status filters                  | P0       |
| FR-04-05 | Employee shall view detailed status and history of their request                    | P0       |
| FR-04-06 | Employee shall add comments to their requests                                       | P1       |
| FR-04-07 | Manager shall view all SUBMITTED requests pending approval                          | P0       |
| FR-04-08 | Manager shall approve a request with optional comment (status → APPROVED)           | P0       |
| FR-04-09 | Manager shall reject a request with mandatory comment (status → REJECTED)           | P0       |
| FR-04-10 | Procurement Officer shall view all APPROVED requests                                | P0       |

## FR-05: RFQ Management

| ID       | Requirement                                                                    | Priority |
| -------- | ------------------------------------------------------------------------------ | -------- |
| FR-05-01 | Procurement Officer shall create an RFQ linked to an approved purchase request | P0       |
| FR-05-02 | RFQ shall include: title, description, submission deadline, terms & conditions | P0       |
| FR-05-03 | Procurement Officer shall invite one or more vendors to an RFQ                 | P0       |
| FR-05-04 | Invited vendors shall see the RFQ in their portal                              | P0       |
| FR-05-05 | Procurement Officer shall close an RFQ after the deadline (status → CLOSED)    | P0       |
| FR-05-06 | Procurement Officer shall view list of all RFQs with status filters            | P0       |
| FR-05-07 | Request status shall update to IN_RFQ when RFQ is created                      | P0       |

## FR-06: Quotation Management

| ID       | Requirement                                                                       | Priority |
| -------- | --------------------------------------------------------------------------------- | -------- |
| FR-06-01 | Vendor shall submit a quotation for an RFQ they are invited to                    | P0       |
| FR-06-02 | Quotation shall include: amount, currency, delivery timeline, terms, description  | P0       |
| FR-06-03 | Vendor shall update their quotation before the RFQ deadline                       | P1       |
| FR-06-04 | Procurement Officer shall view all quotations for an RFQ in a comparison matrix   | P0       |
| FR-06-05 | Procurement Officer shall select a winning quotation (status → SELECTED)          | P0       |
| FR-06-06 | Non-selected quotations shall be marked as REJECTED                               | P0       |

## FR-07: Purchase Order Management

| ID       | Requirement                                                                  | Priority |
| -------- | ---------------------------------------------------------------------------- | -------- |
| FR-07-01 | System shall auto-generate a PO when a vendor quotation is selected          | P0       |
| FR-07-02 | PO shall include: PO number, vendor, amount, terms, delivery date            | P0       |
| FR-07-03 | Procurement Officer shall view all POs with filters                          | P0       |
| FR-07-04 | Vendor shall view POs awarded to them                                        | P0       |
| FR-07-05 | Request status shall update to PO_ISSUED                                     | P0       |

## FR-08: Contract Management

| ID       | Requirement                                                                   | Priority |
| -------- | ----------------------------------------------------------------------------- | -------- |
| FR-08-01 | Procurement Officer shall create a contract linked to a PO                    | P0       |
| FR-08-02 | Contract shall include: start date, end date, terms, deliverables, penalties  | P0       |
| FR-08-03 | Procurement Officer shall mark a contract as DELIVERED upon work completion   | P0       |
| FR-08-04 | Vendor shall view contracts awarded to them                                   | P0       |
| FR-08-05 | Request status shall update to CONTRACTED then DELIVERED                      | P0       |

## FR-09: Invoice Management

| ID       | Requirement                                                                   | Priority |
| -------- | ----------------------------------------------------------------------------- | -------- |
| FR-09-01 | Vendor shall submit an invoice linked to a contract/PO                        | P0       |
| FR-09-02 | Invoice shall include: invoice number, amount, date, description              | P0       |
| FR-09-03 | Finance Officer shall view pending invoices for verification                  | P0       |
| FR-09-04 | Finance Officer shall verify an invoice (status → VERIFIED)                   | P0       |
| FR-09-05 | Finance Officer shall reject an invoice with reason (status → REJECTED)       | P0       |
| FR-09-06 | Request status shall update to INVOICED                                       | P0       |

## FR-10: Payment Processing

| ID       | Requirement                                                                  | Priority |
| -------- | ---------------------------------------------------------------------------- | -------- |
| FR-10-01 | Finance Officer shall process payment for a verified invoice                 | P0       |
| FR-10-02 | Payment shall include: amount, payment date, payment method, reference number| P0       |
| FR-10-03 | Payment status shall be tracked (PENDING → COMPLETED)                        | P0       |
| FR-10-04 | Vendor shall view payment status for their invoices                          | P0       |
| FR-10-05 | Request status shall update to PAID then CLOSED                              | P0       |

## FR-11: Dashboard & Analytics

| ID       | Requirement                                                        | Priority |
| -------- | ------------------------------------------------------------------ | -------- |
| FR-11-01 | Admin dashboard: total users, requests by status, system metrics   | P0       |
| FR-11-02 | Employee dashboard: my requests by status, recent activity         | P0       |
| FR-11-03 | Manager dashboard: pending approvals count, approved/rejected stats| P0       |
| FR-11-04 | Procurement dashboard: active RFQs, POs, pending actions           | P0       |
| FR-11-05 | Vendor dashboard: open RFQs, submitted quotations, active contracts, payment status | P0 |
| FR-11-06 | Finance dashboard: pending invoices, processed payments, spending summary | P0 |

## FR-12: Audit Logging

| ID       | Requirement                                                               | Priority |
| -------- | ------------------------------------------------------------------------- | -------- |
| FR-12-01 | System shall log every create, update, and delete operation                | P0       |
| FR-12-02 | Log entry shall include: user, action, entity type, entity ID, timestamp  | P0       |
| FR-12-03 | Log entry shall capture old and new values for updates                    | P1       |
| FR-12-04 | Admin shall view audit logs with filters (user, entity, date range)       | P0       |

## FR-13: Notifications (In-App)

| ID       | Requirement                                                        | Priority |
| -------- | ------------------------------------------------------------------ | -------- |
| FR-13-01 | System shall create in-app notifications for key status changes    | P1       |
| FR-13-02 | User shall view their unread notification count                    | P1       |
| FR-13-03 | User shall mark notifications as read                              | P1       |

---

# 13. Non-Functional Requirements

| ID     | Category       | Requirement                                                            | Target            |
| ------ | -------------- | ---------------------------------------------------------------------- | ------------------ |
| NFR-01 | Performance    | API response time for simple queries                                   | < 500ms            |
| NFR-02 | Performance    | Dashboard load time                                                    | < 2 seconds        |
| NFR-03 | Performance    | System shall handle 50 concurrent users                                | 50 users           |
| NFR-04 | Security       | All passwords hashed with BCrypt (strength 10+)                        | BCrypt             |
| NFR-05 | Security       | JWT tokens expire after 24 hours                                       | 24h expiry         |
| NFR-06 | Security       | All API endpoints protected except /auth/login and /auth/register      | 100% coverage      |
| NFR-07 | Security       | SQL injection prevention via parameterized queries (JPA)               | Zero vulnerabilities |
| NFR-08 | Security       | XSS prevention via React's built-in escaping                           | Zero vulnerabilities |
| NFR-09 | Usability      | Responsive design — works on 1024px+ screens                           | Desktop-first      |
| NFR-10 | Usability      | Consistent UI using Material UI component library                      | MUI v5             |
| NFR-11 | Reliability    | Database constraints enforce data integrity                            | FK, NOT NULL, UNIQUE |
| NFR-12 | Maintainability| Layered architecture (Controller → Service → Repository)               | Strict separation  |
| NFR-13 | Maintainability| DTO pattern — entities never exposed to API layer                      | 100% DTO coverage  |
| NFR-14 | Testability    | Unit test coverage for service layer                                   | > 60%              |
| NFR-15 | Documentation  | All APIs documented via Swagger/OpenAPI                                | 100% coverage      |

---

# 14. User Stories

## Authentication

| ID    | Story                                                                                                  | Role     |
| ----- | ------------------------------------------------------------------------------------------------------ | -------- |
| US-01 | As a **user**, I want to log in with my email and password so that I can access the system securely.   | All      |
| US-02 | As a **user**, I want to see my role-specific dashboard after login so that I see only relevant info.  | All      |
| US-03 | As a **user**, I want to log out so that my session is terminated securely.                            | All      |

## User Management

| ID    | Story                                                                                                          | Role  |
| ----- | -------------------------------------------------------------------------------------------------------------- | ----- |
| US-04 | As an **admin**, I want to create new users with roles so that people can access the system.                   | Admin |
| US-05 | As an **admin**, I want to view all users in a paginated table so that I can manage the user base.             | Admin |
| US-06 | As an **admin**, I want to deactivate a user so that they can no longer log in.                                | Admin |
| US-07 | As an **admin**, I want to assign/remove roles from a user so that their access is correct.                    | Admin |

## Purchase Requests

| ID    | Story                                                                                                              | Role     |
| ----- | ------------------------------------------------------------------------------------------------------------------ | -------- |
| US-08 | As an **employee**, I want to create a purchase request with title, description, budget, and priority so that my need is formally recorded. | Employee |
| US-09 | As an **employee**, I want to save a request as draft so that I can complete it later.                              | Employee |
| US-10 | As an **employee**, I want to submit my draft request for approval so that the procurement process begins.          | Employee |
| US-11 | As an **employee**, I want to view all my requests with their current status so that I can track progress.          | Employee |
| US-12 | As a **manager**, I want to see all pending requests in one view so that I can approve/reject efficiently.          | Manager  |
| US-13 | As a **manager**, I want to approve a request with an optional comment so that the process can proceed.             | Manager  |
| US-14 | As a **manager**, I want to reject a request with a mandatory comment so that the employee knows why.               | Manager  |

## RFQ & Quotations

| ID    | Story                                                                                                            | Role                |
| ----- | ---------------------------------------------------------------------------------------------------------------- | ------------------- |
| US-15 | As a **procurement officer**, I want to create an RFQ from an approved request so that vendors can be invited.   | Procurement Officer |
| US-16 | As a **procurement officer**, I want to invite specific vendors to an RFQ so that only qualified vendors respond. | Procurement Officer |
| US-17 | As a **vendor**, I want to see RFQs I am invited to so that I can decide whether to respond.                     | Vendor              |
| US-18 | As a **vendor**, I want to submit a quotation with price, timeline, and terms so that I can compete for the work.| Vendor              |
| US-19 | As a **procurement officer**, I want to compare all quotations for an RFQ side-by-side so that I can make an informed decision. | Procurement Officer |
| US-20 | As a **procurement officer**, I want to select a winning vendor so that a PO can be generated.                   | Procurement Officer |

## PO, Contract, Invoice, Payment

| ID    | Story                                                                                                           | Role            |
| ----- | --------------------------------------------------------------------------------------------------------------- | --------------- |
| US-21 | As a **procurement officer**, I want a PO to be auto-generated when I select a vendor.                          | Procurement     |
| US-22 | As a **procurement officer**, I want to create a contract linked to a PO with terms and deliverables.           | Procurement     |
| US-23 | As a **procurement officer**, I want to mark a contract as delivered when work is complete.                      | Procurement     |
| US-24 | As a **vendor**, I want to submit an invoice against my contract so that I can get paid.                        | Vendor          |
| US-25 | As a **finance officer**, I want to see pending invoices so that I can verify and process them.                  | Finance Officer |
| US-26 | As a **finance officer**, I want to verify an invoice against the PO amount so that we don't overpay.           | Finance Officer |
| US-27 | As a **finance officer**, I want to process a payment and record the transaction details.                       | Finance Officer |
| US-28 | As a **vendor**, I want to see my payment status so that I know when I'll receive money.                        | Vendor          |

## Dashboard & Reporting

| ID    | Story                                                                                              | Role  |
| ----- | -------------------------------------------------------------------------------------------------- | ----- |
| US-29 | As an **admin**, I want to view a system-wide dashboard with user counts, request stats, and activity. | Admin |
| US-30 | As a **procurement officer**, I want a dashboard showing active RFQs, POs, and pending actions.    | Procurement |
| US-31 | As a **finance officer**, I want a dashboard showing pending invoices and payment summaries.        | Finance |
| US-32 | As an **admin**, I want to view audit logs filtered by user, entity type, and date range.          | Admin |

---

# 15. Acceptance Criteria

## AC for US-01 (Login)

```
GIVEN a registered user with email "amit@company.com" and valid password
WHEN they POST /api/auth/login with correct credentials
THEN system returns 200 with JWT token, user ID, name, email, and roles
AND the JWT token is valid for 24 hours

GIVEN an unregistered email or wrong password
WHEN they POST /api/auth/login
THEN system returns 401 with message "Invalid email or password"

GIVEN a deactivated user
WHEN they POST /api/auth/login with correct credentials
THEN system returns 401 with message "Account is deactivated"
```

## AC for US-08 (Create Request)

```
GIVEN an authenticated EMPLOYEE
WHEN they POST /api/requests with title, description, category, budget, priority, requiredDate
THEN system creates a request in DRAFT status with the employee as requester
AND returns 201 with the created request details

GIVEN missing required fields (title, description, category)
WHEN they POST /api/requests
THEN system returns 400 with validation error messages for each missing field

GIVEN a non-EMPLOYEE role user
WHEN they POST /api/requests
THEN system returns 403 Forbidden
```

## AC for US-13 (Approve Request)

```
GIVEN an authenticated MANAGER
AND a request in SUBMITTED status
WHEN they PUT /api/requests/{id}/approve with optional comment
THEN system updates status to APPROVED, records approver and timestamp
AND returns 200 with updated request

GIVEN a request NOT in SUBMITTED status
WHEN manager tries to approve
THEN system returns 400 with "Request is not in SUBMITTED status"
```

## AC for US-18 (Submit Quotation)

```
GIVEN an authenticated VENDOR invited to an OPEN RFQ
WHEN they POST /api/rfqs/{rfqId}/quotations with amount, deliveryTimeline, terms
THEN system creates a quotation linked to the RFQ and vendor
AND returns 201

GIVEN a VENDOR not invited to the RFQ
WHEN they POST quotation
THEN system returns 403 "You are not invited to this RFQ"

GIVEN the RFQ deadline has passed or RFQ is CLOSED
WHEN vendor submits quotation
THEN system returns 400 "RFQ is no longer accepting quotations"
```

## AC for US-26 (Verify Invoice)

```
GIVEN a FINANCE_OFFICER and a SUBMITTED invoice
WHEN they PUT /api/invoices/{id}/verify
THEN system validates invoice amount ≤ PO amount
AND updates invoice status to VERIFIED
AND returns 200

GIVEN invoice amount > PO amount
WHEN finance officer verifies
THEN system returns 400 "Invoice amount exceeds PO amount"
```

---

# 16. Business Rules

| ID    | Rule                                                                                              |
| ----- | ------------------------------------------------------------------------------------------------- |
| BR-01 | A purchase request MUST be in SUBMITTED status before it can be approved or rejected.             |
| BR-02 | A rejected request CAN be resubmitted by the employee after editing.                              |
| BR-03 | An RFQ can ONLY be created from an APPROVED request.                                              |
| BR-04 | An RFQ MUST have at least one invited vendor before it can be published.                          |
| BR-05 | A vendor can ONLY submit a quotation for an RFQ they have been invited to.                        |
| BR-06 | A vendor can submit ONLY ONE quotation per RFQ (can update before deadline).                      |
| BR-07 | Quotations CANNOT be submitted after the RFQ deadline has passed.                                 |
| BR-08 | Vendor selection CANNOT happen until the RFQ is CLOSED.                                           |
| BR-09 | Only ONE vendor can be selected per RFQ.                                                          |
| BR-10 | A Purchase Order is auto-generated upon vendor selection.                                         |
| BR-11 | A contract MUST be linked to a Purchase Order.                                                    |
| BR-12 | An invoice can ONLY be submitted for a contract marked as DELIVERED.                              |
| BR-13 | Invoice amount MUST NOT exceed the PO amount.                                                     |
| BR-14 | Payment can ONLY be processed for a VERIFIED invoice.                                             |
| BR-15 | A payment amount MUST match the verified invoice amount.                                          |
| BR-16 | Once a payment is marked COMPLETED, the request lifecycle moves to CLOSED.                        |
| BR-17 | Every status change MUST be recorded in the audit log.                                            |
| BR-18 | Deactivated users CANNOT log in or perform any actions.                                           |
| BR-19 | Vendor users are auto-created when a vendor is registered. Vendor email MUST be unique.           |
| BR-20 | All monetary values are stored in INR (Indian Rupees) with 2 decimal precision.                   |
