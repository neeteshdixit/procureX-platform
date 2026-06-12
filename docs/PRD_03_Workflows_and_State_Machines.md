# ProcureX PRD — Part 3: Workflows, State Machines & Lifecycles

---

# 17. Procurement Workflow

The complete procurement flow consists of 13 sequential stages. Each stage has a responsible role and clear entry/exit criteria.

| Stage | Name                 | Responsible Role    | Input                          | Output                       |
| ----- | -------------------- | ------------------- | ------------------------------ | ---------------------------- |
| 1     | Requirement Request  | Employee            | Business need                  | Draft/Submitted Request      |
| 2     | Approval             | Manager             | Submitted Request              | Approved/Rejected Request    |
| 3     | RFQ Creation         | Procurement Officer | Approved Request               | Open RFQ                     |
| 4     | Vendor Invitation    | Procurement Officer | Open RFQ + Vendor List         | Invited Vendors              |
| 5     | Vendor Quotation     | Vendor              | RFQ Details                    | Submitted Quotation          |
| 6     | Vendor Selection     | Procurement Officer | Quotation Comparison           | Selected Vendor              |
| 7     | Purchase Order       | System (Auto)       | Selected Quotation             | Generated PO                 |
| 8     | Contract Creation    | Procurement Officer | Purchase Order                 | Active Contract              |
| 9     | Work Delivery        | Procurement Officer | Contract + Vendor Confirmation | Delivered Contract           |
| 10    | Invoice Submission   | Vendor              | Delivered Contract             | Submitted Invoice            |
| 11    | Invoice Verification | Finance Officer     | Submitted Invoice + PO         | Verified/Rejected Invoice    |
| 12    | Payment Processing   | Finance Officer     | Verified Invoice               | Completed Payment            |
| 13    | Completion           | System (Auto)       | Completed Payment              | Closed Request               |

---

# 18. Detailed Workflow Explanation

### Stage 1: Requirement Request

**Who:** Employee (Requester)

**What Happens:**
1. Employee logs into ProcureX and navigates to "Create Request"
2. Fills in a form with: Title, Description, Category (dropdown), Estimated Budget, Required Date, Priority (LOW/MEDIUM/HIGH/URGENT)
3. Clicks "Save as Draft" — request is saved but NOT submitted
4. Employee can edit the draft as many times as needed
5. When ready, clicks "Submit for Approval" — status changes from DRAFT to SUBMITTED
6. The request is now visible to the Manager for approval

**Example:** Rajesh (Marketing Executive) needs a website for a product launch. He creates a request titled "Product Launch Website Development" with an estimated budget of ₹5,00,000, priority HIGH, and required date of 3 months from now.

---

### Stage 2: Approval

**Who:** Manager (Approver)

**What Happens:**
1. Manager sees a notification/badge showing pending approvals count
2. Opens the "Pending Approvals" screen — sees all SUBMITTED requests
3. Clicks on a request to view full details
4. Makes a decision:
   - **Approve:** Clicks "Approve" with an optional comment (e.g., "Approved. Keep budget under 5L."). Status → APPROVED
   - **Reject:** Clicks "Reject" with a mandatory comment (e.g., "Budget too high. Revise to 3L."). Status → REJECTED
5. If rejected, the employee can edit and resubmit

**Business Logic:**
- Only requests in SUBMITTED status can be approved/rejected
- The approver's ID and timestamp are recorded
- Rejection requires a comment so the employee knows why

---

### Stage 3: RFQ Creation

**Who:** Procurement Officer

**What Happens:**
1. Procurement Officer sees APPROVED requests in their dashboard
2. Selects a request and clicks "Create RFQ"
3. Fills in RFQ details: Title (auto-filled from request), Description, Submission Deadline, Terms & Conditions
4. RFQ is created in DRAFT status
5. Request status updates to IN_RFQ

---

### Stage 4: Vendor Invitation

**Who:** Procurement Officer

**What Happens:**
1. Procurement Officer opens the RFQ and clicks "Invite Vendors"
2. Sees a searchable list of registered vendors filtered by category
3. Selects 3-5 vendors and sends invitations
4. Each invited vendor gets a notification in their portal
5. RFQ status changes to OPEN once at least one vendor is invited

---

### Stage 5: Vendor Quotation

**Who:** Vendor

**What Happens:**
1. Vendor logs in and sees "New RFQ" notification
2. Opens the RFQ, reads requirements and terms
3. Clicks "Submit Quotation"
4. Fills in: Quoted Amount, Delivery Timeline (days), Payment Terms, Technical Approach/Description
5. Submits the quotation — status is SUBMITTED
6. Vendor can update their quotation before the deadline

