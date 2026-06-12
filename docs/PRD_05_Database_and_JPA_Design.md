# ProcureX PRD — Part 5: Database Design & JPA Entities

---

# Database Design

## Table 1: `users`

**Purpose:** Stores all system users — employees, managers, procurement officers, finance officers, admins, and vendor-linked accounts.

| Column       | Data Type        | Constraints                     | Description                    |
| ------------ | ---------------- | ------------------------------- | ------------------------------ |
| id           | BIGSERIAL        | PRIMARY KEY                     | Auto-generated unique ID       |
| email        | VARCHAR(255)     | NOT NULL, UNIQUE                | Login identifier               |
| password     | VARCHAR(255)     | NOT NULL                        | BCrypt hashed password         |
| full_name    | VARCHAR(255)     | NOT NULL                        | User's display name            |
| phone        | VARCHAR(20)      | NULLABLE                        | Contact number                 |
| department   | VARCHAR(100)     | NULLABLE                        | Department (for internal users)|
| is_active    | BOOLEAN          | NOT NULL, DEFAULT TRUE          | Soft-delete flag               |
| created_at   | TIMESTAMP        | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Record creation time       |
| updated_at   | TIMESTAMP        | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last update time           |

**Indexes:** `idx_users_email` on `email`

---

## Table 2: `roles`

**Purpose:** Lookup table for system roles. Pre-seeded with 6 roles.

| Column | Data Type    | Constraints        | Description              |
| ------ | ------------ | ------------------ | ------------------------ |
| id     | BIGSERIAL    | PRIMARY KEY        | Auto-generated unique ID |
| name   | VARCHAR(50)  | NOT NULL, UNIQUE   | Role name (enum value)   |

**Seed Data:**

| id | name                |
| -- | ------------------- |
| 1  | ADMIN               |
| 2  | EMPLOYEE            |
| 3  | MANAGER             |
| 4  | PROCUREMENT_OFFICER |
| 5  | VENDOR              |
| 6  | FINANCE_OFFICER     |

---

## Table 3: `user_roles`

**Purpose:** Many-to-many join table between users and roles.

| Column  | Data Type | Constraints                          | Description |
| ------- | --------- | ------------------------------------ | ----------- |
| user_id | BIGINT    | NOT NULL, FK → users(id)             | User ref    |
| role_id | BIGINT    | NOT NULL, FK → roles(id)             | Role ref    |

**Constraints:** `PRIMARY KEY (user_id, role_id)`

---

## Table 4: `vendors`

**Purpose:** Stores vendor company information. Each vendor has a linked user account.

| Column         | Data Type    | Constraints                        | Description                    |
| -------------- | ------------ | ---------------------------------- | ------------------------------ |
| id             | BIGSERIAL    | PRIMARY KEY                        | Auto-generated unique ID       |
| company_name   | VARCHAR(255) | NOT NULL                           | Vendor's company name          |
| contact_person | VARCHAR(255) | NOT NULL                           | Primary contact name           |
| email          | VARCHAR(255) | NOT NULL, UNIQUE                   | Vendor contact email           |
| phone          | VARCHAR(20)  | NULLABLE                           | Contact phone                  |
| address        | TEXT         | NULLABLE                           | Business address               |
| category       | VARCHAR(100) | NOT NULL                           | Service category               |
| user_id        | BIGINT       | NOT NULL, FK → users(id), UNIQUE   | Linked user account            |
| is_active      | BOOLEAN      | NOT NULL, DEFAULT TRUE             | Soft-delete flag               |
| created_at     | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP| Record creation time           |
| updated_at     | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP| Last update time               |

**Relationships:** One-to-One with `users` (each vendor has exactly one user account)

---

## Table 5: `purchase_requests`

**Purpose:** Core table — tracks every procurement request through its lifecycle.

