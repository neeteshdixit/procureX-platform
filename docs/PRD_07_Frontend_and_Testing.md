# ProcureX PRD — Part 7: Frontend, Screens, Audit, Reporting, Error Handling & Testing

---

# Frontend Design

## Page List

| # | Page                    | Route                        | Roles                    |
|---|-------------------------|------------------------------|--------------------------|
| 1 | Login                   | `/login`                     | Public                   |
| 2 | Admin Dashboard         | `/dashboard`                 | ADMIN                    |
| 3 | Employee Dashboard      | `/dashboard`                 | EMPLOYEE                 |
| 4 | Manager Dashboard       | `/dashboard`                 | MANAGER                  |
| 5 | Procurement Dashboard   | `/dashboard`                 | PROCUREMENT_OFFICER      |
| 6 | Vendor Dashboard        | `/dashboard`                 | VENDOR                   |
| 7 | Finance Dashboard       | `/dashboard`                 | FINANCE_OFFICER          |
| 8 | User Management         | `/users`                     | ADMIN                    |
| 9 | Create/Edit User        | `/users/new`, `/users/:id`   | ADMIN                    |
| 10| Vendor Management       | `/vendors`                   | PROCUREMENT_OFFICER      |
| 11| Create/Edit Vendor      | `/vendors/new`, `/vendors/:id` | PROCUREMENT_OFFICER    |
| 12| My Requests             | `/requests`                  | EMPLOYEE                 |
| 13| Create/Edit Request     | `/requests/new`, `/requests/:id` | EMPLOYEE              |
| 14| Request Detail          | `/requests/:id/view`         | ALL (role-filtered)      |
| 15| Pending Approvals       | `/approvals`                 | MANAGER                  |
| 16| RFQ Management          | `/rfqs`                      | PROCUREMENT_OFFICER      |
| 17| Create RFQ              | `/rfqs/new`                  | PROCUREMENT_OFFICER      |
| 18| RFQ Detail              | `/rfqs/:id`                  | PROCUREMENT, VENDOR      |
| 19| Quotation Comparison    | `/rfqs/:id/compare`          | PROCUREMENT_OFFICER      |
| 20| Submit Quotation        | `/rfqs/:id/quote`            | VENDOR                   |
| 21| My RFQ Invitations      | `/my-rfqs`                   | VENDOR                   |
| 22| Purchase Orders         | `/purchase-orders`           | PROCUREMENT, FINANCE     |
| 23| Contract Management     | `/contracts`                 | PROCUREMENT, VENDOR      |
| 24| Create Contract         | `/contracts/new`             | PROCUREMENT_OFFICER      |
| 25| Invoice Management      | `/invoices`                  | FINANCE, VENDOR          |
| 26| Submit Invoice          | `/invoices/new`              | VENDOR                   |
| 27| Payment Management      | `/payments`                  | FINANCE_OFFICER          |
| 28| Reports                 | `/reports`                   | ADMIN, PROCUREMENT, FINANCE |
| 29| Audit Logs              | `/audit-logs`                | ADMIN                    |
| 30| Profile                 | `/profile`                   | ALL                      |

## Navigation Structure

```
App Shell
├── Top AppBar
│   ├── Logo + "ProcureX"
│   ├── Notification Bell (badge with unread count)
│   ├── User Avatar + Name dropdown
│   │   ├── Profile
│   │   └── Logout
│
├── Left Sidebar (role-dependent items)
│   ├── Dashboard (all roles)
│   ├── Users (ADMIN)
│   ├── Vendors (PROCUREMENT)
│   ├── My Requests (EMPLOYEE)
│   ├── Approvals (MANAGER)
│   ├── RFQs (PROCUREMENT)
│   ├── My RFQs (VENDOR)
│   ├── Purchase Orders (PROCUREMENT, FINANCE)
│   ├── Contracts (PROCUREMENT, VENDOR)
│   ├── Invoices (FINANCE, VENDOR)
│   ├── Payments (FINANCE)
│   ├── Reports (ADMIN, PROCUREMENT, FINANCE)
│   └── Audit Logs (ADMIN)
│
└── Main Content Area (renders active page)
```

## Sidebar Design

The sidebar is **collapsible** (icon-only mode on small screens). Each menu item has:
- Icon (MUI Icon)
- Label text
- Active indicator (highlighted background)
- Badge for pending action counts (e.g., "3" on Approvals)

