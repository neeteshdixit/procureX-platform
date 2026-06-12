# ProcureX — Product Requirements Document

## Business Requirement Lifecycle Management Platform

| Field              | Value                                      |
| ------------------ | ------------------------------------------ |
| **Document ID**    | PRD-PROCUREX-2026-001                      |
| **Version**        | 1.0                                        |
| **Date**           | June 12, 2026                              |
| **Author**         | Principal Product & Architecture Team      |
| **Status**         | Final — Ready for Development              |
| **Project Type**   | 15-Day MVP — Full Stack Java + React       |
| **Classification** | Internal — Engineering Use Only            |

---

# 1. Executive Summary

ProcureX is a centralized procurement lifecycle management platform purpose-built for Small and Medium Enterprises (SMEs). It replaces fragmented, manual procurement processes — spreadsheets, emails, WhatsApp messages, and paper approvals — with a single, auditable, role-based digital platform.

The platform manages the **complete lifecycle** of any business requirement: from the moment an employee raises a need (e.g., "We need a new website" or "We need 50 laptops") all the way through approval, vendor selection, contract creation, work delivery, invoicing, and final payment.

**Key Value Propositions:**

- **Single Source of Truth:** All procurement data lives in one place — no more scattered Excel files.
- **Role-Based Workflows:** Each user (Admin, Employee, Manager, Procurement Officer, Vendor, Finance Officer) sees only what they need and can do only what their role permits.
- **Automated State Tracking:** Every request moves through a well-defined state machine (Draft → Submitted → Approved → In RFQ → PO Issued → Contracted → Delivered → Paid → Closed), eliminating manual status tracking.
- **Full Audit Trail:** Every action is logged — who did what, when, and what changed.
- **Vendor Portal:** External vendors can log in, view RFQs, submit quotations, and upload invoices — no more email back-and-forth.
- **Real-Time Analytics:** Dashboards show spending trends, vendor performance, pending approvals, and procurement pipeline health.

**Technical Summary:**

| Layer      | Technology                         |
| ---------- | ---------------------------------- |
| Backend    | Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA, Hibernate |
| Frontend   | React 18, Material UI (MUI)        |
| Database   | PostgreSQL 15+                     |
| API Docs   | Swagger / OpenAPI 3.0              |
| Build      | Maven (Backend), npm (Frontend)    |
| VCS        | Git / GitHub                       |

**Scope:** This is a **15-day MVP** designed to run entirely on a local machine. No microservices, no Kafka, no Kubernetes, no cloud deployment. The goal is a fully functional, interview-ready portfolio project that demonstrates enterprise-grade architecture patterns.

---

# 2. Product Vision

> **"To empower SMEs with a simple, transparent, and auditable procurement management system that transforms chaotic, manual procurement into a streamlined digital workflow — enabling better decisions, faster approvals, and complete visibility across the procurement lifecycle."**

### Vision Pillars

| Pillar               | Description                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| **Simplicity**        | A procurement officer with no technical background should be able to use the system within 10 minutes. |
| **Transparency**      | Every stakeholder — from the requesting employee to the finance officer — should see exactly where a request stands at any moment. |
| **Accountability**    | Every action is logged. Every approval has a name and timestamp. Every change is auditable.       |
| **Speed**             | What used to take days of email chains and WhatsApp messages should now take minutes of structured digital workflow. |
| **Extensibility**     | The monolithic MVP should be architected cleanly enough that it could be decomposed into microservices in a future phase without a rewrite. |

---

# 3. Product Goals

### 3.1 Primary Goals (MVP — 15 Days)

