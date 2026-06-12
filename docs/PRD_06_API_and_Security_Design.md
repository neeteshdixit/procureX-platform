# ProcureX PRD — Part 6: Backend Architecture, API Design & JWT Security

---

# Backend Design

## Package Structure

```
com.procurex
├── ProcureXApplication.java              // Main Spring Boot entry point
│
├── config/
│   ├── SecurityConfig.java                // Spring Security + JWT filter chain
│   ├── CorsConfig.java                    // CORS configuration for React
│   ├── SwaggerConfig.java                 // OpenAPI 3.0 configuration
│   └── DataSeeder.java                    // Seed roles + admin user on startup
│
├── security/
│   ├── JwtUtil.java                       // JWT token generation & validation
│   ├── JwtAuthenticationFilter.java       // OncePerRequestFilter — validates JWT
│   ├── CustomUserDetailsService.java      // Loads user from DB for Spring Security
│   └── CustomUserDetails.java             // Wraps User entity for Security context
│
├── controller/
│   ├── AuthController.java
│   ├── UserController.java
│   ├── VendorController.java
│   ├── PurchaseRequestController.java
│   ├── RfqController.java
│   ├── QuotationController.java
│   ├── PurchaseOrderController.java
│   ├── ContractController.java
│   ├── InvoiceController.java
│   ├── PaymentController.java
│   ├── DashboardController.java
│   ├── AuditLogController.java
│   └── NotificationController.java
│
├── service/
│   ├── AuthService.java
│   ├── UserService.java
│   ├── VendorService.java
│   ├── PurchaseRequestService.java
│   ├── RfqService.java
│   ├── QuotationService.java
│   ├── PurchaseOrderService.java
│   ├── ContractService.java
│   ├── InvoiceService.java
│   ├── PaymentService.java
│   ├── DashboardService.java
│   ├── AuditLogService.java
│   └── NotificationService.java
│
├── repository/
│   ├── UserRepository.java
│   ├── RoleRepository.java
│   ├── VendorRepository.java
│   ├── PurchaseRequestRepository.java
│   ├── RequestCommentRepository.java
│   ├── RfqRepository.java
│   ├── VendorInvitationRepository.java
│   ├── QuotationRepository.java
│   ├── PurchaseOrderRepository.java
│   ├── ContractRepository.java
│   ├── InvoiceRepository.java
│   ├── PaymentRepository.java
│   ├── AuditLogRepository.java
│   └── NotificationRepository.java
│
├── entity/
│   ├── User.java
│   ├── Role.java
│   ├── Vendor.java
│   ├── PurchaseRequest.java
│   ├── RequestComment.java
│   ├── Rfq.java
│   ├── VendorInvitation.java
│   ├── Quotation.java
│   ├── PurchaseOrder.java
│   ├── Contract.java
│   ├── Invoice.java
│   ├── Payment.java
│   ├── Notification.java
│   └── AuditLog.java
│
├── dto/
│   ├── request/                           // Incoming request bodies
│   │   ├── LoginRequest.java
│   │   ├── RegisterRequest.java
│   │   ├── CreateUserRequest.java
│   │   ├── CreateVendorRequest.java
│   │   ├── CreatePurchaseRequestDTO.java
│   │   ├── ApprovalRequest.java
│   │   ├── CreateRfqRequest.java
│   │   ├── InviteVendorsRequest.java
│   │   ├── SubmitQuotationRequest.java
│   │   ├── CreateContractRequest.java
│   │   ├── SubmitInvoiceRequest.java
│   │   └── ProcessPaymentRequest.java
│   │
│   └── response/                          // Outgoing response bodies
│       ├── AuthResponse.java
│       ├── UserResponse.java
│       ├── VendorResponse.java
│       ├── PurchaseRequestResponse.java
│       ├── RfqResponse.java
│       ├── QuotationResponse.java
│       ├── PurchaseOrderResponse.java
│       ├── ContractResponse.java
│       ├── InvoiceResponse.java
│       ├── PaymentResponse.java
│       ├── DashboardResponse.java
│       ├── NotificationResponse.java
│       ├── AuditLogResponse.java
│       ├── ApiErrorResponse.java
│       └── PagedResponse.java
│
├── mapper/
│   ├── UserMapper.java
│   ├── VendorMapper.java
│   ├── PurchaseRequestMapper.java
│   ├── RfqMapper.java
│   ├── QuotationMapper.java
│   ├── ContractMapper.java
│   ├── InvoiceMapper.java
│   └── PaymentMapper.java
│
├── enums/
│   ├── RequestStatus.java
│   ├── Priority.java
│   ├── RfqStatus.java
│   ├── QuotationStatus.java
│   ├── PurchaseOrderStatus.java
│   ├── ContractStatus.java
│   ├── InvoiceStatus.java
│   ├── PaymentStatus.java
│   ├── PaymentMethod.java
│   ├── AuditAction.java
│   └── NotificationType.java
│
├── exception/
│   ├── GlobalExceptionHandler.java        // @RestControllerAdvice
│   ├── ResourceNotFoundException.java
│   ├── BadRequestException.java
│   ├── UnauthorizedException.java
│   ├── ForbiddenException.java
│   ├── DuplicateResourceException.java
│   └── InvalidStateTransitionException.java
│
└── util/
    ├── PoNumberGenerator.java             // Generates PO-YYYYMMDD-XXXX numbers
    └── DateUtil.java                      // Date formatting utilities
```