| Menu Item       | MUI Icon            | Badge Source                    |
|-----------------|---------------------|---------------------------------|
| Dashboard       | DashboardIcon       | —                               |
| Users           | PeopleIcon          | —                               |
| Vendors         | BusinessIcon        | —                               |
| My Requests     | AssignmentIcon      | Draft count                     |
| Approvals       | ThumbUpIcon         | Pending approval count          |
| RFQs            | RequestQuoteIcon    | Open RFQ count                  |
| My RFQs         | MailIcon            | New invitation count            |
| Purchase Orders | ReceiptIcon         | —                               |
| Contracts       | DescriptionIcon     | Active contract count           |
| Invoices        | ReceiptLongIcon     | Pending verification count      |
| Payments        | PaymentIcon         | Pending payment count           |
| Reports         | BarChartIcon        | —                               |
| Audit Logs      | SecurityIcon        | —                               |

## Dashboard Layout

Each dashboard uses MUI `Grid` with **stat cards** at the top and **data tables/charts** below.

### Common Dashboard Pattern:
```
┌──────────────────────────────────────────────┐
│  Stat Card 1  │  Stat Card 2  │  Stat Card 3 │  ← KPI row
├───────────────┴───────────────┴──────────────┤
│            Chart / Graph Area                │  ← Visualization
├──────────────────────────────────────────────┤
│          Recent Activity Table               │  ← Data table
└──────────────────────────────────────────────┘
```

### Dashboard Stat Cards by Role:

**Admin:** Total Users | Total Vendors | Active Requests | Total Spending
**Employee:** My Drafts | My Submitted | My Approved | My Completed
**Manager:** Pending Approvals | Approved This Month | Rejected This Month
**Procurement:** Open RFQs | Pending POs | Active Contracts | Delivered
**Vendor:** Open Invitations | My Quotations | Active Contracts | Pending Payments
**Finance:** Pending Invoices | Verified This Month | Total Paid | Outstanding

## Form Design Pattern

All forms use MUI components consistently:

| Element          | MUI Component         | Notes                          |
|------------------|-----------------------|--------------------------------|
| Text input       | `TextField`           | With validation helperText     |
| Dropdown         | `Select` / `Autocomplete` | For categories, vendors    |
| Date picker      | `DatePicker`          | From `@mui/x-date-pickers`    |
| Currency input   | `TextField`           | type="number", adornment="₹"  |
| Multi-line text  | `TextField multiline` | For descriptions               |
| Submit button    | `Button variant="contained"` | Primary color            |
| Cancel button    | `Button variant="outlined"`  | Secondary                |
| Form layout      | `Grid` container      | 2-column on desktop, 1 on mobile |

## Table Design Pattern

All data tables use MUI `DataGrid` or custom `Table`:

- **Pagination:** Server-side, 10/25/50 rows per page
- **Sorting:** Click column header to sort
- **Search:** Global search bar above table
- **Filters:** Dropdown chips for status, category, date range
- **Actions:** Icon buttons in last column (View, Edit, Delete)
- **Status chips:** Colored `Chip` components (green=approved, red=rejected, blue=in-progress)

## UI Component Hierarchy

```
App
├── AuthProvider (Context — stores JWT, user, roles)
├── ThemeProvider (MUI theme — colors, fonts)
├── Router
│   ├── PublicRoute
│   │   └── LoginPage
│   └── PrivateRoute (checks JWT + role)
│       └── AppShell
│           ├── TopAppBar
│           ├── Sidebar
│           └── MainContent
│               ├── DashboardPage
│               │   ├── StatCard (reusable)
│               │   ├── ChartWidget (reusable)
│               │   └── RecentActivityTable
│               ├── UserListPage
│               │   ├── SearchBar
│               │   ├── DataTable
│               │   └── UserFormDialog
│               ├── RequestListPage
│               ├── RequestFormPage
│               ├── RequestDetailPage
│               │   ├── StatusTimeline
│               │   └── CommentSection
│               ├── ApprovalListPage
│               ├── RfqListPage
│               ├── RfqDetailPage
│               │   └── QuotationComparisonTable
│               ├── ContractListPage
│               ├── InvoiceListPage
│               ├── PaymentListPage
│               ├── ReportsPage
│               └── AuditLogPage
```

---

# Screen Design — Wireframe Descriptions

