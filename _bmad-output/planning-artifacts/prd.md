---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-02b-vision', 'step-02c-executive-summary', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional', 'step-11-polish', 'step-12-complete']
status: complete
completedAt: '2026-04-02'
inputDocuments: ['_bmad-output/brainstorming/brainstorming-session-2026-04-01-1312.md']
brainstormingCount: 1
briefCount: 0
researchCount: 0
projectDocsCount: 0
workflowType: 'prd'
classification:
  projectType: web_app
  domain: fintech
  complexity: high
  projectContext: greenfield
---

# Product Requirements Document — APC Billing & Operations System

**Author:** Melissa
**Date:** 2026-04-02

## Executive Summary

APC Coaching (A Portland Career) operates a 9-coach practice that currently relies on a manual, Excel-based workflow to generate client invoices and process coach payouts. A dedicated administrator (Melissa) consolidates coach activity across 9 separate Google Sheets weekly, manually pushes invoices to QuickBooks, and manually enters coach payouts into Gusto — a multi-step, error-prone process that depends on a single human intermediary. This product replaces that workflow entirely.

**APC Billing & Operations System** is a purpose-built web application that automates the full invoicing and payout cycle for APC's coaching practice. Coaches log sessions in a mobile-friendly 3-tap interface. Invoices generate automatically per session and are sent to clients via the QuickBooks API on Dan's weekly approval. Coach payouts are calculated automatically and submitted to Gusto biweekly. Dan's total weekly time investment: approximately 5 minutes.

**Target users:**
- **Coaches (9):** Log billable and non-billable sessions against a shared client database. No other billing responsibilities.
- **Dan Hahn (Practice Owner):** Reviews and approves the weekly invoice batch and biweekly payout summary. Single approval action per cycle.
- **Operations Support (Melissa / future role):** Reviews and approves invoices and payouts, corrects client records, manages QuickBooks and Gusto exceptions. Full administrative access.
- **Clients:** Receive invoices from QuickBooks and pay via QB payment link. No direct interaction with this system.

**Problem solved:** APC's current model uses a human being as the integration layer between coaches, QuickBooks, and Gusto. This product eliminates that role by replacing manual data consolidation and API pushing with automated, event-driven workflows.

### What Makes This Special

This is not general-purpose billing software — it is purpose-built for APC's exact operational model:

- **Rate memory per coach-client pair** — rate set at first paid session, remembered permanently, eliminating brittle JSON config structures
- **Billable and non-billable as first-class data concepts** — both flows handled explicitly in the data model
- **Event-driven invoice generation, weekly batched approval** — invoices generate the moment a session is logged; Dan approves on his own schedule
- **Shared client database (Phase 1 scope)** — practice-wide client records (name, email, intake date, status); coaches retain independent client documentation until Phase 2 is validated
- **Smart recent client list** — coaches see their last 2 weeks of clients at the top of the session log, reducing the common case to 3 taps

**Core insight:** Melissa's role as manual intermediary is not a feature of APC's business — it is a gap in its infrastructure. This system fills that gap permanently.

**Why now:** Dan has wanted this for a long time and the Excel process is actively painful. Melissa has both the deep operational understanding of the current system and the time to build it.

## Project Classification

- **Project Type:** Web application — browser-based SPA; responsive for coach session logging on mobile and desktop, desktop-optimized for admin approval screens
- **Domain:** Fintech / Business Operations — invoicing, automated contractor payouts, direct QuickBooks and Gusto API integrations
- **Complexity:** High — multi-actor workflows, external financial API integrations, billing policy enforcement, payout calculation logic, future booking system webhook
- **Project Context:** Greenfield — no existing codebase; replaces a manual Excel + Google Sheets process

## Success Criteria

### User Success

- **Coaches:** Log a billable or non-billable session in under 60 seconds. Session type selection is unambiguous — rate is shown before confirming, eliminating wrong-type errors that cause underpayment. Common case (recent client, standard rate) completes in 3 taps.
- **Dan:** Reviews and approves the weekly invoice batch in a dedicated screen; reviews and approves the biweekly payout summary in a separate screen. On weeks with both, invoices are approved first. Total interaction per cycle: under 5 minutes, with enough visibility to approve with confidence.
- **Operations Support:** Makes corrections to client records, invoices, and payout data without touching QuickBooks or Gusto directly for routine adjustments.

### Business Success

