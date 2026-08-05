# HRMS CRM — Architecture Foundation Document

**Document Type:** Architecture Foundation
**Version:** 1.0
**Status:** Draft — Awaiting Review

---

## 1. Product Vision

The HRMS CRM is a production-grade, web-based Human Resource Management System designed to centralize and streamline core HR operations for an organization — employee lifecycle management, attendance, leave, payroll, document/KYC tracking, and HR reporting — within a single, secure, role-governed platform.

The system is intended to serve as the operational backbone for HR administration, giving organizational leadership (Super Admin) and HR operational staff (Admin) a reliable, auditable, and consistent way to manage the workforce, with a clear separation between governance-level control and day-to-day operational execution.

The product is being built for long-term ownership by the organization: correctness, auditability, and maintainability take priority over speed of initial delivery.

---

## 2. Architecture Goals

- Establish a clear, layered architecture that separates presentation, business logic, and data persistence concerns.
- Enforce role-based access control (RBAC) as a first-class architectural concern, not an afterthought bolted onto the UI.
- Ensure every module (Employee, Attendance, Leave, Payroll, etc.) is independently reasoned-about and loosely coupled from the others, while sharing common cross-cutting services (auth, audit, notifications).
- Design for auditability from day one — every material change to sensitive data (employee records, payroll, admin actions) must be traceable to a user, action, and timestamp.
- Design for extensibility — the current two-role model (Super Admin, Admin) must not structurally block the future introduction of additional roles (e.g., Employee self-service, Manager) without a rewrite.
- Keep the architecture provider-consistent by standardizing on the Supabase platform (Postgres, Auth, Storage) as the system of record, rather than mixing in ad hoc external services.
- Favor explicit, verifiable security boundaries (e.g., database-level policy enforcement) over trust placed solely in application-layer checks.

---

## 3. Design Principles

1. **Least privilege by default** — every role starts with no access; permissions are explicitly granted, never implicitly inherited.
2. **Single source of truth** — the database is the authority for data and, where possible, for access control enforcement; the frontend reflects state, it does not define it.
3. **Separation of concerns** — presentation (Next.js/UI), business rules, and data access are architecturally distinct layers, even where Supabase collapses some backend concerns.
4. **Auditability over convenience** — destructive or sensitive operations (deletes, payroll changes, admin management) must be logged before they are considered "done," not retrofitted later.
5. **Consistency over cleverness** — common patterns (module structure, permission checks, audit logging) should be applied uniformly across all 13 modules rather than solved per-module.
6. **Fail closed, not open** — in any ambiguous authorization scenario, access must default to denied.
7. **Traceability** — every functional requirement in this document should be traceable to a module and a role responsibility; nothing is implemented that isn't traceable back to a stated requirement.
8. **Explicit over assumed** — where business rules are not yet defined (e.g., payroll computation logic, leave accrual policy), the architecture must accommodate them without requiring the system to guess at them now.

---

## 4. Functional Scope

The system's functional scope, per the provided business requirements, includes the following capability areas:

- **Dashboard** — consolidated operational overview for HR staff.
- **Employee Management** — employee record lifecycle (create, update, deactivate/delete, view).
- **Attendance Management** — tracking and management of employee attendance records.
- **Leave Management** — management of employee leave requests and balances.
- **Payroll Management** — management of employee payroll-related data and processing.
- **Holiday Calendar** — organizational holiday scheduling.
- **Department Management** — organizational department structure.
- **Designation Management** — job title/designation structure.
- **Employee Documents (KYC)** — storage and management of employee identity/compliance documents.
- **Reports** — reporting across HR data domains.
- **Notifications** — system-driven alerts/communications to users.
- **Audit Logs** — record of system and user actions for accountability.
- **Settings** — system-level configuration, scoped to Super Admin.

This document defines the architectural treatment of these areas at a foundational level. It does not define detailed feature behavior within each module — that is a subsequent design phase.

---

## 5. Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Reliability** | The system must behave predictably and consistently for HR-critical operations (payroll, attendance, leave); silent failures are unacceptable. |
| **Auditability** | All create/update/delete actions on sensitive modules (Employee, Payroll, Admin management) must be attributable to a user and timestamp. |
| **Security** | Access control must be enforced at both application and data layers; sensitive documents (KYC) require controlled, non-public storage access. |
| **Maintainability** | The codebase must support long-term evolution — new modules or roles should be addable without structural rewrites. |
| **Availability** | The system should be architected assuming standard business-hours-critical usage; formal uptime/SLA targets are not yet defined (see Open Questions). |
| **Performance** | The system should be responsive for typical HR administrative workloads; no specific latency/throughput targets have been provided (see Open Questions). |
| **Data Integrity** | Payroll, attendance, and leave data require strong consistency guarantees given their downstream financial/compliance impact. |
| **Compliance** | KYC document handling implies a baseline expectation of data privacy and controlled access; specific regulatory frameworks are not yet specified (see Open Questions). |