---

### Stage 6: Vendor Selection

**Who:** Procurement Officer

**What Happens:**
1. After the RFQ deadline passes, Procurement Officer closes the RFQ (status → CLOSED)
2. Opens the "Compare Quotations" view — a side-by-side comparison matrix
3. Compares vendors on: Price, Timeline, Terms, Past Performance
4. Selects the winning vendor — that quotation status → SELECTED, others → REJECTED
5. Request status updates to VENDOR_SELECTED

---

### Stage 7: Purchase Order

**Who:** System (Auto-generated)

**What Happens:**
1. When a vendor is selected, the system automatically generates a Purchase Order
2. PO contains: Auto-generated PO Number (PO-YYYYMMDD-XXXX), Vendor details, Amount (from selected quotation), Terms, Expected Delivery Date
3. PO status is ISSUED
4. Request status updates to PO_ISSUED

---

### Stage 8-9: Contract Creation & Delivery

**Who:** Procurement Officer

**What Happens:**
1. Procurement Officer creates a contract linked to the PO
2. Contract includes: Start Date, End Date, Deliverables, Terms, Penalties for Late Delivery
3. Contract status → ACTIVE, Request status → CONTRACTED
4. When the vendor completes the work, Procurement Officer confirms delivery
5. Contract status → DELIVERED, Request status → DELIVERED

---

### Stage 10-12: Invoice, Verification & Payment

**Who:** Vendor → Finance Officer

**What Happens:**
1. Vendor submits an invoice against the delivered contract (Invoice status → SUBMITTED)
2. Finance Officer reviews the invoice, cross-references with PO amount
3. If valid: Invoice status → VERIFIED; if invalid: → REJECTED (vendor resubmits)
4. Finance Officer processes payment: enters Payment Method, Reference Number, Payment Date
5. Payment status → COMPLETED
6. Request status → PAID → CLOSED

---

# 19. State Machine Design

> [!NOTE]
> Each entity in ProcureX follows a **finite state machine** pattern. An entity can only be in ONE state at a time, and transitions between states are triggered by specific actions performed by authorized roles. Invalid transitions are rejected by the system.

---

# 20. Lifecycle State Transitions

## Overview of All State Machines

```mermaid
graph LR
    subgraph "Entity State Machines"
        A[Request<br/>8 states] --> B[RFQ<br/>3 states]
        B --> C[Quotation<br/>3 states]
        C --> D[PurchaseOrder<br/>2 states]
        D --> E[Contract<br/>3 states]
        E --> F[Invoice<br/>3 states]
        F --> G[Payment<br/>2 states]
    end
```

---

# 21. Request Lifecycle

### States

| State           | Description                                           | Who Can See         |
| --------------- | ----------------------------------------------------- | ------------------- |
| DRAFT           | Created but not submitted. Editable by employee.      | Employee (creator)  |
| SUBMITTED       | Submitted for manager approval. Not editable.         | Employee, Manager   |
| APPROVED        | Manager approved. Ready for procurement action.       | Employee, Manager, Procurement |
| REJECTED        | Manager rejected. Employee can edit and resubmit.     | Employee, Manager   |
| IN_RFQ          | RFQ created for this request. Vendors being invited.  | Employee, Procurement |
| PO_ISSUED       | Vendor selected. PO generated.                        | Employee, Procurement, Vendor |
| CONTRACTED      | Contract created with vendor.                         | All stakeholders    |
| DELIVERED       | Work/goods delivered by vendor.                       | All stakeholders    |
| INVOICED        | Vendor submitted invoice.                             | Procurement, Finance, Vendor |
| PAID            | Finance processed payment.                            | All stakeholders    |
| CLOSED          | Lifecycle complete.                                   | All stakeholders    |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Employee creates request
    DRAFT --> SUBMITTED : Employee submits
    SUBMITTED --> APPROVED : Manager approves
    SUBMITTED --> REJECTED : Manager rejects
    REJECTED --> DRAFT : Employee edits & resubmits
    APPROVED --> IN_RFQ : Procurement creates RFQ
    IN_RFQ --> PO_ISSUED : Vendor selected, PO generated
    PO_ISSUED --> CONTRACTED : Contract created
    CONTRACTED --> DELIVERED : Work delivered
    DELIVERED --> INVOICED : Vendor submits invoice
    INVOICED --> PAID : Finance processes payment
    PAID --> CLOSED : System auto-closes
    CLOSED --> [*]
