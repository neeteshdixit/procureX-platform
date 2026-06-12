# ProcureX PRD — Part 4: Architecture Diagrams

> All diagrams use Mermaid syntax for rendering.

---

## Diagram 1: High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend - React + Material UI"
        UI[React SPA]
        MUI[Material UI Components]
        AXIOS[Axios HTTP Client]
        ROUTER[React Router]
        STORE[Context API / State]
    end

    subgraph "Backend - Spring Boot"
        CTRL[REST Controllers]
        SEC[Spring Security + JWT Filter]
        SVC[Service Layer]
        REPO[Repository Layer - Spring Data JPA]
        MAP[DTO Mappers]
        EXC[Global Exception Handler]
        AUD[Audit Interceptor]
        SWAGGER[Swagger / OpenAPI]
    end

    subgraph "Database - PostgreSQL"
        DB[(PostgreSQL)]
    end

    UI --> AXIOS
    AXIOS -->|HTTP/REST + JWT| SEC
    SEC --> CTRL
    CTRL --> SVC
    SVC --> REPO
    SVC --> MAP
    REPO --> DB
    CTRL --> SWAGGER
    SVC --> AUD
```

---

## Diagram 2: System Context Diagram

```mermaid
graph TB
    EMP["👤 Employee<br/>(Creates Requests)"]
    MGR["👤 Manager<br/>(Approves Requests)"]
    PRO["👤 Procurement Officer<br/>(Manages RFQs, POs, Contracts)"]
    VEN["🏢 Vendor<br/>(Submits Quotations & Invoices)"]
    FIN["👤 Finance Officer<br/>(Processes Payments)"]
    ADM["👤 Admin<br/>(Manages System)"]

    SYS["🖥️ ProcureX Platform<br/>Java + React + PostgreSQL"]

    EMP -->|Create & track requests| SYS
    MGR -->|Approve / reject requests| SYS
    PRO -->|Manage procurement lifecycle| SYS
    VEN -->|Submit quotations & invoices| SYS
    FIN -->|Verify invoices & process payments| SYS
    ADM -->|Manage users, roles & view logs| SYS

    SYS -->|Status updates & notifications| EMP
    SYS -->|Pending approval alerts| MGR
    SYS -->|RFQ invitations| VEN
    SYS -->|Payment confirmations| VEN
```

---

## Diagram 3: User Flow Diagram

```mermaid
graph TD
    START([User Opens ProcureX]) --> LOGIN[Login Page]
    LOGIN -->|Valid Credentials| AUTH{Check Role}
    LOGIN -->|Invalid| ERROR[Show Error Message]
    ERROR --> LOGIN

    AUTH -->|ADMIN| AD[Admin Dashboard]
    AUTH -->|EMPLOYEE| ED[Employee Dashboard]
    AUTH -->|MANAGER| MD[Manager Dashboard]
    AUTH -->|PROCUREMENT_OFFICER| PD[Procurement Dashboard]
    AUTH -->|VENDOR| VD[Vendor Dashboard]
    AUTH -->|FINANCE_OFFICER| FD[Finance Dashboard]

    ED --> CR[Create Request]
    ED --> MR[My Requests]
    CR --> DRAFT[Save as Draft]
    DRAFT --> SUB[Submit for Approval]

    MD --> PA[Pending Approvals]
    PA --> APR[Approve]
    PA --> REJ[Reject]

    PD --> CRFQ[Create RFQ]
    PD --> IV[Invite Vendors]
    PD --> CMP[Compare Quotations]
    PD --> SEL[Select Vendor]
    PD --> CC[Create Contract]

    VD --> VRFQ[View RFQs]
    VRFQ --> SQ[Submit Quotation]
    VD --> SI[Submit Invoice]

    FD --> VI[Verify Invoices]
    VI --> PP[Process Payment]