## Screen 1: Login Page

```
┌─────────────────────────────────────────────┐
│                                             │
│          ┌─────────────────────┐            │
│          │    🏢 ProcureX      │            │
│          │                     │            │
│          │  ┌───────────────┐  │            │
│          │  │ Email         │  │            │
│          │  └───────────────┘  │            │
│          │  ┌───────────────┐  │            │
│          │  │ Password  👁   │  │            │
│          │  └───────────────┘  │            │
│          │                     │            │
│          │  [    LOGIN     ]   │            │
│          │                     │            │
│          └─────────────────────┘            │
│                                             │
│  Left half: gradient background + tagline   │
│  Right half: login card (white, elevated)   │
└─────────────────────────────────────────────┘
```

**Elements:** Centered card with logo, email field, password field with visibility toggle, Login button (primary), error alert below button on failure. Split layout with branding on left.

## Screen 2: Dashboard (Role-Specific)

```
┌──────┬──────────────────────────────────────┐
│      │ Welcome, Amit! (Procurement Officer) │
│ SIDE │──────────────────────────────────────│
│ BAR  │ [Open RFQs: 4] [POs: 7] [Active: 3] │ ← Stat Cards
│      │──────────────────────────────────────│
│      │ ┌────────── Chart ─────────────┐     │
│      │ │  Requests by Status (Donut)  │     │
│      │ └──────────────────────────────┘     │
│      │──────────────────────────────────────│
│      │  Recent Activity                     │
│      │  • RFQ-012 closed — 2 min ago        │
│      │  • PO-045 generated — 1 hr ago       │
│      │  • Contract #8 delivered — 3 hrs ago │
└──────┴──────────────────────────────────────┘
```

## Screen 3: Vendor Management

```
┌──────┬──────────────────────────────────────┐
│      │ Vendor Management     [+ Add Vendor] │
│ SIDE │──────────────────────────────────────│
│ BAR  │ Search: [___________] Category: [▼]  │
│      │──────────────────────────────────────│
│      │ Company     │ Contact │ Category │ ⚡│
│      │─────────────┼─────────┼──────────┼───│
│      │ TechSol     │ Rahul   │ IT       │ ⋮ │
│      │ WebCraft    │ Anita   │ IT       │ ⋮ │
│      │ BuildPro    │ Suresh  │ Infra    │ ⋮ │
│      │──────────────────────────────────────│
│      │ ◀ 1 2 3 ▶   Showing 1-10 of 18      │
└──────┴──────────────────────────────────────┘
```

## Screen 4: Request Management (Employee View)

```
┌──────┬──────────────────────────────────────┐
│      │ My Requests           [+ New Request]│
│ SIDE │──────────────────────────────────────│
│ BAR  │ Status: [All ▼]  Priority: [All ▼]  │
│      │──────────────────────────────────────│
│      │ Title        │ Budget  │Status │ Pri │
│      │──────────────┼─────────┼───────┼─────│
│      │ Website Dev  │ ₹5.0L   │🟢 APR│ HIGH│
│      │ CRM License  │ ₹2.5L   │🟡 SUB│ MED │
│      │ Office Chairs│ ₹0.8L   │⚪ DRF│ LOW │
└──────┴──────────────────────────────────────┘
```

## Screen 5: RFQ Detail + Vendor Invitation

```
┌──────┬──────────────────────────────────────┐
│      │ RFQ-012: Website Development         │
│ SIDE │ Status: OPEN  Deadline: Jul 15, 2026 │
│ BAR  │──────────────────────────────────────│
│      │ Description: [full text...]          │
│      │ Terms: [full text...]                │
│      │──────────────────────────────────────│
│      │ Invited Vendors (4)    [+ Invite]    │
│      │ ✅ TechSolutions — Quotation received│
│      │ ✅ WebCraft — Quotation received      │
│      │ ⏳ DigitalFirst — Pending             │
│      │ ⏳ CloudNine — Pending                │
│      │──────────────────────────────────────│
│      │ [Compare Quotations]  [Close RFQ]    │
└──────┴──────────────────────────────────────┘
```

## Screen 6: Quotation Comparison