- Melissa's operational hours on the weekly billing cycle drop to zero for routine runs — no manual data entry, no consolidation, no manual API pushing.
- Dan can step back from billing operations entirely and trust the system is running correctly.
- Adding a new coach requires no structural changes to the system.

### Technical Success

- QuickBooks API: invoices created, sent, and payment status synced without manual intervention
- Gusto API: payout amounts submitted on biweekly schedule without manual data entry
- Invoice approval (weekly) and payout approval (biweekly) are distinct workflows with independent state tracking
- Coach-client rate memory: set at first paid session, pre-filled on all subsequent sessions, overridable
- No double-billing, no missed payouts, full audit trail on all financial records

### Measurable Outcomes

- Zero manual data entry by Melissa for routine weekly cycles post-launch
- Dan's weekly invoice approval: ≤5 minutes
- Dan's biweekly payout approval: ≤5 minutes
- Coach session log (common case): ≤60 seconds
- Session type error rate: effectively zero (rate shown before confirm, enforced by UI)

## Product Scope

### MVP — Phase 1 (Must Ship)

- Google SSO authentication with role-based access (Coach, Operations Support, Owner/Approver)
- Coach session log — responsive UI, session type picker with rate preview, pre-filled invoice description template per session type, billable/non-billable flag, smart recent clients list, full client search
- Shared client database — name, email, intake date, status (Intake/Active/Alumni), newsletter opt-in; manual add form
- Per coach-client rate memory — set at first paid session, pre-filled on all subsequent sessions, overridable per session
- Auto invoice generation per logged billable session (event-driven)
- Invoice approval screen (weekly) — pending invoice queue with coach/client/session/amount, Approve All + per-invoice drill-down, hold/partial approval
- Payout approval screen (biweekly) — coach payout summary with sessions and period totals, Approve All + per-coach drill-down; invoice approval enforced before payout approval on shared weeks
- QuickBooks API integration — invoice creation, batch send on approval, payment status sync
- Gusto API integration — biweekly payout calculation and submission per coach
- Booking system webhook receiver — API endpoint accepts client intake records (name, email, intake date, intake coach); creates client at Intake status. Payload schema to be agreed with Dan before build. Manual add is fallback until booking system is connected.
- Duplicate session detection prompt (same coach + client + session type + date)
- Full audit trail on all financial record mutations
- Offline session log queuing with automatic sync on reconnect

**QB Configuration (handled with Dan directly, not code):**
- Unpaid invoice auto-reminders at 7/14/30 days
- Payment escalation actions at 30+ days

### Phase 1.5 — After Per-Session Billing is Stable in Production

- Package billing — lump sum and installment payment options
- Per-session-drawn-down payout logic for package clients
- Package coaching path templates
- Dan margin/revenue dashboard (total invoiced → collected → coach payouts → APC margin)

### Phase 2 — Coach Hub (Requires Validation with Coaches and Dan Before Committing)

- Coach client hub — session notes and document storage per client (coaches currently retain all documentation independently; centralization needs validation)
- AI document scrubbing tool — PII removal from uploaded client documents before AI use
- Client feedback and testimonial collection at journey completion
- Full KPI dashboard — sessions, revenue, trends, coach performance metrics

## User Journeys

### Journey 1: Coach — Logging a Session (Happy Path)

**Meet Emily.** It's Tuesday afternoon, 20 minutes after she wraps up a 50-minute session with Marcus, a mid-career professional pivoting into tech. She's walking to her car.

She opens the APC app on her phone. Marcus is at the top of her recent clients list. She taps his name, selects "Client Session Led," changes duration from 60 to 50 minutes. Her rate with Marcus ($170/hr) is already shown. The notes field pre-fills with "Career Coaching Session" — the default for this session type — which she leaves as-is. She taps Log Session.

Forty seconds. She didn't open a spreadsheet, look up a rate, or wonder which session type maps to which QuickBooks item. The default note text appears on Marcus's invoice line item. An invoice generates automatically and sits in Dan's approval queue.

**Capabilities:** Mobile-responsive session log, smart recent clients list, session type picker, rate display before confirm, pre-filled invoice description with optional override, billable session → pending invoice trigger.

---

### Journey 2: Coach — Non-Billable Session and Edge Cases

**Meet Joanie.** Joanie works with nearly every client at APC on resume and document review. Her payout rate is $0 (compensation structured differently). Today she spent 90 minutes reviewing documents — non-billable, no invoice should generate.