---

## 6. Core Modules List

1. Dashboard
2. Employee Management
3. Attendance Management
4. Leave Management
5. Payroll Management
6. Holiday Calendar
7. Department Management
8. Designation Management
9. Employee Documents (KYC)
10. Reports
11. Notifications
12. Audit Logs
13. Settings

Additionally, the following are treated as **cross-cutting architectural concerns** shared across the modules above, rather than standalone business modules:

- Authentication & Session Management
- Authorization / Role-Permission Enforcement
- Audit Logging Infrastructure (distinct from the user-facing "Audit Logs" module, which is the presentation of this infrastructure's output)

---

## 7. User Roles

As defined by current business requirements, the system supports exactly two roles:

1. **Super Admin**
2. **Admin**

No other roles (e.g., Employee self-service, Manager, HR Executive) are in scope for this version. The architecture should not preclude adding roles later, but no design work for additional roles is being done now.

---

## 8. High-Level Responsibilities of Each Role

### 8.1 Super Admin

- Holds full, unrestricted access to all modules and data.
- Sole role authorized to add, edit, and **delete** employee records.
- Sole role authorized to manage Admin accounts (create, modify, deactivate/remove Admins).
- Sole role authorized to access and modify system-level **Settings**.
- Implicitly responsible for governance-level oversight of the system, given exclusive access to Admin management and Settings.

### 8.2 Admin

- Operational role responsible for day-to-day HR administration.
- Can add, edit, and view employee records.
- Cannot delete employee records.
- Can manage Attendance, Leave, and Payroll.
- Cannot manage Admin accounts.
- Cannot access or modify system Settings.

### 8.3 Role Boundary Summary

| Capability | Super Admin | Admin |
|---|---|---|
| Add Employee | ✅ | ✅ |
| Edit Employee | ✅ | ✅ |
| View Employee | ✅ | ✅ |
| Delete Employee | ✅ | ❌ |
| Manage Admins | ✅ | ❌ |
| Manage Attendance | ✅ | ✅ |
| Manage Leave | ✅ | ✅ |
| Manage Payroll | ✅ | ✅ |
| Manage System Settings | ✅ | ❌ |

Note: Permissions for modules not explicitly listed in the provided requirements (Dashboard, Holiday Calendar, Department Management, Designation Management, Employee Documents/KYC, Reports, Notifications, Audit Logs) have not been specified per-role and are flagged in Open Questions.

---

## 9. System Constraints

- **Database:** Supabase PostgreSQL is the mandated system of record. No alternative or supplementary database is in scope.
- **Authentication:** Supabase Auth is the mandated identity provider. No third-party or custom-built authentication mechanism is in scope.
- **Storage:** Supabase Storage is the mandated file/document storage layer (relevant primarily to Employee Documents/KYC).
- **Frontend:** Next.js with TypeScript, Tailwind CSS, and shadcn/ui are mandated. No alternative frontend framework is in scope.
- **Backend:** Supabase is the mandated backend platform. This implies the architecture must work within Supabase's model (Postgres + Row Level Security, Supabase Auth, Supabase-generated or edge-function APIs) rather than assuming a separately hosted custom backend server, unless later clarified otherwise.
- **User base:** Only two roles exist; the system is not currently scoped to support employee self-service accounts.
- **Single-tenant assumption:** Nothing in the provided requirements indicates multi-tenant (multi-company) support is required; this is treated as a single organizational tenant unless clarified otherwise (see Open Questions).

---

## 10. Scalability Goals

Given the two-role, single-organization scope described, scalability goals at this stage are conservative and structural rather than load-driven:

- The architecture should scale in **module count** gracefully — new HR modules should be addable without restructuring existing ones.
- The architecture should scale in **role count** gracefully — the permission model should be designed so that adding a future role (e.g., Employee self-service) is an extension, not a redesign.
- The architecture should scale in **data volume** for core transactional modules (Attendance, Leave, Payroll) in a manner consistent with typical mid-size organizational HR workloads.
- Specific numeric targets (expected employee count, concurrent users, data retention duration) have not been provided and are required before infrastructure sizing or performance-specific architectural decisions can be finalized (see Open Questions).

---

## 11. Security Goals

- **Role-based access control (RBAC):** Every module and action must be gated by role, consistent with Section 8's role boundary table.
- **Defense in depth:** Authorization should not rely solely on frontend UI restrictions; enforcement must also exist at the data/backend layer (e.g., via Supabase Row Level Security policies), given Supabase's architecture.
- **Auditability:** All sensitive actions (employee deletion, admin management, payroll changes, settings changes) must be captured in the Audit Logs module with actor, action, and timestamp.
- **Document security (KYC):** Employee documents stored via Supabase Storage must not be publicly accessible; access must be scoped and access-controlled consistent with role permissions.
- **Session integrity:** Authentication and session management rely on Supabase Auth's security model; no custom session/token handling is to be introduced outside that model.
- **Principle of least privilege:** As stated in Design Principles, no role or component should have more access than its defined responsibilities require.
- Specific compliance/regulatory requirements (e.g., data residency, retention periods, specific privacy regulations) are not yet defined (see Open Questions).

---

## 12. Technology Stack Justification

| Layer | Technology | Justification |
|---|---|---|
| Frontend Framework | Next.js (TypeScript) | Provides a mature, type-safe, production-grade React framework with strong support for server-side rendering, routing, and API integration, suited to enterprise dashboard-style applications. |
| Styling | Tailwind CSS | Utility-first CSS enabling consistent, maintainable styling at scale without proliferating custom CSS files, supporting design consistency across 13+ modules. |
| Component Library | shadcn/ui | Provides accessible, composable, unstyled-by-default components that integrate cleanly with Tailwind, supporting consistent UI patterns across modules without vendor lock-in to a heavier design system. |
| Database | Supabase PostgreSQL | A managed, relational database with strong consistency guarantees, well-suited to the structured, relational nature of HR data (employees, departments, payroll, leave). PostgreSQL's support for Row Level Security directly supports the RBAC and defense-in-depth goals in Section 11. |
| Authentication | Supabase Auth | Provides managed identity and session handling, reducing the risk surface of a custom-built authentication system and integrating natively with Supabase's Postgres RLS model for consistent authorization enforcement. |
| Storage | Supabase Storage | Provides managed, access-controlled file storage suited to the Employee Documents/KYC module's requirement for secure, non-public document handling, integrated with the same platform as Auth and Database for consistent access policies. |
| Backend Platform | Supabase | Consolidating database, auth, and storage under a single platform reduces integration complexity and the number of trust boundaries the architecture must reason about, consistent with the "provider-consistent" architecture goal in Section 2. |

---

## 13. Assumptions

The following assumptions are made only where the provided requirements are silent but a foundational architectural stance is unavoidable. These are flagged for explicit confirmation, not treated as settled decisions:

1. The system is single-tenant (one organization), not a multi-tenant platform serving multiple separate companies.
2. Employees themselves are **data subjects/records** managed by Admin/Super Admin, not system users with login access — no employee self-service login is in current scope, since no "Employee" role/permission set was defined.
3. "Delete Employee" for Super Admin is assumed to mean the data-level lifecycle action within the Employee Management module (as opposed to a distinct separate capability outside that module).
4. Modules not covered by the explicit permission list (Dashboard, Holiday Calendar, Department Management, Designation Management, Employee Documents/KYC, Reports, Notifications, Audit Logs) are assumed to follow the same general pattern as comparable listed modules (i.e., Super Admin: full access; Admin: operate but do not perform destructive/system-level actions) — but this is explicitly unconfirmed and listed in Open Questions rather than finalized here.

---

## 14. Open Questions

The following must be clarified before implementation can begin. These are not invented requirements — they are gaps in the current business requirements that materially affect architecture decisions:

1. **Per-module permissions for unlisted modules:** What are Admin's and Super Admin's exact permissions for Dashboard, Holiday Calendar, Department Management, Designation Management, Employee Documents (KYC), Reports, Notifications, and Audit Logs? Only Employee, Attendance, Leave, Payroll, and Settings/Admin-management permissions were explicitly defined.
2. **Multi-tenancy:** Is this system single-tenant (one organization) or must it support multiple organizations/companies within the same deployment?
3. **Employee system access:** Do employees have any form of login/self-service access (e.g., viewing their own payslips, applying for leave themselves), or are they purely managed records with no system access?
4. **Payroll scope:** What does "Payroll Management" specifically entail (salary structure, payslip generation, statutory deductions/tax compliance, disbursement tracking)? This affects data-sensitivity and compliance considerations.
5. **Compliance/regulatory requirements:** Are there specific data privacy, labor law, or financial compliance regimes (e.g., regional payroll/tax law, data residency rules) this system must adhere to?
6. **Scale targets:** What is the expected number of employees, concurrent Admin/Super Admin users, and data retention period? This affects scalability and infrastructure planning.
7. **Availability/SLA requirements:** Is there a required uptime target or criticality tier for this system (e.g., business-hours-only tool vs. 24/7 critical system)?
8. **Notification channels:** What delivery channels are in scope for the Notifications module (in-app only, email, SMS, push)?
9. **Audit log retention and access:** Who can view Audit Logs (Super Admin only, or also Admin for a limited scope), and is there a required retention period?
10. **Deletion semantics:** Does "Delete Employee" mean a hard delete or a soft delete/deactivation? This has significant implications given the audit and data-integrity goals stated in this document.
11. **Reports scope:** What specific reports are required, and who (which role) can access which reports?
12. **Super Admin count:** Can there be multiple Super Admins, or is it a single designated role per organization?

---

**Architecture Foundation Version 1.0**
**Status: Draft Awaiting Review**