## Layered Architecture

```
┌──────────────────────────────────────────────────┐
│               CLIENT (React + MUI)               │
└──────────────┬──────────────────┬────────────────┘
               │   HTTP / REST    │
┌──────────────▼──────────────────▼────────────────┐
│          CONTROLLER LAYER (@RestController)       │
│  - Receives HTTP requests                         │
│  - Validates input (@Valid)                        │
│  - Delegates to Service layer                     │
│  - Returns ResponseEntity with DTOs               │
└──────────────┬──────────────────┬────────────────┘
               │                  │
┌──────────────▼──────────────────▼────────────────┐
│            SERVICE LAYER (@Service)               │
│  - Contains ALL business logic                    │
│  - Performs state machine validations              │
│  - Orchestrates cross-entity operations            │
│  - Calls Repository layer for data access          │
│  - Uses Mappers to convert Entity ↔ DTO           │
│  - Triggers audit logging                          │
└──────────────┬──────────────────┬────────────────┘
               │                  │
┌──────────────▼──────────────────▼────────────────┐
│         REPOSITORY LAYER (JpaRepository)          │
│  - Spring Data JPA interfaces                      │
│  - Custom query methods                            │
│  - No business logic here                          │
└──────────────┬──────────────────┬────────────────┘
               │                  │
┌──────────────▼──────────────────▼────────────────┐
│              DATABASE (PostgreSQL)                │
└──────────────────────────────────────────────────┘
```

---

# API Design — Complete REST API Documentation

> Base URL: `http://localhost:8080/api`

---

## Module 1: Authentication (`/api/auth`)

### POST `/api/auth/login`

| Field        | Value                                          |
| ------------ | ---------------------------------------------- |
| **Auth**     | None (public)                                  |
| **Purpose**  | Authenticate user and return JWT token         |

**Request Body:**
```json
{
  "email": "amit@company.com",
  "password": "SecurePass123!"
}
```

**Validation:** email: required, valid format | password: required, min 6 chars