She opens the app, searches by name (client not in her recents), selects "Research," taps Non-Billable. Duration: 90 min. Rate shown: $0. She logs it. No invoice generates. Her activity records for the audit trail. On the biweekly payout cycle, her $0 payout is calculated and submitted to Gusto correctly.

**Wrong session type scenario:** In the old system, selecting the wrong type caused rate mapping errors that underpaid coaches — caught only when Melissa reviewed the spreadsheet. In the new system, rate is displayed before confirm. The coach sees the number and can correct before submitting.

**Capabilities:** Non-billable flag, search-based client lookup, $0 payout handling, rate confirmation before submit as error prevention.

---

### Journey 3: Dan — Invoice Approval and Payout Approval

**Meet Dan.** Monday morning, 8 minutes before his first call. He opens the APC system on his laptop.

The invoice approval screen shows 14 pending invoices across 8 coaches, totaling $6,840 — coach name, client name, session type, date, and amount per row. Everything looks right. He taps **Approve All**. QuickBooks receives the batch and sends all 14 invoices to clients.

One invoice gives him pause — $340 for a client he thought had paused. He drills down: Emily, Client Session Led, 2 hours at $170/hr. He holds that invoice, approves the other 13, checks with Emily, then approves the last one separately. **Total: 6 minutes. QuickBooks never opened.**

Two weeks later: payout week. After invoice approval, Dan navigates to the payout approval screen — a separate workflow. It shows 8 coaches, their sessions for the two-week period, and payout totals. He reviews, taps **Approve Payouts**. Gusto receives the amounts. On weeks with both workflows, invoices are always approved first.

**Capabilities:** Invoice approval screen (Approve All + drill-down + hold), QB API batch send, payout approval screen as distinct workflow (biweekly cadence), Gusto API submission, enforced ordering on shared weeks.

---

### Journey 4: Operations Support — Handling Exceptions

**Meet Melissa.** A coach logged a session against the wrong client — Marcus's session billed to Sarah. It's sitting in Dan's pending queue, not yet approved. Melissa finds the pending invoice, corrects the client assignment to Marcus, adds an audit note ("Corrected client — coach error, 2026-04-02"). Dan's queue now shows the corrected invoice and approves normally.

A second scenario: a client disputes an invoice, claiming the session was a cancellation. Melissa pulls up the invoice history, finds the QB invoice ID, verifies the session log. She voids the invoice in QuickBooks directly (QB-side action for sent invoices) and marks the session log as "cancelled — client disputed." The audit trail records both.

**Capabilities:** Admin edit access to pending invoices with required audit notes, invoice history with QB invoice ID linkage, session log status flags (cancelled/disputed), clear boundary between in-app management and direct QB actions.

---

### Journey 5: New Client Intake — Webhook and Manual Add

**Webhook scenario:** Dan's booking system fires when Rachel books an intake: `{ name: "Rachel Kim", email: "rachel@email.com", intake_date: "2026-04-10", intake_coach: "Alma" }`. The APC system creates Rachel's client record at Intake status, recording Alma as intake coach for reference.

Alma logs the intake call as a billable session (Intro Phone Call, her standard rate). Invoice generates, goes through Dan's approval, sent via QuickBooks. Rachel then begins regular sessions with Sarah — a different coach. Sarah logs her first paid session with Rachel and sets the rate for their coach-client pair. That rate pre-fills from Sarah's standard rate; Sarah confirms. If Rachel also works with Joanie, Joanie logs sessions at her $0 rate independently. Each coach-client pair has its own rate — there is no "primary coach" on the client record.

**Manual add fallback:** Before Dan's booking system connects, Melissa adds new clients via the admin form. Same result — client at Intake status, ready for coaches to log against.

**Data model note:** Client records have no single assigned coach. All billing relationships are defined by independent coach-client rate pairs, created per coach at first session.

**Capabilities:** Webhook receiver endpoint (payload schema to be agreed with Dan), idempotent client creation, manual client add form, client status initialization at Intake, first-session rate-setting flow, independent coach-client rate pairs.

## Domain-Specific Requirements

### Compliance & Regulatory

- **PCI-DSS:** Not applicable. Clients pay via QuickBooks-hosted payment links; QB owns PCI compliance. This system never touches card data.
- **KYC/AML:** Not applicable. Internal business operations tool for a small coaching practice.
- **Data privacy (Phase 1):** Client records contain name, email, intake date, and billing history — no highly sensitive personal data. Standard protections apply: encrypted storage, HTTPS, role-based access control. Phase 2 document storage (resumes, cover letters) requires a formal data security review before build.

