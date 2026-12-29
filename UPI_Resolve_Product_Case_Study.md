# UPI Resolve — Product Management Case Study
### Making unclear UPI payments easier to understand and follow up on

> **Honesty note:** This is an independent, conceptual case study built for my PM / Product Analyst internship portfolio. *UPI Resolve* is not a live app and is not connected to NPCI, RBI, banks, or any real UPI provider. Personas and pain-point rankings are hypotheses awaiting real user interviews. All dashboard numbers are illustrative only.  
> **Official sources checked:** 29 December 2026.

---

## 1. Overview & Why I Picked This Problem

Anyone who uses UPI in India has seen this happen: money gets debited per bank SMS, the shopkeeper says *"not received"*, and the payment app shows **Pending** or **Failed**. For a few minutes you're stuck trying to guess whether to wait or pay again.

I picked this problem because it's specific, everyday, and genuinely stressful—and you don't need a backend or AI chatbot to think through how to make the interface clearer.

- **Scope:** Conceptual mobile-first prototype (6 screens), PRD, flows, competitive review, metrics sheet, and tracker.
- **Role:** Independent student project (product thinking, UX flows, front-end prototype, documentation).
- **Explicit boundary:** No live bank APIs, no actual complaint processing, no AI chatbot.

## 2. Problem Statement

When a UPI payment gets stuck between a bank debit SMS and a `Pending` or `Failed` screen, users often cannot tell whether money actually left their account, worry about paying twice, feel unsure whether to wait or raise a complaint, and lose track of what happens after complaining.

## 3. Why It Matters