**Success Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "userId": 1,
  "email": "amit@company.com",
  "fullName": "Amit Kumar",
  "roles": ["PROCUREMENT_OFFICER"]
}
```

**Error Responses:** `401` Invalid credentials | `401` Account deactivated

---

### POST `/api/auth/register`

| Field        | Value                                          |
| ------------ | ---------------------------------------------- |
| **Auth**     | None (public) — for initial admin setup only   |
| **Purpose**  | Register the first admin user                  |

**Request Body:**
```json
{
  "email": "admin@company.com",
  "password": "Admin@123",
  "fullName": "System Admin",
  "phone": "9876543210"
}
```

**Validation:** email: required, unique | password: required, min 8, must contain uppercase + number + special | fullName: required

**Success Response (201):** `{ "message": "User registered successfully" }`

**Error Responses:** `400` Validation errors | `409` Email already exists

---

## Module 2: Users (`/api/users`)

| Method | Endpoint               | Purpose             | Roles      | Status Codes    |
| ------ | ---------------------- | -------------------- | ---------- | --------------- |
| POST   | `/api/users`           | Create user          | ADMIN      | 201, 400, 409   |
| GET    | `/api/users`           | List all users (paginated) | ADMIN | 200             |
| GET    | `/api/users/{id}`      | Get user by ID       | ADMIN      | 200, 404        |
| PUT    | `/api/users/{id}`      | Update user          | ADMIN      | 200, 400, 404   |
| PUT    | `/api/users/{id}/roles`| Assign roles         | ADMIN      | 200, 400, 404   |
| PUT    | `/api/users/{id}/toggle-active` | Activate/deactivate | ADMIN | 200, 404  |
| GET    | `/api/users/me`        | Get current user profile | ALL    | 200             |

### POST `/api/users` — Request Body
```json
{
  "email": "rajesh@company.com",
  "password": "Rajesh@123",
  "fullName": "Rajesh Sharma",
  "phone": "9876543210",
  "department": "Marketing",
  "roleNames": ["EMPLOYEE"]
}
```

### GET `/api/users` — Response (Paginated)
```json
{
  "content": [
    {
      "id": 1,
      "email": "rajesh@company.com",
      "fullName": "Rajesh Sharma",
      "phone": "9876543210",
      "department": "Marketing",
      "roles": ["EMPLOYEE"],
      "isActive": true,
      "createdAt": "2026-06-12T10:00:00"
    }
  ],
  "pageNumber": 0,
  "pageSize": 10,
  "totalElements": 25,
  "totalPages": 3
}
```

---

## Module 3: Vendors (`/api/vendors`)

| Method | Endpoint               | Purpose              | Roles               | Status Codes  |
| ------ | ---------------------- | -------------------- | -------------------- | ------------- |
| POST   | `/api/vendors`         | Register vendor      | PROCUREMENT_OFFICER  | 201, 400, 409 |
| GET    | `/api/vendors`         | List vendors         | PROCUREMENT_OFFICER, ADMIN | 200     |
| GET    | `/api/vendors/{id}`    | Get vendor by ID     | PROCUREMENT_OFFICER, ADMIN, VENDOR* | 200, 404 |
| PUT    | `/api/vendors/{id}`    | Update vendor        | PROCUREMENT_OFFICER  | 200, 400, 404 |
| GET    | `/api/vendors/search`  | Search by name/category | PROCUREMENT_OFFICER | 200         |

### POST `/api/vendors` — Request Body
```json
{
  "companyName": "TechSolutions Pvt Ltd",
  "contactPerson": "Rahul Verma",
  "email": "rahul@techsolutions.com",
  "phone": "9876543210",
  "address": "123 Tech Park, Bangalore",
  "category": "IT_SERVICES"
}
```

> [!NOTE]
> When a vendor is registered, the system auto-creates a user account with the VENDOR role using the vendor's email and a system-generated temporary password.

---

## Module 4: Purchase Requests (`/api/requests`)

| Method | Endpoint                          | Purpose              | Roles              | Status Codes   |
| ------ | --------------------------------- | -------------------- | ------------------- | -------------- |
| POST   | `/api/requests`                   | Create request       | EMPLOYEE, ADMIN    | 201, 400       |
| GET    | `/api/requests`                   | List requests        | ALL (filtered by role) | 200         |
| GET    | `/api/requests/{id}`              | Get request details  | Owner, MANAGER, PROCUREMENT, ADMIN | 200, 404 |
| PUT    | `/api/requests/{id}`              | Update draft request | EMPLOYEE (owner)   | 200, 400, 404  |
| PUT    | `/api/requests/{id}/submit`       | Submit for approval  | EMPLOYEE (owner)   | 200, 400       |
| PUT    | `/api/requests/{id}/approve`      | Approve request      | MANAGER            | 200, 400       |
| PUT    | `/api/requests/{id}/reject`       | Reject request       | MANAGER            | 200, 400       |
| GET    | `/api/requests/pending-approval`  | Pending approvals    | MANAGER            | 200            |
| POST   | `/api/requests/{id}/comments`     | Add comment          | EMPLOYEE, MANAGER, PROCUREMENT | 201, 400 |
| GET    | `/api/requests/{id}/comments`     | Get comments         | Authorized users   | 200            |

### POST `/api/requests` — Request Body
```json
{
  "title": "Product Launch Website Development",
  "description": "Need a responsive marketing website for Q3 product launch...",
  "category": "IT_SERVICES",
  "estimatedBudget": 500000.00,
  "priority": "HIGH",
  "requiredDate": "2026-09-15"
}
```

**Validation:** title: required, max 255 | description: required | category: required | estimatedBudget: required, > 0 | priority: required, one of LOW/MEDIUM/HIGH/URGENT | requiredDate: required, must be future

---

## Module 5: RFQs (`/api/rfqs`)

| Method | Endpoint                          | Purpose              | Roles               | Status Codes  |
| ------ | --------------------------------- | -------------------- | -------------------- | ------------- |
| POST   | `/api/rfqs`                       | Create RFQ           | PROCUREMENT_OFFICER  | 201, 400      |
| GET    | `/api/rfqs`                       | List RFQs            | PROCUREMENT_OFFICER, ADMIN | 200     |
| GET    | `/api/rfqs/{id}`                  | Get RFQ details      | PROCUREMENT_OFFICER, ADMIN, VENDOR* | 200, 404 |
| POST   | `/api/rfqs/{id}/invite-vendors`   | Invite vendors       | PROCUREMENT_OFFICER  | 200, 400      |
| PUT    | `/api/rfqs/{id}/close`            | Close RFQ            | PROCUREMENT_OFFICER  | 200, 400      |
| GET    | `/api/rfqs/my-invitations`        | Vendor's RFQ invitations | VENDOR          | 200           |

### POST `/api/rfqs` — Request Body
```json
{
  "requestId": 5,
  "title": "RFQ - Website Development",
  "description": "Seeking quotations for responsive marketing website...",
  "deadline": "2026-07-15T18:00:00",
  "terms": "Payment: 50% advance, 50% on delivery. Warranty: 3 months."
}
```

### POST `/api/rfqs/{id}/invite-vendors` — Request Body
```json
{
  "vendorIds": [1, 3, 5, 7]
}
```

---

## Module 6: Quotations (`/api/rfqs/{rfqId}/quotations`)

| Method | Endpoint                              | Purpose                | Roles               | Status Codes |
| ------ | ------------------------------------- | ---------------------- | -------------------- | ------------ |
| POST   | `/api/rfqs/{rfqId}/quotations`        | Submit quotation       | VENDOR               | 201, 400     |
| GET    | `/api/rfqs/{rfqId}/quotations`        | List quotations for RFQ| PROCUREMENT_OFFICER  | 200          |
| GET    | `/api/rfqs/{rfqId}/quotations/compare`| Comparison matrix      | PROCUREMENT_OFFICER  | 200          |
| PUT    | `/api/rfqs/{rfqId}/quotations/{id}/select` | Select winner    | PROCUREMENT_OFFICER  | 200, 400     |

### POST `/api/rfqs/{rfqId}/quotations` — Request Body
```json
{
  "amount": 450000.00,
  "deliveryDays": 60,
  "terms": "50% advance, 50% on completion",
  "description": "We will use React + Node.js. Includes 3 rounds of revisions..."
}
```

### GET `.../quotations/compare` — Response
```json
{
  "rfqTitle": "RFQ - Website Development",
  "quotations": [
    {
      "id": 1, "vendorName": "TechSolutions", "amount": 450000,
      "deliveryDays": 60, "terms": "50-50 payment", "status": "SUBMITTED"
    },
    {
      "id": 2, "vendorName": "WebCraft", "amount": 380000,
      "deliveryDays": 75, "terms": "30-40-30 payment", "status": "SUBMITTED"
    },
    {
      "id": 3, "vendorName": "DigitalFirst", "amount": 520000,
      "deliveryDays": 45, "terms": "100% on delivery", "status": "SUBMITTED"
    }
  ]
}
```

---

## Module 7: Purchase Orders (`/api/purchase-orders`)

| Method | Endpoint                     | Purpose            | Roles                                | Status Codes |
| ------ | ---------------------------- | ------------------- | ------------------------------------ | ------------ |
| GET    | `/api/purchase-orders`       | List POs            | PROCUREMENT_OFFICER, ADMIN, FINANCE  | 200          |
| GET    | `/api/purchase-orders/{id}`  | Get PO details      | PROCUREMENT, ADMIN, VENDOR*, FINANCE | 200, 404     |
| GET    | `/api/purchase-orders/my-orders` | Vendor's POs    | VENDOR                               | 200          |

> POs are auto-generated by the system when a vendor is selected. No manual create endpoint.

---

## Module 8: Contracts (`/api/contracts`)

| Method | Endpoint                           | Purpose            | Roles                | Status Codes  |
| ------ | ---------------------------------- | ------------------- | -------------------- | ------------- |
| POST   | `/api/contracts`                   | Create contract     | PROCUREMENT_OFFICER  | 201, 400      |
| GET    | `/api/contracts`                   | List contracts      | PROCUREMENT, ADMIN, FINANCE | 200     |
| GET    | `/api/contracts/{id}`              | Get contract details| PROCUREMENT, ADMIN, VENDOR*, FINANCE | 200, 404 |
| PUT    | `/api/contracts/{id}/deliver`      | Mark as delivered   | PROCUREMENT_OFFICER  | 200, 400      |
| GET    | `/api/contracts/my-contracts`      | Vendor's contracts  | VENDOR               | 200           |

### POST `/api/contracts` — Request Body
```json
{
  "poId": 10,
  "startDate": "2026-07-20",
  "endDate": "2026-09-20",
  "deliverables": "1. Homepage design\n2. 5 inner pages\n3. Mobile responsive\n4. Contact form",
  "terms": "Milestone-based delivery. Weekly progress reports required.",
  "penalties": "2% deduction per week of delay, max 10%"
}
```

---

## Module 9: Invoices (`/api/invoices`)

| Method | Endpoint                       | Purpose            | Roles                | Status Codes  |
| ------ | ------------------------------ | ------------------- | -------------------- | ------------- |
| POST   | `/api/invoices`                | Submit invoice      | VENDOR               | 201, 400      |
| GET    | `/api/invoices`                | List invoices       | FINANCE, PROCUREMENT, ADMIN | 200    |
| GET    | `/api/invoices/{id}`           | Get invoice details | FINANCE, PROCUREMENT, ADMIN, VENDOR* | 200, 404 |
| PUT    | `/api/invoices/{id}/verify`    | Verify invoice      | FINANCE_OFFICER      | 200, 400      |
| PUT    | `/api/invoices/{id}/reject`    | Reject invoice      | FINANCE_OFFICER      | 200, 400      |
| GET    | `/api/invoices/pending`        | Pending verification| FINANCE_OFFICER      | 200           |
| GET    | `/api/invoices/my-invoices`    | Vendor's invoices   | VENDOR               | 200           |

### POST `/api/invoices` — Request Body
```json
{
  "contractId": 8,
  "invoiceNumber": "INV-TS-2026-0042",
  "amount": 450000.00,
  "invoiceDate": "2026-09-22",
  "description": "Final invoice for website development as per contract."
}
```

**Validation:** amount: must not exceed PO amount | invoiceNumber: required, unique | contract must be in DELIVERED status

---

## Module 10: Payments (`/api/payments`)

| Method | Endpoint                       | Purpose            | Roles            | Status Codes |
| ------ | ------------------------------ | ------------------- | ---------------- | ------------ |
| POST   | `/api/payments`                | Process payment     | FINANCE_OFFICER  | 201, 400     |
| GET    | `/api/payments`                | List payments       | FINANCE, ADMIN   | 200          |
| GET    | `/api/payments/{id}`           | Get payment details | FINANCE, ADMIN, VENDOR* | 200, 404 |
| PUT    | `/api/payments/{id}/complete`  | Mark as completed   | FINANCE_OFFICER  | 200, 400     |

### POST `/api/payments` — Request Body
```json
{
  "invoiceId": 15,
  "amount": 450000.00,
  "paymentDate": "2026-09-25",
  "paymentMethod": "BANK_TRANSFER",
  "referenceNumber": "UTR20260925XYZ123"
}
```

---

## Module 11: Dashboard (`/api/dashboard`)

| Method | Endpoint                      | Purpose                 | Roles               | Status |
| ------ | ----------------------------- | ----------------------- | -------------------- | ------ |
| GET    | `/api/dashboard/admin`        | Admin stats             | ADMIN                | 200    |
| GET    | `/api/dashboard/employee`     | Employee's request stats| EMPLOYEE             | 200    |
| GET    | `/api/dashboard/manager`      | Pending approvals stats | MANAGER              | 200    |
| GET    | `/api/dashboard/procurement`  | Procurement pipeline    | PROCUREMENT_OFFICER  | 200    |
| GET    | `/api/dashboard/vendor`       | Vendor's activity stats | VENDOR               | 200    |
| GET    | `/api/dashboard/finance`      | Finance overview        | FINANCE_OFFICER      | 200    |

### GET `/api/dashboard/admin` — Response
```json
{
  "totalUsers": 45,
  "activeUsers": 42,
  "totalVendors": 18,
  "requestsByStatus": {
    "DRAFT": 5, "SUBMITTED": 3, "APPROVED": 8,
    "IN_RFQ": 4, "CONTRACTED": 6, "CLOSED": 25
  },
  "totalSpending": 12500000.00,
  "recentActivity": [ ... ]
}
```

---

## Module 12: Audit Logs (`/api/audit-logs`)

| Method | Endpoint          | Purpose             | Roles | Status |
| ------ | ----------------- | -------------------- | ----- | ------ |
| GET    | `/api/audit-logs` | List audit logs (paginated, filterable) | ADMIN | 200 |

**Query Parameters:** `userId`, `entityType`, `action`, `startDate`, `endDate`, `page`, `size`

---

# JWT Security Design

## Login Flow (Step-by-Step)

1. User submits email + password to `POST /api/auth/login`
2. `AuthService` loads user from DB by email
3. If user not found or inactive → throw `UnauthorizedException`
4. `BCryptPasswordEncoder.matches(rawPassword, storedHash)` — if false → throw `UnauthorizedException`
5. Generate JWT token containing: `sub` (user ID), `email`, `roles` (list), `iat` (issued at), `exp` (expiry = now + 24h)
6. Sign token with HMAC-SHA256 using a secret key from `application.properties`
7. Return `AuthResponse` with token + user details

## Token Structure

```
Header:  { "alg": "HS256", "typ": "JWT" }
Payload: { "sub": "1", "email": "amit@company.com", "roles": ["PROCUREMENT_OFFICER"], "iat": 1749724800, "exp": 1749811200 }
Signature: HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