### Authentication & Access Control

- **Authentication:** Google SSO for all users. APC uses Google Workspace — no new credentials needed.
- **Role-based access:**
  - **Coach:** Sees and manages only their own sessions and coach-client rate pairs. Can search the shared client list to log sessions; sees no other coach's billing data, even for shared clients.
  - **Operations Support:** Full read/write access to all records, invoices, session logs, and client data. Can make corrections and record audit notes.
  - **Owner/Approver:** All Operations Support access plus invoice batch and payout approval permissions.
- **Data scoping:** Shared client database (name, email, status) is visible to all coaches for session logging. Session history is per-coach — Coach A cannot view Coach B's sessions for a shared client.

### Technical Constraints

- **Audit trail:** Every create, update, and delete on sessions, invoices, client records, and approvals logged with timestamp, actor, and before/after values.
- **Duplicate session detection:** System prompts (does not block) when a coach logs a session matching an existing entry on the same coach + client + session type + date. Multiple legitimate sessions on the same date by different coaches, or different session types, proceed without prompting.
- **API credential security:** QuickBooks and Gusto OAuth tokens stored as server-side environment secrets; never in source code or exposed to the client.
- **Invoice idempotency:** Invoice generation triggers once per session log event. Page refresh or network retry must not create duplicate invoices. Idempotency key required on all QB invoice creation calls.

### Integration Requirements

- **QuickBooks API:** Invoice creation, send, payment status sync, QB customer record lookup/creation. OAuth 2.0. Sandbox environment required for development.
- **Gusto API:** Payout submission per coach per biweekly period. OAuth 2.0. Sandbox environment required.
- **Booking system webhook (future):** Payload schema to be defined with Dan. Must handle duplicate webhook delivery without creating duplicate clients.
- **Google OAuth:** Authentication for all user types.

### Backup & Data Recovery

- Automated daily backups with 30-day retention. Acceptable recovery point: previous day's state.
- Point-in-time recovery via managed database provider (e.g., Supabase, PlanetScale).
- Approved invoices with QB invoice IDs are the most critical records; QB retains its own copy as the reconciliation baseline.

### Risk Mitigations

| Risk | Mitigation |
|---|---|
| Coach logs session twice | Duplicate detection prompt: same coach + client + type + date |
| Wrong session type (rate error) | Rate displayed before confirm; coach sees the number before submitting |
| QB API fails mid-approval | Batch approval is atomic — all succeed or none; retry on failure |
| Gusto API fails | Retry with exponential backoff; Dan notified if retries exhausted |
| OAuth token expires | Automatic refresh; graceful re-auth prompt if refresh fails |
| Data loss | Daily automated backup, 30-day retention, point-in-time recovery |

## Web Application Requirements

### Architecture

APC Billing & Operations is a browser-based SPA serving two interface contexts from a single codebase:

- **Coach interface:** Fully responsive — mobile and desktop. Coaches log sessions from whatever device is at hand.
- **Admin/Approval interface:** Desktop-optimized. Dan and Melissa use desktop for invoice approval, payout review, and admin management.

Private, authenticated application — no public-facing pages, no SEO requirements.

### Browser Support

| Browser | Support |
|---|---|
| Chrome (last 2 versions) | Primary — all APC staff use Google Workspace |
| Safari (last 2 versions) | Supported — iOS mobile use by coaches |
| Firefox (last 2 versions) | Supported |
| Edge (last 2 versions) | Supported |
| Internet Explorer / legacy | Not supported |

### Responsive Design

- **Coach session log:** Fully responsive. Mobile: thumb-friendly tap targets (minimum 44px), single-column flow, large session type buttons, prominent rate display. Desktop: adapts gracefully with no feature gaps.
- **Admin screens:** Desktop-first. Tabular data requires adequate horizontal space. Tablet accessible; mobile is secondary.
- **Breakpoints:** Mobile < 768px, Tablet 768–1024px, Desktop > 1024px.

### Offline Support

Coach session logging is offline-capable. Sessions logged without connectivity queue locally (browser storage) and sync automatically when connectivity is restored. UI displays offline/online status and pending sync state. Admin functions (invoice and payout approval) require active connectivity.

### Implementation Guidance

