# CallFlow (Tutu Futu CRM) — Product & Business Analysis

> **Document purpose:** Comprehensive product, business and commercial analysis of the CallFlow CRM application based on direct repository inspection. Intended as a foundation for product design, business planning, commercial positioning and SaaS subscription development. All findings are derived from source code unless explicitly marked as an assumption or recommendation.
>
> **Source commit:** branch `newui`, repository snapshot dated 2026-12-12.
> **Author:** AI-assisted business analysis (Amazon Q).

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Overview](#2-product-overview)
3. [Complete Feature Catalogue](#3-complete-feature-catalogue)
4. [User-Role Permission Matrix](#4-user-role-permission-matrix)
5. [End-to-End Business Workflows](#5-end-to-end-business-workflows)
6. [B2B and B2C Use Cases](#6-b2b-and-b2c-use-cases)
7. [Technical Architecture and Module Relationships](#7-technical-architecture-and-module-relationships)
8. [Commercial Strengths and Limitations](#8-commercial-strengths-and-limitations)
9. [SaaS Readiness and Capability Gaps](#9-saas-readiness-and-capability-gaps)
10. [Glossary](#10-glossary)
11. [Open Business and Product-Planning Questions](#11-open-business-and-product-planning-questions)

---

## 1. Executive Summary

CallFlow (internally branded "Tutu Futu CRM") is a purpose-built, full-stack operations management platform for a service and sales business based in Gujarat, India. It digitises three previously manual business streams that typically run on paper, WhatsApp and spreadsheets:

1. **Field service dispatch** — logging customer complaints, assigning engineers, tracking visits and completions, and managing delivery challans.
2. **Walk-in / carry-in workshop repairs** — intake, diagnosis, repair, warranty and customer collection tracking.
3. **B2B sales CRM** — a dealer/distributor directory with field-visit and telecalling logs, order lifecycle management from placement through billing to completion, and brand-specific access control.

The application is a single-tenant, role-based web application currently deployed on Render (backend) + Neon PostgreSQL + Netlify (frontend). It supports nine distinct user roles, real-time updates via Socket.IO, email notifications, one-time public share links for customer-facing data entry, and Excel export.

**Commercial potential:** The product solves real, recurring pain points for small-to-medium service businesses, equipment dealers, repair centres and distributor networks — particularly in India where these operations are still largely manual. The core functionality is largely complete and production-capable with targeted security hardening. The primary gaps for broader commercial adoption are multi-tenancy, self-service onboarding, subscription management, and several security issues documented in `docs/security-and-tech-debt.md`.

**Current status (as of 2026-12-12):** An MVC backend refactor is in progress. Several security vulnerabilities are known but not yet fixed. The product is in active development and not yet commercially released.

---

## 2. Product Overview

### 2.1 What the Application Does

CallFlow is an internal operations CRM that replaces manual, paper-based or WhatsApp-based workflows for businesses that:
- Receive customer service requests (calls) and dispatch field engineers to resolve them.
- Accept equipment for in-workshop repair (carry-in services).
- Employ a sales team that visits and calls B2B clients (dealers, distributors, firms).
- Process orders from those B2B clients through a billing and fulfilment lifecycle.

### 2.2 Business Problems Solved

| Problem | How CallFlow Solves It |
|---|---|
| Service calls tracked on paper or WhatsApp, no visibility | Centralised call log with status, assignment, visit and completion tracking |
| Engineers don't know their assignments | Real-time push via Socket.IO; engineers see only their own calls |
| Duplicate service calls for the same customer | Automatic duplicate detection by phone + category |
| No audit trail for completed/deleted records | Deletion history with count, operator and timestamp; Excel export before delete |
| Workshop repairs lost or forgotten | Carry-in service lifecycle: intake → check → repair/warranty → complete → collect |
| Sales team activity invisible to management | Visit logs with GPS coordinates, call logs (inbound/outbound), per-executive filtering |
| B2B order status unknown across teams | Order lifecycle: pending → hold → billed → completed, with hold history |
| Customers submit requests only through staff | Public share links allow customers to submit calls, services or sales entries directly |
| No accountability for bulk data deletion | Secret-password confirmation + email notification to all HOST users |
| Brand-specific order visibility for company partners | `COMPANY_BASED_ACCESS` role scoped to a single brand |

### 2.3 Target Users, Businesses and Industries

**Primary target (verified from code and data):**
- Service businesses with field engineers (appliance repair, HVAC, IT support, equipment maintenance).
- Equipment dealers and distributors with a B2B sales team.
- Repair centres with a walk-in workshop.
- Businesses operating in Gujarat, India (city/area seed data is Gujarat-specific, GST number validation is Indian format).

**Secondary targets (supported with minor customisation):**
- Any SME with a field service + sales combination.
- Businesses needing brand-partitioned order visibility for multiple supplier/brand relationships.

### 2.4 Value vs Manual Operations

| Manual Operation | CallFlow Equivalent | Business Gain |
|---|---|---|
| WhatsApp group for service calls | Dashboard with filters, search, status | Searchable, auditable, role-filtered |
| Paper register for carry-in repairs | CarryIn module with full lifecycle | No lost items, clear accountability |
| Excel sheet for sales visits | SalesDashboard with GPS logs | Real-time visibility, manager oversight |
| Phone calls to check order status | Orders page with status and hold history | Self-service status check |
| Manual email for deletion alerts | Automated email + in-app notification | Instant, documented audit trail |
| Separate forms for customer intake | Public share links | No staff involvement for data entry |

---

## 3. Complete Feature Catalogue

### 3.1 Authentication and Session Management

**Source:** `backend/src/controllers/auth.controller.ts`, `backend/src/services/auth/`

| Feature | Details |
|---|---|
| Username/password login | POST /auth/login; bcrypt verification; returns 7-day JWT |
| Progressive rate limiting | Per-device + per-action lockout; backed by `AuthAttempt` table; `backend/src/services/auth/rateLimit.ts` |
| Session validation | Every authenticated request re-validates the JWT credential stamp against the live password hash |
| Secret password verification | POST /auth/verify-secret; second bcrypt factor required for destructive actions |
| OTP-based secret password reset | Forgot password → email OTP → verify → reset; HOST role only |
| Special Admin login | Environment-variable credentials; separate `/secreturl` UI; not a database user |
| Special Admin OTP recovery | Multi-step: login → verify secret → request OTP → verify OTP → update credentials (stub) |
| Force logout via WebSocket | User edit/delete triggers `force_logout` event to that user's socket |
| Rate limit status endpoint | GET /auth/rate-limit-status; used by login page to show lockout state |

**Business value:** Prevents unauthorised access; protects destructive operations with a second factor; provides account recovery without IT intervention.

### 3.2 User Management

**Source:** `backend/src/controllers/users.controller.ts`, `frontend/src/pages/UserManagement.jsx`, `frontend/src/pages/AdminUserManagement.jsx`

| Feature | Details |
|---|---|
| List all users | GET /users; returns id, username, email, phone, role, brandName, createdAt |
| Create user | POST /users; HOST or SPECIAL_ADMIN; all 9 roles supported; brandName required for COMPANY_BASED_ACCESS |
| Edit user | PUT /users/:id; can change username, password, email, phone, role, brandName; triggers force logout |
| Delete user | DELETE /users/:id; reassigns all open calls to PENDING; blocked if user has sales logs (FK) |
| Admin user management | `/secreturl/manage` — SPECIAL_ADMIN-only UI for user CRUD without needing a HOST account |
| Profile page | `/profile` — any authenticated user can view their own profile details |

**Business value:** Centralised staff management; role changes take effect immediately via force logout; no orphaned assignments after staff departure.

### 3.3 Call (Field Service) Management

**Source:** `backend/src/controllers/calls.controller.ts`, `frontend/src/pages/Dashboard.jsx`, `frontend/src/components/CallCard.jsx`, `frontend/src/components/CallTable.jsx`

| Feature | Details |
|---|---|
| Create call | POST /calls; captures customer name, phone, email, address, problem, category; auto-upserts Customer record |
| List calls | GET /calls; ENGINEER sees only their own; HOST/ADMIN see all; paginated with filters |
| Edit call | PUT /calls/:id; HOST/ADMIN only; blocked on COMPLETED calls |
| Assign call to engineer | POST /calls/:id/assign; HOST/ADMIN; sets status to ASSIGNED; notifies via Socket.IO |
| Mark visited | POST /calls/:id/visited; assignee or HOST/ADMIN; appends timestamped remark; status → VISITED |
| Complete call | POST /calls/:id/complete; assignee or HOST/ADMIN; optional DC flag; status → COMPLETED |
| Delivery Challan (DC) | POST /calls/:id/complete-dc; HOST/ADMIN; marks DC as completed after physical delivery |
| DC queue page | GET /calls/dc + `/dc` frontend page; HOST/ADMIN; lists calls with pending/completed DC |
| Duplicate detection | POST /calls/check-duplicate; checks phone + category among active calls |
| Repeat call increment | PUT /calls/:id/increment; bumps callCount, updates lastCalledAt, notifies creator + assignee + all HOST/ADMIN |
| Bulk delete completed calls | POST /calls/bulk-delete; HOST only; secret password required; emails other HOSTs; auto-exports to Excel |
| Search and filter | By status, category, user (created/assigned/completed by), date range (created/assigned/completed/lastCalled) |
| Excel export | HOST only; secret password required; exports filtered or all calls |
| Share form link | Generates 24h one-time JWT link; customer fills public form; call created without staff involvement |
| Real-time updates | All call events broadcast via Socket.IO to relevant connected clients |

**Business value:** Complete field service dispatch lifecycle; engineer accountability; customer history; audit trail for deletions.

### 3.4 Carry-In (Workshop) Service Management

**Source:** `backend/src/controllers/carryIn.controller.ts`, `frontend/src/pages/CarryInService.jsx`

| Feature | Details |
|---|---|
| Create carry-in service | POST /carry-in-services; captures customer, category, service description; auto-upserts Customer |
| List services | GET /carry-in-services; all authenticated users; paginated |
| Edit service | PUT /carry-in-services/:id; HOST/ADMIN; only while PENDING |
| Check (diagnosis) | POST /carry-in-services/:id/check; HOST/ADMIN/ENGINEER; appends timestamped check remark |
| Mark warranty | POST /carry-in-services/:id/warranty; any auth user; mutually exclusive with repairing |
| Mark repairing | POST /carry-in-services/:id/repairing; any auth user; mutually exclusive with warranty |
| Complete (repair done) | POST /carry-in-services/:id/complete; status → COMPLETED_NOT_COLLECTED |
| Deliver (customer collected) | POST /carry-in-services/:id/deliver; status → COMPLETED_AND_COLLECTED |
| Bulk delete delivered services | POST /carry-in-services/bulk-delete; HOST only; secret password; emails other HOSTs |
| Share service form link | Generates 24h one-time JWT link for customer self-submission |
| Real-time updates | All service events broadcast via Socket.IO |

**Business value:** Prevents lost equipment; tracks repair status; clear handoff between technician and front desk.

### 3.5 Customer Directory

**Source:** `backend/src/controllers/customers.controller.ts`, `frontend/src/pages/CustomerDirectory.jsx`

| Feature | Details |
|---|---|
| Customer list | GET /customers/directory; all auth users; searchable |
| Customer lookup by phone | GET /customers/phone/:phone and /carry-in-customers/phone/:phone; used by call/service creation forms |
| Customer history | GET /customers/:id/history; shows all calls and carry-in services for a customer |
| Customer analytics | GET /customers/analytics; HOST only; aggregated stats |
| Edit customer | PUT /customers/:id; HOST/ADMIN; updates name, email, address |
| Activity counters | outsideCalls, carryInServices, totalInteractions, lastCallDate, lastServiceDate, lastActivityDate — maintained by handlers |

**Business value:** 360-degree customer view; prevents duplicate customer records (phone is unique key); supports repeat-customer identification.

### 3.6 Sales CRM (B2B Dealer/Distributor Management)

**Source:** `backend/src/controllers/sales.controller.ts`, `frontend/src/pages/SalesDashboard.jsx`

| Feature | Details |
|---|---|
| Create sales entry (firm) | POST /sales-entries; captures firm name, GST number (validated), contacts ×3, address, city, area, pincode, WhatsApp |
| List sales entries | GET /sales-entries; paginated; server-side filters by field, city, area, executive, date range |
| View entry details | GET /sales-entries/:id; includes full log history |
| Edit entry | PUT /sales-entries/:id; HOST/SALES_ADMIN only |
| Log a visit | POST /sales-entries/:id/visit; any sales role; captures remark + optional GPS (lat/long/accuracy) |
| Log a call | POST /sales-entries/:id/call; any sales role; call type RECEIVED or OUTGOING; remark |
| Sales logs (summary) | GET /sales-logs; sales roles; id, entryId, logType, loggedBy, loggedAt |
| Sales logs (full) | GET /sales-logs/full; HOST/SALES_ADMIN; includes firm name, city, area, GST |
| Search entries | GET /sales-entries/search; by firm name, contact number, GST; used by order creation form |
| Excel export | HOST only; secret password; exports entries + full log sheet |
| Share intake link | Generates 24h one-time JWT; external party fills public sales form; entry created automatically |
| Activity stats | Server-computed visitCount, callCount per entry; aggregate stats (totalEntries, totalVisits, totalCalls, filteredVisits, filteredCalls) |
| Autocomplete search | Server-side options list for firm name, contact names/numbers, GST, city |

**Business value:** Replaces Excel-based dealer directories; field visit accountability with GPS; telecalling log; management visibility across all executives.

### 3.7 Orders Management

**Source:** `backend/src/controllers/orders.controller.ts`, `frontend/src/pages/OrdersPage.jsx`

| Feature | Details |
|---|---|
| Create order | POST /orders; linked to a sales entry; requires brand (validated against Brand table), dispatch location, order remark |
| List orders | GET /orders; role-scoped (SALES_EXECUTIVE and COMPANY_PAYROLL see only their own; COMPANY_BASED_ACCESS sees by brand) |
| Edit order | PUT /orders/:id; HOST only; can change remark, calledBy, brand, dispatchFrom |
| Place on hold | POST /orders/:id/hold; HOST/ACCOUNTANT/SALES_ADMIN; remark required; appends OrderHold record |
| Bill order | POST /orders/:id/bill; HOST/ACCOUNTANT/SALES_ADMIN; billing remark required |
| Complete order | POST /orders/:id/complete; HOST/ACCOUNTANT/SALES_ADMIN; completion remark required |
| Cancel order | POST /orders/:id/cancel; any ORDER_PAGE_ROLES user |
| Revert order | POST /orders/:id/revert; HOST only; secret password required; can revert to PENDING, ON_HOLD or BILLED |
| Hold history | Each hold appends an OrderHold record with remark, operator and timestamp |
| Order bill modal | Frontend modal showing billing details |
| Concurrency protection | Prisma serializable transaction on hold/bill/complete/revert; 409 on concurrent edit |
| Real-time updates | All order events broadcast via Socket.IO (filtered by role/brand/ownership) |

**Business value:** Tracks B2B order fulfilment from placement to delivery; hold history provides dispute resolution trail; brand-scoped access for partner companies.

### 3.8 Delivery Challan (DC) Management

**Source:** `backend/src/routes/calls.routes.ts` (API-025, API-026), `frontend/src/pages/DCPage.jsx`, `frontend/src/store/dcStore.js`

| Feature | Details |
|---|---|
| DC queue | GET /calls/dc; HOST/ADMIN; lists calls where dcRequired=true, filterable by pending/completed |
| Complete DC | POST /calls/:id/complete-dc; HOST/ADMIN; marks dcStatus=COMPLETED, records operator and timestamp |
| DC flag on call completion | When completing a call, engineer/admin can set dcRequired=true with a DC remark |
| Bulk delete gate | Completed calls with pending DC cannot be bulk-deleted until DC is completed |

**Business value:** Ensures physical delivery documentation is completed before records are archived; prevents premature deletion of calls awaiting delivery.

### 3.9 Analytics and Reporting

**Source:** `backend/src/controllers/analytics.controller.ts`, `frontend/src/pages/EngineerAnalytics.jsx`

| Feature | Details |
|---|---|
| Engineer performance analytics | GET /analytics/engineers; HOST only; per-engineer: totalAssigned, completed, pending, completionRate, avgResolutionTime; filterable by days |
| Call deletion history | GET /analytics/deletion-history; HOST only; last 30 bulk-delete events |
| Service deletion history | GET /analytics/service-deletion-history; HOST only; last 30 bulk-delete events |
| Dashboard stat cards | Real-time counters: total calls, today's inflow, pending, completed (computed server-side) |
| Sales dashboard stats | totalEntries, totalVisits, totalCalls, filteredVisits, filteredCalls (server-computed) |
| Customer analytics | GET /customers/analytics; HOST only; aggregated customer activity |

**Business value:** Management visibility into engineer productivity; audit trail for data deletions; operational KPIs without a separate BI tool.

### 3.10 Notifications

**Source:** `backend/src/controllers/notifications.controller.ts`, `frontend/src/components/NotificationBell.jsx`

| Feature | Details |
|---|---|
| In-app notifications | GET /notifications; last 50 per user; types: DUPLICATE_CALL, VISITED_DUPLICATE_CALL, BULK_DELETION, SERVICE_BULK_DELETION |
| Unread count badge | GET /notifications/unread-count; drives the bell icon badge |
| Mark as read | PUT /notifications/:id/read |
| Delete notification | DELETE /notifications/:id |
| Bulk delete notifications | POST /notifications/bulk-delete; up to 100 at once |
| Auto-cleanup | Background job deletes notifications older than 24 hours |
| Real-time delivery | notification_created event via Socket.IO |

**Business value:** Keeps staff informed of repeat calls and bulk deletions without requiring them to monitor the dashboard continuously.

### 3.11 Email Integration

**Source:** `backend/src/integrations/email.ts`, `backend/src/services/emailOutbox.ts`

| Feature | Details |
|---|---|
| OTP email | Sent on secret password reset request; Gmail SMTP via nodemailer |
| Bulk deletion notification | Sent to all other HOST users when completed calls are bulk-deleted |
| Service deletion notification | Sent to all other HOST users when delivered services are bulk-deleted |
| Special admin OTP | Sent to the configured admin email for credential recovery |
| Email outbox (durable) | Optional `EMAIL_OUTBOX=1` mode; emails queued in `EmailOutbox` table in the same transaction as the business event; background worker sends them (at-least-once) |

**Business value:** Audit trail for destructive operations delivered outside the application; account recovery without IT support.

### 3.12 Public Share Links and Forms

**Source:** `backend/src/controllers/share.controller.ts`, `frontend/src/pages/PublicCallForm.jsx`, `frontend/src/pages/PublicServiceForm.jsx`, `frontend/src/pages/PublicSalesForm.jsx`

| Feature | Details |
|---|---|
| Call share link | POST /share/create-link; 24h JWT; one-time use; customer fills call form without login |
| Service share link | POST /share/create-service-link; 24h JWT; one-time use; customer submits carry-in request |
| Sales intake link | POST /share/create-sales-link; 24h JWT; one-time use; external party submits firm details |
| Link validation | GET /share/:linkId etc.; checks JWT validity and one-time-use status |
| Atomic submission | Link consumption and record creation in a single serializable transaction (prevents double-submission) |
| Public city/area data | GET /api/public/cities and /areas; requires a 1h public access token (cookie); used by sales form |
| WhatsApp share | Frontend generates a WhatsApp share URL for the link |

**Business value:** Eliminates staff involvement in data entry for inbound requests; enables customer self-service; prevents duplicate submissions.

### 3.13 Reference Data Management (Settings)

**Source:** `backend/src/controllers/reference.controller.ts`, `backend/src/controllers/brands.controller.ts`, `backend/src/controllers/locations.controller.ts`

| Feature | Details |
|---|---|
| Categories (call) | CRUD; HOST only for write; soft delete (isActive); used in call creation and filtering |
| Service categories | CRUD; HOST only for write; soft delete; used in carry-in service creation |
| Cities | CRUD; HOST for edit/delete; sales roles can create; soft delete; hierarchical with Areas |
| Areas | CRUD; HOST for edit/delete; sales roles can create; linked to City (cascade delete) |
| Brands | CRUD; HOST only; soft delete; validated on order creation and COMPANY_BASED_ACCESS user creation |
| Brand products | POST/DELETE /brands/:brandName/products; HOST only; bulk import from Excel; code + configuration per product |
| Locations | CRUD; HOST only; used as dispatch origin on orders |

**Business value:** Configurable lookup data without code changes; brand catalogue for order management; geographic hierarchy for sales territory management.

### 3.14 Background Jobs

**Source:** `backend/src/jobs/index.ts`

| Job | Interval | Action |
|---|---|---|
| Database keep-alive | Configurable (env: KEEP_ALIVE_INTERVAL) | SELECT 1 to prevent connection drops on free-tier hosting |
| OTP cache cleanup | Every 60 seconds | Removes expired OTP entries from in-memory Map |
| Share token cleanup | Every 60 minutes | Clears usedShareTokens Set if > 1,000 entries |
| Notification cleanup | Every 60 minutes | Hard-deletes notifications older than 24 hours |
| Public access token cleanup | Every 10 minutes | Deletes expired and used PublicAccessToken rows |
| Email outbox worker | Every 30 seconds (when EMAIL_OUTBOX=1) | Sends pending emails from EmailOutbox table; at-least-once delivery |

### 3.15 Import and Export

| Feature | Details |
|---|---|
| Excel export — calls | HOST only; secret password; exports all or filtered calls to .xlsx via exceljs |
| Excel export — sales entries | HOST only; secret password; two-sheet export: entries + full activity log |
| Excel export — auto on bulk delete | Calls/services data exported to client before deletion |
| Brand product import | HOST; uploads Excel file; bulk-creates BrandProduct records |
| City/area seed scripts | `backend/scripts/add-gujarat-cities.js`, `migrate-cities-areas.js` — one-time data migration tools |

---

## 4. User-Role Permission Matrix

### 4.1 Role Definitions

| Role | Type | Landing Page | Description |
|---|---|---|---|
| `HOST` | DB user | `/` Dashboard | Super-admin; full access to everything including destructive operations |
| `ADMIN` | DB user | `/` Dashboard | Operations manager; manages calls, carry-ins, customers; cannot access sales or orders |
| `ENGINEER` | DB user | `/` Dashboard | Field technician; sees only their own calls; can create calls and carry-ins |
| `SALES_EXECUTIVE` | DB user | `/sales-dashboard` | Field sales rep; manages sales entries, logs visits/calls, creates orders (own only) |
| `TALLY_CALLER` | DB user | `/sales-dashboard` | Telecaller; same as SALES_EXECUTIVE for sales; likely tied to Tally ERP (unconfirmed) |
| `SALES_ADMIN` | DB user | `/sales-dashboard` | Sales manager; all sales access + edit entries + order actions (hold/bill/complete) |
| `ACCOUNTANT` | DB user | `/orders` | Finance; order actions (hold/bill/complete) on all orders; can list users |
| `COMPANY_PAYROLL` | DB user | `/orders` | Company staff; creates orders; sees only their own orders |
| `COMPANY_BASED_ACCESS` | DB user | `/orders` | Partner/brand rep; sees orders filtered to their assigned brand only |
| `SPECIAL_ADMIN` | Env-var | `/secreturl/manage` | Platform-level admin; not a DB user; manages users only; separate login flow |

### 4.2 Feature Permission Matrix

| Feature | HOST | ADMIN | ENGINEER | SALES_EXEC | TALLY_CALLER | SALES_ADMIN | ACCOUNTANT | CO_PAYROLL | CO_BRAND | SPECIAL_ADMIN |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Authentication** |
| Login | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Reset secret password (OTP) | ✓ | — | — | — | — | — | — | — | — | — |
| **User Management** |
| List users | ✓ | ✓ | — | — | — | ✓ | ✓ | — | — | ✓ |
| Create / edit / delete users | ✓ | — | — | — | — | — | — | — | — | ✓ |
| **Calls** |
| View calls | ✓ all | ✓ all | ✓ own | — | — | — | — | — | — | — |
| Create call | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Edit call | ✓ | ✓ | — | — | — | — | — | — | — | — |
| Assign call | ✓ | ✓ | — | — | — | — | — | — | — | — |
| Complete / visited | ✓ | ✓ | ✓ own | — | — | — | — | — | — | — |
| DC queue + complete DC | ✓ | ✓ | — | — | — | — | — | — | — | — |
| Bulk delete calls | ✓ | — | — | — | — | — | — | — | — | — |
| Export calls (Excel) | ✓ | — | — | — | — | — | — | — | — | — |
| **Carry-In Services** |
| View services | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Create service | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Edit service | ✓ | ✓ | — | — | — | — | — | — | — | — |
| Check / warranty / repairing | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Complete / deliver | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Bulk delete services | ✓ | — | — | — | — | — | — | — | — | — |
| **Customers** |
| View customer directory | ✓ | ✓ | ✓ | — | — | — | — | — | — | — |
| Customer analytics | ✓ | — | — | — | — | — | — | — | — | — |
| Edit customer | ✓ | ✓ | — | — | — | — | — | — | — | — |
| **Sales CRM** |
| View / create sales entries | ✓ | — | — | ✓ | ✓ | ✓ | — | — | — | — |
| Edit sales entries | ✓ | — | — | — | — | ✓ | — | — | — | — |
| Log visit / call | ✓ | — | — | ✓ | ✓ | ✓ | — | — | — | — |
| Full sales logs | ✓ | — | — | — | — | ✓ | — | — | — | — |
| Export sales (Excel) | ✓ | — | — | — | — | — | — | — | — | — |
| **Orders** |
| View orders | ✓ all | — | — | ✓ own | — | ✓ all | ✓ all | ✓ own | ✓ brand | — |
| Create order | ✓ | — | — | ✓ | — | ✓ | ✓ | ✓ | — | — |
| Hold / bill / complete order | ✓ | — | — | — | — | ✓ | ✓ | — | — | — |
| Cancel order | ✓ | — | — | ✓ own | — | ✓ | ✓ | ✓ own | ✓ | — |
| Edit order | ✓ | — | — | — | — | — | — | — | — | — |
| Revert order (secret) | ✓ | — | — | — | — | — | — | — | — | — |
| **Analytics** |
| Engineer analytics | ✓ | — | — | — | — | — | — | — | — | — |
| Deletion history | ✓ | — | — | — | — | — | — | — | — | — |
| **Settings** |
| Manage categories / service categories | ✓ | — | — | — | — | — | — | — | — | — |
| Manage brands / brand products | ✓ | — | — | — | — | — | — | — | — | — |
| Manage locations | ✓ | — | — | — | — | — | — | — | — | — |
| Create cities / areas | ✓ | — | — | ✓ | ✓ | ✓ | — | — | — | — |
| Edit / delete cities / areas | ✓ | — | — | — | — | — | — | — | — | — |
| **Share Links** |
| Create share links | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Submit via share link | public | public | public | public | public | public | public | public | public | — |

### 4.3 Role Collaboration in Daily Operations

**Service operations team (HOST + ADMIN + ENGINEER):**
- HOST or ADMIN creates calls or assigns incoming calls to engineers.
- Engineers see their assigned calls, mark visits with remarks, and complete calls.
- HOST/ADMIN monitors the dashboard, handles escalations, manages the DC queue.
- HOST performs periodic bulk deletion of completed calls (with Excel backup).

**Sales team (SALES_EXECUTIVE / TALLY_CALLER + SALES_ADMIN + HOST):**
- Sales executives add new firm entries and log daily visits/calls.
- SALES_ADMIN reviews all executive activity, edits entries, manages orders.
- ACCOUNTANT processes billing and completion of orders.
- HOST has full visibility and override capability.

**Order fulfilment (SALES_EXECUTIVE + ACCOUNTANT + COMPANY_BASED_ACCESS):**
- Sales executive creates an order linked to a firm entry.
- ACCOUNTANT or SALES_ADMIN moves it through hold → billed → completed.
- COMPANY_BASED_ACCESS partner sees only orders for their brand.

---

## 5. End-to-End Business Workflows

### 5.1 Field Service Call Lifecycle

**Actors:** Customer, Staff (HOST/ADMIN), Engineer
**Starting event:** Customer contacts the business with a service complaint.

```mermaid
flowchart TD
    A([Customer contacts business]) --> B[Staff creates Call\nPOST /calls]
    B --> C{Assign engineer?}
    C -- Yes --> D[Status: ASSIGNED\nassignedTo set\nSocket: call_assigned]
    C -- No --> E[Status: PENDING]
    E --> D
    D --> F[Engineer visits site\nPOST /calls/:id/visited\nremark required]
    F --> G[Status: VISITED\nvisitedRemark appended]
    G --> H[Engineer completes\nPOST /calls/:id/complete]
    H --> I{DC required?}
    I -- No --> J[Status: COMPLETED\nSocket: call_completed]
    I -- Yes --> K[dcStatus: PENDING\ndcRemark set]
    K --> L[HOST/ADMIN completes DC\nPOST /calls/:id/complete-dc]
    L --> M[dcStatus: COMPLETED\nSocket: dc_completed]
    J --> N{HOST bulk delete?}
    M --> N
    N -- Yes --> O[Secret password verify\nExcel export\nDeletion email to other HOSTs\nDeletionHistory record]
```

**Status transitions:** PENDING → ASSIGNED → VISITED → COMPLETED (+ optional DC: PENDING → COMPLETED)

**Duplicate call handling:**
- On call creation, staff can check for duplicates (POST /calls/check-duplicate).
- If a repeat call is logged for an existing active call, PUT /calls/:id/increment bumps callCount and sends notifications to the creator, assignee and all HOST/ADMIN users.

### 5.2 Carry-In Workshop Service Lifecycle

**Actors:** Customer (walk-in), Front desk (any auth user), Technician (ENGINEER/ADMIN/HOST)
**Starting event:** Customer brings equipment to the workshop.

```mermaid
flowchart TD
    A([Customer walks in with equipment]) --> B[Staff creates CarryIn\nPOST /carry-in-services\nStatus: PENDING]
    B --> C[Technician checks equipment\nPOST /check\ncheckRemark appended]
    C --> D{Diagnosis outcome}
    D -- Repairable --> E[Mark repairing\nPOST /repairing\nrepairingRemark set]
    D -- Under warranty --> F[Mark warranty\nPOST /warranty\nwarrantyRemark set]
    E --> G[Repair complete\nPOST /complete\nStatus: COMPLETED_NOT_COLLECTED]
    F --> G
    G --> H[Customer collects\nPOST /deliver\nStatus: COMPLETED_AND_COLLECTED]
    H --> I{HOST bulk delete?}
    I -- Yes --> J[Secret password\nExcel export\nEmail to other HOSTs\nServiceDeletionHistory]
```

**Notes:**
- `check`, `warranty` and `repairing` are sub-states within PENDING; they do not change the main status.
- Warranty and repairing are mutually exclusive: setting one clears the other.
- Only COMPLETED_AND_COLLECTED services can be bulk-deleted.

### 5.3 B2B Sales Entry and Activity Logging

**Actors:** Sales Executive / Tally Caller, Sales Admin, HOST
**Starting event:** Sales rep identifies a new dealer/distributor prospect.

```mermaid
flowchart TD
    A([New firm identified]) --> B[Create SalesEntry\nPOST /sales-entries\nGST validated]
    B --> C[Field visit\nPOST /sales-entries/:id/visit\nremark + optional GPS]
    C --> D[Telecall\nPOST /sales-entries/:id/call\nRECEIVED or OUTGOING]
    D --> E{Activity continues}
    E -- More visits/calls --> C
    E -- Order placed --> F[Create Order\nPOST /orders\nbrand + location required]
    F --> G[Order lifecycle\nsee 5.4]
    B --> H[External party submits\nvia share link\nPOST /share/sales/:linkId/submit]
```

**Sales entry has no status.** All activity is recorded as SalesLog entries (VISIT or CALL type). Management views activity through the SalesDashboard with filters by executive, city, area and date range.

### 5.4 Order Lifecycle

**Actors:** Sales Executive / COMPANY_PAYROLL (create), ACCOUNTANT / SALES_ADMIN / HOST (process)
**Starting event:** A B2B client places an order.

```mermaid
flowchart TD
    A([Order placed by client]) --> B[Create Order\nPOST /orders\nStatus: PENDING\nbrand + dispatchFrom required]
    B --> C{Action}
    C -- Hold --> D[POST /orders/:id/hold\nStatus: ON_HOLD\nOrderHold record appended]
    D --> C
    C -- Bill --> E[POST /orders/:id/bill\nStatus: BILLED\nbillingRemark]
    E --> F{Action}
    F -- Hold --> D
    F -- Complete --> G[POST /orders/:id/complete\nStatus: COMPLETED\ncompletionRemark]
    C -- Cancel --> H[POST /orders/:id/cancel\nStatus: CANCELLED]
    H --> I{HOST revert?}
    I -- Yes + secret --> J[POST /orders/:id/revert\nTarget: PENDING or ON_HOLD or BILLED]
    J --> C
```

**Role-scoped visibility:**
- SALES_EXECUTIVE and COMPANY_PAYROLL: own orders only.
- COMPANY_BASED_ACCESS: orders where brandName matches their assigned brand.
- ACCOUNTANT, SALES_ADMIN, HOST: all orders.

### 5.5 Public Share Link Workflow

**Actors:** Staff (link creator), Customer / External party (link consumer)
**Starting event:** Staff needs a customer to submit a request without logging in.

```mermaid
sequenceDiagram
    participant Staff
    participant Backend
    participant Customer

    Staff->>Backend: POST /share/create-link (or service/sales variant)
    Backend-->>Staff: shareUrl (24h JWT, one-time)
    Staff->>Customer: Sends URL via WhatsApp/email
    Customer->>Backend: GET /share/:linkId (validate)
    Backend-->>Customer: valid=true, expiresAt
    Customer->>Backend: POST /share/:linkId/submit (form data)
    Backend->>Backend: Serializable TX: consume link + create record
    Backend-->>Customer: success
    Backend->>Staff: Socket.IO: call_created / service_created / sales_entry_created
```

**One-time enforcement:** Link consumption and record creation happen in a single serializable transaction. Concurrent submissions result in exactly one success.

### 5.6 User and Role Management Workflow

**Actors:** HOST or SPECIAL_ADMIN
**Starting event:** New staff member joins or role changes.

1. HOST logs in → navigates to `/users`.
2. Creates user with role, email, phone, password, optional brandName (for COMPANY_BASED_ACCESS).
3. System hashes password and secret password; emits `user_created` via Socket.IO.
4. To change role: PUT /users/:id → system force-logouts the user via `force_logout` socket event.
5. To remove user: DELETE /users/:id → all assigned calls reset to PENDING; blocked if user has sales logs.

**SPECIAL_ADMIN path:** Accesses `/secreturl` → separate login with env-var credentials → manages users at `/secreturl/manage` without needing a HOST account.

### 5.7 Bulk Deletion and Audit Workflow

**Actors:** HOST
**Starting event:** HOST decides to archive completed records.

1. HOST selects completed calls (or delivered services) on the dashboard.
2. Clicks Delete → BulkDeleteModal prompts for secret password.
3. Backend verifies secret password via bcrypt.
4. Fetches eligible records (COMPLETED calls with DC done or not required; COMPLETED_AND_COLLECTED services).
5. In a single transaction: deletes records + creates DeletionHistory row.
6. Frontend auto-downloads Excel file with deleted records.
7. Email sent to all other HOST users (immediate or via outbox).
8. Socket.IO event `calls_bulk_deleted` / `services_bulk_deleted` broadcast to relevant clients.

### 5.8 Secret Password Reset Workflow

**Actors:** HOST user
**Starting event:** HOST forgets their secret password.

1. HOST logs in normally (regular password).
2. Navigates to `/forgot-password`.
3. Enters their registered email address.
4. Backend verifies email matches the logged-in HOST's account.
5. Generates OTP, stores in memory cache (2-minute expiry), sends via Gmail SMTP.
6. HOST enters OTP → verified → can set new secret password.
7. New secret password hashed and stored.

---

## 6. B2B and B2C Use Cases

### 6.1 Already Supported Use Cases

#### B2B: Equipment Dealer / Distributor with Field Service Team

**Business problem:** A dealer sells appliances or industrial equipment and also provides after-sales service. Service calls come in by phone; engineers are dispatched manually; no visibility into pending work or engineer performance.

**Participating users:** HOST (owner/manager), ADMIN (service coordinator), ENGINEER (field technician), ACCOUNTANT (billing).

**Workflow:**
1. Coordinator creates service calls as they come in; assigns to engineers.
2. Engineers see their queue, mark visits and completions from their phone.
3. Manager views the dashboard: pending calls, today's inflow, engineer performance analytics.
4. Completed calls are periodically archived (bulk delete with Excel backup).

**Business benefit:** Eliminates missed calls, provides engineer accountability, creates a searchable service history.

---

#### B2B: Repair Centre / Workshop

**Business problem:** Walk-in customers bring equipment for repair. Items get lost, repair status is unknown, customers call repeatedly to check.

**Participating users:** HOST, ADMIN, ENGINEER.

**Workflow:**
1. Front desk creates a carry-in service record on intake.
2. Technician logs check remarks, marks warranty or repairing status.
3. On completion, status moves to COMPLETED_NOT_COLLECTED.
4. When customer collects, status moves to COMPLETED_AND_COLLECTED.

**Business benefit:** No lost items; clear repair status; customer can be informed accurately.

---

#### B2B: Distributor with Sales Team and B2B Clients

**Business problem:** Sales reps visit dealers but management has no visibility into who visited whom, when, and what was discussed. Orders are tracked on WhatsApp.

**Participating users:** SALES_EXECUTIVE, TALLY_CALLER, SALES_ADMIN, ACCOUNTANT, HOST.

**Workflow:**
1. Sales reps add dealer firms to the directory (with GST validation).
2. Log each visit (with GPS) and each call (inbound/outbound).
3. Create orders linked to firms; ACCOUNTANT processes billing.
4. Management filters by executive, city, date to review activity.

**Business benefit:** Sales accountability; territory management; order tracking without spreadsheets.

---

#### B2B: Multi-Brand Distributor with Partner Access

**Business problem:** A distributor handles multiple brands. Each brand's company representative wants to see only their brand's orders.

**Participating users:** HOST, SALES_ADMIN, COMPANY_BASED_ACCESS (one per brand).

**Workflow:**
1. HOST creates brands in settings.
2. Creates COMPANY_BASED_ACCESS users, each assigned to one brand.
3. Orders are created with a brand name.
4. Brand reps log in and see only their brand's orders.

**Business benefit:** Partner transparency without exposing other brands' data.

---

#### B2C: Customer Self-Service Request Submission

**Business problem:** Customers need to submit service requests outside business hours or without calling.

**Participating users:** Staff (creates link), Customer (submits form, no login required).

**Workflow:**
1. Staff generates a share link and sends it via WhatsApp.
2. Customer opens the link, fills in their details and problem description.
3. Call or carry-in service is created automatically; staff sees it in real time.

**Business benefit:** 24/7 intake; no staff involvement for data entry; reduces phone load.

---

### 6.2 Use Cases Supported with Minor Customisation

#### IT Support Company

**Gap:** Category names need to be configured for IT issues (hardware, software, network, etc.). City/area data needs to be updated for the operating geography.
**Effort:** Configuration only (no code changes). Categories and locations are fully configurable by HOST.

---

#### HVAC / Plumbing / Electrical Service Business

**Gap:** Same as above — category configuration. The carry-in module may not apply.
**Effort:** Configuration only.

---

#### Sales Organisation with Territory Management

**Gap:** The city/area hierarchy supports territory management, but there is no formal territory assignment to a sales executive. Filtering by executive is manual.
**Effort:** Minor — add a territory field to SalesEntry or a user-territory mapping table.

---

#### Order Management with Basic Invoicing

**Gap:** Orders have no line items, quantities or prices. Billing is tracked by remark only. Integration with Tally or another accounting system is not implemented.
**Effort:** Medium — add order line items model; or integrate with an external billing API.

---

### 6.3 Use Cases Requiring Significant New Features

#### Multi-Tenant SaaS (Multiple Independent Businesses)

**Gap:** The entire application is single-tenant. There is no organisation/workspace concept, no data isolation between tenants, no subscription management.
**Effort:** High — requires tenant ID on every table, row-level security, onboarding flow, billing integration. See Section 9.

---

#### Customer Portal (Customer Tracks Their Own Requests)

**Gap:** Customers can submit requests via share links but cannot log in to track status. There is no customer-facing authenticated portal.
**Effort:** High — requires a separate authentication system for end customers, a customer-facing UI, and status notification (SMS/WhatsApp/email).

---

#### WhatsApp Business API Integration

**Gap:** The application has a WhatsApp icon/image in the public folder and a `whatsappNumber` field on SalesEntry, but no actual WhatsApp API integration exists. Share links can be sent via WhatsApp manually.
**Effort:** High — requires WhatsApp Business API account, webhook integration, message templates.

---

#### Payroll and HR Management

**Gap:** The `COMPANY_PAYROLL` role name suggests payroll intent, but the role only creates orders. There is no payroll, attendance, or HR functionality.
**Effort:** Very high — entirely new domain; out of scope for the current product.

---

#### Advanced Reporting and BI Dashboard

**Gap:** Analytics are limited to engineer performance and deletion history. No revenue reports, trend analysis, or exportable dashboards beyond Excel.
**Effort:** Medium-high — requires additional report queries, a charting library, and possibly a separate reporting service.

---

## 7. Technical Architecture and Module Relationships

### 7.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        NETLIFY CDN                              │
│  React 19 + Vite 7 + Tailwind 3 + Zustand 5 + React Router 7  │
│  frontend/src/                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │  Pages   │ │Components│ │  Stores  │ │  Hooks/Utils     │  │
│  │ /dashboard│ │CallCard  │ │callStore │ │useSocket         │  │
│  │ /sales   │ │OrderModal│ │salesStore│ │useRealtimeRefresh│  │
│  │ /orders  │ │ShareModal│ │authStore │ │apiClient (axios) │  │
│  │ /carry-in│ │...       │ │...       │ │excelExport       │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘  │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS REST + Socket.IO (WSS)
                         │ Bearer JWT on every request
┌────────────────────────▼────────────────────────────────────────┐
│                     RENDER (Node.js)                            │
│  Express 4 + TypeScript + Prisma 6 + Socket.IO                 │
│  backend/src/                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │  Routes  │ │Controllers│ │ Services │ │  Middleware       │  │
│  │calls     │ │calls.ctrl │ │callList  │ │authenticate      │  │
│  │sales     │ │sales.ctrl │ │salesList │ │requireRole       │  │
│  │orders    │ │orders.ctrl│ │orderList │ │publicAccess      │  │
│  │...       │ │...        │ │...       │ │                  │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │ Sockets  │ │  Jobs    │ │Integrations│ │  Policies       │  │
│  │publisher │ │keepAlive │ │email.ts  │ │authorization.ts  │  │
│  │index.ts  │ │outbox    │ │nodemailer│ │orderScope        │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘  │
└────────────────────────┬────────────────────────────────────────┘
                         │ Prisma ORM (connection pool)
┌────────────────────────▼────────────────────────────────────────┐
│                  NEON PostgreSQL (Singapore)                     │
│  21 tables across 6 domains                                     │
│  User, Call, Customer, CarryInService, Notification             │
│  SalesEntry, SalesLog, Order, OrderHold                         │
│  Brand, BrandProduct, Location, City, Area                      │
│  Category, ServiceCategory                                      │
│  OtpToken, PublicAccessToken, AuthAttempt, EmailOutbox          │
│  DeletionHistory, ServiceDeletionHistory                        │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Backend Module Dependency Map

```
app.ts
  └── registerRoutes(app, dependencies)
        ├── authRoutes       → auth.controller    → auth/sessions, auth/rateLimit, auth/tokens
        ├── usersRoutes      → users.controller   → users.service
        ├── callsRoutes      → calls.controller   → calls.service, callList, interactions, emailOutbox
        ├── customersRoutes  → customers.controller → customerList, customerHistory
        ├── analyticsRoutes  → analytics.controller → reportQueries (raw SQL)
        ├── notificationsRoutes → notifications.controller
        ├── referenceRoutes  → reference.controller (cities, areas, categories)
        ├── carryInRoutes    → carryIn.controller → carryIn.service, serviceList, interactions, emailOutbox
        ├── publicAccessRoutes → publicAccess.controller
        ├── shareRoutes      → share.controller  → shareConsumption, interactions, transaction
        ├── salesRoutes      → sales.controller  → salesList, reportQueries
        ├── brandsRoutes     → brands.controller
        ├── locationsRoutes  → locations.controller
        └── ordersRoutes     → orders.controller → orders.service, orderList, authorization, accountVerification

Cross-cutting:
  dependencies.ts  → injects prisma, emitToAll, authMiddleware, requireRole into all controllers
  sockets/index.ts → authenticates socket connections; registers force_logout timer
  sockets/publisher.ts → emitToAll (broadcasts to all connected sockets)
  jobs/index.ts    → background cleanup intervals; email outbox worker
  policies/authorization.ts → orderScope, canCancelOrder, canReceiveEvent
  middleware/authenticate.ts → JWT validation + credential stamp check
  middleware/requireRole.ts  → role whitelist enforcement
```

### 7.3 Frontend Module Dependency Map

```
App.jsx
  ├── useAuthStore (Zustand, persisted) — login, logout, user, token, users list
  ├── useSocket (hook) — Socket.IO connection; routes events to stores
  └── Routes
        ├── Dashboard.jsx
        │     ├── useCallStore — calls, fetchCallPage, bulkDeleteCalls
        │     ├── useCategoryStore — categories
        │     └── components: CallTable, CallCard, AddCallForm, ShareModal, ExportModal, BulkDeleteModal
        ├── SalesDashboard.jsx
        │     ├── useSalesStore — entries, logs, stats, fetchEntryPage
        │     └── components: SalesEntryTable, SalesEntryCard, AddSalesEntryForm, VisitLogModal, CallLogModal
        ├── OrdersPage.jsx
        │     ├── useOrderStore — orders, fetchOrders
        │     └── components: AddOrderModal, OrderDetailModal, OrderBillModal, OrderCompleteModal, OrderHoldModal
        ├── CarryInService.jsx
        │     └── useCarryInServiceStore — services, fetchServices
        ├── DCPage.jsx
        │     └── useDcStore — dcCalls, completeDc
        ├── CustomerDirectory.jsx — direct API calls
        ├── EngineerAnalytics.jsx — direct API calls
        ├── UserManagement.jsx — useAuthStore (users)
        └── Settings pages — useCategoryStore, useBrandStore, useLocationStore

Shared utilities:
  api/apiClient.js — axios instance; adds JWT + X-Device-Id; handles 401
  utils/excelExport.js — exceljs-based export for calls and sales
  utils/callFilters.js, salesFilters.js, orderFilters.js — client-side filter logic
  hooks/useRealtimeRefresh.js — triggers store refresh on socket reconnect
```

### 7.4 Authentication and Authorization Flow

```
1. Client: POST /auth/login → JWT returned (7-day, contains id/username/role/brandName/credentialStamp)
2. Client stores JWT in localStorage (via Zustand persist)
3. Every request: Authorization: Bearer <token>
4. authMiddleware:
   a. Decodes JWT
   b. Fetches live user from DB
   c. Computes credentialStamp(livePassword, JWT_SECRET)
   d. Compares with token's credentialStamp → rejects if password changed
   e. Sets req.user and req.accountProfile
5. requireRole([...]) middleware: checks req.user.role against whitelist
6. Handler-level checks: orderScope(), canCancelOrder(), assignee checks
7. Destructive actions: POST /auth/verify-secret → bcrypt check of secretPassword
```

### 7.5 Real-Time Data Flow (Socket.IO)

```
Backend mutation (e.g. call completed)
  → emitToAll('call_completed', updatedCall)
  → sockets/publisher.ts broadcasts to ALL connected sockets
  → Each socket's canReceiveEvent() filters by role/ownership
  → frontend/src/hooks/useSocket.js receives event
  → Routes to appropriate store handler (e.g. callStore.handleCallCompleted)
  → Zustand store updates state
  → React components re-render

Special case — force logout:
  → PUT /users/:id or DELETE /users/:id
  → revokeSockets(userId) → emits 'force_logout' to user:${userId} room
  → Client receives → authStore.logout() → redirect to /login
```

### 7.6 Database Design Conventions

Key conventions from `docs/data-model.md` and `backend/prisma/schema.prisma`:

- **Statuses are plain strings**, not PostgreSQL enums. Allowed values enforced only in handlers.
- **Users referenced by username string** on most operational records (Call, CarryInService, Notification). Newer models (SalesEntry, SalesLog, Order, OrderHold) have both a `*By` string and an optional `*ById` FK.
- **Customer data is denormalized** onto Call and CarryInService. `Customer.phone` is the unique upsert key.
- **Soft delete** on lookup tables (City, Area, Category, ServiceCategory, Brand, Location) via `isActive` flag.
- **Hard delete** on operational records (Call, CarryInService) with audit count in DeletionHistory.
- **`OtpToken` model exists but is unused** — OTPs are stored in an in-memory Map.
- **`SalesEntry.delayCount/delayedBy/reminderDate`** exist in schema but backend never reads/writes them.

### 7.7 Deployment Architecture

| Component | Platform | Notes |
|---|---|---|
| Frontend | Netlify | Static SPA; `_redirects` for React Router; `netlify.toml` at root |
| Backend | Render | Node.js; how deployed is not documented in repo |
| Database | Neon PostgreSQL | Singapore region; connection via `DATABASE_URL` env var |
| Email | Gmail SMTP | Via nodemailer; `EMAIL_USER` + `EMAIL_PASS` env vars |
| Assets | Netlify CDN | Hashed assets with immutable cache headers (FE-1 change, uncommitted) |

---

## 8. Commercial Strengths and Limitations

### 8.1 Strongest Selling Points

| Strength | Evidence |
|---|---|
| **Covers three business streams in one product** | Field service + workshop repair + B2B sales CRM + order management — rare in SME tools |
| **Real-time collaboration** | Socket.IO pushes every state change to all relevant users instantly; no page refresh needed |
| **Role-based access with 9 distinct roles** | Fine-grained control; brand-scoped partner access is a differentiator |
| **Public share links for customer intake** | No customer login required; one-time use prevents abuse; atomic submission prevents duplicates |
| **Duplicate call detection** | Prevents double-booking of engineer time for the same customer issue |
| **Audit trail for destructive operations** | Secret password + email notification + deletion history + auto Excel export |
| **GPS-tagged field visits** | Sales visit logs capture latitude/longitude/accuracy — useful for territory management |
| **GST-validated B2B directory** | Indian GST format validation on firm entries; unique GST key prevents duplicates |
| **Excel export** | Familiar format for Indian SME owners; no BI tool required |
| **Configurable reference data** | Categories, brands, locations, cities/areas all managed by HOST without code changes |

### 8.2 Potential Customer Segments

| Segment | Fit | Key Features Used |
|---|---|---|
| Appliance / electronics service centres | High | Calls, carry-in, DC, engineer analytics |
| HVAC / plumbing / electrical contractors | High | Calls, engineer dispatch, customer directory |
| IT support companies | High | Calls, carry-in, engineer assignment |
| Equipment dealers with after-sales service | High | All modules |
| Distributor networks with sales teams | High | Sales CRM, orders, brand access |
| Repair workshops (no field service) | Medium | Carry-in only |
| Pure sales organisations | Medium | Sales CRM + orders only |

### 8.3 Core vs Advanced Functionality

**Core (used by every customer):**
- Authentication and user management
- Call creation, assignment and completion
- Notifications and real-time updates
- Basic reference data (categories, cities)

**Advanced (used by specific roles/industries):**
- Carry-in workshop service lifecycle
- DC (Delivery Challan) management
- B2B sales CRM with GPS visit logs
- Order lifecycle with brand-scoped access
- Engineer performance analytics
- Public share links
- Email outbox (durable delivery)
- Brand product catalogue

### 8.4 Configurable vs Hardcoded Business Rules

| Item | Configurable | Hardcoded |
|---|---|---|
| Call categories | ✓ HOST manages | — |
| Service categories | ✓ HOST manages | — |
| Brands | ✓ HOST manages | — |
| Dispatch locations | ✓ HOST manages | — |
| Cities and areas | ✓ Sales roles can add | — |
| Call status values | — | PENDING, ASSIGNED, VISITED, COMPLETED |
| Carry-in status values | — | PENDING, COMPLETED_NOT_COLLECTED, COMPLETED_AND_COLLECTED |
| Order status values | — | PENDING, ON_HOLD, BILLED, COMPLETED, CANCELLED |
| Notification retention | — | 24 hours (hardcoded in job) |
| Share link expiry | — | 24 hours (hardcoded in controller) |
| OTP expiry | — | 2 minutes (hardcoded) |
| JWT expiry | — | 7 days (hardcoded) |
| Deletion history cap | — | 30 rows (hardcoded) |
| Email provider | — | Gmail SMTP only |
| GST format | — | Indian 15-character format |

### 8.5 Industry-Specific vs Reusable Capabilities

**India-specific (would need adaptation for other markets):**
- GST number validation (Indian format)
- City/area seed data (Gujarat cities)
- Currency and billing assumptions (no amounts stored, but context is INR)
- DPDP Act compliance considerations

**Reusable globally:**
- Call dispatch and engineer assignment
- Carry-in workshop lifecycle
- B2B CRM with visit/call logging
- Order lifecycle management
- Role-based access control
- Real-time Socket.IO updates
- Public share links

### 8.6 Customer Onboarding Requirements

For a new customer to go live, the following must be completed:
1. Deploy backend (Render or equivalent) with environment variables.
2. Run Prisma migrations on a new database.
3. Seed a HOST user (`backend/scripts/seedHost.js`).
4. HOST logs in and configures: categories, service categories, brands, locations, cities/areas.
5. HOST creates all staff users with appropriate roles.
6. (Optional) Import brand products from Excel.
7. (Optional) Configure Gmail SMTP for email notifications.

**Current gap:** This is entirely manual. There is no self-service onboarding, no demo data, no guided setup wizard.

### 8.7 Current Functional Limitations

| Limitation | Impact |
|---|---|
| Single-tenant only | Cannot serve multiple independent businesses on one deployment |
| No pricing or invoice amounts on orders | Cannot replace an accounting system; billing is remark-only |
| No customer-facing portal | Customers cannot track their own requests after submission |
| No SMS or WhatsApp API integration | Notifications are in-app and email only |
| No scheduled reminders | `reminderDate` field exists in schema but is never used |
| No mobile app | Web-only; mobile experience depends on responsive design |
| No pagination on some endpoints | Large datasets may cause performance issues (legacy endpoints) |
| Notification retention is 24 hours | Missed notifications are permanently lost |
| In-memory OTP and share token state | Lost on server restart; not safe for multi-instance deployment |
| Gmail SMTP only | No support for other email providers without code changes |

### 8.8 Known Security Issues (Pre-Commercial Release Blockers)

The following are verified findings from `docs/security-and-tech-debt.md` that must be resolved before commercial release:

| # | Severity | Issue |
|---|---|---|
| S1 | High | Share-link JWTs accepted as auth tokens (data exposure) |
| S2 | High | Socket.IO has no authentication (all data broadcast to any connected client) |
| S3 | High | JWT_SECRET falls back to `'dev-secret'` if env var is missing |
| S12 | High | Plaintext password fallback in login and verify-secret |
| S13 | High | Rate limiter keyed on client-controlled header (brute force possible) |
| S14 | High | OTP returned in response body when email fails |

---

## 9. SaaS Readiness and Capability Gaps

### 9.1 Intended Future Model

The target model is: businesses sign up → receive a 10-day free trial → purchase a subscription plan. This section analyses the current application's readiness for this model without implementing or finalising it.

### 9.2 Existing Capabilities Relevant to SaaS

| Capability | Current State |
|---|---|
| User authentication | ✓ JWT-based; bcrypt passwords; rate limiting |
| Role-based access control | ✓ 9 roles; enforced at route and handler level |
| Configurable reference data | ✓ HOST manages categories, brands, locations |
| Email integration | ✓ Gmail SMTP; OTP delivery; deletion notifications |
| Real-time updates | ✓ Socket.IO |
| Excel export | ✓ For data portability |
| Health endpoint | ✓ GET /health for uptime monitoring |
| Background jobs | ✓ Cleanup, keep-alive, email outbox |

### 9.3 Missing Requirements for SaaS

#### 9.3.1 Multi-Tenancy and Data Isolation

**Current state:** Single-tenant. All data is shared in one database with no organisation/tenant concept.

**Required:**
- An `Organisation` (or `Workspace`) model with a unique identifier.
- A `tenantId` (or `organisationId`) foreign key on every business table: User, Call, Customer, CarryInService, SalesEntry, SalesLog, Order, Brand, Category, etc.
- Row-level security or application-level tenant filtering on every query.
- Separate HOST per organisation (currently HOST is a global super-admin).

**Architectural constraint:** Adding multi-tenancy to an existing single-tenant schema is a significant migration. Every Prisma query must be updated to include the tenant filter.

#### 9.3.2 Self-Service Business Registration and Onboarding

**Current state:** No signup flow. Users are created manually by HOST or SPECIAL_ADMIN.

**Required:**
- Public registration page (business name, admin email, password).
- Email verification for new accounts.
- Automatic workspace creation on registration.
- Guided setup wizard (configure categories, add first users).
- Demo/seed data option for trial accounts.

#### 9.3.3 Trial Activation and Expiration

**Current state:** No trial concept. Access is permanent once a user is created.

**Required:**
- `Organisation.trialEndsAt` field.
- Middleware that checks trial/subscription status on every request.
- Grace period handling.
- Trial expiry notification (email + in-app).
- Account suspension (read-only mode or full block) after trial/subscription lapses.

#### 9.3.4 Subscription and Billing

**Current state:** No subscription, payment or billing infrastructure.

**Required:**
- Subscription plan model (plan name, price, feature limits).
- Integration with a payment gateway (Razorpay for India, Stripe for international).
- Subscription lifecycle: active, past_due, cancelled, suspended.
- Billing portal for customers to manage their subscription.
- Webhook handling for payment events.
- Invoice generation and delivery.

#### 9.3.5 Feature-Based Access and Usage Limits

**Current state:** No feature flags or usage limits. All features are available to all users.

**Required:**
- Plan-based feature entitlements (e.g. basic plan: calls only; pro plan: calls + sales CRM + orders).
- Usage limits (e.g. max users per organisation, max records per month, storage limits).
- Enforcement middleware that checks entitlements before allowing access.
- Usage tracking and metering.

#### 9.3.6 Platform-Level Administration

**Current state:** SPECIAL_ADMIN can manage users but has no platform-level visibility across organisations.

**Required:**
- A platform admin dashboard showing all organisations, their subscription status, usage and health.
- Ability to impersonate an organisation for support purposes.
- Platform-level metrics and alerts.

#### 9.3.7 Customer-Specific Configuration

**Current state:** Configuration (categories, brands, locations) is per-deployment. In a multi-tenant model, each organisation needs its own configuration.

**Required:** All reference data must be scoped to the organisation (already partially true for brands and locations, but not enforced by tenant ID).

#### 9.3.8 Data Retention and Account Deletion

**Current state:** No data retention policy. Notifications are deleted after 24h. Completed calls are manually deleted by HOST. No account deletion flow.

**Required:**
- Configurable data retention per plan.
- Account deletion workflow: export all data → anonymise or delete → confirmation.
- GDPR/DPDP compliance for customer PII.

### 9.4 Architectural Constraints and Decisions Required

| Constraint / Decision | Details |
|---|---|
| **In-memory state** | OTP cache and share token set are in-memory. Multi-instance deployment requires Redis or database-backed state. |
| **Single database** | Multi-tenancy requires either a shared database with tenant IDs (simpler, less isolation) or a database-per-tenant model (stronger isolation, higher cost). |
| **Username-string references** | Operational records reference users by username string. In a multi-tenant model, usernames may collide across organisations. Migration to user ID references is needed. |
| **SPECIAL_ADMIN as env-var account** | This pattern does not scale to a SaaS platform. A proper platform admin role in the database is needed. |
| **Gmail SMTP** | Not suitable for transactional email at scale. A dedicated email service (SendGrid, AWS SES, Postmark) is required. |
| **Hardcoded business rules** | Share link expiry (24h), notification retention (24h), JWT expiry (7 days) should be configurable per plan or organisation. |
| **No CI/CD** | Commercial release requires automated testing, deployment pipelines and rollback capability. |

### 9.5 Open SaaS Architecture Questions

1. Shared database with tenant IDs, or database-per-tenant? (Cost vs isolation trade-off)
2. What are the subscription plan tiers and their feature/limit boundaries?
3. Which payment gateway? (Razorpay for India-first, Stripe for international)
4. Should the trial be feature-complete or feature-limited?
5. What is the data residency requirement? (India DPDP Act implications)
6. Should the platform admin be a separate application or a role within the same app?
7. What is the migration path for the existing single-tenant customer to the multi-tenant model?

---

## 10. Glossary

| Term | Definition |
|---|---|
| **Call** | A field service request from a customer; tracked from creation through engineer assignment, site visit and completion. |
| **Carry-In Service** | A walk-in workshop repair job; customer brings equipment to the service centre. |
| **DC (Delivery Challan)** | A physical delivery document required for some completed calls; tracked separately with its own completion step. Exact business meaning unconfirmed — likely a goods delivery receipt. |
| **HOST** | The highest-privilege database user role; typically the business owner or senior manager. |
| **ADMIN** | Operations manager role; manages calls, carry-ins and customers but not sales or orders. |
| **ENGINEER** | Field technician; sees and acts on only their own assigned calls. |
| **SALES_EXECUTIVE** | Field sales representative; manages the B2B firm directory and logs visits/calls. |
| **TALLY_CALLER** | Telecaller role; same permissions as SALES_EXECUTIVE; name suggests possible Tally ERP integration (unconfirmed). |
| **SALES_ADMIN** | Sales manager; full sales access plus order processing. |
| **ACCOUNTANT** | Finance role; processes order billing and completion. |
| **COMPANY_PAYROLL** | Company staff role; creates orders; sees only their own. Name suggests payroll context but no payroll features exist. |
| **COMPANY_BASED_ACCESS** | Partner/brand representative; sees only orders for their assigned brand. |
| **SPECIAL_ADMIN** | Platform-level administrator; credentials stored in environment variables, not the database; manages users only. |
| **SalesEntry** | A B2B firm record in the sales CRM; identified uniquely by GST number. |
| **SalesLog** | An activity record on a SalesEntry; type is VISIT (with optional GPS) or CALL (RECEIVED or OUTGOING). |
| **Order** | A purchase order from a B2B client; linked to a SalesEntry; tracked through PENDING → ON_HOLD → BILLED → COMPLETED. |
| **OrderHold** | A record of each time an order was placed on hold; includes remark, operator and timestamp. |
| **Brand** | A product brand managed by HOST; used to categorise orders and restrict COMPANY_BASED_ACCESS users. |
| **BrandProduct** | A product within a brand; has a code and configuration string; imported from Excel. |
| **Location** | A dispatch origin for orders (e.g. warehouse or branch name). |
| **Share Link** | A 24-hour, one-time-use JWT URL that allows an unauthenticated person to submit a call, carry-in service or sales entry. |
| **PublicAccessToken** | A 1-hour cookie-based token issued to anonymous users accessing the public sales form; allows fetching city/area data. |
| **Secret Password** | A second bcrypt-hashed password on HOST accounts; required to confirm destructive operations (bulk delete, order revert). |
| **Credential Stamp** | A hash of the user's password and JWT_SECRET embedded in the JWT; invalidates the token if the password changes. |
| **EmailOutbox** | A database table used for durable email delivery; emails are written in the same transaction as the business event and sent by a background worker. |
| **DeletionHistory** | An audit record of each bulk-delete operation on calls; stores operator, timestamp and count. |
| **ServiceDeletionHistory** | Same as DeletionHistory but for carry-in service bulk deletions. |
| **AuthAttempt** | A database record tracking failed login attempts per device/action for the progressive rate limiter. |
| **emitToAll** | The Socket.IO broadcast function; sends an event to all connected and authenticated clients (filtered client-side by canReceiveEvent). |
| **force_logout** | A Socket.IO event sent to a specific user's socket when their account is edited or deleted; triggers immediate logout. |
| **MVC migration** | An in-progress refactor of the backend from a single `index.ts` file (~4,800 lines) to a Model-View-Controller structure with separate controllers, services and repositories. |

---

## 11. Open Business and Product-Planning Questions

The following questions are unresolved in the codebase. They must be answered by the product owner before commercial planning, SaaS design or significant new feature development.

### 11.1 Business and Domain Questions

1. **What does DC stand for?** Is it Delivery Challan? What physical document or process does "complete DC" represent in the business?
2. **What are the exact duties of TALLY_CALLER?** Is there a planned integration with Tally ERP? If so, what data flows between the systems?
3. **What is COMPANY_PAYROLL's actual role?** The name implies payroll but the role only creates orders. Is payroll functionality planned?
4. **Should orders have line items, quantities and prices?** Currently orders are remark-only. Is billing done in Tally or another system?
5. **What are BrandProducts (code + configuration) used for?** They are imported from Excel but never linked to orders. What is the intended use?
6. **What were `SalesEntry.delayCount`, `delayedBy` and `reminderDate` intended for?** Follow-up reminders? Are they still needed?
7. **What counts as a duplicate call?** Currently: same phone + category while not completed. Should the definition change?

### 11.2 Policy and Compliance Questions

8. **Data retention policy:** Is it acceptable that notifications are deleted after 24 hours? That deletion audit is capped at 30 rows and lost when the user is deleted?
9. **Privacy and regulatory requirements:** What are the obligations under India's DPDP Act for customer PII and GPS location data in sales logs? How long may they be kept?
10. **Share link policy:** Who should be able to create share links? Should the 24-hour expiry be configurable?
11. **Is the SPECIAL_ADMIN account still required?** Who holds those credentials? Should it be replaced by a proper platform admin role?
12. **Are there plaintext passwords in the production database?** The login code has a plaintext fallback (S12). Can it be removed?

### 11.3 Operations and Infrastructure Questions

13. **How is the backend deployed?** The repo has no backend deployment configuration. What process manager, host and deployment method are used?
14. **Is the production database managed with `prisma db push` or `migrate deploy`?** Which migration state is authoritative?
15. **Expected data volume and concurrent users?** No endpoint paginates by default. At what record count does performance become unacceptable?
16. **Is the GitHub repository private?** `CLAUDE.md` and `docs/` contain vulnerability details. This determines whether they may be committed.
17. **What is the branch and release flow?** Branches `main`, `newui` and `tempui` appear in history.

### 11.4 SaaS and Commercial Planning Questions

18. **What subscription plan tiers are envisioned?** What features and limits define each tier?
19. **Which payment gateway?** Razorpay (India-first) or Stripe (international)?
20. **Shared database or database-per-tenant?** This is the most consequential architectural decision for the SaaS model.
21. **What is the trial experience?** Feature-complete trial or limited feature set?
22. **What is the data residency requirement?** Neon has no India region. Does the DPDP Act require data to stay in India?
23. **What is the migration path for the existing single-tenant customer** when the multi-tenant SaaS version is released?
24. **Should the platform admin be a separate application** or a privileged role within the same app?
25. **What is the onboarding experience?** Self-service signup, guided setup, or assisted onboarding by the vendor?

### 11.5 Security Remediation Priorities

26. **Which security issues are pre-commercial-release blockers?** The roadmap identifies S1, S2, S3, S12, S13, S14 as High severity. What is the fix timeline?
27. **Should the rate limiter lock a device or an account?** Currently device-wise (keyed on a client-supplied header). A shared PC could lock out multiple users.
28. **Is the OTP-in-response fallback still needed?** Which mailbox is used for `EMAIL_USER`, and is Gmail delivery reliable enough to remove the fallback?

---

*Document generated by AI-assisted analysis of the CallFlow repository (branch `newui`, 2026-12-12). All findings are derived from source code, configuration files and existing documentation. Assumptions and recommendations are explicitly marked. This document should be reviewed and validated by the product owner before use in commercial planning.*

## 9. SaaS Readiness and Capability Gaps

### 9.1 Intended Future Model

The target model is: businesses sign up → receive a 10-day free trial → purchase a subscription plan. This section analyses the current application's readiness for this model without implementing or finalising it.

### 9.2 Existing Capabilities Relevant to SaaS

| Capability | Current State |
|---|---|
| User authentication | ✓ JWT-based; bcrypt passwords; rate limiting |
| Role-based access control | ✓ 9 roles; enforced at route and handler level |
| Configurable reference data | ✓ HOST manages categories, brands, locations |
| Email integration | ✓ Gmail SMTP; OTP delivery; deletion notifications |
| Real-time updates | ✓ Socket.IO |
| Excel export | ✓ For data portability |
| Health endpoint | ✓ GET /health for uptime monitoring |
| Background jobs | ✓ Cleanup, keep-alive, email outbox |

### 9.3 Missing Requirements for SaaS

#### 9.3.1 Multi-Tenancy and Data Isolation

**Current state:** Single-tenant. All data is in one database with no organisation/tenant concept.

**Required:**
- An `Organisation` (or `Workspace`) model with a unique identifier.
- A `tenantId` FK on every business table: User, Call, Customer, CarryInService, SalesEntry, SalesLog, Order, Brand, Category, etc.
- Row-level security or application-level tenant filtering on every query.
- Separate HOST per organisation (currently HOST is a global super-admin).

**Architectural constraint:** Adding multi-tenancy to an existing single-tenant schema is a significant migration. Every Prisma query must be updated to include the tenant filter.

#### 9.3.2 Self-Service Business Registration and Onboarding

**Current state:** No signup flow. Users are created manually by HOST or SPECIAL_ADMIN.

**Required:**
- Public registration page (business name, admin email, password).
- Email verification for new accounts.
- Automatic workspace creation on registration.
- Guided setup wizard (configure categories, add first users).
- Demo/seed data option for trial accounts.

#### 9.3.3 Trial Activation and Expiration

**Current state:** No trial concept. Access is permanent once a user is created.

**Required:**
- `Organisation.trialEndsAt` field.
- Middleware that checks trial/subscription status on every request.
- Grace period handling.
- Trial expiry notification (email + in-app).
- Account suspension (read-only mode or full block) after trial/subscription lapses.

#### 9.3.4 Subscription and Billing

**Current state:** No subscription, payment or billing infrastructure.

**Required:**
- Subscription plan model (plan name, price, feature limits).
- Integration with a payment gateway (Razorpay for India, Stripe for international).
- Subscription lifecycle: active, past_due, cancelled, suspended.
- Billing portal for customers to manage their subscription.
- Webhook handling for payment events.
- Invoice generation and delivery.

#### 9.3.5 Feature-Based Access and Usage Limits

**Current state:** No feature flags or usage limits. All features are available to all users.

**Required:**
- Plan-based feature entitlements (e.g. basic plan: calls only; pro plan: calls + sales CRM + orders).
- Usage limits (e.g. max users per organisation, max records per month).
- Enforcement middleware that checks entitlements before allowing access.
- Usage tracking and metering.

#### 9.3.6 Platform-Level Administration

**Current state:** SPECIAL_ADMIN can manage users but has no platform-level visibility across organisations.

**Required:**
- A platform admin dashboard showing all organisations, subscription status, usage and health.
- Ability to impersonate an organisation for support purposes.
- Platform-level metrics and alerts.

#### 9.3.7 Customer-Specific Configuration

**Current state:** Configuration (categories, brands, locations) is per-deployment. In a multi-tenant model, each organisation needs its own isolated configuration.

**Required:** All reference data must be scoped to the organisation by tenant ID.

#### 9.3.8 Data Retention and Account Deletion

**Current state:** No data retention policy. Notifications are deleted after 24h. Completed calls are manually deleted by HOST. No account deletion flow.

**Required:**
- Configurable data retention per plan.
- Account deletion workflow: export all data → anonymise or delete → confirmation.
- GDPR/DPDP compliance for customer PII.

### 9.4 Architectural Constraints and Decisions Required

| Constraint / Decision | Details |
|---|---|
| **In-memory state** | OTP cache and share token set are in-memory. Multi-instance deployment requires Redis or database-backed state. |
| **Single database** | Multi-tenancy requires either a shared database with tenant IDs (simpler, less isolation) or a database-per-tenant model (stronger isolation, higher cost). |
| **Username-string references** | Operational records reference users by username string. In a multi-tenant model, usernames may collide across organisations. Migration to user ID references is needed. |
| **SPECIAL_ADMIN as env-var account** | This pattern does not scale to a SaaS platform. A proper platform admin role in the database is needed. |
| **Gmail SMTP** | Not suitable for transactional email at scale. A dedicated email service (SendGrid, AWS SES, Postmark) is required. |
| **Hardcoded business rules** | Share link expiry (24h), notification retention (24h), JWT expiry (7 days) should be configurable per plan or organisation. |
| **No CI/CD** | Commercial release requires automated testing, deployment pipelines and rollback capability. |

### 9.5 Open SaaS Architecture Questions

1. Shared database with tenant IDs, or database-per-tenant? (Cost vs isolation trade-off)
2. What are the subscription plan tiers and their feature/limit boundaries?
3. Which payment gateway? (Razorpay for India-first, Stripe for international)
4. Should the trial be feature-complete or feature-limited?
5. What is the data residency requirement? (India DPDP Act implications)
6. Should the platform admin be a separate application or a role within the same app?
7. What is the migration path for the existing single-tenant customer to the multi-tenant model?

---

## 10. Glossary

| Term | Definition |
|---|---|
| **Call** | A field service request from a customer; tracked from creation through engineer assignment, site visit and completion. |
| **Carry-In Service** | A walk-in workshop repair job; customer brings equipment to the service centre. |
| **DC (Delivery Challan)** | A physical delivery document required for some completed calls; tracked separately with its own completion step. Exact business meaning unconfirmed — likely a goods delivery receipt. |
| **HOST** | The highest-privilege database user role; typically the business owner or senior manager. |
| **ADMIN** | Operations manager role; manages calls, carry-ins and customers but not sales or orders. |
| **ENGINEER** | Field technician; sees and acts on only their own assigned calls. |
| **SALES_EXECUTIVE** | Field sales representative; manages the B2B firm directory and logs visits/calls. |
| **TALLY_CALLER** | Telecaller role; same permissions as SALES_EXECUTIVE; name suggests possible Tally ERP integration (unconfirmed). |
| **SALES_ADMIN** | Sales manager; full sales access plus order processing. |
| **ACCOUNTANT** | Finance role; processes order billing and completion. |
| **COMPANY_PAYROLL** | Company staff role; creates orders; sees only their own. Name suggests payroll context but no payroll features exist. |
| **COMPANY_BASED_ACCESS** | Partner/brand representative; sees only orders for their assigned brand. |
| **SPECIAL_ADMIN** | Platform-level administrator; credentials stored in environment variables, not the database; manages users only. |
| **SalesEntry** | A B2B firm record in the sales CRM; identified uniquely by GST number. |
| **SalesLog** | An activity record on a SalesEntry; type is VISIT (with optional GPS) or CALL (RECEIVED or OUTGOING). |
| **Order** | A purchase order from a B2B client; linked to a SalesEntry; tracked through PENDING → ON_HOLD → BILLED → COMPLETED. |
| **OrderHold** | A record of each time an order was placed on hold; includes remark, operator and timestamp. |
| **Brand** | A product brand managed by HOST; used to categorise orders and restrict COMPANY_BASED_ACCESS users. |
| **BrandProduct** | A product within a brand; has a code and configuration string; imported from Excel. |
| **Location** | A dispatch origin for orders (e.g. warehouse or branch name). |
| **Share Link** | A 24-hour, one-time-use JWT URL that allows an unauthenticated person to submit a call, carry-in service or sales entry. |
| **PublicAccessToken** | A 1-hour cookie-based token issued to anonymous users accessing the public sales form; allows fetching city/area data. |
| **Secret Password** | A second bcrypt-hashed password on HOST accounts; required to confirm destructive operations (bulk delete, order revert). |
| **Credential Stamp** | A hash of the user's password and JWT_SECRET embedded in the JWT; invalidates the token if the password changes. |
| **EmailOutbox** | A database table used for durable email delivery; emails are written in the same transaction as the business event and sent by a background worker. |
| **DeletionHistory** | An audit record of each bulk-delete operation on calls; stores operator, timestamp and count. |
| **ServiceDeletionHistory** | Same as DeletionHistory but for carry-in service bulk deletions. |
| **AuthAttempt** | A database record tracking failed login attempts per device/action for the progressive rate limiter. |
| **emitToAll** | The Socket.IO broadcast function; sends an event to all connected clients (filtered client-side by canReceiveEvent). |
| **force_logout** | A Socket.IO event sent to a specific user's socket when their account is edited or deleted; triggers immediate logout. |
| **MVC migration** | An in-progress refactor of the backend from a single `index.ts` file (~4,800 lines) to a Model-View-Controller structure with separate controllers, services and repositories. |

---

## 11. Open Business and Product-Planning Questions

The following questions are unresolved in the codebase. They must be answered by the product owner before commercial planning, SaaS design or significant new feature development.

### 11.1 Business and Domain Questions

1. **What does DC stand for?** Is it Delivery Challan? What physical document or process does "complete DC" represent in the business?
2. **What are the exact duties of TALLY_CALLER?** Is there a planned integration with Tally ERP?
3. **What is COMPANY_PAYROLL's actual role?** The name implies payroll but the role only creates orders. Is payroll functionality planned?
4. **Should orders have line items, quantities and prices?** Currently orders are remark-only. Is billing done in Tally or another system?
5. **What are BrandProducts (code + configuration) used for?** They are imported from Excel but never linked to orders.
6. **What were `SalesEntry.delayCount`, `delayedBy` and `reminderDate` intended for?** Follow-up reminders? Are they still needed?
7. **What counts as a duplicate call?** Currently: same phone + category while not completed. Should the definition change?

### 11.2 Policy and Compliance Questions

8. **Data retention policy:** Is it acceptable that notifications are deleted after 24 hours? That deletion audit is capped at 30 rows and lost when the user is deleted?
9. **Privacy and regulatory requirements:** What are the obligations under India's DPDP Act for customer PII and GPS location data in sales logs?
10. **Share link policy:** Who should be able to create share links? Should the 24-hour expiry be configurable?
11. **Is the SPECIAL_ADMIN account still required?** Who holds those credentials? Should it be replaced by a proper platform admin role?
12. **Are there plaintext passwords in the production database?** The login code has a plaintext fallback (S12). Can it be removed?

### 11.3 Operations and Infrastructure Questions

13. **How is the backend deployed?** The repo has no backend deployment configuration. What process manager, host and deployment method are used?
14. **Is the production database managed with `prisma db push` or `migrate deploy`?** Which migration state is authoritative?
15. **Expected data volume and concurrent users?** No endpoint paginates by default. At what record count does performance become unacceptable?
16. **Is the GitHub repository private?** `CLAUDE.md` and `docs/` contain vulnerability details.
17. **What is the branch and release flow?** Branches `main`, `newui` and `tempui` appear in history.

### 11.4 SaaS and Commercial Planning Questions

18. **What subscription plan tiers are envisioned?** What features and limits define each tier?
19. **Which payment gateway?** Razorpay (India-first) or Stripe (international)?
20. **Shared database or database-per-tenant?** This is the most consequential architectural decision for the SaaS model.
21. **What is the trial experience?** Feature-complete trial or limited feature set?
22. **What is the data residency requirement?** Neon has no India region. Does the DPDP Act require data to stay in India?
23. **What is the migration path for the existing single-tenant customer** when the multi-tenant SaaS version is released?
24. **Should the platform admin be a separate application** or a privileged role within the same app?
25. **What is the onboarding experience?** Self-service signup, guided setup, or assisted onboarding by the vendor?

### 11.5 Security Remediation Priorities

26. **Which security issues are pre-commercial-release blockers?** The roadmap identifies S1, S2, S3, S12, S13, S14 as High severity. What is the fix timeline?
27. **Should the rate limiter lock a device or an account?** Currently device-wise (keyed on a client-supplied header). A shared PC could lock out multiple users.
28. **Is the OTP-in-response fallback still needed?** Which mailbox is used for `EMAIL_USER`, and is Gmail delivery reliable enough to remove the fallback?

---

*Document generated by AI-assisted analysis of the CallFlow repository (branch `newui`, 2026-12-12). All findings are derived from source code, configuration files and existing documentation. Assumptions and recommendations are explicitly marked. This document should be reviewed and validated by the product owner before use in commercial planning.*
