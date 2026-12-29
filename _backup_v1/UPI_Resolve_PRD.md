# UPI Resolve — Phase 2: Product Requirements Document (PRD) & MVP Prioritization

> **Document Version:** 1.0  
> **Owner:** Product Manager (Conceptual Internship Portfolio Case Study)  
> **Target Platform:** Mobile-first web prototype (simulating an Android/iOS UPI app experience)  
> **Status:** Ready for Prototype & Usability Validation *(No live banking or NPCI integration)*  
> **Aligned With:** [UPI_Resolve_Product_Foundation.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md)

---

## 1. Product Overview

| Field | Detail |
| :--- | :--- |
| **Product Name** | **UPI Resolve** |
| **Product Description** | A conceptual mobile UX and payment issue resolution flow that helps Indian UPI users understand *Pending*, *Failed*, and *Insufficient Info* transactions, avoid accidental duplicate payments, decide whether to wait or raise a complaint, submit complaints cleanly, and track dispute progress. |
| **Problem Being Solved** | Users who see a bank debit SMS alongside an app status of *Pending* or *Failed*—while the recipient says they haven't received the money—lack clear status explanations, fear paying twice, struggle to locate transaction-specific help, and lose visibility after filing a complaint. |
| **Target Users** | Primary: Everyday Indian UPI users (P2P & P2M, ages 18–45). Secondary: Occasional/low-confidence digital payers (ages 45–65+). |
| **Product Objective** | Reduce status confusion and double-payment risk while making complaint submission and tracking transparent, calm, and accessible. |
| **Value Proposition** | Plain-language answers anchored directly to the problematic transaction—separating *Payment Status* from *Bank Debit Status* (when supported), highlighting verified regulatory context without jargon, and turning complaint handling into a trackable process. |
| **Product Scope (MVP)** | 6 core mobile screens (Transaction History, Transaction Details, Resolution Guidance, Raise a Complaint, Complaint Tracking, Error & Empty States) powered by deterministic mock data in a clickable front-end prototype. |

---

## 2. User Stories & Acceptance Criteria

*Every story traces directly to a prioritized pain point from Phase 1 and maps to a user flow (Phase 3) and prototype screen.*

### US-01: Search and filter recent transactions *(Pain Point P1 / Screen 1)*
- **As an** everyday UPI user,  
- **I want** to view, search, and filter my recent transactions by payment status (`All`, `Completed`, `Pending`, `Failed`, `Needs Info`),  
- **So that** I can quickly locate the exact payment I am worried about.
- **Acceptance Criteria:**
  1. Each transaction row displays recipient name, formatted amount in INR (`₹1,250.00`), date/time, and a color-coded + text-labeled status pill.
  2. Typing in the search bar filters by recipient name, UPI ID, or transaction ID in real time (case-insensitive).
  3. Status filter chips narrow the list immediately and accurately reflect active selection.
  4. When no results match, an empty state explains there are no matching transactions and offers a "Clear Filters" button.

### US-02: Understand payment status vs. bank debit status *(Pain Point P1, P4 / Screen 2)*
- **As a** user whose bank debited money while the app shows *Pending* or *Failed*,  
- **I want** to clearly see the payment status and (when supported by data) the bank debit status separately,  
- **So that** I know what happened without guessing or decoding banking jargon.
- **Acceptance Criteria:**
  1. Screen 2 displays amount, recipient name & UPI ID, Transaction ID, 12-digit UTR/Ref (when available), date/time, payment type (`P2P` or `P2M`), and status badge.
  2. A **Bank Debit Status** row appears **only** when supported by the transaction record (`Debited`, `Not Debited`, or `Pending Confirmation`). If unavailable, it explicitly states: *"Could not confirm debit — please check your bank SMS or statement."*
  3. A copy icon allows one-tap copying of Transaction ID / UTR with brief visual confirmation (`Copied`).

### US-03: Avoid accidental double payment *(Pain Point P2 / Screens 2 & 3)*
- **As a** user standing at a merchant counter or waiting to pay a friend,  
- **I want** an unmistakable warning when retrying could cause me to pay twice,  
- **So that** I don't accidentally send the same amount twice.
- **Acceptance Criteria:**
  1. For `Pending` transactions and `Failed (Debited)` transactions awaiting reversal, a prominent amber warning callout reads: *"Do not pay again right now unless you have confirmed the previous debit will be reversed or didn't leave your account."* (Short, scannable headline: **"Wait before paying again"**).
  2. The warning clearly explains the consequence of retrying prematurely.
  3. No primary "Retry Payment" CTA is displayed on unresolved `Pending` transactions.

