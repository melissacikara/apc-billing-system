---
stepsCompleted: [1, 2, 3]
inputDocuments: ['Production - APC Billing and Invoicing.xlsx']
session_topic: 'New invoicing and payment system for APC coaching practice'
session_goals: 'Replace clunky multi-Excel workflow; eliminate Melissa role; reduce Dan to one approval action; support per-session billing (packages Phase 1.5); direct QB and Gusto integration; coach hub Phase 2'
selected_approach: 'ai-recommended'
techniques_used: ['Assumption Reversal', 'First Principles Thinking', 'Solution Matrix']
ideas_generated: [32]
context_file: ''
status: 'complete'
---

## Session Overview

**Topic:** New invoicing and payment system for APC (A Portland Career) coaching practice
**Goals:** Build a custom system in Cursor that eliminates the weekly manual invoicing workflow, reduces Dan's role to a single approval action, supports per-session billing (packages later), integrates directly with QuickBooks and Gusto, and provides a coach client hub in Phase 2.

### Session Setup

_Session informed by review of Production - APC Billing and Invoicing.xlsx, which revealed the full data model: 9 coaches with individual Google Sheets, service type mapping to QB items, billable/non-billable activity tracking, per-coach payout rates stored as JSON, and 640+ historical invoice records._

---

## Key Context: Current System Understanding

**Data Model (from Excel file):**
- 9 coaches, each with their own Google Sheet (linked via Sheet IDs in System Config)
- Per-coach, per-session-type payout rates stored as JSON strings in config tab
- Session types: Client Session Led, Intro Phone Call, Research, Observation, Training Time, Meeting w/ APC coach
- Service mapping translates rate strings (e.g. "$170/hr") to named QB items (e.g. "Coaching - Insight") with QB Item IDs
- Current Invoicing tab → Pending Invoices tab → manual QB push → manual send
- Sent Invoices: 640+ historical records with QB Invoice IDs
- Coach Activity: consolidated billable + non-billable log with payout amounts
- KPI Dashboard: auto-generated business metrics

**Current workflow (to be eliminated):**
Coach logs session in own Google Sheet → Melissa pulls data weekly via IMPORTRANGE → Melissa reviews and runs invoices → Melissa populates Current Invoicing + Pending Invoices tabs → Dan pushes to QuickBooks → Dan selects invoices to send → Joanie chases unpaid invoices → Melissa enters Gusto payout biweekly

**Special cases:**
- Ursina Teuscher: bills clients directly, pays APC her share — operates in reverse. **Excluded from new system.**
- Joanie Donnelly: very high client volume, works with nearly every client (resume/documents focus), payout rate currently $0 (handled differently)
- Dan Hahn: multiple rates per client ($180 standard, but some clients at $220, $150, $100)

---

## Design Constraints (Locked)

- **Build custom in Cursor** — Dan's preference, avoids subscription sprawl and Zapier complexity
- **Keep QuickBooks** — direct API integration
- **Keep Gusto** — direct API integration, biweekly payout cycle unchanged
- **Ursina excluded** from new system entirely
- **Uniform coach experience** — scalable as Dan hires more coaches
- **Coach-owned time entry** — coaches confirm their own time, UX dramatically simplified
- **Shared client database** — clients are practice-wide entities, not per-coach
- **Rate = per coach-client pair** — set at first paid session, remembered, overridable
- **Coaches always paid after session** — regardless of whether client has paid (unchanged policy)
- **Gusto payout: biweekly on schedule** — unchanged
- **Dan approval: weekly batch** — one screen, one action, drill-down available
- **APC owns client billing communication** — coaches not involved in payment follow-up
- **Phase 1 = per-session billing only** — packages deferred to Phase 1.5
- **Phase 2 = coach client hub + AI document scrubbing tool**
- **Booking system = Dan building separately** — will connect via API/webhook

---

## Policy Decisions (Locked)

- Coaches paid after every session regardless of client payment status — will not change
- Unpaid invoice policy: needs to be created — proposed flow below
- Gusto payout: biweekly, schedule-based (not payment-triggered)
- Package terms: to be defined by Dan separately before Phase 1.5 build
- Client intake: added to system at first contact (booking), not at first session

---

## Technique Selection

**Approach:** AI-Recommended Techniques
**Analysis Context:** System redesign challenge requiring assumption-breaking → first principles rebuild → prioritization

**Recommended Techniques:**
- **Assumption Reversal:** Surface and flip hidden assumptions baked into the current workflow
- **First Principles Thinking:** Rebuild from fundamental truths what the system must do
- **Solution Matrix:** Systematically prioritize solution directions

---

## Technique Execution Results

### Technique 1: Assumption Reversal