```
┌──────┬──────────────────────────────────────┐
│      │ Quotation Comparison — RFQ-012       │
│ SIDE │──────────────────────────────────────│
│ BAR  │ Criteria  │TechSol │WebCraft│Digital │
│      │───────────┼────────┼────────┼────────│
│      │ Amount    │₹4.5L   │₹3.8L ⭐│₹5.2L  │
│      │ Timeline  │60 days │75 days │45 days⭐│
│      │ Terms     │50-50   │30-40-30│100% del│
│      │ Approach  │React   │Vue.js  │React   │
│      │───────────┼────────┼────────┼────────│
│      │ Action    │[Select]│[Select]│[Select]│
└──────┴──────────────────────────────────────┘
```

⭐ = Best value highlighted automatically.

## Screen 7: Contract Management

Table view of all contracts with columns: Contract ID, Vendor, PO#, Start Date, End Date, Status (ACTIVE/DELIVERED/TERMINATED), Actions (View, Mark Delivered).

## Screen 8: Invoice Management (Finance View)

Table with: Invoice#, Vendor, Amount, Contract#, PO Amount, Status, Actions (Verify, Reject). Amount mismatch highlighted in red.

## Screen 9: Payment Management

Table with: Payment ID, Invoice#, Vendor, Amount, Method, Reference#, Status, Date. "Process Payment" button for verified invoices.

## Screen 10: Reports

Tabbed interface with 5 report tabs. Each tab shows filtered data tables + summary charts. Date range picker at top for all reports.

---

# Audit Logging Design

## What Is Tracked

| Event Type      | Tracked Fields                                                   |
|-----------------|------------------------------------------------------------------|
| CREATE          | Entity type, entity ID, all field values (as new_value JSON)     |
| UPDATE          | Entity type, entity ID, changed fields only (old + new JSON)    |
| STATUS_CHANGE   | Entity type, entity ID, old status, new status                  |
| DELETE          | Entity type, entity ID, all field values (as old_value JSON)    |

## Implementation

- **AuditLogService** called from every Service method that modifies data
- JSON serialization of old/new values using Jackson `ObjectMapper`
- Stores: `userId`, `action`, `entityType`, `entityId`, `oldValue`, `newValue`, `ipAddress`, `createdAt`

## Example Audit Log Entry

```json
{
  "id": 1042,
  "action": "STATUS_CHANGE",
  "entityType": "PURCHASE_REQUEST",
  "entityId": 5,
  "oldValue": "{\"status\":\"SUBMITTED\"}",
  "newValue": "{\"status\":\"APPROVED\",\"approverId\":3}",
  "userId": 3,
  "userName": "Priya (Manager)",
  "ipAddress": "192.168.1.105",
  "createdAt": "2026-07-10T14:32:00"
}
```

---

# Reporting Design

## Report 1: Procurement Summary

| Metric                        | Source                              |
|-------------------------------|-------------------------------------|
| Total requests (by status)    | COUNT GROUP BY status               |
| Average approval time         | AVG(approved_at - created_at)       |
| Average procurement cycle time| AVG(closed_at - created_at)         |
| Requests by category          | COUNT GROUP BY category             |
| Requests by priority          | COUNT GROUP BY priority             |

## Report 2: Vendor Summary

| Metric                  | Source                                     |
|-------------------------|--------------------------------------------|
| Total registered vendors| COUNT from vendors                         |
| Active vs inactive      | COUNT GROUP BY is_active                   |
| Vendors by category     | COUNT GROUP BY category                    |
| Quotations submitted    | COUNT from quotations GROUP BY vendor_id   |
| Contracts awarded       | COUNT from contracts GROUP BY vendor_id    |
| Win rate                | (selected quotations / total) per vendor   |

## Report 3: Spending Analysis

| Metric                  | Source                                     |
|-------------------------|--------------------------------------------|
| Total spending (period) | SUM(amount) from payments WHERE completed  |
| Spending by category    | SUM via request category join              |
| Spending by vendor      | SUM GROUP BY vendor                        |
| Monthly spending trend  | SUM GROUP BY month                         |
| Budget vs actual        | estimated_budget vs PO amount              |

## Report 4: Contract Status Report

| Metric                    | Source                                |
|---------------------------|---------------------------------------|
| Active contracts          | COUNT WHERE status=ACTIVE             |
| Delivered contracts       | COUNT WHERE status=DELIVERED          |
| Contracts expiring soon   | WHERE end_date within 30 days         |
| Overdue contracts         | WHERE end_date < today AND status=ACTIVE |

## Report 5: Invoice Report

