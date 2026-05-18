---
stepsCompleted: ['step-01-document-discovery', 'step-02-prd-analysis', 'step-03-epic-coverage-skipped', 'step-04-ux-alignment', 'step-05-epic-quality-skipped', 'step-06-final-assessment']
status: complete
completedAt: '2026-04-02'
scope: PRD-only (no Epics, Architecture, or UX documents exist yet)
---

# Implementation Readiness Assessment Report

**Date:** 2026-04-02
**Project:** APC Billing & Operations System (invoice-bmad)
**Assessor:** BMad PM/SM Agent
**Scope:** PRD-only assessment — run prior to architecture and epics creation

---

## Document Discovery

### Files Included in Assessment

| Document Type | File | Status |
|---|---|---|
| PRD | `_bmad-output/planning-artifacts/prd.md` (31,429 bytes, Apr 2 2026) | ✅ Found |
| Architecture | — | ❌ Not yet created |
| Epics & Stories | — | ❌ Not yet created |
| UX Design | — | ❌ Not yet created |

**Note:** Assessment scope is PRD-only per user direction. Epics, Architecture, and UX steps are skipped — this is the intended state.

---

## PRD Analysis

### Functional Requirements

**FR1:** A user can sign in using their Google account (Google SSO)
**FR2:** The system restricts access to features and data based on the user's assigned role (Coach, Operations Support, Owner/Approver)
**FR3:** A Coach can only view and manage their own session logs and coach-client rate pairs
**FR4:** An Operations Support user can view and edit all session logs, client records, invoices, and payout data across all coaches
**FR5:** An Owner/Approver user can perform all Operations Support actions plus approve invoice batches and payout submissions
**FR6:** An Operations Support or Owner user can manually add a new client record to the shared client database
**FR7:** The system receives a webhook payload from an external booking system and automatically creates a client record with Intake status
**FR8:** A Coach can search the shared client database by name to find a client for session logging
**FR9:** The system displays a smart recent clients list to a Coach showing clients logged against in the past two weeks
**FR10:** An Operations Support or Owner user can update a client's status (Intake, Active, Alumni)
**FR11:** An Operations Support or Owner user can update a client's core record fields (name, email, newsletter opt-in)
**FR12:** The system records the intake coach on the client's intake event
**FR13:** A Coach can log a billable session against a client, specifying session type, date, and duration
**FR14:** A Coach can log a non-billable session against a client, specifying session type, date, and duration
**FR15:** The system displays the applicable coach-client rate to a Coach before they confirm a session log
**FR16:** The system pre-fills a default invoice description based on session type; the Coach can optionally override with free text
**FR17:** The system sets and remembers the rate for a coach-client pair at the first paid session, pre-filling it on all subsequent sessions for that pair
**FR18:** A Coach can override the pre-filled rate for a specific session at time of logging
**FR19:** The system prompts a Coach for confirmation if the session matches an existing log on the same coach + client + session type + date
**FR20:** A Coach can log sessions while offline; the system queues entries locally and syncs when connectivity is restored
**FR21:** The system displays the Coach's connectivity status and any pending sync state
**FR22:** The system automatically generates a pending invoice when a Coach logs a billable session
**FR23:** An Owner/Approver can view all pending invoices in a weekly approval queue showing coach, client, session type, date, and amount
**FR24:** An Owner/Approver can approve all pending invoices in a single batch action
**FR25:** An Owner/Approver can drill down into an individual invoice to view full session details before approving
**FR26:** An Owner/Approver can hold an individual invoice (exclude from batch approval) while approving the rest
**FR27:** The system submits approved invoices to QuickBooks via API, creating and sending each invoice to the client
**FR28:** The system syncs invoice payment status from QuickBooks and displays it in invoice history
**FR29:** An Operations Support or Owner user can view the full invoice history including QuickBooks invoice IDs
**FR30:** An Operations Support user can edit a pending invoice's details before approval and must record an audit note on the correction
**FR31:** An Operations Support user can mark a session log as cancelled or disputed with a recorded reason
**FR32:** The system calculates each coach's payout amount for a biweekly period based on logged sessions and applicable rates
**FR33:** An Owner/Approver can view the biweekly payout summary showing each coach's sessions, calculated payout, and period dates
**FR34:** An Owner/Approver can drill down into an individual coach's payout to review sessions included in the calculation
**FR35:** An Owner/Approver can approve all coach payouts in a single batch action
**FR36:** The system submits approved payout amounts to Gusto via API, posting to each coach's Gusto profile
**FR37:** The system enforces that invoice approval is completed before payout approval on weeks where both occur
**FR38:** The system maintains a full audit trail of all create, update, and delete actions on sessions, invoices, client records, and approvals — recording timestamp and acting user
**FR39:** The system prevents duplicate invoice generation from the same session log event (idempotent invoice creation)
**FR40:** An Operations Support or Owner user can view the audit trail for any record
**FR41:** The system authenticates with QuickBooks via OAuth 2.0 and automatically refreshes tokens
**FR42:** The system authenticates with Gusto via OAuth 2.0 and automatically refreshes tokens
**FR43:** The system exposes a webhook receiver endpoint that accepts client intake records from an external booking system
**FR44:** The system handles duplicate webhook deliveries without creating duplicate client records (idempotent)

