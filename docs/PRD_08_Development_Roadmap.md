# ProcureX PRD — Part 8: 15-Day Development Plan

---

# 15-Day MVP Development Roadmap

> [!IMPORTANT]
> This roadmap assumes 8-10 hours of focused development per day. Each day builds on the previous day's work. By Day 15, you will have a fully functional, interview-ready procurement management platform.

---

## Day 1: Project Setup & Database Foundation

### Backend Tasks
- Initialize Spring Boot project (Maven, Java 17) with dependencies: Spring Web, Spring Security, Spring Data JPA, PostgreSQL Driver, Lombok, Validation, jjwt (JWT library)
- Configure `application.properties`: DB connection, JPA DDL auto, JWT secret, server port
- Create base package structure (config, controller, service, repository, entity, dto, enums, exception, security, mapper, util)

### Frontend Tasks
- Initialize React app with Vite (`npx create-vite@latest`)
- Install Material UI (`@mui/material`, `@mui/icons-material`, `@emotion/react`, `@emotion/styled`)
- Install Axios, React Router DOM
- Set up folder structure: `pages/`, `components/`, `services/`, `context/`, `utils/`
- Configure MUI theme (primary/secondary colors, typography)

### Database Tasks
- Install and configure PostgreSQL locally
- Create `procurex` database
- Design and create all 15 tables using JPA entity auto-generation (ddl-auto=update)

### Testing Tasks
- Verify Spring Boot starts without errors
- Verify React dev server runs
- Verify PostgreSQL connection from Spring Boot

### Deliverable: ✅ Both servers running, database connected

---

## Day 2: Entity Layer & Enums

### Backend Tasks
- Create all 11 enum classes (RequestStatus, Priority, RfqStatus, etc.)
- Create all 14 JPA entities with annotations:
  - `User`, `Role` (with `@ManyToMany`)
  - `Vendor` (with `@OneToOne` to User)
  - `PurchaseRequest` (with `@ManyToOne` to User)
  - `RequestComment`, `Rfq`, `VendorInvitation`, `Quotation`
  - `PurchaseOrder`, `Contract`, `Invoice`, `Payment`
  - `Notification`, `AuditLog`
- Add `@CreationTimestamp`, `@UpdateTimestamp` to all entities
- Create `BaseEntity` with common fields (id, createdAt, updatedAt)

### Frontend Tasks
- Create `AuthContext` with login/logout state management
- Create `PrivateRoute` component for protected routes
- Create `AppShell` layout component (TopAppBar + Sidebar + Content area)
- Create `LoginPage` with MUI Card, TextField, Button

### Database Tasks
- Run application to auto-generate all tables
- Verify all tables, columns, constraints, and foreign keys in PostgreSQL
- Create `DataSeeder` to insert roles and default admin user on startup

### Testing Tasks
- Verify all tables are created correctly
- Verify seed data (6 roles + admin user) is inserted

### Deliverable: ✅ All entities mapped, DB schema complete, Login page UI ready

---

## Day 3: Authentication (JWT)

### Backend Tasks
- Create `JwtUtil`: generateToken(), validateToken(), extractClaims()
- Create `CustomUserDetailsService` (loads user from DB)
- Create `JwtAuthenticationFilter` (extracts/validates JWT per request)
- Configure `SecurityConfig`: disable CSRF, set stateless session, configure JWT filter, public paths (`/api/auth/**`, `/swagger-ui/**`)
- Create `AuthController` with `POST /login` and `POST /register`
- Create `AuthService` with BCrypt password hashing
- Create `LoginRequest`, `RegisterRequest` DTOs
- Create `AuthResponse` DTO
- Configure CORS for React (localhost:5173)

### Frontend Tasks
- Create `authService.js` (Axios calls to `/api/auth/login`)
- Implement login form submission with error handling
- Store JWT in localStorage on success
- Create Axios interceptor to attach JWT header to all requests
- Implement logout (clear localStorage + redirect)
- Create role-based redirect after login

### Database Tasks
- None (tables already exist)

### Testing Tasks
- Test login with valid/invalid credentials via Postman
- Test JWT token generation and validation
- Test protected endpoint returns 401 without token
- Test React login flow end-to-end

### Deliverable: ✅ JWT authentication working end-to-end

---

## Day 4: User Management (Admin)