| Column           | Data Type      | Constraints                          | Description                    |
| ---------------- | -------------- | ------------------------------------ | ------------------------------ |
| id               | BIGSERIAL      | PRIMARY KEY                          | Auto-generated unique ID       |
| title            | VARCHAR(255)   | NOT NULL                             | Short request title            |
| description      | TEXT           | NOT NULL                             | Detailed requirement           |
| category         | VARCHAR(100)   | NOT NULL                             | Request category               |
| estimated_budget | DECIMAL(15,2)  | NOT NULL                             | Estimated cost in INR          |
| priority         | VARCHAR(20)    | NOT NULL                             | LOW, MEDIUM, HIGH, URGENT      |
| required_date    | DATE           | NOT NULL                             | When the item/service is needed|
| status           | VARCHAR(30)    | NOT NULL, DEFAULT 'DRAFT'            | Current lifecycle state        |
| requester_id     | BIGINT         | NOT NULL, FK → users(id)             | Employee who created request   |
| approver_id      | BIGINT         | NULLABLE, FK → users(id)             | Manager who approved/rejected  |
| rejection_reason | TEXT           | NULLABLE                             | Reason for rejection           |
| approved_at      | TIMESTAMP      | NULLABLE                             | When approved/rejected         |
| created_at       | TIMESTAMP      | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Record creation time           |
| updated_at       | TIMESTAMP      | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Last update time               |

**Valid `status` values:** `DRAFT`, `SUBMITTED`, `APPROVED`, `REJECTED`, `IN_RFQ`, `PO_ISSUED`, `CONTRACTED`, `DELIVERED`, `INVOICED`, `PAID`, `CLOSED`

**Indexes:** `idx_pr_status` on `status`, `idx_pr_requester` on `requester_id`

---

## Table 6: `request_comments`

**Purpose:** Threaded comments on purchase requests.

| Column     | Data Type | Constraints                          | Description            |
| ---------- | --------- | ------------------------------------ | ---------------------- |
| id         | BIGSERIAL | PRIMARY KEY                          | Auto-generated ID      |
| content    | TEXT      | NOT NULL                             | Comment text           |
| request_id | BIGINT    | NOT NULL, FK → purchase_requests(id) | Parent request         |
| user_id    | BIGINT    | NOT NULL, FK → users(id)             | Comment author         |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | When comment was posted|

---

## Table 7: `rfqs`

**Purpose:** Request for Quotation — sent to vendors for competitive bidding.

| Column      | Data Type    | Constraints                          | Description                |
| ----------- | ------------ | ------------------------------------ | -------------------------- |
| id          | BIGSERIAL    | PRIMARY KEY                          | Auto-generated ID          |
| title       | VARCHAR(255) | NOT NULL                             | RFQ title                  |
| description | TEXT         | NOT NULL                             | Detailed requirements      |
| deadline    | TIMESTAMP    | NOT NULL                             | Quotation submission deadline |
| terms       | TEXT         | NULLABLE                             | Terms and conditions       |
| status      | VARCHAR(20)  | NOT NULL, DEFAULT 'DRAFT'            | DRAFT, OPEN, CLOSED        |
| request_id  | BIGINT       | NOT NULL, FK → purchase_requests(id), UNIQUE | Linked purchase request |
| created_by  | BIGINT       | NOT NULL, FK → users(id)             | Procurement officer        |
| created_at  | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Record creation time       |
| updated_at  | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Last update time           |

---

## Table 8: `vendor_invitations`

**Purpose:** Tracks which vendors are invited to which RFQs.

| Column    | Data Type    | Constraints                     | Description            |
| --------- | ------------ | ------------------------------- | ---------------------- |
| id        | BIGSERIAL    | PRIMARY KEY                     | Auto-generated ID      |
| rfq_id    | BIGINT       | NOT NULL, FK → rfqs(id)         | RFQ being invited to   |
| vendor_id | BIGINT       | NOT NULL, FK → vendors(id)      | Vendor being invited   |
| invited_at| TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP | When invitation sent |

**Constraints:** `UNIQUE (rfq_id, vendor_id)` — a vendor can only be invited once per RFQ.

---

## Table 9: `quotations`

**Purpose:** Vendor bids submitted in response to RFQs.