**Total FRs: 44**

---

### Non-Functional Requirements

**NFR1 (Performance):** Coach session log initial load < 3 seconds on 4G mobile
**NFR2 (Performance):** Session log submit response < 2 seconds
**NFR3 (Performance):** Invoice approval screen load < 3 seconds on desktop broadband
**NFR4 (Performance):** Time to interactive (coach interface) < 4 seconds on 4G mobile
**NFR5 (Performance):** QB and Gusto API actions complete or return clear failure state within 10 seconds; must not block the UI
**NFR6 (Security):** All client-server data transmission uses HTTPS/TLS
**NFR7 (Security):** All data at rest encrypted with industry-standard encryption
**NFR8 (Security):** QuickBooks and Gusto OAuth tokens stored server-side; never client-accessible
**NFR9 (Security):** Role-based access control enforced server-side; client-side role checks are UI convenience only
**NFR10 (Security):** Google SSO is the sole authentication mechanism
**NFR11 (Security):** Session tokens expire after 8 hours of inactivity
**NFR12 (Security):** All financial record mutations require an authenticated, authorized session
**NFR13 (Reliability):** Automated daily database backups with 30-day retention
**NFR14 (Reliability):** Point-in-time recovery via managed database provider
**NFR15 (Reliability):** QB and Gusto API calls use retry logic with exponential backoff on transient failures
**NFR16 (Reliability):** Invoice batch approval is atomic — all succeed or none; no partial-send state without explicit error
**NFR17 (Reliability):** Offline session log queue survives browser refresh, app restart, and browser close before sync
**NFR18 (Accessibility):** WCAG 2.1 AA compliance across all interfaces
**NFR19 (Accessibility):** Minimum 44×44px touch targets on coach mobile interface
**NFR20 (Accessibility):** Keyboard navigability for all admin screen functions
**NFR21 (Accessibility):** Color contrast minimum 4.5:1 for normal text, 3:1 for large text
**NFR22 (Accessibility):** Focus management on all modal and confirmation dialogs
**NFR23 (Scalability):** Supports 9-coach base with headroom to ~25 coaches without architectural changes
**NFR24 (Scalability):** No high-availability infrastructure required; managed hosting with standard SLAs sufficient
**NFR25 (Integration Reliability):** QB and Gusto OAuth automatic token refresh; re-auth prompt shown to admin if refresh fails
**NFR26 (Integration Reliability):** Booking system webhook idempotent processing; returns appropriate HTTP status codes
**NFR27 (Integration Reliability):** All external API integrations use sandbox environments during development

**Total NFRs: 27**

---

### Additional Requirements & Constraints

