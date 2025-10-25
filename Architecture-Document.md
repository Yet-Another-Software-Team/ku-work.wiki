# KU-Work — Software Architecture Overview

This document provides a architecture overview of this software. Use this to understand how to extend the system consistently.

---

## 1) System Context

- Primary users
  - Students: authenticate (OAuth), register profiles, apply to jobs.
  - Companies: register/login (local), create/manage jobs, review applications.
  - Admins: manage approvals for jobs/students, view audit logs.

- External systems
  - Identity: Google OAuth (server-side code exchange).
  - Database: PostgreSQL (via ORM).
  - Email: Pluggable provider (Dummy, SMTP, Gmail).
  - AI: Pluggable approval engine (e.g., Ollama) for auto-approval signals.

- Core goals
  - Enable job postings and discovery.
  - Ensure trust via approval workflows (students and jobs).
  - Notify stakeholders via email and maintain an audit trail.

---

## 2) Containers

- Backend API
  - Stateless API process exposing REST endpoints.
  - Handles authentication/authorization, validation, orchestration.
  - Delegates to domain services (AI, Email) and persistence.
  - Serves Swagger UI for API docs.

- Frontend Web App (Nuxt 3)
  - SSR-capable SPA built with Nuxt 3 and Nitro (Bun preset); communicates with the backend via Axios.
  - Uses runtimeConfig (public.apiBaseUrl, googleClientId) to target the API and Google OAuth.
  - Manages access tokens in localStorage; uses HTTP-only refresh cookies during automatic token refresh.
  - Route middleware guards access by role (admin/company/student/viewer).

- PostgreSQL
  - System of record for users, roles, jobs, applications, files (metadata), audits, and mail logs.

- File storage (local)
  - Disk-backed storage for uploaded images/documents referenced by file IDs.

- AI service (optional external container)
  - Large Language Model endpoint (e.g., Ollama) used for auto-approval.

- Email provider (external)
  - SMTP relay or Gmail API; also a dummy provider for development.

---

## 3) Components
- API Layer (HTTP Handlers)
  - Responsibilities: input binding/validation, role checks, authorization, orchestration, JSON responses, Swagger annotations.
  - Thin by design—business logic delegated to services.

- Middlewares
  - Auth: validates JWT, extracts user ID.
  - Permission: admin-only guard.
  - CORS: policy derived from configuration.

- Domain Services
  - AI Service: evaluates job/student submissions; updates status; writes audit; notifies via email; runs long tasks async.
  - Email Service: abstracts providers, enforces timeouts, logs outcomes to DB.
  - File Utilities: type/size validation, image metadata cleaning, safe serving.
  ![Top level backend Architecture](./figures/top-level-backend-architecture.png)
  Figure 1: Top level backend Architecture

- Persistence
  - ORM models for Users/Admins/Companies/Students/Jobs/Applications/Files/Audits/MailLogs.
  - Transactions for multi-step writes.
  - Lifecycle hooks ensure cascading cleanup (e.g., remove files once records are deleted).

- Composition (Dependency Injection)
  - Dependencies are constructed at startup (DB connection, services, handlers).
  - Handlers are created with explicit dependencies and registered on routes.
  - No global mutable singletons for business logic.

- Frontend (Nuxt 3)
  - Runtime config: public.apiBaseUrl, public.googleClientId.
  - Plugins:
    - axios.client: Axios instance with baseURL, Authorization header from localStorage, 401 interceptor that posts to /auth/refresh (withCredentials) and updates localStorage; global loading tracking.
    - auth.client: schedules token refresh using JWT exp and refresh endpoint; provides global logout.
    - google-login.client: integrates Google OAuth client.
  - Composables: useApi wrapper providing get/post/put/patch/delete/postFormData and toast helpers.
  - Middleware: route guards for auth, admin, company, student, and viewer roles.
  - Pages/layouts/components: job board with infinite scroll and filters, dashboards, registration flows, profile editing; UI via @nuxt/ui.


### Backend Architecture

<div>
    <img src="./figures/architecture-diagram/summary-diagram.png" alt="Summary Backend Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.1: Summary Backend Architecture
    </p>
</div>

<div>
    <img src="./figures/architecture-diagram/db-component-diagram.png" alt="Database Component Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.2: Database Component Architecture
    </p>
</div>

<div>
    <img src="./figures/architecture-diagram/middlewares-component-diagram.png" alt="Middlewares Component Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.3: Middlewares Component Architecture
    </p>
</div>

<div>
    <img src="./figures/architecture-diagram/services-component-diagram.png" alt="Services Component Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.4: Services Component Architecture
    </p>
</div>

<div>
    <img src="./figures/architecture-diagram/handlers-component-diagram.png" alt="Handlers Component Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.5: Handlers Component Architecture
    </p>
</div>

<div>
    <img src="./figures/architecture-diagram/full-class-diagram.png" alt="Full Backend Architecture">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 1.6: Overall Backend Architecture
    </p>
</div>

### Entity Relationship

<div>
    <img src="./figures/er-diagram.png" alt="Entity Relationship Diagram">
    <br>
    <p style="text-align: center; width: 100%;">
        Figure 2: Entity Relationship Diagram (PostgreSQL)
    </p>