| Metric                    | Source                                |
|---------------------------|---------------------------------------|
| Total invoices submitted  | COUNT from invoices                   |
| Pending verification      | COUNT WHERE status=SUBMITTED          |
| Verified                  | COUNT WHERE status=VERIFIED           |
| Rejected                  | COUNT WHERE status=REJECTED           |
| Average verification time | AVG(verified_at - submitted_at)       |

---

# Error Handling Design

## Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)    // → 404
    @ExceptionHandler(BadRequestException.class)          // → 400
    @ExceptionHandler(DuplicateResourceException.class)   // → 409
    @ExceptionHandler(UnauthorizedException.class)        // → 401
    @ExceptionHandler(ForbiddenException.class)           // → 403
    @ExceptionHandler(InvalidStateTransitionException.class) // → 400
    @ExceptionHandler(MethodArgumentNotValidException.class) // → 400 (validation)
    @ExceptionHandler(Exception.class)                    // → 500 (catch-all)
}
```

## Standard Error Response

```json
{
  "timestamp": "2026-07-10T14:32:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Request is not in SUBMITTED status. Current status: DRAFT",
  "path": "/api/requests/5/approve",
  "errors": [
    { "field": "title", "message": "Title is required" },
    { "field": "estimatedBudget", "message": "Budget must be greater than 0" }
  ]
}
```

## Validation Strategy

| Layer      | Tool                        | Purpose                                      |
|------------|-----------------------------|----------------------------------------------|
| DTO        | `@NotBlank`, `@NotNull`, `@Min`, `@Email`, `@Size`, `@Future` | Field-level validation |
| Service    | Custom validation methods   | Business rule validation (state transitions, budget checks) |
| Entity     | JPA `@Column(nullable=false)` | Database-level constraints                 |
| Database   | NOT NULL, UNIQUE, FK, CHECK | Final safety net                             |

## Business Exception Examples

| Exception                        | When Thrown                                           | HTTP |
|----------------------------------|-------------------------------------------------------|------|
| `ResourceNotFoundException`      | Entity with given ID not found                        | 404  |
| `InvalidStateTransitionException`| Trying to approve a DRAFT request (must be SUBMITTED) | 400  |
| `DuplicateResourceException`     | Creating user with existing email                     | 409  |
| `BadRequestException`            | Invoice amount exceeds PO amount                      | 400  |
| `ForbiddenException`             | Vendor trying to access another vendor's data         | 403  |

---

# Testing Strategy

## Unit Testing

| Target              | Tool     | Coverage Target | What to Test                              |
|---------------------|----------|-----------------|-------------------------------------------|
| Service classes     | JUnit 5  | 60%+            | Business logic, state transitions, validations |
| Mapper classes      | JUnit 5  | 80%+            | Entity ↔ DTO conversion correctness        |
| JwtUtil             | JUnit 5  | 90%+            | Token generation, validation, expiry       |

**Example Test Cases:**

```
RequestServiceTest:
  ✓ createRequest_shouldReturnDraftStatus
  ✓ submitRequest_shouldChangeStatusToSubmitted
  ✓ submitRequest_whenNotDraft_shouldThrowException
  ✓ approveRequest_shouldSetApproverAndTimestamp
  ✓ approveRequest_whenNotSubmitted_shouldThrowException
  ✓ rejectRequest_withoutComment_shouldThrowException
```

## Integration Testing

| Target           | Tool             | What to Test                                |
|------------------|------------------|---------------------------------------------|
| Repository layer | `@DataJpaTest`   | Custom queries return correct results        |
| Full flow        | `@SpringBootTest`| End-to-end: create request → approve → RFQ   |

## API Testing

| Target        | Tool                     | What to Test                             |
|---------------|--------------------------|------------------------------------------|
| All endpoints | `MockMvc` / `WebMvcTest` | Status codes, response structure, auth    |
| Auth          | `MockMvc`                | Login success/failure, token validation   |
| RBAC          | `MockMvc`                | Role-based endpoint access control        |

**Example API Test:**
```
POST /api/requests with EMPLOYEE role → 201 Created
POST /api/requests with VENDOR role → 403 Forbidden
GET /api/requests/999 → 404 Not Found
PUT /api/requests/5/approve with MANAGER role → 200 OK
PUT /api/requests/5/approve with EMPLOYEE role → 403 Forbidden
```