| # | Goal                                                         | Success Metric                              |
|---|--------------------------------------------------------------|---------------------------------------------|
| 1 | Digitize the end-to-end procurement lifecycle                | All 13 lifecycle stages functional           |
| 2 | Implement role-based access control with JWT                 | 6 roles with granular permissions            |
| 3 | Enable vendor self-service (quotation submission, invoicing) | Vendor portal functional with 3+ workflows   |
| 4 | Provide real-time procurement dashboards                     | Dashboard loads in < 2 seconds               |
| 5 | Maintain complete audit trail                                | 100% of state changes logged                 |
| 6 | Demonstrate enterprise-grade architecture patterns           | Clean layered architecture, proper DTOs, validation |

### 3.2 Stretch Goals (Post-MVP)

| # | Goal                            | Notes                                    |
|---|----------------------------------|------------------------------------------|
| 1 | Email notifications              | SMTP integration for approval alerts     |
| 2 | File attachments                  | Upload specs, contracts, invoices as PDFs |
| 3 | Multi-level approval chains       | Director → VP → CFO approval routing     |
| 4 | Budget management                 | Department-level budget tracking          |
| 5 | Vendor rating system              | Post-delivery vendor performance scoring |

---

# 4. Business Objectives

| # | Objective                                          | Measurable Outcome                             |
|---|---------------------------------------------------|------------------------------------------------|
| 1 | Reduce procurement cycle time                     | 60% reduction in average request-to-payment time |
| 2 | Eliminate information silos                        | 100% of procurement data in one system          |
| 3 | Improve approval turnaround                       | Approvals visible in real-time; no lost requests |
| 4 | Enable competitive vendor selection               | Side-by-side quotation comparison for every RFQ |
| 5 | Ensure financial accountability                   | Every payment linked to an approved PO and verified invoice |
| 6 | Provide procurement intelligence                  | Spending analytics by category, vendor, department, and time |
| 7 | Maintain regulatory compliance through audit logs | Every action timestamped and attributed to a user |

---

# 5. Problem Statement

### Current State (As-Is)

Most SMEs manage procurement through a patchwork of disconnected tools:

```
Employee sends requirement → WhatsApp message to Manager
Manager approves → Reply on WhatsApp or verbal approval
Procurement searches vendors → Google, personal contacts, old emails
Quotations received → Email attachments, sometimes forwarded, sometimes lost
Vendor selected → Phone call or email
Purchase Order → Word document or Excel, emailed to vendor
Contract → PDF signed manually, stored in someone's laptop
Invoice → Email attachment, forwarded to Finance
Payment → Manual bank transfer, status tracked in Excel
Reporting → Manual Excel compilation at month-end
```

### Problems Created

| Problem                    | Impact                                                                  |
| -------------------------- | ----------------------------------------------------------------------- |
| **Scattered Information**  | Requirements in WhatsApp, quotations in email, contracts on laptops — no single source of truth |
| **Delayed Approvals**      | Managers forget to respond to WhatsApp messages; requests sit for days  |
| **Poor Visibility**        | Employees have no idea what happened to their request after submission  |
| **Vendor Management**      | No centralized vendor database; same vendor contacted differently each time |
| **Contract Tracking**      | Contracts expire without notice; deliverables not tracked against contract terms |
| **Missing Audit Trail**    | No record of who approved what, when, or why                           |
| **Poor Analytics**         | Month-end reporting requires manual data compilation from 5+ sources   |
| **Compliance Risk**        | No proof that competitive bidding was conducted; no approval chain documentation |

### Desired State (To-Be)

```
Employee creates requirement → ProcureX web form
Manager approves → ProcureX approval screen (one click)
Procurement creates RFQ → ProcureX RFQ module
Vendors submit quotations → ProcureX vendor portal
Procurement compares & selects → ProcureX comparison matrix
PO generated → ProcureX auto-generates PO
Contract created → ProcureX contract module
Vendor delivers → ProcureX delivery confirmation
Invoice submitted → ProcureX vendor portal
Finance verifies & pays → ProcureX payment module
Reports → ProcureX real-time dashboards
```

---

# 6. Target Audience

### Primary Audience