### Backend Tasks
- Create `UserRepository` with custom queries (findByEmail, findByIsActive)
- Create `UserService`: createUser, getAllUsers (paginated), getUserById, updateUser, toggleActive, assignRoles
- Create `UserController` with all endpoints secured for ADMIN role
- Create `CreateUserRequest`, `UserResponse`, `PagedResponse` DTOs
- Create `UserMapper` (entity ↔ DTO)
- Add `@Valid` validation on request DTOs

### Frontend Tasks
- Create `UserListPage` with MUI DataGrid/Table
- Create `UserFormDialog` (modal for create/edit user)
- Create `RoleSelector` component (multi-select checkboxes)
- Implement activate/deactivate toggle
- Add search/filter functionality

### Database Tasks
- None

### Testing Tasks
- Test CRUD operations via Postman
- Test role-based access (non-ADMIN gets 403)
- Test React user management screens

### Deliverable: ✅ Admin can manage users and assign roles

---

## Day 5: Vendor Management + Purchase Request Creation

### Backend Tasks
- Create `VendorService`: registerVendor (auto-creates user), listVendors, updateVendor, searchVendors
- Create `VendorController` secured for PROCUREMENT_OFFICER
- Create `PurchaseRequestService`: createRequest (DRAFT), updateDraft, submitRequest (DRAFT→SUBMITTED)
- Create `PurchaseRequestController` endpoints: POST, PUT, PUT /submit
- Create all DTOs and Mappers for both modules
- Implement auto-creation of VENDOR user account on vendor registration

### Frontend Tasks
- Create `VendorListPage` with search and category filter
- Create `VendorFormPage` (create/edit vendor)
- Create `RequestListPage` for Employee (My Requests with status filter)
- Create `RequestFormPage` (create/edit request with all fields)
- Implement "Save as Draft" and "Submit" buttons

### Database Tasks
- None

### Testing Tasks
- Test vendor registration creates both vendor record and user account
- Test request creation in DRAFT status
- Test DRAFT → SUBMITTED transition

### Deliverable: ✅ Vendors manageable, employees can create & submit requests

---

## Day 6: Approval Workflow

### Backend Tasks
- Create approval endpoints: PUT `/requests/{id}/approve`, PUT `/requests/{id}/reject`
- Implement state validation (only SUBMITTED requests can be approved/rejected)
- Enforce mandatory comment on rejection
- Create `GET /requests/pending-approval` for Manager
- Record approver ID and timestamp on approval
- Implement REJECTED → DRAFT transition (employee resubmits)

### Frontend Tasks
- Create `ApprovalListPage` for Manager (pending requests table)
- Create `RequestDetailPage` with full request info + status timeline
- Add "Approve" and "Reject" buttons with comment dialog
- Create `StatusBadge` component (colored chip per status)
- Create `StatusTimeline` component (vertical timeline of status changes)

### Database Tasks
- None

### Testing Tasks
- Test approve flow: SUBMITTED → APPROVED
- Test reject flow: SUBMITTED → REJECTED (comment required)
- Test invalid transitions return 400
- Test Manager-only access to approval endpoints

### Deliverable: ✅ Complete approval workflow functioning

---

## Day 7: RFQ Management + Vendor Invitation

### Backend Tasks
- Create `RfqService`: createRfq (from APPROVED request), inviteVendors, closeRfq
- Request status update to IN_RFQ when RFQ created
- RFQ status: DRAFT → OPEN (on vendor invite) → CLOSED
- Create `VendorInvitation` records on invite
- Create `GET /rfqs/my-invitations` for Vendor role
- Validate: only APPROVED requests can generate RFQs

### Frontend Tasks
- Create `RfqListPage` for Procurement Officer
- Create `CreateRfqPage` with request selector and form fields
- Create `RfqDetailPage` with invited vendor list
- Create `InviteVendorDialog` (search + multi-select vendors)
- Create `MyRfqInvitationsPage` for Vendor

### Database Tasks
- None

### Testing Tasks
- Test RFQ creation from approved request
- Test vendor invitation
- Test vendor can see their invitations
- Test RFQ close functionality

### Deliverable: ✅ RFQs can be created, vendors invited, RFQs closed

---

## Day 8: Quotation Submission + Comparison

