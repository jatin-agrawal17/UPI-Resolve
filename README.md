# UPI Resolve

A conceptual **Product Management case study and clickable mobile prototype** exploring how Indian UPI apps can make `Pending`, `Failed`, and incomplete payment states easier to understand and follow up on.

> **Disclaimer:** *UPI Resolve* is an independent student portfolio project. It is **not** a live banking app and is **not** integrated with NPCI, RBI, banks, or any third-party UPI provider. Transactions and complaint reference numbers are simulated locally in the browser, personas are hypotheses, and dashboard metrics are illustrative only.

---

## Why I Chose This Problem

Almost everyone using UPI in India has experienced this: you pay someone, your bank sends a debit SMS, the receiver says they didn't get it, and the app shows **Pending** or **Failed**. For a few stressful minutes, you're unsure whether money actually left, whether paying again means paying twice, and whether to wait or raise a complaint.

## Proposed Solution

A calm, mobile-first resolution flow across 6 screens:
1. **Payment History** — search by name, UPI ID, Txn ID, or UTR; filter by status.
2. **Transaction Details** — separates **Payment Status** from **Bank Debit Status** (says *"Could not confirm"* when unavailable), copyable IDs, and a **`Wait before paying again`** banner on unresolved debits.
3. **Resolution Guidance** — 4 plain-language blocks + official RBI outer limits (`RBI/DPSS/2026-27/484`, 24 Dec 2026) + bank/NPCI/RBI Ombudsman/`1930` escalation steps.
4. **Raise a Complaint** — pre-linked transaction, validation, **confirmation review modal**, duplicate guard, and simulated reference number (`UPI-RES-2026-XXXX`).
5. **Complaint Tracking** — reference search, 4-step timeline, plain resolution notes, and copyable bank summary.
6. **Error & Empty States** — all 6 recovery screens plus a demo reset toggle.

## Prototype Screenshots

| History | Transaction Details | Resolution Guidance | Complaint Tracking |
| :---: | :---: | :---: | :---: |
| ![History](screenshots/01-history.png) | ![Details](screenshots/02-details-pending.png) | ![Guidance](screenshots/03-guidance-pending.png) | ![Tracking](screenshots/04-complaint-tracking.png) |

## Run Locally

No server, build step, or internet connection required—just open [`UPI_Resolve_Prototype.html`](UPI_Resolve_Prototype.html) in any modern browser.

Useful direct links inside the prototype:
- `#history` · `#details:TXN26122901` (Pending, debited) · `#details:TXN26122902` (Failed, debited)
- `#details:TXN26122803` (Missing UTR / Needs Info) · `#details:TXN26122804` (Duplicate ticket guard)
- `#guidance:TXN26122901` · `#complaints` · `#states`

## Key Product Decisions

- **No AI chatbot:** Fixed, plain rules are safer than probabilistic answers on money disputes.
- **Conditional debit status:** Never guess *Not debited* when bank data is missing.
- **Confirmation modal before submit:** One extra tap reduces wrong-transaction complaints.
- **Simplified North Star metric:** Retired an earlier composite metric (`UICSR`) in favour of **Self-Service Clarity Rate** (per unique `txn_id`), paired with confidence and abandonment guardrails.

## Competitive Context & Regulatory Sources

Checked **29 December 2026** against official public docs (Google Pay India, PhonePe, Paytm, and **NPCI MyUPI / UDIR**). All four already handle dispute filing and support at scale; *UPI Resolve* focuses narrowly on clarity in those first few minutes after a payment looks stuck.

- **RBI:** *Digital Payments – Customer Protection Directions, 2026* (`RBI/DPSS/2026-27/484`, dated 24 Dec 2026; consolidates earlier 2019 TAT rules including `RBI/2019-20/67`). Outer limits for failed transactions not caused by the customer: **T+1 calendar day (P2P)**, **T+5 calendar days (P2M)**, ₹100/day *suo motu* compensation beyond TAT. [rbi.org.in](https://www.rbi.org.in/)
- **NPCI:** MyUPI, UPI Help & UDIR Dispute Redressal — [npci.org.in](https://www.npci.org.in/)
- **Escalation:** RBI Integrated Ombudsman — [cms.rbi.org.in](https://cms.rbi.org.in/) · Fraud helpline `1930` — [cybercrime.gov.in](https://cybercrime.gov.in/)

## Deliverables

- [Case Study PDF](UPI_Resolve_Product_Case_Study.pdf) · [Case Study Markdown](UPI_Resolve_Product_Case_Study.md)
- [Product Foundation & Research Plan](UPI_Resolve_Product_Foundation.md)
- [PRD & MoSCoW Prioritisation](UPI_Resolve_PRD.md)
- [User Flows (Mermaid)](UPI_Resolve_User_Flows.md)
- [UX Specification & Wireframes](UPI_Resolve_UX_Specification.md)
- [Competitive Analysis, Metrics, Edge Cases & Roadmap](UPI_Resolve_Product_Analysis.md)
- [Metrics & Scoring Workbook (.xlsx)](UPI_Resolve_Product_Metrics.xlsx)
- [Interview Prep Notes](UPI_Resolve_Interview_Prep.md)
- [Project Tracker & QA Report](UPI_Resolve_Project_Tracker.md)

## Limitations & What I Would Validate Next

1. Run the 15–20 minute interview script with **3–5 real UPI users** (including at least 1 older user) to test status wording and the *Wait before paying again* banner.
2. Benchmark live screens inside Google Pay, PhonePe, Paytm, and MyUPI directly (current comparison uses public help docs).
3. Test Hindi / regional phrasing for terms like `UTR` and `P2P`/`P2M`.
4. Confirm exact clause-level regulatory wording inside the official PDF of `RBI/DPSS/2026-27/484`.