- **Framework preference:** Next.js (App Router); React Context or Zustand for state; service worker/IndexedDB for offline queue
- **Browser support:** Chrome, Safari, Firefox, Edge (last 2 versions each); IE not supported
- **Responsive breakpoints:** Mobile < 768px, Tablet 768–1024px, Desktop > 1024px
- **Offline scope:** Coach session logging only; admin functions require active connectivity
- **Payout exclusions:** Joanie Donnelly and Dan Hahn excluded from Gusto payout calculations
- **QB configuration:** Invoice reminder cadence configured directly in QB — not in code
- **Webhook schema:** Payload to be agreed with Dan before build (open item — affects FR7, FR43, FR44)
- **Newsletter opt-in:** Flag in data model; Mailchimp connection deferred to Phase 1.5
- **Transition plan:** 2–4 week parallel run with Excel process before cutover
- **Build order:** Core UI and data model first; QB/Gusto integrations as a discrete sprint

---

### PRD Completeness Assessment

The PRD is well-structured and unusually thorough for a greenfield project. Key strengths:

- All 44 FRs are specific, actor-attributed, and testable
- User journeys are concrete and detailed — Emily, Joanie, Dan, and Melissa scenarios are all present
- Business rules are embedded correctly (rate memory, payout exclusions, atomicity, idempotency)
- Open items are explicitly identified and tracked
- Phase structure is clear with explicit deferral of scope

**Gaps and issues are documented in the Final Assessment below.**

---

## Epic Coverage Validation

**Status:** SKIPPED — no epics document exists (intended; this assessment is pre-epics)

- Total PRD FRs: 44
- FRs covered in epics: 0 (epics not yet authored)
- Coverage: N/A

---

## UX Alignment Assessment

### UX Document Status

Not Found — no dedicated UX design document exists.

### Assessment

UX is strongly implied. This is a user-facing web application with mobile and desktop interface contexts. The PRD contains meaningful embedded UX specification:

- 3-tap session log flow (smart recent clients, session type picker, confirm)
- Rate displayed before confirm as error-prevention mechanism
- Approve All + per-item drill-down + hold pattern for Dan's approval screen
- Offline/online status display requirement
- Touch target minimum sizes (44px)
- Responsive breakpoints defined
- Desktop-first admin, mobile-first coach interface distinction

### Warnings

⚠️ **WARNING:** No dedicated UX design document. Inline PRD UX is sufficient for architecture design, but a UX document should be produced before implementation begins to ensure the 3-tap session log flow, approval screen layouts, and mobile edge cases are fully designed before development stories are written.

---

## Summary and Recommendations

### Overall Readiness Status

**✅ READY TO PROCEED TO ARCHITECTURE** — with four items to address either now or before epics are written.

The PRD is in excellent shape. The requirements are complete, specific, traceable, and well-organized. There are no blocking issues. The items below are gaps or ambiguities that, left unresolved, will require judgment calls during architecture or implementation — better to resolve them deliberately now.

---

### Issues Found

#### 🔴 Critical — Resolve Before Architecture

**Issue 1: Webhook payload schema is undefined (affects FR7, FR43, FR44)**

The PRD correctly flags this as an open item but the impact is significant. The webhook receiver endpoint, idempotent client creation logic, and the data model for client intake records all depend on the agreed payload schema. If this isn't resolved, the architect will have to design around an unknown interface.

- **Recommendation:** Define a draft schema with Dan before architecture begins. Even a tentative schema is better than none — it can be revised later. Minimum fields: `name`, `email`, `intake_date`, `intake_coach` (as shown in the PRD journey example).

---

#### 🟠 Major — Address Before Epics Are Written

**Issue 2: Session type list is not defined anywhere**

FR13, FR14, FR15, FR16 all reference "session type" as a first-class concept. The rate pre-fill (FR17), the duplicate detection logic (FR19), the invoice description (FR16), and the QB line item mapping all depend on the session type list. The PRD never defines what session types exist.

Journey 1 mentions "Client Session Led." Journey 2 mentions "Research." These appear to be examples, not a complete list. The data model, QB item mapping, and the coach session log UI all need the actual list.

- **Recommendation:** Define and enumerate all session types before epics are authored. Include: session type name, whether it's billable or non-billable by default, default invoice description template, and QB line item name (if applicable).

**Issue 3: QB customer record strategy is underspecified**

FR27 says the system submits approved invoices to QuickBooks "creating and sending each invoice to the client." The integration requirement mentions "QB customer record lookup/creation." But the PRD does not clarify:
- Are QB customer records created at client intake, or only when a first invoice is about to be sent?
- What is the lookup key — email? Name?
- What happens if a QB customer already exists under a slightly different name or email?