### Backend Tasks
- Create `QuotationService`: submitQuotation, getQuotationsByRfq, compareQuotations, selectVendor
- Validate: only invited vendors can submit, only before deadline, one per vendor
- On vendor selection: selected quotation → SELECTED, others → REJECTED
- Auto-generate Purchase Order on selection (PO number: PO-YYYYMMDD-XXXX)
- Update request status to PO_ISSUED

### Frontend Tasks
- Create `SubmitQuotationPage` for Vendor (form within RFQ detail)
- Create `QuotationComparisonPage` (side-by-side table with highlight for best values)
- Add "Select Vendor" button per quotation row
- Create `PurchaseOrderListPage` (read-only table of generated POs)

### Database Tasks
- None

### Testing Tasks
- Test quotation submission by invited vendor
- Test rejection of non-invited vendor
- Test comparison endpoint returns all quotations
- Test vendor selection generates PO automatically

### Deliverable: ✅ Vendors submit quotations, procurement compares and selects, PO auto-generated

---

## Day 9: Contract Management + Delivery

### Backend Tasks
- Create `ContractService`: createContract (from PO), markDelivered
- Update request status: PO_ISSUED → CONTRACTED → DELIVERED
- Validate: contract can only be created for existing PO
- Validate: only ACTIVE contracts can be marked DELIVERED

### Frontend Tasks
- Create `ContractListPage` with status filters
- Create `CreateContractPage` (PO selector + date/deliverables/terms/penalties)
- Create `ContractDetailPage` with "Mark as Delivered" button
- Create `MyContractsPage` for Vendor

### Database Tasks
- None

### Testing Tasks
- Test contract creation from PO
- Test delivery confirmation
- Test request status cascades correctly

### Deliverable: ✅ Contracts created, delivery tracked

---

## Day 10: Invoice + Payment

### Backend Tasks
- Create `InvoiceService`: submitInvoice (by Vendor), verifyInvoice, rejectInvoice
- Validate: invoice only for DELIVERED contracts; amount ≤ PO amount
- Create `PaymentService`: processPayment, completePayment
- Validate: payment only for VERIFIED invoices; amount = invoice amount
- Update request status: DELIVERED → INVOICED → PAID → CLOSED

### Frontend Tasks
- Create `SubmitInvoicePage` for Vendor
- Create `InvoiceListPage` for Finance (pending verification view)
- Create `InvoiceDetailPage` with Verify/Reject buttons
- Create `PaymentListPage` with "Process Payment" form
- Create `PaymentDetailPage`

### Database Tasks
- None

### Testing Tasks
- Test invoice submission, verification, rejection
- Test invoice amount validation against PO
- Test payment processing and completion
- Test full lifecycle: request → closed

### Deliverable: ✅ Complete financial workflow — invoice to payment to closure

---

## Day 11: Dashboards

### Backend Tasks
- Create `DashboardService` with role-specific aggregation queries
- Create `DashboardController` with 6 endpoints (one per role)
- Implement: counts by status, totals, recent activity queries
- Create `DashboardResponse` DTOs for each role

### Frontend Tasks
- Create `StatCard` reusable component (icon, label, value, color)
- Create role-specific dashboard pages with stat card grids
- Add simple charts using a charting library (Recharts or Chart.js)
- Create `RecentActivityList` component

### Database Tasks
- None

### Testing Tasks
- Test each dashboard endpoint returns correct aggregated data
- Test role-based access to dashboards
- Verify dashboard renders correctly for each role

### Deliverable: ✅ Role-specific dashboards with real-time metrics

---

## Day 12: Audit Logging + Notifications

### Backend Tasks
- Create `AuditLogService`: logAction(userId, action, entityType, entityId, oldValue, newValue)
- Integrate audit logging into ALL service methods that modify data
- Create `AuditLogController`: GET with pagination + filters (user, entity, date range)
- Create `NotificationService`: createNotification, getUserNotifications, markAsRead
- Create `NotificationController`
- Add notification triggers on key events (approval, RFQ invitation, payment)

### Frontend Tasks
- Create `AuditLogPage` (ADMIN only) with filterable table
- Add notification bell icon to AppBar with unread badge
- Create `NotificationDropdown` component
- Mark notifications as read on click

### Database Tasks
- None

### Testing Tasks
- Verify audit logs are created for all state changes
- Verify notification count and read/unread status

