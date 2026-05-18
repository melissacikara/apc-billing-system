# APC Billing & Operations System

A purpose-built web application that automates the full invoicing and payout cycle for APC (A Portland Career) coaching practice.

## What This Is

Replaces a manual, Excel-based workflow where an administrator consolidates coach activity weekly, pushes invoices to QuickBooks, and enters coach payouts into Gusto. The new system eliminates that manual intermediary role entirely.

**How it works:**
- Coaches log sessions in a mobile-friendly interface
- Invoices generate automatically per session
- Dan approves the weekly invoice batch → QuickBooks sends them
- Dan approves the biweekly payout summary → Gusto processes payouts

**Dan's weekly time investment: ~5 minutes.**

## Project Status

Currently in planning phase. See [`_bmad-output/planning-artifacts/prd.md`](./_bmad-output/planning-artifacts/prd.md) for the full Product Requirements Document.

## Planning Documents

- **PRD:** `_bmad-output/planning-artifacts/prd.md`
- **Brainstorming Session:** `_bmad-output/brainstorming/brainstorming-session-2026-04-01-1312.md`

## Tech Stack (Planned)

- **Framework:** Next.js (App Router)
- **Auth:** Google SSO
- **Integrations:** QuickBooks API, Gusto API
- **Database:** TBD (managed provider with point-in-time recovery)

## Key Actors

| Role | Responsibilities |
|---|---|
| Coaches (9) | Log billable and non-billable sessions |
| Dan Hahn (Owner/Approver) | Weekly invoice approval, biweekly payout approval |
| Operations Support (Melissa) | Admin corrections, exception handling |
| Clients | Receive invoices via QuickBooks, pay via QB link |