### US-04: Receive plain-language resolution guidance *(Pain Point P3, P4 / Screen 3)*
- **As a** user confused about whether to wait or raise a complaint,  
- **I want** step-by-step guidance explaining what the current status means, what I should do next, and when to check again,  
- **So that** I can take the right action without reading dense banking FAQs.
- **Acceptance Criteria:**
  1. Resolution Guidance clearly answers 4 questions: *(a) What this status means, (b) What to do next, (c) Is further action needed right now?, (d) When to check again / Official context*.
  2. Regulatory context (RBI `T+1` calendar day for P2P, `T+5` calendar days for P2M failed transactions per `RBI/2019-20/67`) is labeled clearly as **Official RBI Outer Limits**, never as a guaranteed refund promise by UPI Resolve.
  3. Includes a clear escalation path (`Raise a Complaint` or `External Escalation Checklist` for bank/NPCI/RBI Ombudsman).

### US-05: Raise a complaint linked to the right transaction *(Pain Point P3, P6 / Screen 4)*
- **As a** user whose issue requires formal help,  
- **I want** to submit a complaint pre-linked to my selected transaction with a clear category and confirmation step,  
- **So that** I don't have to re-type complex IDs or accidentally report the wrong payment.
- **Acceptance Criteria:**
  1. Allows selecting an issue category (e.g., *Money debited, recipient didn't receive*, *Payment stuck on Pending*, *Failed payment not reversed*, *Charged twice*, *Other*).
  2. Displays a locked summary card of the selected transaction (with a `"Change"` option if user wants to pick another transaction).
  3. Requires a brief issue description (minimum 10 characters; inline validation error if shorter) and optional note about bank debit SMS confirmation.
  4. Displays a **confirmation review step** before final submission so the user verifies transaction amount, recipient, date, and category.
  5. On submit, simulates complaint creation, displays a clear **"Prototype Simulation"** badge, and generates a unique Reference Number (e.g., `UPI-RES-2026-XXXX`).

### US-06: Prevent duplicate complaints on the same transaction *(Pain Point P5 / Screens 2, 4 & 6)*
- **As a** user who forgot they already reported an issue,  
- **I want** the app to alert me if an active complaint already exists for this transaction,  
- **So that** I don't create duplicate tickets that delay review.
- **Acceptance Criteria:**
  1. Attempting to tap `Raise a Complaint` on a transaction that already has an open complaint intercepts the action and shows the existing Reference Number, current status, and a `"Track Existing Complaint"` CTA.
  2. Duplicate complaint creation is blocked in prototype state.

### US-07: Track an existing complaint *(Pain Point P5 / Screen 5)*
- **As a** user who submitted a complaint,  
- **I want** to view my complaint's Reference Number, current status, submission date, last update, and plain-language resolution notes,  
- **So that** I stay informed without repeatedly contacting customer support.
- **Acceptance Criteria:**
  1. Users can access complaints via the bottom navigation `Complaints` tab, directly from Screen 2/4, or by searching a Reference Number.
  2. Displays Reference Number, linked transaction summary, status badge (`Submitted`, `Under Review`, `Awaiting Bank Update`, `Resolved` — simulated), submission timestamp, last updated timestamp, vertical progress timeline, and plain-language resolution notes.
  3. Includes explicit disclaimer when prototype/simulated statuses are shown.
  4. Shows support & escalation options (bank contact checklist, official NPCI DRM / RBI Ombudsman info).

### US-08: Handle missing or insufficient transaction information gracefully *(Pain Point P6 / Flows 5 & Screen 6)*
- **As a** user whose transaction record is missing a UTR, debit status, or network details,  
- **I want** honest feedback on what is unavailable and what exact details I should check in my bank SMS/statement,  
- **So that** I am never misled by placeholder data or stranded at a dead end.
- **Acceptance Criteria:**
  1. Displays *"Insufficient Transaction Information"* state listing which fields are unavailable (e.g., Beneficiary Confirmation, Bank Debit Status).
  2. Provides a checklist of what to gather from the bank (SMS debit alert, 12-digit UTR/RRN, exact timestamp).
  3. Provides direct CTA to either log a manual support inquiry or follow bank escalation instructions.

### US-09: Access contextual error and empty states *(Pain Point P4, P6 / Screen 6)*
- **As a** user encountering a lookup failure, empty history, or missing complaint,  
- **I want** clear, calm explanations and a practical next action,  
- **So that** I never encounter a blank screen or confusing technical error code.
- **Acceptance Criteria:**
  1. Distinct, clear UI states exist for: (1) Transaction not found, (2) Complaint not found, (3) Unable to load transaction details (with `Retry`), (4) Duplicate complaint prevention, (5) Missing information, and (6) No transaction history.
  2. Every error/empty state includes a headline, 1–2 sentence plain-language explanation, and a clear recovery action button.

### US-10: Use high-contrast, accessible, plain-language controls *(Secondary Persona / All Screens)*
- **As an** older or less tech-confident UPI user,  
- **I want** readable text, clear status words (not color alone), and large tap targets,  
- **So that** I can understand my payment issue calmly and independently.
- **Acceptance Criteria:**
  1. Status indicators always pair color + icon + text label (`Pending`, `Failed`, `Completed`, `Needs Info`).
  2. Primary text-to-background contrast meets WCAG AA (≥ 4.5:1) and interactive controls have ≥ 44×44 px tap targets.
  3. No unexplained acronyms: acronyms like `UTR` or `P2P`/`P2M` include brief plain-language labels on first/detail appearance.

---

## 3. Functional Requirements (FR)

| ID | Category | Requirement | Priority (MVP) | Mapped US |
| :--- | :--- | :--- | :---: | :---: |
| **FR-01** | Transaction History | Display scrollable list of fictional INR transactions with recipient, amount, date/time, payment type (`P2P`/`P2M`), and status badge. | Must | US-01 |
| **FR-02** | Search & Filter | Live search by recipient, UPI ID, or Txn ID; single-select filter chips (`All`, `Completed`, `Pending`, `Failed`, `Needs Info`). | Must | US-01 |
| **FR-03** | Transaction Details | Display full metadata: amount, recipient, VPA, date/time, Txn ID, UTR (if available), P2P/P2M label, payment status, copyable IDs. | Must | US-02 |
| **FR-04** | Conditional Debit Status | Render Bank Debit Status *only* when supported by the scenario data; otherwise explicitly disclose inability to confirm. | Must | US-02, US-08 |
| **FR-05** | Double-Payment Warning | Render prominent warning banner on unresolved `Pending` / debited `Failed` records advising user not to retry payment blindly. | Must | US-03 |
| **FR-06** | Resolution Guidance | Dedicated screen/drawer explaining: status meaning, recommended next step, action-required flag, when to check again, official RBI/NPCI context, and escalation link. | Must | US-04 |
| **FR-07** | Complaint Submission | Guided form with issue category, linked transaction selector (changeable), description input with inline validation, optional debit confirmation toggle, and review confirmation modal. | Must | US-05 |
| **FR-08** | Reference Number | Generate deterministic-format simulated Complaint Reference Number (`UPI-RES-YYYY-XXXX`) on submission and persist in browser session (`localStorage` optional/safe). | Must | US-05 |
| **FR-09** | Duplicate Prevention | Check existing open complaints for selected Transaction ID; block duplicate submission and surface link to existing complaint. | Must | US-06 |
| **FR-10** | Complaint Tracking | Dedicated tracking view & list with Reference Number search, status badge, submission/update timestamps, timeline steps, resolution notes, and support options. | Must | US-07 |
| **FR-11** | Support Escalation | Provide structured fallback channels: bank support checklist (with copyable details), official NPCI DRM link (`npci.org.in`), RBI Ombudsman (`cms.rbi.org.in`), and cyber fraud helpline notice (`1930` for suspected fraud only). | Should | US-04, US-07 |
| **FR-12** | Error & Empty States | Render all 6 distinct states: Transaction Not Found, Complaint Not Found, Unable to Load Details (with retry), Duplicate Complaint Blocked, Missing Info, No Transaction History. | Must | US-08, US-09 |
| **FR-13** | Prototype Simulation Notice | Display an unobtrusive, honest label reminding reviewers that transaction/complaint states are simulated prototype data. | Must | All |

---

## 4. Non-Functional Requirements (NFR)

| Category | Requirement | Practical Verification (Prototype vs. Production) |
| :--- | :--- | :--- |
| **Security** | Never request, store, or display UPI PIN, CVV, OTP, or bank login credentials. | Prototype collects no sensitive credentials; Production requires TLS 1.3, tokenization, OWASP Mobile ASVS compliance. |
| **Privacy** | Mask sensitive identifiers where appropriate (e.g., `•••• 4821` for account suffix); collect minimum data needed for complaint form. | Prototype uses fictional masked accounts only; Production must comply with India's DPDP Act, 2023. |
| **Accessibility** | WCAG 2.1 AA color contrast (≥ 4.5:1), semantic HTML landmarks, keyboard navigation, ARIA labels on icon buttons, status never conveyed by color alone, ≥ 44px touch targets. | Verified directly in HTML prototype styling and markup. |
| **Reliability** | Graceful recovery when transaction lookup fails (`Retry` action), deterministic client state, no uncaught console errors during navigation or form submission. | Tested across all flows & edge states in prototype; Production requires circuit breakers & idempotent APIs. |
| **Performance** | Prototype loads instantly with zero external network dependencies required for core flows; instantaneous filter/screen transitions (<100 ms client render). | Self-contained HTML/CSS/JS prototype. Production target: P95 transaction detail load <1.5 s on 4G. |
| **Usability** | Mobile-first 375px–430px viewport layout (gracefully centered on desktop), max 1 primary CTA per decision moment, plain-English reading level (no unexplained banking jargon). | Testable via 3–5 moderated usability interviews. |
| **Clear Financial Communication** | Zero implied refund guarantees; clear distinction between *official RBI/NPCI framework facts*, *prototype simulations*, and *proposed product UX*. | Audited via content checklist across all screens and docs. |

---

## 5. Product Constraints, Assumptions, Dependencies & Risks

### Prototype Constraints
- **No live data / APIs:** The prototype uses a curated static dataset of fictional transactions and client-side state (`localStorage` in-browser) to simulate complaint submission and tracking.
- **No payment rails:** Does not execute UPI calls, check real bank account balances, raise actual UDIR tickets, or reverse money.
- **Time-box:** MVP scope intentionally kept tight so the UX flows, specifications, and clickable prototype can be executed cleanly in ~2 hours of focused hands-on work.

### Real-World Production Dependencies (If Built Inside a Licensed TPAP / Bank App)
1. **NPCI UDIR & PSP APIs:** Live status checks, auto-reversal flags, and real complaint ticket creation require PSP bank & NPCI switch integration.
2. **Core Banking / Remitter Signals:** Accurate "Bank Debit Status" depends on reliable SMS/switch acknowledgment—often unavailable instantaneously during bank downtime.
3. **Legal & Compliance Review:** Every status message, TAT disclaimer, escalation timeline, and fraud warning requires sign-off from legal, risk, and compliance teams against current RBI/NPCI circulars.
4. **Customer Support CRM:** Complaint status updates, resolution notes, and SLA breach flags depend on Zendesk/Salesforce/internal ticketing + UDIR webhook synchronization.

### Key Product Risks
- **False Reassurance:** Displaying outdated or overly optimistic wording can make users miss critical escalation windows.
- **Misselection Risk:** Users filing a complaint on the wrong ₹500 payment when they made two similar transactions on the same day.
- **Premature Ticket Volume:** If "Raise a Complaint" is too prominent during normal `Pending` processing windows, support load could temporarily spike before auto-reversal runs.

---

## 6. MVP Feature Prioritization (MoSCoW Framework)

*Scoring Scale:*  
- **User Value (1–5):** 5 = Solves a top-ranked P1/P2/P3 pain point directly; 1 = Nice-to-have convenience.  
- **Implementation Effort (1–5):** 1 = Very low effort (static UI/simple logic in prototype); 5 = High effort (requires live APIs, ML, or backend systems).  
- **Priority Rule:** High Value / Low–Med Effort → **Must**; Moderate/High Value & Low–Med Effort → **Should**; Low Value or Non-essential polish → **Could**; Out-of-scope / High Effort / Requires real banking infra → **Won't (MVP)**.

### Classification Summary

| Category | Features | Rationale |
| :--- | :--- | :--- |
| **Must Have (MVP)** | Transaction History with Search & Status Filter; Transaction Details with Conditional Debit Status; Double-Payment Warning Banner; Resolution Guidance Screen (with official RBI/NPCI context); Raise a Complaint Form with Review Confirmation & Simulated Ref #; Duplicate Complaint Prevention; Complaint Tracking Screen; 6 Error & Empty States; Accessibility & Plain-Language Copy. | Together, these deliver the complete end-to-end issue resolution loop within a ~2-hour prototype scope, addressing every P1–P6 pain point honestly without backend overhead. |
| **Should Have (Fast Follow / Lightly Included)** | Copyable Transaction ID / Bank Escalation Checklist; Complaint Reference Search Box; Demo Mode State Switcher (to let reviewers inspect error/empty states easily). | Very low effort with strong clarity & reviewer usability value; included cleanly in prototype where lightweight. |
| **Could Have (Phase 2)** | Regional language toggle (Hindi/Tamil/Telugu/etc.); Push/SMS-style simulated status update preview; Export complaint summary receipt as PDF/image; Proactive bank downtime banner. | Meaningful UX enhancements for Tier-2/3 users and ongoing anxiety reduction, but not required to validate core resolution comprehension in MVP. |
| **Won't Have in MVP (Future / Out of Scope)** | Live NPCI/UDIR API integration; Real-time bank debit reconciliation; AI chatbot / LLM Q&A; Actual payment retry/refund processing; Merchant settlement & reconciliation dashboard; Automated fraud investigation engine; Multi-account aggregator syncing. | Explicitly excluded due to high engineering/regulatory effort, zero necessity for UX validation, and risk of financial hallucination (AI) or fake banking claims. |

### Prioritization Scoring Table

| Feature | User Value (1–5) | Effort (1–5) | Value / Effort | Priority (MoSCoW) | Reason |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Transaction Details + Conditional Debit Status | 5 | 2 | 2.50 | **Must Have** | Directly solves P1 (root ambiguity about where money is). |
| Double-Payment Warning Banner | 5 | 1 | 5.00 | **Must Have** | Minimal UI effort; prevents immediate financial loss (P2). |
| Resolution Guidance Screen (Plain Language + RBI Context) | 5 | 2 | 2.50 | **Must Have** | Directly answers *Wait vs. Complain* (P3, P4). |
| Raise a Complaint + Confirmation + Ref # | 5 | 3 | 1.67 | **Must Have** | Core action path with pre-filled data; prevents wrong-txn errors. |
| Complaint Tracking Timeline & Notes | 4 | 2 | 2.00 | **Must Have** | Addresses P5 opacity and reduces repeat follow-ups. |
| Duplicate Complaint Prevention | 4 | 1 | 4.00 | **Must Have** | Trivial client-side check; high operational/UX value. |
| Error & Empty States (All 6) | 4 | 2 | 2.00 | **Must Have** | Prevents dead ends and builds trust during partial data scenarios. |
| Transaction History + Search & Filter | 4 | 2 | 2.00 | **Must Have** | Essential entry point to locate the problematic transaction. |
| Copyable UTR/Txn ID + Escalation Checklist | 3 | 1 | 3.00 | **Should Have** | Tiny effort; saves manual retyping during bank escalation. |
| Complaint Ref # Lookup Search | 3 | 1 | 3.00 | **Should Have** | Fast lookup for returning users with a saved ref number. |
| Reviewer Error-State Preview Switcher | 3 | 1 | 3.00 | **Should Have** | Helps portfolio reviewers test edge states in 1 click without backend mocks. |
| Regional Language Support (Hindi + others) | 4 | 3 | 1.33 | **Could Have** | High accessibility impact for Phase 2; multiplies copy/QA effort in 2-hr MVP. |
| Downloadable Complaint Summary Receipt | 3 | 2 | 1.50 | **Could Have** | Helpful for offline records; defer to Phase 2. |
| Live Bank Downtime Banner | 4 | 4 | 1.00 | **Could Have** | Requires real bank health feed in production; Phase 2/3. |
| Live NPCI UDIR / Bank API Integration | 5 | 5 | 1.00 | **Won't Have (MVP)** | Requires licensed PSP/bank partnership; impossible for student MVP. |
| AI Dispute Chatbot | 2 | 5 | 0.40 | **Won't Have (MVP)** | High risk of financial misinformation; contradicts explicit non-goal. |
| Payment Processing / Auto-Refund Trigger | 5 | 5 | 1.00 | **Won't Have (MVP)** | Core banking function; out of scope for UX resolution case study. |
| Merchant Reconciliation Dashboard | 3 | 5 | 0.60 | **Won't Have (MVP)** | Separate user segment & product workflow; Phase 3 candidate. |

---

## 7. MVP Scope vs. Future Enhancements Summary

- **In MVP (Prototyped Today):** Complete client-side simulation of Screens 1–6 covering discovery, diagnosis, plain-language guidance, complaint filing with duplicate guard, tracking, and graceful error/empty states.
- **Not in MVP (Documented in Roadmap):** Multi-language localization, downloadable dispute packets, bank downtime context, live UDIR/PSP status sync, SLA breach automation, and merchant tools.