| Audience                | Description                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| **SME Organizations**   | Companies with 20–500 employees that procure services, software, hardware, or consulting |
| **Internal Employees**  | Staff who need to request business resources                       |
| **Procurement Teams**   | 1–5 person teams managing vendor relationships and purchasing      |
| **Finance Teams**       | Staff responsible for invoice verification and payment processing  |
| **External Vendors**    | Suppliers, consultants, and service providers who respond to RFQs  |

### Secondary Audience

| Audience                    | Description                                              |
| --------------------------- | -------------------------------------------------------- |
| **C-Level Executives**      | Need procurement analytics and spending visibility       |
| **IT Administrators**       | Manage system configuration, users, and roles            |
| **Auditors**                | Review procurement audit trails for compliance           |

---

# 7. User Personas

### Persona 1: Rajesh — The Employee (Requester)

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | Marketing Executive                                                       |
| **Age**        | 28                                                                        |
| **Tech Level** | Moderate — comfortable with web apps                                      |
| **Goal**       | "I need to get a new website built for our product launch. I want to submit my requirement and track its progress without chasing people on WhatsApp." |
| **Pain Point** | "I submitted a request 2 weeks ago and I have no idea if it was approved. My manager says he doesn't remember seeing it." |
| **Needs**      | Simple request form, real-time status tracking, notification when status changes |

### Persona 2: Priya — The Manager (Approver)

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | Marketing Manager                                                         |
| **Age**        | 35                                                                        |
| **Tech Level** | Moderate                                                                  |
| **Goal**       | "I want to see all pending requests from my team in one place and approve or reject them quickly with comments." |
| **Pain Point** | "I get requirements on WhatsApp, email, and verbally. I lose track. Sometimes I approve something I shouldn't because I'm rushing." |
| **Needs**      | Approval dashboard, request details view, approve/reject with comments    |

### Persona 3: Amit — The Procurement Officer

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | Procurement Lead                                                          |
| **Age**        | 32                                                                        |
| **Tech Level** | High — power user of Excel and ERP systems                                |
| **Goal**       | "I need to create RFQs, invite vendors, compare quotations side-by-side, and generate POs — all in one place." |
| **Pain Point** | "I spend 3 hours every week compiling quotations from different email threads into an Excel comparison sheet." |
| **Needs**      | RFQ management, vendor database, quotation comparison matrix, PO generation |

### Persona 4: TechSolutions Pvt Ltd — The Vendor

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | IT Services Vendor                                                        |
| **Company**    | 15-person web development firm                                            |
| **Tech Level** | High                                                                      |
| **Goal**       | "I want to see RFQs addressed to me, submit competitive quotations, and track my contracts and payments." |
| **Pain Point** | "I submitted an invoice 45 days ago and have no idea when I'll get paid. I keep calling their procurement guy." |
| **Needs**      | RFQ notifications, quotation submission, contract view, invoice upload, payment status |

### Persona 5: Sneha — The Finance Officer

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | Accounts Payable Executive                                                |
| **Age**        | 30                                                                        |
| **Tech Level** | Moderate                                                                  |
| **Goal**       | "I need to verify invoices against POs and contracts before releasing payment. I need a clear audit trail." |
| **Pain Point** | "I receive invoices by email with no reference to which PO or contract they belong to. I spend hours matching them." |
| **Needs**      | Invoice-PO-Contract matching, payment processing, payment history         |

### Persona 6: Vikram — The Admin

| Attribute      | Detail                                                                    |
| -------------- | ------------------------------------------------------------------------- |
| **Role**       | IT Administrator                                                          |
| **Age**        | 40                                                                        |
| **Tech Level** | Very High                                                                 |
| **Goal**       | "I need to manage users, assign roles, and monitor system health."        |
| **Pain Point** | "When someone joins or leaves, I have to update access in 5 different systems." |
| **Needs**      | User CRUD, role assignment, system configuration, audit log review        |