| Column        | Data Type     | Constraints                   | Description              |
| ------------- | ------------- | ----------------------------- | ------------------------ |
| id            | BIGSERIAL     | PRIMARY KEY                   | Auto-generated ID        |
| amount        | DECIMAL(15,2) | NOT NULL                      | Quoted price in INR      |
| delivery_days | INTEGER       | NOT NULL                      | Proposed delivery timeline |
| terms         | TEXT          | NULLABLE                      | Payment/delivery terms   |
| description   | TEXT          | NULLABLE                      | Technical approach       |
| status        | VARCHAR(20)   | NOT NULL, DEFAULT 'SUBMITTED' | SUBMITTED, SELECTED, REJECTED |
| rfq_id        | BIGINT        | NOT NULL, FK → rfqs(id)       | Parent RFQ               |
| vendor_id     | BIGINT        | NOT NULL, FK → vendors(id)    | Submitting vendor        |
| submitted_at  | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | When submitted      |
| updated_at    | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last update          |

**Constraints:** `UNIQUE (rfq_id, vendor_id)` — one quotation per vendor per RFQ.

---

## Table 10: `purchase_orders`

**Purpose:** Formal purchase orders generated when a vendor is selected.

| Column       | Data Type     | Constraints                          | Description               |
| ------------ | ------------- | ------------------------------------ | ------------------------- |
| id           | BIGSERIAL     | PRIMARY KEY                          | Auto-generated ID         |
| po_number    | VARCHAR(50)   | NOT NULL, UNIQUE                     | Format: PO-YYYYMMDD-XXXX |
| amount       | DECIMAL(15,2) | NOT NULL                             | PO amount from quotation  |
| delivery_date| DATE          | NOT NULL                             | Expected delivery date    |
| terms        | TEXT          | NULLABLE                             | PO terms                  |
| status       | VARCHAR(20)   | NOT NULL, DEFAULT 'ISSUED'           | ISSUED, COMPLETED         |
| quotation_id | BIGINT        | NOT NULL, FK → quotations(id), UNIQUE| Source quotation          |
| vendor_id    | BIGINT        | NOT NULL, FK → vendors(id)           | Awarded vendor            |
| request_id   | BIGINT        | NOT NULL, FK → purchase_requests(id) | Parent request            |
| created_by   | BIGINT        | NOT NULL, FK → users(id)             | Who generated the PO      |
| created_at   | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Record creation time      |

---

## Table 11: `contracts`

**Purpose:** Formal agreements between the organization and the selected vendor.

| Column       | Data Type    | Constraints                          | Description           |
| ------------ | ------------ | ------------------------------------ | --------------------- |
| id           | BIGSERIAL    | PRIMARY KEY                          | Auto-generated ID     |
| start_date   | DATE         | NOT NULL                             | Contract start        |
| end_date     | DATE         | NOT NULL                             | Contract end          |
| deliverables | TEXT         | NOT NULL                             | What vendor must deliver |
| terms        | TEXT         | NULLABLE                             | Contract terms        |
| penalties    | TEXT         | NULLABLE                             | Late delivery penalties|
| status       | VARCHAR(20)  | NOT NULL, DEFAULT 'ACTIVE'           | ACTIVE, DELIVERED, TERMINATED |
| po_id        | BIGINT       | NOT NULL, FK → purchase_orders(id), UNIQUE | Linked PO       |
| vendor_id    | BIGINT       | NOT NULL, FK → vendors(id)           | Contracted vendor     |
| created_by   | BIGINT       | NOT NULL, FK → users(id)             | Who created contract  |
| created_at   | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Record creation time  |
| updated_at   | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | Last update time      |

---

## Table 12: `invoices`

**Purpose:** Invoices submitted by vendors for payment.

| Column         | Data Type     | Constraints                       | Description             |
| -------------- | ------------- | --------------------------------- | ----------------------- |
| id             | BIGSERIAL     | PRIMARY KEY                       | Auto-generated ID       |
| invoice_number | VARCHAR(100)  | NOT NULL, UNIQUE                  | Vendor's invoice number |
| amount         | DECIMAL(15,2) | NOT NULL                          | Invoice amount in INR   |
| invoice_date   | DATE          | NOT NULL                          | Date on invoice         |
| description    | TEXT          | NULLABLE                          | Invoice description     |
| status         | VARCHAR(20)   | NOT NULL, DEFAULT 'SUBMITTED'     | SUBMITTED, VERIFIED, REJECTED |
| rejection_reason | TEXT        | NULLABLE                          | Why rejected            |
| contract_id    | BIGINT        | NOT NULL, FK → contracts(id)      | Linked contract         |
| vendor_id      | BIGINT        | NOT NULL, FK → vendors(id)        | Submitting vendor       |
| verified_by    | BIGINT        | NULLABLE, FK → users(id)          | Finance officer         |
| submitted_at   | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | When submitted        |
| updated_at     | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last update           |

