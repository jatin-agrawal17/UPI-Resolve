# UPI Resolve — Product Requirements Document (PRD)

> **Status:** Conceptual portfolio PRD (v2.0 — updated after regulatory review on 29 Dec 2026)  
> **Platform:** Mobile-first web prototype (simulates an Android/iOS UPI resolution flow)  
> **Companion docs:** [Product Foundation](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md) · [User Flows](file:///d:/UPI%20Resolve/UPI_Resolve_User_Flows.md) · [UX Spec](file:///d:/UPI%20Resolve/UPI_Resolve_UX_Specification.md)

---

## 1. Overview

| Field | Details |
| :--- | :--- |
| **Name** | UPI Resolve |
| **Summary** | A mobile payment issue resolution flow for Indian UPI users covering `Pending`, `Failed`, and `Needs Info` transactions, complaint filing, and tracking. |
| **Problem** | When a bank debit SMS arrives while the app shows `Pending` or `Failed`, users aren't sure where their money is, worry about paying twice, don't know whether to wait or complain, and lose visibility after filing a complaint. |
| **Target users** | Primary: Everyday Indian UPI users (18–45). Secondary: Cautious/older users (45–65+). |
| **MVP goal** | Make payment status, safe next steps, and complaint tracking clear and accessible in a small prototype build—without live banking integrations or AI chatbots. |
| **In scope** | 6 core mobile screens (`History`, `Details`, `Guidance`, `Raise a Complaint`, `Complaint Tracking`, `Error & Empty States`) running on fictional local data. |

---

## 2. User Stories & Acceptance Criteria

Each story links back to a pain point from the Product Foundation (`P1`–`P6`).

### US-01: Find a problematic payment quickly *(P1 · Screen 1)*
- **As a** UPI user,  
- **I want** to search and filter my recent payments by status,  
- **So that** I can open the exact payment I'm worried about without scrolling through everything.
- **Acceptance Criteria:**
  1. Each row shows recipient, amount in Indian format (`₹1,450.00`), date/time, payment type (`P2P` or `P2M`), and a status badge (icon + text + colour).
  2. Search filters by recipient name, UPI ID, Transaction ID, or 12-digit UTR (case-insensitive).
  3. Filter chips (`All`, `Pending`, `Failed`, `Needs Info`, `Completed`) update the list immediately.
  4. Searching with no match shows the *"Transaction not found"* empty state with a `Clear Search & Filters` button.

### US-02: See Payment Status and Bank Debit Status separately *(P1, P4 · Screen 2)*
- **As a** user who got a debit SMS for a `Pending` or `Failed` payment,  
- **I want** to see payment status and bank debit status on separate lines,  
- **So that** I understand whether money left my account instead of guessing.
- **Acceptance Criteria:**
  1. Screen 2 displays amount, recipient, UPI ID, payment type (`P2P`/`P2M`), account (masked, e.g., `•••• 4821`), date/time, Transaction ID, and UTR (if present).
  2. Debit status shows `Debited from your bank account` or `Not debited` **only** when supported by the record. If unavailable, it displays *"Could not confirm — check bank SMS or statement."*
  3. Transaction ID and UTR include one-tap `Copy` buttons with brief confirmation feedback.

### US-03: Warn clearly before double payment *(P2 · Screens 2 & 3)*
- **As a** user standing at a shop counter,  
- **I want** an unmistakable warning before retrying an unresolved payment,  
- **So that** I don't accidentally pay twice.
- **Acceptance Criteria:**
  1. `Pending` and `Failed (Debited)` screens display an amber warning banner titled **"Wait before paying again"**.
  2. No primary "Retry Payment" button is shown while a transaction is `Pending` or `Failed (Debited)`.
  3. On `Failed (Not Debited)`, the app reassures the user that no money left their account and it is safe to check SMS once and retry.

### US-04: Explain what to do next in plain language *(P3, P4 · Screen 3)*
- **As a** user unsure whether to wait or complain,  
- **I want** short, plain-language guidance based on my transaction status,  
- **So that** I know what the status means, what to do next, and when to escalate.
- **Acceptance Criteria:**
  1. Screen 3 answers four questions cleanly: *What this status means*, *What to do next*, *Do you need to act right now?*, and *Official RBI context* (when applicable).
  2. Regulatory context cites **RBI (Digital Payments – Customer Protection) Directions, 2026** (`RBI/DPSS/2026-27/484`, dated 24 Dec 2026, consolidating earlier TAT rules such as `RBI/2019-20/67`): **T+1 calendar day** outer limit for failed P2P and **T+5 calendar days** outer limit for failed P2M, plus ₹100/day *suo motu* compensation beyond TAT.
  3. Copy explicitly notes these are **official outer limits for banks**, not refund guarantees from the prototype.
  4. Includes a collapsible escalation guide: app first → bank → NPCI (`MyUPI` / DRM at `npci.org.in`) → RBI Integrated Ombudsman (`cms.rbi.org.in`) after 30 days → **1930 / `cybercrime.gov.in`** for suspected fraud only.

### US-05: Submit a complaint linked to the right transaction *(P3, P6 · Screen 4)*
- **As a** user who needs to report an issue,  
- **I want** a complaint form pre-filled with my selected payment and a review step before submitting,  
- **So that** I don't mistype IDs or accidentally report the wrong payment.
- **Acceptance Criteria:**
  1. Shows a summary card of the selected transaction with a `Change` link to pick another transaction.
  2. Includes issue category dropdown, optional *"bank SMS confirms debit"* checkbox, and issue description (minimum 10 characters; inline validation if shorter).
  3. Warns users not to enter their UPI PIN, OTP, or password.
  4. Opens a confirmation modal displaying Recipient, Amount, Date, Txn ID, and Category before submission.
  5. Generates a simulated reference number (`UPI-RES-2026-XXXX`), labels it clearly as **Prototype Simulation**, and saves it in browser `localStorage`.

### US-06: Block duplicate complaints *(P5 · Screens 2, 4 & 6)*
- **As a** user who may forget they already reported a payment,  
- **I want** the app to alert me if an open complaint already exists for that transaction,  
- **So that** I track the existing ticket instead of creating duplicates.
- **Acceptance Criteria:**
  1. Clicking `Raise a Complaint` on a transaction with an open ticket opens the duplicate-blocked state showing the existing Reference #, submission date, and a `Track Existing Complaint` button.
  2. History rows with open tickets show a subtle `"Ticket Open"` badge.

### US-07: Track an existing complaint *(P5 · Screen 5)*
- **As a** user who submitted a complaint,  
- **I want** to look up my reference number and see current status, dates, timeline, and notes,  
- **So that** I don't have to keep contacting support just to check progress.
- **Acceptance Criteria:**
  1. Accessible anytime from the `Complaints` bottom-nav tab.
  2. Search filters by Reference #, recipient, or Transaction ID; no match shows the `Complaint Not Found` state.
  3. Detail screen displays Reference # (copyable), linked transaction, status badge, submission date, last update date, 4-step timeline, plain-language resolution notes, and a button to copy a bank-ready summary.

### US-08: Handle missing or incomplete transaction details honestly *(P6 · Flow 5 & Screen 6)*
- **As a** user whose payment record is missing UTR or debit confirmation,  
- **I want** to know exactly which fields are unavailable and what to check in my bank SMS,  
- **So that** I'm not misled by guessed values.
- **Acceptance Criteria:**
  1. `Needs Info` records list the specific missing fields (e.g., 12-digit UTR, debit confirmation, beneficiary response).
  2. Guidance directs the user to check bank SMS/statement first, then offers a clearly labeled *Manual Inquiry* path.

### US-09: Recover cleanly from error and empty states *(P4, P6 · Screen 6)*
- **As a** user hitting an empty search, load failure, or missing ticket,  
- **I want** a plain explanation and a clear next button,  
- **So that** I never hit a blank or dead-end screen.
- **Acceptance Criteria:**
  1. Dedicated states exist for all 6 cases: Transaction Not Found, Complaint Not Found, Unable to Load Details (with `Retry`), Duplicate Complaint Blocked, Missing/Insufficient Info, and No Transaction History.
  2. Each state includes a short headline, 1–2 sentence explanation, and at least one recovery button.

### US-10: Read and navigate comfortably on mobile *(Secondary Persona · All Screens)*
- **As an** older or less frequent UPI user,  
- **I want** readable text, clear labels (not colour alone), and comfortably sized buttons,  
- **So that** I can figure out my payment issue calmly on my own.
- **Acceptance Criteria:**
  1. Every status badge combines colour + icon + text (`Pending`, `Failed`, `Completed`, `Needs Info`).
  2. Text contrast targets WCAG 2.1 AA (≥ 4.5:1) and interactive controls use ≥ 44px touch targets.
  3. Acronyms like `UTR`, `P2P`, and `P2M` are paired with plain labels.

---

## 3. Functional Requirements Summary

| ID | Feature | MVP Priority | Mapped Stories |
| :--- | :--- | :---: | :--- |
| **FR-01** | Transaction history list with INR formatting & status badges | Must | US-01, US-10 |
| **FR-02** | Live search + status filter chips | Must | US-01 |
| **FR-03** | Transaction details screen with copyable IDs | Must | US-02 |
| **FR-04** | Conditional bank debit status + unconfirmed fallback | Must | US-02, US-08 |
| **FR-05** | Double-payment warning banner on unresolved debits | Must | US-03 |
| **FR-06** | Resolution guidance with official RBI Directions (Dec 2026) context | Must | US-04 |
| **FR-07** | Complaint form with transaction picker, validation & confirm modal | Must | US-05 |
| **FR-08** | Simulated reference number (`UPI-RES-2026-XXXX`) + local persistence | Must | US-05 |
| **FR-09** | Duplicate complaint detection & intercept | Must | US-06 |
| **FR-10** | Complaint list, search, timeline & resolution notes | Must | US-07 |
| **FR-11** | External escalation checklist (bank, MyUPI/NPCI, RBI Ombudsman, 1930) | Should | US-04, US-07 |
| **FR-12** | All 6 error & empty states + recovery actions | Must | US-08, US-09 |
| **FR-13** | Clear "Conceptual Prototype / Simulated Data" labels | Must | All |

---

## 4. Non-Functional Requirements

- **Security:** Never ask for UPI PIN, OTP, CVV, or bank passwords. Production would require TLS 1.3, server-side authorization, and OWASP Mobile ASVS compliance.
- **Privacy:** Mask bank account numbers (`•••• 4821`) and collect only minimal complaint details. Production must align with India's Digital Personal Data Protection (DPDP) Act, 2023.
- **Accessibility:** WCAG 2.1 AA contrast, semantic landmarks (`<header>`, `<main>`, `<nav>`), `aria-label` on icon buttons, `role="alert"` on warnings/errors, keyboard focus outlines, and colour never used alone.
- **Reliability:** Keep form input intact on simulated submission failure; recover cleanly on lookup errors; zero uncaught JS errors during navigation.
- **Performance:** Zero external runtime assets in prototype; instant client-side filtering. *(Production target would be P95 detail load <1.5 s on 4G.)*
- **Honest financial wording:** Never guarantee refund dates; separate official RBI rules from app guidance and prototype simulation.

---

## 5. Constraints, Dependencies & Production Reality

- **Prototype constraints:** Static fictional transactions and browser `localStorage` only. No live APIs, bank feeds, or backend database.
- **What a real UPI app would need:**
  1. **PSP / NPCI UDIR & MyUPI integration** for authoritative transaction status, reversal flags, and real CRN ticket creation.
  2. **Bank reconciliation signals** before claiming a debit succeeded or failed.
  3. **Legal & compliance sign-off** on every status message, TAT citation, and fraud warning under `RBI/DPSS/2026-27/484`.
  4. **Support CRM wiring** (e.g., Zendesk/Salesforce) for real agent notes, SLA alerts, and status updates.

---

## 6. MVP Feature Prioritisation (MoSCoW & Scoring)

*Scale:* **User Value (1–5)** = how directly it addresses P1–P6 · **Effort (1–5)** = build complexity inside a ~2-hour prototype scope (higher = harder / needs backend).

| Feature | Value | Effort | Value / Effort | MoSCoW | Why |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Double-payment warning banner | 5 | 1 | 5.00 | **Must Have** | Tiny UI cost, prevents immediate financial loss (P2). |
| Duplicate complaint guard | 4 | 1 | 4.00 | **Must Have** | Simple client check that avoids repeat tickets (P5). |
| Details + conditional debit status | 5 | 2 | 2.50 | **Must Have** | Answers the #1 question: did money leave my bank? (P1). |
| Resolution guidance + RBI context | 5 | 2 | 2.50 | **Must Have** | Clarifies wait vs. complain without jargon (P3, P4). |
| History + search & status filters | 4 | 2 | 2.00 | **Must Have** | Entry point to locate the problem payment fast. |
| Complaint tracking timeline & notes | 4 | 2 | 2.00 | **Must Have** | Reduces "did anyone read my ticket?" frustration (P5). |
| 6 error & empty states | 4 | 2 | 2.00 | **Must Have** | Prevents dead ends when data is missing or lookup fails. |
| Raise complaint + confirm + ref # | 5 | 3 | 1.67 | **Must Have** | Core action flow with guard against picking wrong txn. |
| Copyable UTR + escalation checklist | 3 | 1 | 3.00 | **Should Have** | Small effort; saves retyping when contacting a bank. |
| Complaint Ref # lookup search | 3 | 1 | 3.00 | **Should Have** | Handy for returning users checking a saved ticket. |
| Error-state preview tab (reviewer aid) | 3 | 1 | 3.00 | **Should Have** | Lets interviewers inspect Screen 6 edge states in one click. |
| Regional language toggle (Hindi etc.) | 4 | 3 | 1.33 | **Could Have** | High real-world value for Phase 2; doubles copy QA in MVP. |
| Downloadable complaint receipt (PDF/img) | 3 | 2 | 1.50 | **Could Have** | Useful offline record; defer to Phase 2. |
| Bank downtime banner | 4 | 4 | 1.00 | **Could Have** | Needs live bank-health feed in production (Phase 2/3). |
| Live NPCI UDIR / MyUPI / bank APIs | 5 | 5 | 1.00 | **Won't (MVP)** | Requires licensed PSP/bank access; not feasible in student MVP. |
| AI dispute chatbot | 2 | 5 | 0.40 | **Won't (MVP)** | High risk of wrong financial advice; outside product goal. |
| Payment processing / auto-refund trigger | 5 | 5 | 1.00 | **Won't (MVP)** | Banking rail responsibility, not a UX case study feature. |
| Merchant reconciliation dashboard | 3 | 5 | 0.60 | **Won't (MVP)** | Separate user segment and workflow (Phase 3 idea). |