```

### Transition Table

| From      | To         | Trigger                       | Actor               | Validations                      |
| --------- | ---------- | ----------------------------- | -------------------- | -------------------------------- |
| —         | DRAFT      | Create request                | Employee             | Required fields present          |
| DRAFT     | SUBMITTED  | Submit request                | Employee (creator)   | All required fields filled       |
| SUBMITTED | APPROVED   | Approve request               | Manager              | Request in SUBMITTED status      |
| SUBMITTED | REJECTED   | Reject request                | Manager              | Comment is mandatory             |
| REJECTED  | DRAFT      | Edit for resubmission         | Employee (creator)   | —                                |
| APPROVED  | IN_RFQ     | Create RFQ                    | Procurement Officer  | Request in APPROVED status       |
| IN_RFQ    | PO_ISSUED  | Select vendor / generate PO   | Procurement / System | Quotation selected               |
| PO_ISSUED | CONTRACTED | Create contract               | Procurement Officer  | PO exists                        |
| CONTRACTED| DELIVERED  | Confirm delivery              | Procurement Officer  | Contract is ACTIVE               |
| DELIVERED | INVOICED   | Invoice submitted             | Vendor               | Contract is DELIVERED            |
| INVOICED  | PAID       | Payment processed             | Finance Officer      | Invoice VERIFIED                 |
| PAID      | CLOSED     | Auto-close after payment      | System               | Payment COMPLETED                |

---

# 22. RFQ Lifecycle

### States

| State  | Description                                           |
| ------ | ----------------------------------------------------- |
| DRAFT  | Created but no vendors invited yet                    |
| OPEN   | Vendors invited; accepting quotations                 |
| CLOSED | Deadline passed or manually closed; quotations locked |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Procurement creates RFQ
    DRAFT --> OPEN : Vendors invited
    OPEN --> CLOSED : Deadline passes or manual close
    CLOSED --> [*]
```

### Transition Table

| From  | To     | Trigger                     | Actor               | Validations                        |
| ----- | ------ | --------------------------- | -------------------- | ---------------------------------- |
| —     | DRAFT  | Create RFQ from request     | Procurement Officer  | Request in APPROVED status         |
| DRAFT | OPEN   | Invite vendors              | Procurement Officer  | At least 1 vendor invited          |
| OPEN  | CLOSED | Close RFQ / deadline passes | Procurement Officer  | At least 1 quotation received (recommended) |

---

# 23. Quotation Lifecycle

### States

| State    | Description                                         |
| -------- | --------------------------------------------------- |
| SUBMITTED| Vendor has submitted their bid                      |
| SELECTED | This quotation was chosen as the winner             |
| REJECTED | This quotation was not selected                     |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Vendor submits quotation
    SUBMITTED --> SELECTED : Procurement selects this vendor
    SUBMITTED --> REJECTED : Another vendor selected
    SELECTED --> [*]
    REJECTED --> [*]
```

---

# 24. Contract Lifecycle

### States

| State     | Description                                       |
| --------- | ------------------------------------------------- |
| ACTIVE    | Contract is active; work in progress              |
| DELIVERED | Work has been completed and confirmed              |
| TERMINATED| Contract ended prematurely (edge case)             |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Procurement creates contract
    ACTIVE --> DELIVERED : Work delivery confirmed
    ACTIVE --> TERMINATED : Contract terminated early
    DELIVERED --> [*]
    TERMINATED --> [*]
```

---

# 25. Invoice Lifecycle

### States

| State    | Description                                          |
| -------- | ---------------------------------------------------- |
| SUBMITTED| Vendor submitted invoice                             |
| VERIFIED | Finance officer verified against PO/contract         |
| REJECTED | Finance officer rejected (discrepancy found)         |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Vendor submits invoice
    SUBMITTED --> VERIFIED : Finance verifies
    SUBMITTED --> REJECTED : Finance rejects
    REJECTED --> SUBMITTED : Vendor resubmits corrected invoice
    VERIFIED --> [*]
```

---

# 26. Payment Lifecycle

### States

| State     | Description                                     |
| --------- | ----------------------------------------------- |
| PENDING   | Payment initiated but not completed             |
| COMPLETED | Payment processed and confirmed                 |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING : Payment initiated for verified invoice
    PENDING --> COMPLETED : Finance confirms payment
    COMPLETED --> [*]
```