This will be a non-trivial design decision for the QB integration sprint.

- **Recommendation:** Add a clarifying note to the PRD (or resolve in architecture) defining the QB customer lifecycle — when created, what the lookup strategy is, and how conflicts are handled.

**Issue 4: Gusto coach profile mapping is not specified**

FR36 says "submits approved payout amounts to Gusto via API, posting to each coach's Gusto profile." The PRD does not clarify how the system knows which Gusto profile corresponds to which coach. This is likely a one-time manual configuration, but it needs to be explicit.

- **Recommendation:** Clarify whether Gusto employee IDs are stored per-coach in the system as a configuration field, or whether the Gusto API provides a lookup by name/email. Document the resolution in the PRD or architecture.

---

#### 🟡 Minor — Good to Know for Epics

**Issue 5: "Hold" invoice state and its downstream behavior**

FR26 says an Owner can hold an individual invoice while approving the rest. The PRD is clear on the happy path but does not specify:
- Does a held invoice remain in the pending queue indefinitely?
- Can it be approved later independently (not as part of a batch)?
- Is there a notification or alert when a held invoice is aging?

This is small but will affect story design for the invoice management epic.

**Issue 6: Payout period boundary definition**

FR32 references "a biweekly period" but the PRD does not define how periods are determined — are they calendar-aligned (e.g., 1st–15th, 16th–31st)? Rolling 14-day windows? Configured by Dan? This affects both the payout calculation logic and the approval UI.

**Issue 7: First-session rate-setting flow for non-standard rates**

FR17 says the rate is "set at first paid session." FR18 says the coach can override the pre-filled rate per session. The PRD's Journey 5 describes Sarah setting the rate for her pair with Rachel and confirms it from her "standard rate." But it does not define:
- What is the coach's "standard rate" — is there a per-coach default rate stored in the system, or does the coach just type a number at first session?
- If the coach overrides at session 2 (FR18), does that new rate replace the remembered rate permanently or only apply to that session?

This is a data model question with real implications for the rate memory feature.

**Issue 8: No explicit admin user management described**

The PRD defines three roles clearly, but never describes how users are assigned roles. Google SSO handles authentication, but who grants a new coach the Coach role? Is there a user management screen for Operations Support? This is likely an implicit admin function but it's not in the FR list.

- **Recommendation:** Either add an FR for user/role management (even if it's just "Operations Support can assign roles to Google-authenticated users") or explicitly note that role assignment is handled out-of-band (e.g., by Melissa in a config/database directly).

---

### Recommended Next Steps

1. **Resolve the webhook payload schema** with Dan — define a draft before architecture begins (affects FR7, FR43, FR44 and the data model)
2. **Define and enumerate all session types** — name, billability default, invoice description template, QB line item mapping
3. **Clarify the Gusto coach profile mapping** — how is the system → Gusto employee link established and stored?
4. **Clarify QB customer record lifecycle** — when created, lookup strategy, conflict handling
5. **Proceed to Architecture** — the PRD is sound and ready. The four items above can be resolved in parallel or early in architecture. Do not block on them.
6. **Create UX Design document** before implementation begins — the PRD inline UX is sufficient for architecture but not sufficient for development stories.

---

### Final Note

This assessment identified **8 issues** across **3 severity levels**. None are blockers to architecture. The PRD is one of the more thorough and operationally grounded product documents I've reviewed — the user journeys are specific, the business rules are correctly embedded, and the phase structure is disciplined.

The critical item (webhook schema) and the major items (session types, QB customer strategy, Gusto mapping) are all known unknowns that experienced practitioners would anticipate — the PRD's open items section already flags the webhook. The others are architectural decision points that the architecture phase is the right place to resolve, with the PRD providing sufficient context for those decisions to be made well.

**The PRD is ready. Proceed to architecture.**

---

*Report generated: `_bmad-output/planning-artifacts/implementation-readiness-report-2026-04-02.md`*
*Assessment scope: PRD-only (Epics, Architecture, UX not yet created)*