---

# 8. User Roles

| Role                    | Type       | Description                                                                                   |
| ----------------------- | ---------- | --------------------------------------------------------------------------------------------- |
| **ADMIN**               | Internal   | Full system access. Manages users, roles, and system configuration. Can view all data and reports. |
| **EMPLOYEE**            | Internal   | Creates purchase/service requests. Can only view and track their own requests.                 |
| **MANAGER**             | Internal   | Reviews and approves/rejects requests from employees. Can view requests assigned to them.      |
| **PROCUREMENT_OFFICER** | Internal   | Manages the procurement process: creates RFQs, invites vendors, compares quotations, selects vendors, creates POs and contracts. |
| **VENDOR**              | External   | External user. Views RFQs they're invited to, submits quotations, views awarded contracts, uploads invoices, tracks payment status. |
| **FINANCE_OFFICER**     | Internal   | Verifies invoices against POs/contracts, processes payments, manages payment records.          |

> [!IMPORTANT]
> A single user can have **multiple roles**. For example, in a small SME, the same person might be both MANAGER and PROCUREMENT_OFFICER. The system uses a **many-to-many** relationship between users and roles.

---

# 9. Role Permission Matrix

### 9.1 Module-Level Permissions

| Module / Action               | ADMIN | EMPLOYEE | MANAGER | PROCUREMENT_OFFICER | VENDOR | FINANCE_OFFICER |
| ----------------------------- | :---: | :------: | :-----: | :-----------------: | :----: | :-------------: |
| **User Management**           |       |          |         |                     |        |                 |
| Create User                   | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| View All Users                | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| Update User                   | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| Deactivate User               | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| Assign Roles                  | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| **Purchase Requests**         |       |          |         |                     |        |                 |
| Create Request                | ✅    | ✅       | ❌      | ❌                  | ❌     | ❌              |
| View Own Requests             | ✅    | ✅       | ✅      | ✅                  | ❌     | ✅              |
| View All Requests             | ✅    | ❌       | ❌      | ✅                  | ❌     | ✅              |
| Approve/Reject Request        | ❌    | ❌       | ✅      | ❌                  | ❌     | ❌              |
| Add Comments                  | ✅    | ✅       | ✅      | ✅                  | ❌     | ❌              |
| **RFQ Management**            |       |          |         |                     |        |                 |
| Create RFQ                    | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| View RFQs                     | ✅    | ❌       | ❌      | ✅                  | ✅*    | ❌              |
| Invite Vendors to RFQ         | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| Close RFQ                     | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| **Quotation Management**      |       |          |         |                     |        |                 |
| Submit Quotation              | ❌    | ❌       | ❌      | ❌                  | ✅     | ❌              |
| View Quotations               | ✅    | ❌       | ❌      | ✅                  | ✅*    | ❌              |
| Compare Quotations            | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| Select Vendor                 | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| **Purchase Orders**           |       |          |         |                     |        |                 |
| Create PO                     | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| View POs                      | ✅    | ❌       | ❌      | ✅                  | ✅*    | ✅              |
| **Contract Management**       |       |          |         |                     |        |                 |
| Create Contract               | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| View Contracts                | ✅    | ❌       | ❌      | ✅                  | ✅*    | ✅              |
| Mark Delivered                | ❌    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| **Invoice Management**        |       |          |         |                     |        |                 |
| Submit Invoice                | ❌    | ❌       | ❌      | ❌                  | ✅     | ❌              |
| View Invoices                 | ✅    | ❌       | ❌      | ✅                  | ✅*    | ✅              |
| Verify Invoice                | ❌    | ❌       | ❌      | ❌                  | ❌     | ✅              |
| **Payment Management**        |       |          |         |                     |        |                 |
| Process Payment               | ❌    | ❌       | ❌      | ❌                  | ❌     | ✅              |
| View Payment Status           | ✅    | ❌       | ❌      | ✅                  | ✅*    | ✅              |
| **Reports & Dashboard**       |       |          |         |                     |        |                 |
| View Admin Dashboard          | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |
| View Procurement Dashboard    | ✅    | ❌       | ❌      | ✅                  | ❌     | ❌              |
| View Finance Dashboard        | ✅    | ❌       | ❌      | ❌                  | ❌     | ✅              |
| View Vendor Dashboard         | ❌    | ❌       | ❌      | ❌                  | ✅     | ❌              |
| View Reports                  | ✅    | ❌       | ❌      | ✅                  | ❌     | ✅              |
| **Audit Logs**                |       |          |         |                     |        |                 |
| View Audit Logs               | ✅    | ❌       | ❌      | ❌                  | ❌     | ❌              |