- **Framework:** Next.js (App Router) preferred — server-side API routes simplify QB/Gusto webhook handling within the same project.
- **State management:** React context or Zustand; Redux-level complexity not warranted.
- **Offline queue:** Service worker or IndexedDB-based local queue.
- **API layer:** RESTful server-side routes; all sensitive operations server-side only.
- **Environment separation:** QB and Gusto sandbox environments for development; production credentials in production only.

## Project Scoping & Build Strategy

### MVP Philosophy

Operational replacement MVP — the system succeeds only when it fully replaces the existing manual workflow end-to-end. A partial replacement creates two parallel systems and adds operational complexity.

**Resource profile:** Primary developer is Melissa, with deep operational knowledge of the current system. Dan (practice owner, technically skilled) may contribute — particularly on QB/Gusto integration and the booking system webhook — via shared GitHub. No fixed deadline; quality and correctness over speed.

**Build order:** Build and validate locally-testable components first (session log, client database, approval UI), then layer in QB/Gusto integrations. This ensures the data model is correct before connecting to live financial systems.

### Transition Plan

Run both the Excel process and the new system in parallel for 2–4 weeks before full cutover. Validate new system output against known-correct Excel data before Melissa stops the manual process.

### Risk Strategy

| Risk | Mitigation |
|---|---|
| QB/Gusto API complexity | Build core UI first; treat API integration as a discrete sprint |
| OAuth token management | Use established OAuth libraries; implement refresh from day one; test expiry in sandbox |
| Invoice idempotency | Implement idempotency keys before connecting to production |
| Coach adoption | UI simplicity is the primary driver; brief coach demo/walkthrough before go-live |
| Scope creep | Phase structure is clear; anything outside Phase 1 defers without blocking MVP |

## Functional Requirements

### Authentication & Access Control

- **FR1:** A user can sign in using their Google account (Google SSO)
- **FR2:** The system restricts access to features and data based on the user's assigned role (Coach, Operations Support, Owner/Approver)
- **FR3:** A Coach can only view and manage their own session logs and coach-client rate pairs
- **FR4:** An Operations Support user can view and edit all session logs, client records, invoices, and payout data across all coaches
- **FR5:** An Owner/Approver user can perform all Operations Support actions plus approve invoice batches and payout submissions

### Client Management

- **FR6:** An Operations Support or Owner user can manually add a new client record to the shared client database
- **FR7:** The system receives a webhook payload from an external booking system and automatically creates a client record with Intake status
- **FR8:** A Coach can search the shared client database by name to find a client for session logging
- **FR9:** The system displays a smart recent clients list to a Coach showing clients logged against in the past two weeks
- **FR10:** An Operations Support or Owner user can update a client's status (Intake, Active, Alumni)
- **FR11:** An Operations Support or Owner user can update a client's core record fields (name, email, newsletter opt-in)
- **FR12:** The system records the intake coach on the client's intake event

### Session Logging

- **FR13:** A Coach can log a billable session against a client, specifying session type, date, and duration
- **FR14:** A Coach can log a non-billable session against a client, specifying session type, date, and duration
- **FR15:** The system displays the applicable coach-client rate to a Coach before they confirm a session log
- **FR16:** The system pre-fills a default invoice description based on session type; the Coach can optionally override with free text
- **FR17:** The system sets and remembers the rate for a coach-client pair at the first paid session, pre-filling it on all subsequent sessions for that pair
- **FR18:** A Coach can override the pre-filled rate for a specific session at time of logging
- **FR19:** The system prompts a Coach for confirmation if the session matches an existing log on the same coach + client + session type + date
- **FR20:** A Coach can log sessions while offline; the system queues entries locally and syncs when connectivity is restored
- **FR21:** The system displays the Coach's connectivity status and any pending sync state

### Invoice Generation & Management

- **FR22:** The system automatically generates a pending invoice when a Coach logs a billable session
- **FR23:** An Owner/Approver can view all pending invoices in a weekly approval queue showing coach, client, session type, date, and amount
- **FR24:** An Owner/Approver can approve all pending invoices in a single batch action
- **FR25:** An Owner/Approver can drill down into an individual invoice to view full session details before approving
- **FR26:** An Owner/Approver can hold an individual invoice (exclude from batch approval) while approving the rest
- **FR27:** The system submits approved invoices to QuickBooks via API, creating and sending each invoice to the client
- **FR28:** The system syncs invoice payment status from QuickBooks and displays it in invoice history
- **FR29:** An Operations Support or Owner user can view the full invoice history including QuickBooks invoice IDs
- **FR30:** An Operations Support user can edit a pending invoice's details before approval and must record an audit note on the correction
- **FR31:** An Operations Support user can mark a session log as cancelled or disputed with a recorded reason