**[Assumption #1]**: Coach-Owned Time Entry is Non-Negotiable
_Concept_: Tested removing coaches from time entry entirely (calendar auto-logging, AI drafting, client confirmation). Conclusion: coach ownership is a legitimate design constraint. Coaches are 1099 contractors responsible for confirming their own time.
_Novelty_: Confirmed constraint — reframed from "coaches fill out forms" to "coaches confirm activity in a simpler experience."

**[Assumption #2]**: Time Entry Requires Filling Out a Form
_Concept_: Replace the 7-field Google Sheet row with a mobile-first "Log a Session" flow — tap client (from smart recent list or search), select session type, enter duration. Rate pre-fills. Everything else auto-populated.
_Novelty_: Reduces cognitive load from 7+ manual fields to 3 taps for the common case.

**[Assumption #3]**: All Coaches Use the System the Same Way
_Concept_: Tested per-coach customized experiences. Rejected — Dan is hiring more coaches and needs a scalable uniform system.
_Novelty_: Constraint that simplifies the build significantly and future-proofs onboarding.

**[Assumption #4]**: Client List is Coach-Specific
_Concept_: Clients are a shared entity across the practice. Once a client exists in the system (added at intake), any coach can find and log time against them. Rate memory is per coach-client pair.
_Novelty_: Eliminates duplicate client data across 9 separate sheets; enables multi-coach client relationships cleanly.

**[Assumption #5]**: Rate is Set in a Config File
_Concept_: Rate is set by the coach at the first paid session with a client, remembered per coach-client pair, pre-filled on all future sessions. Coach can override anytime. Default shown = coach's standard rate.
_Novelty_: Removes brittle JSON config rate structure; makes rate a living relationship attribute.

**[Assumption #6]**: Smart Recent Client List
_Concept_: Time entry shows a "Recent Clients" smart list (last 2 weeks) at top, plus full search. Solves the Joanie problem of scrolling 40+ clients.
_Novelty_: Prioritizes the 80% use case over the edge case.

**[Assumption #7]**: The Admin (Melissa) is a Necessary Hub
_Concept_: Melissa's entire role is a manual integration layer. Eliminating this is the explicit goal of Phase 1. Coach logs → system auto-generates invoices → Dan approves in one action → sent.
_Novelty_: Reduces 5+ handoffs to 3 steps. Melissa's role is eliminated.

**[Assumption #8]**: Dan Must Manually Push to QuickBooks
_Concept_: Direct QuickBooks API integration — invoices created automatically, Dan receives a summary screen, taps approve, invoices sent. Dan never opens QB unless investigating something unusual.
_Novelty_: Eliminates the manual QB middleman step entirely.

**[Assumption #9]**: Gusto Payout is a Separate Manual Process
_Concept_: Direct Gusto API integration — payout amounts calculated automatically, Dan sees a summary, approves. Done.
_Novelty_: Payout becomes an approval action, not a data entry task.

**[Assumption #10]**: This is a Billing System
_Concept_: What if this is a coaching practice management platform and billing is one output? Coaches update client records and invoicing happens as a side effect. Phase 2 direction.
_Novelty_: Changes coach motivation from "ugh, timesheet" to "I'm updating my client file."

**[Assumption #11]**: Client Entry Happens in the Billing System
_Concept_: First point of client entry = booking/intake. Client exists in system from first contact — before any coach logs a session. Intake record captures name, email, intake date, who did intake.
_Novelty_: Client database becomes the CRM foundation, not just a billing lookup table.

**[Assumption #12]**: Build vs. Assemble
_Concept_: Tested assembling from existing tools (Calendly + HoneyBook + QB + Gusto + Zapier). Rejected — Dan's preference is custom build in Cursor. Avoids subscription sprawl and Zapier complexity.
_Novelty_: Custom build owned fully by APC; QB and Gusto retained as paid integrations.

**[Assumption #13]**: Invoices Go Out Weekly
_Concept_: Weekly cadence was driven by Melissa's manual consolidation, not business need. Invoice generation should be event-driven (session logged → invoice ready), but Dan approval remains batched weekly.
_Novelty_: Decouples invoice generation (real-time) from invoice approval/send (weekly batch). Urgent same-day invoices possible without breaking the process.

---

### Technique 2: First Principles Thinking

**The four core events this system must perform:**
1. A session is recorded (who, what, when, how long, at what rate)
2. An invoice is generated and sent to the client
3. Payment is tracked
4. The coach is paid out their portion

**[FP #1]**: Package vs. Per-Session Payment Logic Split
_Concept_: Package clients and per-session clients have different payment logic. Package: payout triggered per session drawn down (money already received). Per-session: invoice sent after session, payout on biweekly cycle regardless of payment status.
_Novelty_: Deferred to Phase 1.5 — per-session only in Phase 1.

**[FP #2]**: Coaching Path Packages
_Concept_: Packages tied to defined coaching paths (e.g. "Career Pivot Path" = 6 sessions with clear curriculum). Client pays lump sum upfront (lower price) or monthly installments (higher price). Terms, termination policy, and refund rules to be defined by Dan separately.
_Novelty_: Structured journey with known milestones. Natural end state — no "running low" alert needed. Phase 1.5.

**[FP #3]**: Payout Per Session Drawn Down (Packages)
_Concept_: For package clients, coach payout triggers per session completed. For per-session clients, payout is on biweekly schedule regardless of invoice payment status.
_Novelty_: Aligns coach incentive with revenue recognition for packages. Phase 1.5.

**[FP #4]**: Payment Tracking Gap → Unpaid Invoice Policy
_Concept_: Proposed flow: Auto-reminder at 7 days → 14 days → 30 days (via QB, already supported). At 30 days: flag client as "Payment Hold," Dan notified. At 60 days: escalate to Dan for decision (write off, collections, pause coaching). Coaches not involved — APC owns this communication entirely.
_Novelty_: Creates a policy where none currently exists. System enforces it automatically.

**[FP #5]**: Dan's Role = One Approval Screen
_Concept_: Dan's entire weekly interaction: one screen showing pending invoices (coach name, client name, session type, amount) + coach payout summary (coach name, sessions, total). Approve All button + per-invoice drill-down. Two approve actions. Everything else automated.
_Novelty_: Reduces Dan from multi-step QB/Gusto operator to executive approver. ~5 minutes/week.

**[FP #6]**: Invoice Cadence — Event-Driven Generation, Weekly Batched Approval
_Concept_: Invoice generated the moment a coach logs a billable session. Sits in "pending approval." Dan reviews and approves in weekly batch. Approved invoices send immediately via QB API. Urgent invoices can be approved on-demand without breaking the weekly flow.
_Novelty_: No more waiting for weekly consolidation. No more missed same-day requests.

**[FP #7]**: Session Verification Layer
_Concept_: Explored using invoice email as de facto session confirmation. Rejected — coaches own their calendar and timesheet. Invoice is sent after coach logs, not as a verification mechanism. If a session was canceled, coach is responsible for not logging it.
_Novelty_: Rejected — confirmed that coach time entry is the system of record.

**[FP #8]**: APC Margin Dashboard
_Concept_: System tracks total invoiced → total collected → total coach payouts → APC margin. Margin varies significantly by coach (Emily: APC keeps $100 of $170; Joanie: APC keeps 100%; Ursina: excluded). Dan-only reporting view.
_Novelty_: Makes the business model's financial health visible in real time.

**[FP #9]**: Client Journey States
_Concept_: Every client has a status: Intake → Active → Package Complete → Alumni. Session notes attached to client record, visible to any coach. Newsletter opt-in persists after coaching ends. Feedback/testimonial collection at journey end — Phase 2.
_Novelty_: Enables multi-coach continuity, re-engagement of past clients, and practice-level client history.

**[FP #10]**: Billable vs. Non-Billable as First-Class Data Model Concepts
_Concept_: Two parallel flows from a single time entry type: Billable → invoice → client payment → coach payout. Non-billable → no invoice → coach payout only (on biweekly cycle). Both must be first-class concepts in the data model, not afterthoughts or special cases.
_Novelty_: The current system handles this implicitly in Excel formulas. The new system must make it explicit and rule-driven.

**[FP #11]**: Unpaid Invoice Policy — System Enforcement
_Concept_: Proposed tiered enforcement: 7-day auto-reminder (QB) → 14-day follow-up (QB) → 30-day "Payment Hold" flag + Dan notification → 60-day escalation to Dan for write-off/collections/pause decision. APC handles all client communication; coaches are not notified or involved.
_Novelty_: Turns a currently ad-hoc process (Joanie manually chasing) into an automated, policy-driven workflow.

**[FP #12]**: Booking System Integration Point
_Concept_: Dan building intake booking system separately (Google Workspace). Connection point: when a client books an intake, their record (name, email, intake date, who they booked with) is pushed to this system via API webhook. Client status set to "Intake" automatically. Manual add option always available as fallback.
_Novelty_: Defines the seam between the two systems now so both are built to connect cleanly.

---

### Technique 3: Solution Matrix

**Phase 1 — Core Build (Must Have):**

| Feature | Rationale |
|---|---|
| Coach time entry app (mobile-friendly, 3-field log) | Replaces 9 Google Sheets — foundation of everything |
| Shared client database | Single source of truth for all coaches |
| Client journey status (Intake / Active / Alumni) | One status field — tiny to build, big Phase 2 payoff |
| Per coach-client rate memory + override | Eliminates rate config complexity |
| Smart recent client list + search | Solves Joanie problem; reduces friction for all coaches |
| Billable / non-billable as first-class data model | Must be designed in from the start |
| Auto invoice generation (event-driven, per session logged) | Eliminates Melissa's consolidation role |
| QuickBooks API integration — direct invoice creation + send | No manual QB push |
| Dan's weekly approval screen (invoices + payouts) | His one weekly action |
| Coach payout calculation (biweekly, auto) | Eliminates manual Gusto entry |
| Gusto API integration — direct payout | No manual Gusto entry |
| Sent invoice history + audit trail | Replaces Sent Invoices tab |
| Newsletter opt-in flag on client record | One checkbox, connects to email tool later |
| Manual client add option | Fallback before booking system integration is ready |
| Booking system webhook receiver | API endpoint ready for Dan's booking system to push into |

**Phase 1 — Quick Wins (Add if Low Complexity):**

| Feature | Rationale |
|---|---|
| Unpaid invoice auto-reminders via QB (7/14/30 day) | QB already supports this — just needs to be configured |
| Payment Hold flag + Dan notification at 30 days | One status flag + one notification trigger |
| Dan margin/revenue dashboard | Reporting view only — no workflow impact |

**Phase 1.5 — After Per-Session Billing is Stable:**

| Feature | Rationale |
|---|---|
| Package billing (lump sum + installment) | Terms need to be defined by Dan first |
| Per-session-drawn-down payout logic for packages | Depends on package structure being defined |
| Package coaching path templates | Depends on Dan defining the paths |

**Phase 2 — Coach Hub:**

| Feature | Rationale |
|---|---|
| Coach client hub (session notes, document storage per client) | Needs Phase 1 shared client DB as foundation |
| AI document scrubbing tool | Auto-strips PII from uploaded client docs before AI use |
| Client feedback / testimonial collection at journey end | Needs client journey states from Phase 1 |
| Full KPI dashboard (sessions, revenue, trends, coach performance) | Nice to have — Excel already has a version |

**Deferred / Rejected:**

| Feature | Reason |
|---|---|
| Per-coach custom UX | Not scalable — rejected |
| Ursina in the system | Her model is inverted — excluded |
| Calendar auto-logging | Coaches own time entry — rejected |
| Zapier / multi-tool assembly | Dan's preference is custom build — rejected |
| Session invoice as client verification | Poor UX — clients could receive invoices for canceled sessions — rejected |
| Coach notification on overdue invoices | APC owns billing communication — coaches excluded from this workflow |

---

## Phase 1 System Summary

**What gets built:**
> A web app (mobile-friendly) where coaches log sessions against a shared client database → invoices auto-generate in real time → QuickBooks API creates and sends them on Dan's weekly approval → biweekly Gusto payouts calculated automatically and approved by Dan in the same screen. Melissa's role is eliminated. Dan's time investment is ~5 minutes/week.

**The five actors:**
- **Coach:** logs sessions (billable + non-billable) in mobile app. That's it.
- **Dan:** reviews and approves weekly invoice batch + payout summary. That's it.
- **Client:** receives invoice from QuickBooks, pays via QB payment link.
- **APC (system):** handles all reminders, calculations, QB/Gusto API calls, payment tracking, escalations.
- **Melissa:** no role in Phase 1 system.

**Key integration points:**
- QuickBooks API: invoice creation, send, payment status sync, reminders
- Gusto API: coach payout submission
- Dan's booking system (future): webhook to push intake records into shared client DB

---

## Open Items for Future Conversations

- Unpaid invoice policy: exact reminder cadence and escalation rules to finalize with Dan
- Package terms: session count, pricing tiers, cancellation/refund policy — Dan to define
- Joanie's $0 payout rate: confirm how her compensation actually works
- Newsletter/email tool: what does APC use for newsletters? (Mailchimp, etc.) — newsletter opt-in flag needs to connect somewhere
- AI tool usage policy: which AI tools are coaches currently using? What are clients being told? Shapes Phase 2 scrubbing tool design.
- Feedback/testimonial: what format, triggered when, goes where?

---

## Creative Facilitation Narrative

_This session moved from a surface-level "let's improve the Excel process" framing into a genuine system redesign. The most significant breakthrough was recognizing that Melissa's role is not a person doing work — it's a missing automation layer. The second breakthrough was separating invoice generation (event-driven) from invoice approval (weekly batched), which solves both the "same-day invoice" problem and the "Dan doesn't want to approve daily" problem simultaneously. The third was surfacing the unpaid invoice policy gap — a real business risk that has no current resolution. The system being designed is not just an invoicing tool; it is the operational backbone of APC's coaching practice._