> **✅* (Vendor):** Vendors can only view data **related to themselves** — RFQs they're invited to, their own quotations, POs/contracts awarded to them, their own invoices, and payments to them.

---

# 10. System Scope

### 10.1 In Scope (MVP)

| # | Feature                              | Description                                                    |
|---|--------------------------------------|----------------------------------------------------------------|
| 1 | User Authentication & Authorization | JWT-based login, role-based access control for 6 roles          |
| 2 | User Management                     | CRUD operations for users, role assignment (Admin only)         |
| 3 | Purchase Request Management         | Create, submit, track requests with status workflow             |
| 4 | Approval Workflow                   | Manager approval/rejection with comments                        |
| 5 | RFQ Management                      | Create RFQs from approved requests, set deadlines               |
| 6 | Vendor Management                   | Register vendors, maintain vendor database                      |
| 7 | Vendor Invitation                   | Invite specific vendors to specific RFQs                        |
| 8 | Quotation Management                | Vendors submit quotations; procurement compares them            |
| 9 | Vendor Selection                    | Select winning vendor from quotation comparison                 |
| 10| Purchase Order Generation           | Create POs linked to selected quotations                        |
| 11| Contract Management                 | Create contracts linked to POs, track delivery status           |
| 12| Invoice Management                  | Vendors submit invoices; finance verifies against PO/contract   |
| 13| Payment Processing                  | Finance processes payments; payment status tracking             |
| 14| Dashboard & Analytics               | Role-specific dashboards with key metrics                       |
| 15| Audit Logging                       | Complete action audit trail                                     |
| 16| Request Comments                    | Threaded comments on purchase requests                          |
| 17| Notifications (In-App)             | Basic in-app notifications for status changes                   |
| 18| Swagger API Documentation           | Auto-generated REST API documentation                           |

### 10.2 Out of Scope (Post-MVP / Future Phases)

| # | Feature                        | Reason for Exclusion                           |
|---|-------------------------------|------------------------------------------------|
| 1 | Email/SMS Notifications       | Requires external SMTP/SMS service integration |
| 2 | File Upload/Attachments       | Adds complexity; not critical for MVP demo     |
| 3 | Multi-level Approval Chains   | Single-manager approval sufficient for MVP     |
| 4 | Budget Management             | Department budget tracking is a Phase 2 feature|
| 5 | Vendor Rating/Scoring         | Post-delivery rating is a Phase 2 feature      |
| 6 | Multi-currency Support        | INR only for MVP                               |
| 7 | Multi-language (i18n)         | English only for MVP                           |
| 8 | Microservices Architecture    | Monolith for MVP; clean enough to decompose later |
| 9 | Message Queues (Kafka/RabbitMQ)| Not needed for monolith                        |
| 10| Container Orchestration (K8s)| Local deployment only                          |
| 11| Cloud Deployment             | Runs on localhost                              |
| 12| Mobile Application           | Web-only for MVP                               |
| 13| SSO / OAuth2 Integration     | JWT-only for MVP                               |
| 14| Advanced Reporting (PDF/Excel export) | Screen-based reports sufficient for MVP |