</div>

---

## 4) Key Flows

- Authentication
  - Local (admin/company): username/password → JWT + refresh token.
  - OAuth (student/viewer): Google code exchange → user record (create-or-update) → JWT + refresh token.
  - Token refresh: rotates refresh token (cookie) and issues a new JWT.
  - Logout: deletes refresh token entry and clears cookie.

- Frontend ↔ Backend Integration
  - Axios instance adds Authorization: Bearer <token> and uses withCredentials for refresh; on 401, interceptor calls /auth/refresh, updates localStorage, retries the original request.
  - Route middleware enforces role-based access client-side; backend middleware remains the source of truth for authorization.

- Company Job Lifecycle
  - Create/Update Job: validate payload and invariants; set status to “pending” on create.
  - Approval: async AI service or Admin may approve/reject; writes audit; sends email.
  - Listing/Filtering: role-aware (company sees own jobs + stats; admin sees all; others see approved/open).

- Student Lifecycle
  - Registration: upload profile + proof; status “pending”; AI may auto-approve; admin can finalize; audit/notify.
  - Apply to Job: upload up to two documents; create application; optional company notification.

- Admin Actions
  - Approvals: job/student approval or rejection; audit with reason; notify stakeholders.
  - Audits: view paginated audit logs.

---

## 5) Security

- Auth
  - Short-lived JWT access tokens (Authorization: Bearer).
  - Long-lived refresh tokens stored server-side; rotated on refresh; sent as secure, HTTP-only cookies.
  - Role derivation from persisted relations (admin/company/student/viewer).

- Input and File Safety
  - Strong request validation with length/enums.
  - File whitelist (images: jpg/jpeg/png/webp, docs: pdf/doc/docx), size limits, metadata cleaning.
  - Safe file serving prevents path traversal; content-type detection on stream.

- CORS and Hardening
  - CORS configured by environment (tighten for production).
  - Secrets from environment; avoid reading env in business logic—pass configured instances via DI.
  - Auditing for sensitive state transitions.

---

## 6) Quality Attributes

- Maintainability
  - Manual DI, thin handlers, cohesive services, small interfaces, clear DTOs.
  - Swagger annotations kept near endpoints.

- Scalability
  - Stateless API enables horizontal scaling.
  - Local disk storage is simple; consider object storage for multi-instance deployments.

- Performance
  - Async goroutines for slow/non-critical operations (email, AI) to reduce request latency.

- Reliability and Consistency
  - Transactions for multi-step writes.
  - AI tasks re-check state prior to write to limit staleness.

- Observability and Traceability
  - Audits for decisions.
  - Email outcomes logged (delivered/temporary/permanent error).
  - Structured logs can be added for deeper observability.

---

## 7) Deployment

- Typical composition
  - Frontend Web App container (Nuxt 3 Nitro) or static hosting (Nitro output) behind a reverse proxy
  - Backend API container
  - PostgreSQL container
  - Optional AI engine (e.g., Ollama) container
  - Email provider configuration (SMTP relay or Gmail API)
  - Local volume for file storage (development) or external object storage in the future

- Ports and endpoints
  - Frontend served at its own origin or reverse-proxied path; configured to call the API via public.apiBaseUrl
  - Backend HTTP port configurable; Swagger UI exposed at /swagger/*.
  - AI endpoint configured; email credentials injected at runtime.

- Environments
  - Development: dummy providers (AI/email) acceptable; permissive CORS.
  - Production: real providers, strict CORS, robust secrets management, externalized file storage recommended.

---

## 8) Architectural Decisions

- Go + Gin
  - Simple, performant, easy to reason about concurrency.

- ORM (GORM) with Auto-Migration
  - Developer velocity; consider explicit migrations for production governance.

- JWT + Refresh Tokens
  - Separation of concerns (short-lived access, long-lived refresh); server-side token storage for revocation and rotation.

- Manual Dependency Injection
  - Explicit composition for testability and clarity; avoids hidden globals.

- Pluggable Providers
  - Email and AI behind interfaces to support multiple backends and easy local/dev fallbacks.

- Local File Storage
  - Fast and simple; plan to move to object storage to support horizontal scaling and durability.

- Async via Goroutines
  - Lightweight background execution; consider a job/queue system if tasks grow in duration/complexity or need retries.

---

## 9) How to Extend (in practice)

- Follow the layering:
  - Add request/response DTOs with validation.
  - Keep handlers thin; add/extend services for business logic and integrations.
  - Use transactions across multi-step operations.
  - Add role/ownership checks in handlers.
  - For slow/non-critical side effects, spawn short-lived goroutines.
  - Write audits and send notifications on state transitions.
  - Update Swagger annotations.

- Wire dependencies explicitly:
  - Construct new services in the composition section and pass them to new/updated handlers.
  - Keep constructors free of side effects (other than dependency validation).

- Keep it consistent:
  - Return structured errors.
  - Clean up files on failure paths.
  - Avoid reading env in business logic; inject configured instances.

---

This overview should give you enough context to implement new features consistently:
- think “thin handlers + service encapsulation,”
- wire dependencies explicitly,
- validate inputs and roles,
- use transactions where needed,
- and keep slow work async with audits and notifications.