### Deliverable: ✅ Complete audit trail + in-app notifications

---

## Day 13: Reports + Swagger + Error Handling Polish

### Backend Tasks
- Create `ReportController` with 5 report endpoints (Procurement, Vendor, Spending, Contract, Invoice)
- Implement complex aggregation queries using JPQL/native queries
- Configure Swagger/OpenAPI with descriptions, tags, and security scheme
- Polish `GlobalExceptionHandler` — ensure all exceptions return consistent ApiErrorResponse
- Add `@Valid` to all remaining DTOs

### Frontend Tasks
- Create `ReportsPage` with tabbed interface (5 tabs)
- Add date range picker for report filtering
- Create summary tables for each report
- Polish all forms: add validation messages, loading states, success toasts
- Add MUI `Snackbar` for success/error notifications

### Database Tasks
- None

### Testing Tasks
- Test each report endpoint with sample data
- Verify Swagger UI is accessible and all endpoints documented
- Test error responses for all exception types

### Deliverable: ✅ Reports functional, Swagger complete, error handling polished

---

## Day 14: UI Polish + Edge Cases + Integration Testing

### Backend Tasks
- Handle edge cases: duplicate submissions, concurrent modifications
- Add pagination to all list endpoints
- Optimize N+1 queries with `@EntityGraph` or JOIN FETCH
- Add request/response logging for debugging

### Frontend Tasks
- Polish all pages: loading spinners, empty states, error boundaries
- Ensure responsive layout on 1024px+ screens
- Add confirmation dialogs for destructive actions (reject, close RFQ)
- Polish login page with branding and gradient
- Add breadcrumb navigation
- Review color consistency and typography

### Database Tasks
- Insert comprehensive seed data: 5+ users, 3+ vendors, 10+ requests in various states

### Testing Tasks
- Full end-to-end walkthrough: create request → approval → RFQ → quotation → selection → PO → contract → delivery → invoice → payment → close
- Test with multiple browser tabs (different roles simultaneously)
- Test all role-based access restrictions

### Deliverable: ✅ Polished, edge-case-handled application

---

## Day 15: Final Testing, Documentation & Demo Readiness

### Backend Tasks
- Write unit tests for critical service methods (10-15 tests minimum)
- Write 3-5 API integration tests using MockMvc
- Final code review and cleanup (remove dead code, add comments)
- Create `README.md` with setup instructions

### Frontend Tasks
- Final UI review and fixes
- Create demo walkthrough script (which pages to show, in what order)
- Ensure all console errors are resolved
- Take screenshots for README

### Database Tasks
- Create `data.sql` seed script for demo data
- Document database schema in README

### Testing Tasks
- Run all unit and integration tests — ensure 100% pass
- Full regression test of all workflows
- Cross-browser check (Chrome + Edge)

### Deliverable: ✅ Interview-ready MVP with tests, docs, and demo script

---

## Summary Timeline

| Day | Theme                              | Key Deliverable                   |
| --- | ---------------------------------- | --------------------------------- |
| 1   | Project Setup                      | Servers running, DB connected     |
| 2   | Entities & Enums                   | Schema complete, Login UI ready   |
| 3   | JWT Authentication                 | Auth working end-to-end           |
| 4   | User Management                    | Admin CRUD for users              |
| 5   | Vendors + Requests                 | Vendor reg + request creation     |
| 6   | Approval Workflow                  | Manager approve/reject flow       |
| 7   | RFQ + Vendor Invitation            | RFQ lifecycle                     |
| 8   | Quotations + Comparison            | Vendor bidding + PO generation    |
| 9   | Contracts + Delivery               | Contract lifecycle                |
| 10  | Invoice + Payment                  | Financial lifecycle complete      |
| 11  | Dashboards                         | Role-specific dashboards          |
| 12  | Audit + Notifications              | Audit trail + notifications       |
| 13  | Reports + Swagger + Polish         | Analytics + API docs              |
| 14  | UI Polish + Edge Cases             | Production-quality UX             |
| 15  | Testing + Documentation            | Interview-ready MVP               |

> [!TIP]
> **Interview Tip:** When demonstrating ProcureX, walk through one complete lifecycle — from an employee creating a request to the final payment. This demonstrates your understanding of enterprise workflow management, role-based access control, state machines, and full-stack development.