### Payout Management

- **FR32:** The system calculates each coach's payout amount for a biweekly period based on logged sessions and applicable rates
- **FR33:** An Owner/Approver can view the biweekly payout summary showing each coach's sessions, calculated payout, and period dates
- **FR34:** An Owner/Approver can drill down into an individual coach's payout to review sessions included in the calculation
- **FR35:** An Owner/Approver can approve all coach payouts in a single batch action
- **FR36:** The system submits approved payout amounts to Gusto via API, posting to each coach's Gusto profile
- **FR37:** The system enforces that invoice approval is completed before payout approval on weeks where both occur

### Audit & Data Integrity

- **FR38:** The system maintains a full audit trail of all create, update, and delete actions on sessions, invoices, client records, and approvals — recording timestamp and acting user
- **FR39:** The system prevents duplicate invoice generation from the same session log event (idempotent invoice creation)
- **FR40:** An Operations Support or Owner user can view the audit trail for any record

### System Integration

- **FR41:** The system authenticates with QuickBooks via OAuth 2.0 and automatically refreshes tokens
- **FR42:** The system authenticates with Gusto via OAuth 2.0 and automatically refreshes tokens
- **FR43:** The system exposes a webhook receiver endpoint that accepts client intake records from an external booking system
- **FR44:** The system handles duplicate webhook deliveries without creating duplicate client records (idempotent)

## Non-Functional Requirements

### Performance

- Coach session log initial load: < 3 seconds on 4G mobile
- Session log submit response: < 2 seconds
- Invoice approval screen load: < 3 seconds on desktop broadband
- Time to interactive (coach interface): < 4 seconds on 4G mobile
- QB and Gusto API actions: complete or return clear failure state within 10 seconds; must not block the UI

### Security

- All client-server data transmission uses HTTPS/TLS
- All data at rest encrypted with industry-standard encryption
- QuickBooks and Gusto OAuth tokens stored as server-side environment secrets; never client-accessible
- Role-based access control enforced server-side; client-side role checks are UI convenience only
- Google SSO is the sole authentication mechanism
- Session tokens expire after 8 hours of inactivity
- All financial record mutations require an authenticated, authorized session

### Reliability

- Automated daily database backups with 30-day retention
- Point-in-time recovery via managed database provider
- QB and Gusto API calls use retry logic with exponential backoff on transient failures
- Invoice batch approval is atomic — all invoices in a batch succeed or none; no partial-send state without explicit error
- Offline session log queue survives browser refresh, app restart, and browser close before sync

### Accessibility

- WCAG 2.1 AA compliance across all interfaces
- Minimum 44×44px touch targets on coach mobile interface
- Keyboard navigability for all admin screen functions
- Color contrast: minimum 4.5:1 for normal text, 3:1 for large text
- Focus management on all modal and confirmation dialogs

### Scalability

- Supports current 9-coach base with headroom to ~25 coaches without architectural changes
- No high-availability infrastructure required at current scale; managed hosting with standard SLAs is sufficient

### Integration Reliability

- QB and Gusto OAuth: automatic token refresh; re-auth prompt shown to admin if refresh fails
- Booking system webhook: idempotent processing; returns appropriate HTTP status codes for sender confirmation
- All external API integrations use sandbox environments during development; production credentials in production only

## Open Items

The following items require resolution before or during specific phases:

| Item | When Needed | Notes |
|---|---|---|
| Booking system webhook payload schema | Before building webhook receiver (MVP) | Agree with Dan on exact fields sent when a client books |
| Unpaid invoice reminder cadence | Post-launch QB configuration | Configure 7/14/30-day triggers directly in QB settings with Dan |
| Newsletter opt-in destination | Phase 1.5 or later | Flag exists in data model; connect to Mailchimp when ready |
| Package terms | Before Phase 1.5 build | Session count, pricing tiers, cancellation/refund policy — Dan to define |
| Phase 2 coach hub validation | Before Phase 2 build | Confirm with coaches and Dan whether centralizing client documentation is desired |

**Resolved during PRD:**
- Joanie Donnelly and Dan Hahn do not receive Gusto payouts — their compensation is handled separately and outside this system. They are excluded from payout calculations.