## Token Validation (Every Request)

1. `JwtAuthenticationFilter` intercepts every request (except public paths)
2. Extracts `Authorization: Bearer <token>` header
3. Parses token → validates signature, checks expiry
4. Extracts userId and roles from claims
5. Loads user from DB, creates `UsernamePasswordAuthenticationToken`
6. Sets `SecurityContextHolder` with authenticated user
7. Request proceeds to controller

## Endpoint Security Matrix

| Path Pattern                    | HTTP Method | Allowed Roles                         |
| ------------------------------- | ----------- | ------------------------------------- |
| `/api/auth/**`                  | ALL         | PUBLIC (permitAll)                    |
| `/api/users/**`                 | ALL         | ADMIN                                 |
| `/api/users/me`                 | GET         | ALL AUTHENTICATED                     |
| `/api/vendors/**`               | POST, PUT   | PROCUREMENT_OFFICER                   |
| `/api/vendors/**`               | GET         | PROCUREMENT_OFFICER, ADMIN            |
| `/api/requests`                 | POST        | EMPLOYEE, ADMIN                       |
| `/api/requests/pending-approval`| GET         | MANAGER                               |
| `/api/requests/*/approve`       | PUT         | MANAGER                               |
| `/api/requests/*/reject`        | PUT         | MANAGER                               |
| `/api/rfqs`                     | POST        | PROCUREMENT_OFFICER                   |
| `/api/rfqs/*/invite-vendors`    | POST        | PROCUREMENT_OFFICER                   |
| `/api/rfqs/my-invitations`      | GET         | VENDOR                                |
| `/api/rfqs/*/quotations`        | POST        | VENDOR                                |
| `/api/rfqs/*/quotations/compare`| GET         | PROCUREMENT_OFFICER                   |
| `/api/rfqs/*/quotations/*/select`| PUT        | PROCUREMENT_OFFICER                   |
| `/api/contracts`                | POST        | PROCUREMENT_OFFICER                   |
| `/api/contracts/*/deliver`      | PUT         | PROCUREMENT_OFFICER                   |
| `/api/contracts/my-contracts`   | GET         | VENDOR                                |
| `/api/invoices`                 | POST        | VENDOR                                |
| `/api/invoices/*/verify`        | PUT         | FINANCE_OFFICER                       |
| `/api/invoices/*/reject`        | PUT         | FINANCE_OFFICER                       |
| `/api/invoices/pending`         | GET         | FINANCE_OFFICER                       |
| `/api/payments`                 | POST        | FINANCE_OFFICER                       |
| `/api/payments/*/complete`      | PUT         | FINANCE_OFFICER                       |
| `/api/dashboard/admin`          | GET         | ADMIN                                 |
| `/api/dashboard/procurement`    | GET         | PROCUREMENT_OFFICER                   |
| `/api/dashboard/vendor`         | GET         | VENDOR                                |
| `/api/dashboard/finance`        | GET         | FINANCE_OFFICER                       |
| `/api/audit-logs`               | GET         | ADMIN                                 |
| `/swagger-ui/**`                | GET         | PUBLIC                                |
| `/v3/api-docs/**`               | GET         | PUBLIC                                |