```

---

## Diagram 4: Procurement Lifecycle Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Employee Creates Request]
    B --> C{Save as Draft?}
    C -->|Yes| D[DRAFT - Editable]
    D --> E[Employee Submits]
    C -->|No| E
    E --> F[SUBMITTED]
    F --> G{Manager Decision}
    G -->|Approve| H[APPROVED]
    G -->|Reject| I[REJECTED]
    I --> J{Employee Resubmits?}
    J -->|Yes| D
    J -->|No| END1([Request Abandoned])

    H --> K[Procurement Creates RFQ]
    K --> L[IN_RFQ]
    L --> M[Invite Vendors]
    M --> N[Vendors Submit Quotations]
    N --> O[RFQ Deadline Passes]
    O --> P[Procurement Compares Quotations]
    P --> Q[Select Winning Vendor]
    Q --> R[PO Auto-Generated]
    R --> S[PO_ISSUED]
    S --> T[Create Contract]
    T --> U[CONTRACTED]
    U --> V[Vendor Delivers Work]
    V --> W[DELIVERED]
    W --> X[Vendor Submits Invoice]
    X --> Y[INVOICED]
    Y --> Z{Finance Verifies}
    Z -->|Valid| AA[Invoice VERIFIED]
    Z -->|Invalid| AB[Invoice REJECTED]
    AB --> X
    AA --> AC[Finance Processes Payment]
    AC --> AD[PAID]
    AD --> AE[CLOSED]
    AE --> END2([Complete])
```

---

## Diagram 5: Role Interaction Diagram

```mermaid
graph LR
    subgraph "Internal Users"
        ADMIN["🔧 Admin"]
        EMP["📝 Employee"]
        MGR["✅ Manager"]
        PROC["📋 Procurement"]
        FIN["💰 Finance"]
    end

    subgraph "External Users"
        VEND["🏢 Vendor"]
    end

    subgraph "Core Entities"
        REQ["Purchase Request"]
        RFQ["RFQ"]
        QUO["Quotation"]
        PO["Purchase Order"]
        CON["Contract"]
        INV["Invoice"]
        PAY["Payment"]
    end

    EMP -->|creates| REQ
    MGR -->|approves| REQ
    PROC -->|creates| RFQ
    PROC -->|invites to| VEND
    VEND -->|submits| QUO
    PROC -->|selects from| QUO
    PROC -->|generates| PO
    PROC -->|creates| CON
    VEND -->|submits| INV
    FIN -->|verifies| INV
    FIN -->|processes| PAY
    ADMIN -->|manages| EMP
    ADMIN -->|manages| MGR
    ADMIN -->|manages| PROC
    ADMIN -->|manages| FIN
```

---

## Diagram 6: Request State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Employee creates
    DRAFT --> SUBMITTED : Submit for approval
    SUBMITTED --> APPROVED : Manager approves
    SUBMITTED --> REJECTED : Manager rejects
    REJECTED --> DRAFT : Employee edits
    APPROVED --> IN_RFQ : RFQ created
    IN_RFQ --> PO_ISSUED : Vendor selected
    PO_ISSUED --> CONTRACTED : Contract created
    CONTRACTED --> DELIVERED : Delivery confirmed
    DELIVERED --> INVOICED : Invoice submitted
    INVOICED --> PAID : Payment processed
    PAID --> CLOSED : Auto-close
    CLOSED --> [*]
```

---

## Diagram 7: RFQ State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Create RFQ
    DRAFT --> OPEN : Invite vendors
    OPEN --> CLOSED : Deadline / manual close
    CLOSED --> [*]
```

---

## Diagram 8: Contract State Diagram

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Contract created
    ACTIVE --> DELIVERED : Delivery confirmed
    ACTIVE --> TERMINATED : Early termination
    DELIVERED --> [*]
    TERMINATED --> [*]
```

---

## Diagram 9: Invoice State Diagram

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Vendor submits
    SUBMITTED --> VERIFIED : Finance verifies
    SUBMITTED --> REJECTED : Finance rejects
    REJECTED --> SUBMITTED : Vendor resubmits
    VERIFIED --> [*]
```

---