Confusing failure states hit users right when trust matters most—often at a busy counter or on a bill deadline. Clearer wording and status visibility protect users from accidental double payments and can reduce avoidable *"where is my money?"* support contacts for payment apps and banks. *(I don't claim specific cost savings or retention gains since no live product exists.)*

## 4. Target Users

- **Primary:** Regular Indian UPI users (roughly 18–45) paying daily for groceries, commute, bills, and splitting costs.
- **Secondary:** Cautious or occasional users (roughly 45–65+) who lean heavily on bank SMS alerts and plain words.
- **Out of scope:** Small merchants needing B2B settlement dashboards.

## 5. Research Approach *(Status: `Needs Validation`)*

I did not fabricate interviews or surveys. Instead, I put together a practical **15–20 minute interview plan** for 3–5 real participants: 5 minutes recalling their last stuck payment (5 non-leading questions), 10 minutes walking through the prototype aloud, and 3–5 minutes rating clarity and naming confusing words. Full script and note template are in [UPI_Resolve_Product_Foundation.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md).

## 6. Hypothesis Personas

Three starting hypotheses based on everyday UPI scenarios—not real interviewees:
- **Rohan (21, Student):** Pays at busy canteens on patchy Wi-Fi; needs a 10-second answer so he doesn't double-pay.
- **Sneha (28, Working professional):** Makes 5–8 payments a day; wants pre-filled complaints and an easy ticket tracker.
- **Arvind (55, Tier-2 city parent):** Pays bills and family transfers; needs plain words, high contrast, and clear bank escalation steps.

## 7. Current Journey & Prioritised Pain Points *(Hypotheses)*

`Payment Attempt → Debit SMS vs Pending/Failed → Staring at Jargon/IDs → Wait or Pay Again? → Waiting 1–5 Days → Reversal / Escalation`

Ranked pain points:
1. **P1:** Not knowing whether money actually left the bank account.
2. **P2:** Fear of paying twice.
3. **P3:** Not knowing whether to wait or raise a complaint.
4. **P4:** Confusing banking terms (`UTR`, `RRN`, `processing`).
5. **P5:** Little visibility after submitting a complaint.
6. **P6:** Trouble finding help linked to that exact payment.

## 8. Product Hypothesis, Goals & Non-Goals

**Hypothesis:** Separating *Payment Status* from *Bank Debit Status* (only when confirmed), placing a clear *"Wait before paying again"* warning above the fold, tying guidance to official RBI outer limits, and offering a simple duplicate-guarded tracker will help users understand what happened faster and reduce unnecessary retries or repeat complaints.

- **Goals:** Plain-language status clarity · Prevent accidental double payments · Clear wait-vs-complain guidance · Trackable non-duplicate complaint flow · Honest error & empty states.
- **Non-goals:** AI chatbot · Live NPCI/bank integrations · Guaranteed refund timestamps · Fraud investigation backend · Merchant dashboard.

## 9. Regulatory Grounding (Updated 29 December 2026)

- **Reserve Bank of India (Digital Payments – Customer Protection) Directions, 2026** (`RBI/DPSS/2026-27/484`, issued **24 December 2026**, effective immediately; consolidates earlier TAT rules including `RBI/2019-20/67`). Sets outer limits for auto-reversal of failed domestic digital transactions not caused by the customer: **T+1 calendar day** for failed UPI P2P and **T+5 calendar days** for failed UPI P2M, with **₹100/day** *suo motu* (automatic) compensation for delays beyond TAT.
- **NPCI UDIR, MyUPI & Dispute Redressal** (`npci.org.in`). Users raise complaints via the app first (or supported MyUPI/bank channels), then escalate to their bank, NPCI's dispute mechanism, and finally the **RBI Integrated Ombudsman** (`cms.rbi.org.in`) after 30 days.
- *Important:* These are official rules for banks/payment operators—never refund guarantees made by this prototype.

## 10. Key Product Decisions & Trade-Offs

| Decision | Why I Made It |
| :--- | :--- |
| **No AI chatbot in MVP** | Financial disputes need exact, reliable wording. Probabilistic answers risk confusing users or inventing timelines. |
| **Conditional debit status** | Bank debit confirmation can lag during timeouts. Showing *"Could not confirm — check bank SMS"* is safer than guessing. |
| **No Retry button on Pending** | Reduces the chance of paying twice under counter pressure. |
| **Confirm modal before submitting a complaint** | Adds one tap (slightly higher abandonment risk), but helps stop users from reporting the wrong payment. |
| **Retired composite `UICSR` metric** | My v1 draft blended *"safe wait"* and *"valid complaint"* into one rate. I replaced it with a single-definition North Star (**Self-Service Clarity Rate**) so changes are easier to diagnose. |

## 11. PRD, Stories & Prioritisation

Full requirements live in [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md): **10 user stories** with testable acceptance criteria, **13 functional requirements**, NFRs (security, DPDP privacy, WCAG AA, reliability, honest financial wording), and MoSCoW scoring:
- **Must Have:** History + search/filter · Details + conditional debit · Double-pay warning · Guidance + RBI context · Complaint form + confirm modal + simulated ref # · Duplicate guard · Complaint tracker · All 6 error/empty states.
- **Should Have:** Copyable UTR & escalation checklist · Ref # search · Error-state preview tab.
- **Could Have (Phase 2):** Regional languages · Downloadable summary receipt · Bank downtime banner.
- **Won't Have (MVP):** Live NPCI UDIR/MyUPI/bank APIs · AI chatbot · Payment/refund processing · Merchant dashboard.

## 12. User Flows, UX & Clickable Prototype

All 5 Mermaid flows are in [UPI_Resolve_User_Flows.md](file:///d:/UPI%20Resolve/UPI_Resolve_User_Flows.md), and wireframes/copy are in [UPI_Resolve_UX_Specification.md](file:///d:/UPI%20Resolve/UPI_Resolve_UX_Specification.md). The clickable prototype ([UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html)) uses inline SVG icons, tabular INR formatting, accessible colour + symbol + text badges, Escape/focus handling on modals, URL hash deep links, and local persistence (`localStorage`).

| History | Details (Pending) | Guidance (RBI 2026) | Complaint Tracking |
| :---: | :---: | :---: | :---: |
| ![History](screenshots/01-history.png) | ![Details](screenshots/02-details-pending.png) | ![Guidance](screenshots/03-guidance-pending.png) | ![Tracking](screenshots/04-complaint-tracking.png) |

## 13. Competitive Analysis (Fair Benchmark)

Full table in [UPI_Resolve_Product_Analysis.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Analysis.md), comparing **Google Pay India**, **PhonePe**, **Paytm**, and **NPCI MyUPI** using official public docs checked 29 Dec 2026. All four already handle dispute filing, backend UDIR checks, or support tracking at scale (Google Pay's live timeline UI was not directly tested). *UPI Resolve* doesn't invent ticketing—it focuses specifically on making status, debit state, wait-vs-complain guidance, and duplicate/missing-info handling clearer in plain English.

## 14. Product Metrics *(Illustrative Only — No Real Data)*

- **North Star — Self-Service Clarity Rate:** Unique problematic transactions viewed with no repeat payment attempt (2h) and no support contact/complaint (48h) ÷ total unique problematic transactions viewed. Paired with confidence & abandonment guardrails so we can't cheat by hiding Help.
- **5 Primary:** Double-Payment Retry Rate · Time to Next Decision · Support Contact Rate · Repeat Complaint Rate · User Confidence Rating (4–5/5).
- **5 Guardrails:** Incorrect Guidance Rate · Submit Failure Rate · Duplicate Tickets Created · Form Abandonment Rate · Security/Privacy Incidents (strictly 0).
- Interactive formula workbook: [UPI_Resolve_Product_Metrics.xlsx](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Metrics.xlsx).

## 15. Edge Cases, Roadmap & Honest Limitations

- **12 edge cases** documented in [UPI_Resolve_Product_Analysis.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Analysis.md) (including *Failed + Debited*, *wrong txn picked*, *duplicate submit*, *missing UTR*, *stale RBI copy*, and *suspected fraud → `1930` / `cybercrime.gov.in`*).
- **Roadmap:** Phase 1 MVP *(prototyped)* → Phase 2 Better UX *(regional languages, receipt download, downtime alerts, proactive pings)* → Phase 3 Live Integrations *(NPCI UDIR/MyUPI & PSP bank APIs, TAT breach helpers, Ombudsman packet)*.
- **Limitations:** No real user interviews completed yet; simulated data & `localStorage` only; live competitor mobile UIs not personally benchmarked; no legal/compliance review.

## 16. Resume Summary (Honest & Copy-Paste Ready)

> **UPI Resolve — Payment Issue Resolution Case Study** *(Conceptual Product & Prototype)*  
> - Scoped an independent mobile UX case study around stuck `Pending`/`Failed` UPI payments, grounded in RBI's *Digital Payments – Customer Protection Directions, 2026* (`RBI/DPSS/2026-27/484`) and NPCI UDIR/MyUPI documentation.  
> - Wrote a PRD (10 user stories with acceptance criteria, 13 FRs, MoSCoW matrix), 5 Mermaid user flows, 12 edge cases, a fair 4-product competitive review, and a North Star + 10-metric Excel workbook.  
> - Built a self-contained, accessible HTML mobile prototype with conditional debit status, double-pay warning, duplicate complaint guard, confirmation modal, simulated tracking, and 6 error/empty states.

## 17. Sources & References (Checked 29 Dec 2026)

- [rbi.org.in](https://www.rbi.org.in/) — *Reserve Bank of India (Digital Payments – Customer Protection) Directions, 2026* (`RBI/DPSS/2026-27/484`, 24 Dec 2026); earlier `RBI/2019-20/67` (20 Sept 2019).
- [npci.org.in](https://www.npci.org.in/) — NPCI *MyUPI*, *UPI Help*, and *UDIR / Dispute Redressal Mechanism*.
- [cms.rbi.org.in](https://cms.rbi.org.in/) — RBI Integrated Ombudsman Scheme.
- [support.google.com/pay/india](https://support.google.com/pay/india) · [support.phonepe.com](https://support.phonepe.com/) · [paytm.com](https://paytm.com/) · [cybercrime.gov.in](https://cybercrime.gov.in/) (`1930`).