---

## Table 13: `payments`

**Purpose:** Payment records for verified invoices.

| Column           | Data Type     | Constraints                       | Description              |
| ---------------- | ------------- | --------------------------------- | ------------------------ |
| id               | BIGSERIAL     | PRIMARY KEY                       | Auto-generated ID        |
| amount           | DECIMAL(15,2) | NOT NULL                          | Payment amount in INR    |
| payment_date     | DATE          | NOT NULL                          | Date payment was made    |
| payment_method   | VARCHAR(50)   | NOT NULL                          | BANK_TRANSFER, CHEQUE, UPI |
| reference_number | VARCHAR(100)  | NOT NULL                          | Bank reference / UTR     |
| status           | VARCHAR(20)   | NOT NULL, DEFAULT 'PENDING'       | PENDING, COMPLETED       |
| invoice_id       | BIGINT        | NOT NULL, FK → invoices(id), UNIQUE | Linked invoice         |
| processed_by     | BIGINT        | NOT NULL, FK → users(id)          | Finance officer          |
| created_at       | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Record creation time   |
| updated_at       | TIMESTAMP     | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last update            |

---

## Table 14: `notifications`

**Purpose:** In-app notifications for status changes and important events.

| Column    | Data Type    | Constraints                          | Description           |
| --------- | ------------ | ------------------------------------ | --------------------- |
| id        | BIGSERIAL    | PRIMARY KEY                          | Auto-generated ID     |
| message   | TEXT         | NOT NULL                             | Notification text     |
| type      | VARCHAR(50)  | NOT NULL                             | Notification category |
| is_read   | BOOLEAN      | NOT NULL, DEFAULT FALSE              | Read status           |
| user_id   | BIGINT       | NOT NULL, FK → users(id)             | Recipient user        |
| entity_type | VARCHAR(50)| NULLABLE                             | Related entity type   |
| entity_id | BIGINT       | NULLABLE                             | Related entity ID     |
| created_at| TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | When created          |

**Indexes:** `idx_notif_user_unread` on `(user_id, is_read)`

---

## Table 15: `audit_logs`

**Purpose:** Immutable audit trail of all system actions.

| Column      | Data Type    | Constraints                          | Description                |
| ----------- | ------------ | ------------------------------------ | -------------------------- |
| id          | BIGSERIAL    | PRIMARY KEY                          | Auto-generated ID          |
| action      | VARCHAR(50)  | NOT NULL                             | CREATE, UPDATE, DELETE, STATUS_CHANGE |
| entity_type | VARCHAR(50)  | NOT NULL                             | e.g., PURCHASE_REQUEST, RFQ |
| entity_id   | BIGINT       | NOT NULL                             | ID of affected entity      |
| old_value   | TEXT         | NULLABLE                             | JSON of old field values   |
| new_value   | TEXT         | NULLABLE                             | JSON of new field values   |
| user_id     | BIGINT       | NOT NULL, FK → users(id)             | Who performed the action   |
| ip_address  | VARCHAR(50)  | NULLABLE                             | Client IP address          |
| created_at  | TIMESTAMP    | NOT NULL, DEFAULT CURRENT_TIMESTAMP  | When action occurred       |

**Indexes:** `idx_audit_entity` on `(entity_type, entity_id)`, `idx_audit_user` on `user_id`, `idx_audit_date` on `created_at`

> [!IMPORTANT]
> Audit logs are **INSERT-ONLY**. No UPDATE or DELETE operations are permitted on this table. This ensures tamper-proof audit compliance.

---

# JPA Entity Design

## Entity List & Relationships