## Diagram 10: Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : has
    USERS ||--o{ PURCHASE_REQUESTS : creates
    USERS ||--o{ REQUEST_COMMENTS : writes
    PURCHASE_REQUESTS ||--o{ REQUEST_COMMENTS : has
    PURCHASE_REQUESTS ||--o| RFQS : generates
    RFQS ||--o{ VENDOR_INVITATIONS : has
    VENDORS ||--o{ VENDOR_INVITATIONS : receives
    RFQS ||--o{ QUOTATIONS : receives
    VENDORS ||--o{ QUOTATIONS : submits
    QUOTATIONS ||--o| PURCHASE_ORDERS : generates
    VENDORS ||--o{ PURCHASE_ORDERS : receives
    PURCHASE_ORDERS ||--o| CONTRACTS : creates
    CONTRACTS ||--o{ INVOICES : has
    VENDORS ||--o{ INVOICES : submits
    INVOICES ||--o| PAYMENTS : triggers
    USERS ||--o{ AUDIT_LOGS : generates
    USERS ||--o{ NOTIFICATIONS : receives
    VENDORS ||--|| USERS : linked_to

    USERS {
        bigint id PK
        string email UK
        string password
        string full_name
        string phone
        string department
        boolean is_active
        timestamp created_at
    }

    ROLES {
        bigint id PK
        string name UK
    }

    USER_ROLES {
        bigint user_id FK
        bigint role_id FK
    }

    VENDORS {
        bigint id PK
        string company_name
        string contact_person
        string email UK
        string phone
        string address
        string category
        bigint user_id FK
        boolean is_active
    }

    PURCHASE_REQUESTS {
        bigint id PK
        string title
        text description
        string category
        decimal estimated_budget
        string priority
        date required_date
        string status
        bigint requester_id FK
        bigint approver_id FK
        string rejection_reason
        timestamp created_at
        timestamp updated_at
    }

    RFQS {
        bigint id PK
        string title
        text description
        timestamp deadline
        text terms
        string status
        bigint request_id FK
        bigint created_by FK
        timestamp created_at
    }

    QUOTATIONS {
        bigint id PK
        decimal amount
        integer delivery_days
        text terms
        text description
        string status
        bigint rfq_id FK
        bigint vendor_id FK
        timestamp submitted_at
    }

    PURCHASE_ORDERS {
        bigint id PK
        string po_number UK
        decimal amount
        date delivery_date
        text terms
        string status
        bigint quotation_id FK
        bigint vendor_id FK
        bigint request_id FK
        timestamp created_at
    }

    CONTRACTS {
        bigint id PK
        date start_date
        date end_date
        text deliverables
        text terms
        text penalties
        string status
        bigint po_id FK
        bigint vendor_id FK
        timestamp created_at
    }

    INVOICES {
        bigint id PK
        string invoice_number UK
        decimal amount
        date invoice_date
        text description
        string status
        bigint contract_id FK
        bigint vendor_id FK
        timestamp submitted_at
    }

    PAYMENTS {
        bigint id PK
        decimal amount
        date payment_date
        string payment_method
        string reference_number
        string status
        bigint invoice_id FK
        timestamp created_at
    }
```

---

## Diagram 11: Database Relationship Diagram

```mermaid
graph TD
    subgraph "Identity & Access"
        USERS["users"]
        ROLES["roles"]
        UR["user_roles"]
    end

    subgraph "Vendor Management"
        VENDORS["vendors"]
    end

    subgraph "Request & Approval"
        PR["purchase_requests"]
        RC["request_comments"]
    end

    subgraph "Sourcing"
        RFQ["rfqs"]
        VI["vendor_invitations"]
        QUO["quotations"]
    end

    subgraph "Ordering & Contracting"
        PO["purchase_orders"]
        CON["contracts"]
    end

    subgraph "Finance"
        INV["invoices"]
        PAY["payments"]
    end

    subgraph "System"
        AL["audit_logs"]
        NOTIF["notifications"]
    end

    USERS --- UR --- ROLES
    USERS -->|requester_id| PR
    USERS -->|user_id| RC
    VENDORS -->|user_id| USERS
    PR -->|request_id| RFQ
    RFQ -->|rfq_id| VI
    VENDORS -->|vendor_id| VI
    RFQ -->|rfq_id| QUO
    VENDORS -->|vendor_id| QUO
    QUO -->|quotation_id| PO
    PO -->|po_id| CON
    CON -->|contract_id| INV
    VENDORS -->|vendor_id| INV
    INV -->|invoice_id| PAY
    USERS -->|user_id| AL
    USERS -->|user_id| NOTIF
```

---

## Diagram 12: Approval Workflow Diagram

```mermaid
flowchart TD
    A[Employee Creates Request] --> B[Status: DRAFT]
    B --> C[Employee Submits]
    C --> D[Status: SUBMITTED]
    D --> E{Manager Reviews}
    E -->|Approves with comment| F[Status: APPROVED]
    E -->|Rejects with mandatory comment| G[Status: REJECTED]
    G --> H{Employee Action}
    H -->|Edits and Resubmits| B
    H -->|Abandons| I([Request Abandoned])
    F --> J[Available for RFQ Creation]
```

---

## Diagram 13: Authentication Flow Diagram

```mermaid
sequenceDiagram
    participant U as User/Browser
    participant R as React Frontend
    participant S as Spring Security Filter
    participant A as AuthController
    participant SV as AuthService
    participant DB as PostgreSQL

    Note over U,DB: LOGIN FLOW
    U->>R: Enter email + password
    R->>A: POST /api/auth/login
    A->>SV: authenticate(email, password)
    SV->>DB: Find user by email
    DB-->>SV: User entity
    SV->>SV: BCrypt.matches(password, hash)
    alt Valid credentials
        SV->>SV: Generate JWT with userId, email, roles
        SV-->>A: AuthResponse(token, user info)
        A-->>R: 200 OK + JWT + user details
        R->>R: Store JWT in localStorage
        R->>R: Redirect to role-based dashboard
    else Invalid credentials
        SV-->>A: throw AuthException
        A-->>R: 401 Unauthorized
        R->>U: Show error message
    end

    Note over U,DB: AUTHENTICATED REQUEST
    U->>R: Click "My Requests"
    R->>S: GET /api/requests (Header: Bearer JWT)
    S->>S: Extract JWT from Authorization header
    S->>S: Validate token signature & expiry
    alt Token valid
        S->>S: Set SecurityContext with user details
        S->>A: Forward request to controller
        A->>SV: getRequests(userId)
        SV->>DB: Query
        DB-->>SV: Results
        SV-->>A: DTO list
        A-->>R: 200 OK + data
        R->>U: Render table
    else Token invalid/expired
        S-->>R: 401 Unauthorized
        R->>R: Clear localStorage
        R->>U: Redirect to login
    end
```

---

## Diagram 14: Module Dependency Diagram

```mermaid
graph TD
    subgraph "Presentation Layer"
        AUTH_C["AuthController"]
        USER_C["UserController"]
        VENDOR_C["VendorController"]
        REQ_C["RequestController"]
        RFQ_C["RfqController"]
        QUO_C["QuotationController"]
        PO_C["PurchaseOrderController"]
        CON_C["ContractController"]
        INV_C["InvoiceController"]
        PAY_C["PaymentController"]
        DASH_C["DashboardController"]
        AUDIT_C["AuditLogController"]
    end

    subgraph "Service Layer"
        AUTH_S["AuthService"]
        USER_S["UserService"]
        VENDOR_S["VendorService"]
        REQ_S["RequestService"]
        RFQ_S["RfqService"]
        QUO_S["QuotationService"]
        PO_S["PurchaseOrderService"]
        CON_S["ContractService"]
        INV_S["InvoiceService"]
        PAY_S["PaymentService"]
        DASH_S["DashboardService"]
        AUDIT_S["AuditLogService"]
    end

    subgraph "Cross-Cutting"
        SEC["SecurityConfig"]
        JWT["JwtUtil"]
        EXH["GlobalExceptionHandler"]
        AUDF["AuditFilter"]
    end

    AUTH_C --> AUTH_S
    USER_C --> USER_S
    VENDOR_C --> VENDOR_S
    REQ_C --> REQ_S
    RFQ_C --> RFQ_S
    QUO_C --> QUO_S
    PO_C --> PO_S
    CON_C --> CON_S
    INV_C --> INV_S
    PAY_C --> PAY_S
    DASH_C --> DASH_S
    AUDIT_C --> AUDIT_S

    RFQ_S --> REQ_S
    QUO_S --> RFQ_S
    PO_S --> QUO_S
    CON_S --> PO_S
    INV_S --> CON_S
    PAY_S --> INV_S

    AUTH_S --> JWT
    SEC --> JWT
    ALL_CTRL["All Controllers"] -.-> EXH
    ALL_CTRL -.-> AUDF
```