| Entity            | Table              | Key Relationships                                              |
| ----------------- | ------------------ | -------------------------------------------------------------- |
| User              | users              | ManyToMany → Role; OneToMany → PurchaseRequest, Comment        |
| Role              | roles              | ManyToMany → User                                              |
| Vendor            | vendors            | OneToOne → User; OneToMany → Quotation, Invoice, PO, Contract |
| PurchaseRequest   | purchase_requests  | ManyToOne → User (requester, approver); OneToOne → RFQ         |
| RequestComment    | request_comments   | ManyToOne → PurchaseRequest, User                              |
| Rfq               | rfqs               | ManyToOne → PurchaseRequest, User; OneToMany → VendorInvitation, Quotation |
| VendorInvitation  | vendor_invitations | ManyToOne → Rfq, Vendor                                       |
| Quotation         | quotations         | ManyToOne → Rfq, Vendor; OneToOne → PurchaseOrder              |
| PurchaseOrder     | purchase_orders    | ManyToOne → Quotation, Vendor, PurchaseRequest; OneToOne → Contract |
| Contract          | contracts          | ManyToOne → PurchaseOrder, Vendor; OneToMany → Invoice         |
| Invoice           | invoices           | ManyToOne → Contract, Vendor; OneToOne → Payment               |
| Payment           | payments           | ManyToOne → Invoice, User (processedBy)                        |
| Notification      | notifications      | ManyToOne → User                                               |
| AuditLog          | audit_logs         | ManyToOne → User                                               |

## Enum Definitions

```java
public enum RequestStatus {
    DRAFT, SUBMITTED, APPROVED, REJECTED, IN_RFQ,
    PO_ISSUED, CONTRACTED, DELIVERED, INVOICED, PAID, CLOSED
}

public enum Priority {
    LOW, MEDIUM, HIGH, URGENT
}

public enum RfqStatus {
    DRAFT, OPEN, CLOSED
}

public enum QuotationStatus {
    SUBMITTED, SELECTED, REJECTED
}

public enum PurchaseOrderStatus {
    ISSUED, COMPLETED
}

public enum ContractStatus {
    ACTIVE, DELIVERED, TERMINATED
}

public enum InvoiceStatus {
    SUBMITTED, VERIFIED, REJECTED
}

public enum PaymentStatus {
    PENDING, COMPLETED
}

public enum PaymentMethod {
    BANK_TRANSFER, CHEQUE, UPI, CASH
}

public enum AuditAction {
    CREATE, UPDATE, DELETE, STATUS_CHANGE
}

public enum NotificationType {
    REQUEST_SUBMITTED, REQUEST_APPROVED, REQUEST_REJECTED,
    RFQ_CREATED, RFQ_INVITATION, QUOTATION_RECEIVED,
    VENDOR_SELECTED, PO_GENERATED, CONTRACT_CREATED,
    DELIVERY_CONFIRMED, INVOICE_SUBMITTED, INVOICE_VERIFIED,
    INVOICE_REJECTED, PAYMENT_PROCESSED
}
```

## Key JPA Annotations Summary

| Relationship                  | Annotation                                           | Fetch   |
| ----------------------------- | ---------------------------------------------------- | ------- |
| User ↔ Role                   | `@ManyToMany` with `@JoinTable("user_roles")`        | EAGER   |
| Vendor → User                 | `@OneToOne` with `@JoinColumn("user_id")`            | EAGER   |
| PurchaseRequest → User        | `@ManyToOne` with `@JoinColumn("requester_id")`      | LAZY    |
| PurchaseRequest → User        | `@ManyToOne` with `@JoinColumn("approver_id")`       | LAZY    |
| RFQ → PurchaseRequest         | `@OneToOne` with `@JoinColumn("request_id")`         | LAZY    |
| RFQ ← Quotation               | `@OneToMany(mappedBy = "rfq")`                       | LAZY    |
| Quotation → Vendor            | `@ManyToOne` with `@JoinColumn("vendor_id")`         | LAZY    |
| PurchaseOrder → Quotation     | `@OneToOne` with `@JoinColumn("quotation_id")`       | LAZY    |
| Contract → PurchaseOrder      | `@OneToOne` with `@JoinColumn("po_id")`              | LAZY    |
| Invoice → Contract            | `@ManyToOne` with `@JoinColumn("contract_id")`       | LAZY    |
| Payment → Invoice             | `@OneToOne` with `@JoinColumn("invoice_id")`         | LAZY    |
