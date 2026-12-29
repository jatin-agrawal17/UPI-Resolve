# UPI Resolve — Phase 1: Product Foundation

> **Document Status:** Conceptual Case Study & Hypothesis-Driven Foundation (v1.0)  
> **Disclaimer:** *UPI Resolve* is a fictional, conceptual UX and product management case study. It is **not** a live banking application and is **not** integrated with NPCI, RBI, banks, or any third-party UPI app. All personas, pain-point rankings, and research insights below are **explicitly labeled as hypotheses** until validated with real users.  
> **Official Sources Checked:** December 29, 2026 (RBI Circular `RBI/2019-20/67`, NPCI UDIR/DRM documentation).

---

## 1. Problem Statement

**When** an Indian UPI user sends money, sees the amount debited from their bank account, and the recipient reports not receiving it while the app shows *Pending* or *Failed*, **they experience acute uncertainty and anxiety** because current status indicators often fail to distinguish clearly between *money left my bank*, *recipient bank received it*, and *auto-reversal status*. As a result, users fear paying twice, do not know whether to wait or raise a complaint, struggle to find the right transaction-specific support path, and lack visibility into what happens after filing a dispute.

### Clear Separation: User Problem vs. Business Opportunity vs. Proposed Solution

| Layer | Description |
| :--- | :--- |
| **User Problem** | Ambiguous payment status (`Pending` / `Failed` alongside a bank debit SMS), fear of double payment, unclear next steps (wait vs. complain), and fragmented post-complaint tracking. |
| **Business Opportunity** | For any UPI app/PSP, reducing avoidable "Where is my money?" tickets lowers support operations cost, prevents repeat/duplicate complaint volume, protects user trust during high-anxiety moments, and retains active payment users who might otherwise switch apps after a bad failure experience. *(No fabricated ROI or ticket-reduction percentages are claimed.)* |
| **Proposed Solution** | *UPI Resolve* — a structured, plain-language mobile payment issue resolution flow combining clear status & debit breakdown, action-oriented guidance grounded in official RBI/NPCI frameworks, guarded complaint submission with duplicate prevention, and transparent complaint tracking. |

---

## 2. Problem Background & Verified Regulatory Context

India's UPI ecosystem processes high volumes of instant retail transactions across multiple parties (Payer App/TPAP → Payer PSP → Remitter Bank → NPCI Switch → Beneficiary Bank → Payee PSP/Merchant). Because settlement spans multiple institutions, network drops, timeouts, or delayed acknowledgments can leave a transaction temporarily unresolved—causing an SMS debit alert from the remitter bank before final confirmation reaches the payer app or payee.

### Verified Official Frameworks (Distinguished from Proposed Features)

| Official Rule / System | Summary | Source |
| :--- | :--- | :--- |
| **RBI Harmonisation of Turn Around Time (TAT)** (`RBI/2019-20/67`, `DPSS.CO.PD No.629/02.01.014/2019-20`, Sept 20, 2019) | Sets **outer limits** for auto-reversal of failed transactions where failure is not attributable to the customer: **T+1 calendar day** for UPI P2P (debited, beneficiary not credited) and **T+5 calendar days** for UPI P2M (debited, confirmation not received at merchant). Delays beyond TAT attract **₹100/day** *suo motu* compensation. | [rbi.org.in](https://www.rbi.org.in/) (Checked 2026-12-29) |
| **NPCI UDIR & Dispute Redressal Mechanism (DRM)** | Backend automated system (Unified Dispute and Issue Resolution) linked to URCS allowing participating banks/PSPs to handle failed/pending disputes electronically. Users should raise issues **in the UPI app first**, then escalate to their bank, then NPCI DRM, and finally **RBI Integrated Ombudsman** (`cms.rbi.org.in`) if unresolved after 30 days. | [npci.org.in](https://www.npci.org.in/) & [cms.rbi.org.in](https://cms.rbi.org.in/) (Checked 2026-12-29) |

> **Important Product Boundary:** RBI timelines are **outer limits mandated for banks/participants**, *not* guarantees made by a UX layer. *UPI Resolve* displays regulatory context purely as verified informational guidance—it never guarantees an exact refund timestamp.

---

## 3. Pain Point Validation, Refinement & Prioritization (Hypotheses)

Not all pain points carry equal weight in the moment a payment goes wrong. Below is a prioritized hypothesis ranking using *Frequency × Emotional Urgency × Actionability via UX* (to be validated in user interviews).

| Priority | Pain Point (Hypothesis) | Refined Core Need | Why Ranked Here |
| :---: | :--- | :--- | :--- |
| **P1** | **Uncertainty about whether money has been transferred** | Clear separation of *Payment Status* vs. *Bank Debit Status* (only when known). | Root trigger of panic; drives all downstream behaviors. |
| **P2** | **Fear of paying twice** | Explicit "Do not pay again right now" warning at the moment of doubt. | Immediate financial risk if user retries while standing at a shop counter. |
| **P3** | **Confusion about whether to wait or raise a complaint** | Plain-language next-step guidance indicating *Wait vs. Check Bank vs. Raise Complaint*. | Directly impacts unnecessary ticket volume and user helplessness. |
| **P4** | **Difficulty understanding transaction status** | Jargon-free explanation (avoiding raw terms like "UDIR", "RRN", "benf timeout" without context). | High cognitive load during stressful P2M/P2P encounters. |
| **P5** | **Lack of transparency about the resolution process** | Clear complaint reference number, timeline view, and realistic status notes. | Drives repeat follow-up complaints and erodes trust over days. |
| **P6** | **Difficulty locating customer support** | Direct, contextual "Get Help" button anchored to the selected transaction. | Critical fallback when self-service guidance cannot resolve the issue. |

---

## 4. Target Users

| Segment | Description | Why Relevant |
| :--- | :--- | :--- |
| **Primary: Everyday Indian UPI Users (P2P & P2M)** | Young professionals, college students, and salaried adults (ages 18–45) who use UPI daily for groceries, transit, rent, bills, and splitting expenses, with limited familiarity with banking dispute terminology. | Highest transaction frequency and acute exposure to pending/failed payments in time-sensitive moments. |
| **Secondary: Family & Low-Confidence Digital Payers** | Occasional users (ages 45–65+) who rely heavily on SMS alerts and visual trust cues, and experience disproportionate anxiety when money disappears without confirmation. | Tests clarity, readability, accessibility, and jargon-free copy. |
| **Out of Scope for MVP: Small Merchants** | Shopkeepers receiving payments via QR/soundbox who need settlement dashboards and reconciliation tools. | Distinct B2B/merchant problem space; noted for future exploration. |

### Core User Needs
1. **Immediate clarity** on whether the money left their account and what the current status actually means.
2. **Safe actionability** so they do not accidentally pay twice.
3. **Clear decision support** on whether to wait, check their bank statement, or file a complaint.
4. **Low-effort escalation** anchored to the right transaction, with no re-typing of IDs unless missing.
5. **Traceability** after raising a complaint via a reference number and plain-language updates.

---

## 5. Product Hypothesis

> **We believe that** providing Indian UPI users with plain-language status explanations, explicit debit-vs-credit transparency, a clear "Wait vs. Raise Complaint" recommendation, and a trackable complaint workflow inside the transaction flow  
> **will** help users understand what happened faster, avoid accidental duplicate payments, and feel more confident about next steps without filing premature or duplicate complaints.  
> **We will test this hypothesis** by conducting 3–5 moderated usability interviews using the *UPI Resolve* clickable prototype and tracking comprehension, task completion, and self-reported confidence. *(Note: No real-world validation has been run yet.)*

---

## 6. Product Vision

> *"Make every unclear UPI payment understandable, calm, and actionable—so users always know where their money stands, what to do next, and how their issue is progressing."*

---

## 7. Product Goals & Non-Goals

### Product Goals
1. **Clarity:** Help users interpret `Pending`, `Failed`, and `Insufficient Info` states in plain language without banking jargon.
2. **Double-Payment Prevention:** Clearly warn users when retrying could result in paying twice.
3. **Guided Action:** Reduce guesswork between waiting, checking the bank statement, and raising a formal complaint.
4. **Transparent Tracking:** Provide an easy-to-find complaint reference number, submission details, and status history.
5. **Graceful Failure Handling:** Provide honest, helpful error and empty states when data is missing, unavailable, or a duplicate complaint is attempted.

### Explicit Non-Goals (Out of Scope for MVP)
1. **No AI Chatbot / LLM Assistant:** Core experience relies on deterministic, verified rules and clear UX—not probabilistic AI answers on financial issues.
2. **No Live Payment Processing or Banking APIs:** Does not connect to NPCI, UPI switches, or banks; does not initiate real refunds or reversals.
3. **No Guaranteed Refund Timelines:** Never promises exact refund dates beyond referencing official RBI outer limits as informational context.
4. **No Merchant Reconciliation Dashboard:** Focuses strictly on payer-side issue resolution.
5. **No Fraud / Cybercrime Case Management Engine:** Provides a clear signpost (e.g., 1930 / `cybercrime.gov.in`) rather than building fraud investigation tooling.

---

## 8. Key Assumptions & Risks

| Type | Statement | Risk if Wrong | Mitigation / Validation Plan |
| :--- | :--- | :--- | :--- |
| **Assumption** | Users read and trust plain-language explanations before contacting support. | Users may still skip directly to calling support or paying twice. | Validate reading order & comprehension in prototype usability tests. |
| **Assumption** | Separating *Payment Status* from *Bank Debit Status* reduces confusion. | Showing two statuses could feel contradictory if poorly labeled. | Test exact copy wording with 3–5 users to verify understanding. |
| **Assumption** | Users know which transaction in history corresponds to their issue. | Users may select the wrong transaction and submit an inaccurate complaint. | Include confirmation screen showing amount, recipient, date, and txn ID before submission. |
| **Risk** | **Financial misinformation:** Displaying outdated TAT or implying guaranteed refunds. | Erodes trust, creates legal/regulatory exposure. | Separate official RBI/NPCI references from app guidance; flag last-verified date. |
| **Risk** | **Over-reliance on unavailable data:** Real bank debit confirmation is sometimes delayed. | App might claim "Not debited" when bank actually debited. | Show *Debit Status* strictly when supported by data; otherwise display *"Could not confirm debit — please check bank SMS/statement."* |

---

## 9. Lightweight User Research Plan (15–20 Minutes per Session)

**Research Status:** `Needs Validation` *(No interviews have been conducted yet; zero fabricated findings.)*

### Research Objectives
1. Validate whether users experience confusion between bank debit alerts and in-app `Pending`/`Failed` statuses.
2. Discover what users actually do right after a stuck payment (retry, wait, call bank, ask merchant to check).
3. Test comprehension of *UPI Resolve* status labels, guidance cards, and complaint flow copy.
4. Identify which missing information makes users abandon self-service and look for human support.

### Execution Plan (Total ~20 min/user, 3–5 participants)
- **Recruiting (5 min prior):** Convenience sample of 3–5 Indian UPI users (e.g., 2 students, 1 salaried professional, 1 older family member, 1 frequent merchant payer).
- **Part A — Past Experience Recall (5 min):** Ask the 5 interview questions below before showing the prototype.
- **Part B — Prototype Walkthrough (10 min):** Ask participant to think aloud on *Pending* transaction, *Failed (debited)* transaction, raising a complaint, and tracking it.
- **Part C — Debrief & Confidence Check (3–5 min):** Record clarity rating (1–5) and top confusion points.

### 5 User Interview Questions (Non-Leading)
1. *"Tell me about the last time you paid someone via UPI and something felt unclear or stuck. What happened right after you entered your PIN?"*
2. *"When money gets debited from your bank account but the app shows Pending or Failed, what do you check first, and how do you decide whether to pay again or wait?"*
3. *"Have you ever tried to raise a complaint or contact support for a payment issue? Walk me through what was easy or frustrating about finding help."*
4. *"After raising a payment complaint (or waiting for a refund), what information would make you feel calm enough not to keep checking or contacting support again?"*
5. *"What words or status messages in payment apps confuse you the most, or feel untrustworthy?"*

### Reusable Interview Note Template (For Real Sessions)

```text
Session ID: P-01  |  Date: YYYY-MM-DD  |  Participant Segment: [Student / Salaried / Family Elder]
Primary UPI App Used: _______________  |  Interviewed By: _______________

Q1 (Last stuck payment):
Q2 (Wait vs. Pay again logic):
Q3 (Support/complaint experience):
Q4 (Post-complaint peace of mind):
Q5 (Confusing jargon/messages):

Prototype Observations:
- Understood Pending vs. Debit status without help? [Yes / Partial / No] — Notes:
- Would they retry payment on Screen 2 (Pending)? [Yes / No] — Notes:
- Found "Raise a Complaint" & Reference # easily? [Yes / No] — Notes:
- Self-reported confidence (1–5): ___

Surprises / Unexpected Behaviors:
Key Decision Affected:
```

### Which Product Decisions Could Change Based on Research Findings?
- **Double-Payment Warning Placement:** If users still tap "Retry" or plan to pay again despite the banner, elevate it to a modal or stronger visual state.
- **Debit Status Wording:** If users misread *"Debit not yet confirmed"*, revise copy to link directly to SMS/bank statement cues.
- **Complaint Entry Point Timing:** If users strongly expect to file a complaint immediately on a *Pending* payment (even within T+1), test whether soft-friction education ("Why waiting helps right now") outperforms hard gating.
- **Escalation Visibility:** If older/low-confidence users ask for a phone number immediately, promote verified helpline/bank escalation info higher on Screen 3.
- **Regional Language Need:** If multiple users struggle with English financial terms even when simplified, prioritize Hindi/regional language toggle in Phase 2.

---

## 10. Hypothesis-Based User Personas

> **Label:** *All 3 personas are composite hypotheses designed to frame UX decisions—NOT derived from completed interviews.*

| Attribute | Persona 1: Aarav (Hypothesis) | Persona 2: Priya (Hypothesis) | Persona 3: Rajesh (Hypothesis) |
| :--- | :--- | :--- | :--- |
| **Profile** | 21, Final-year engineering student, Tier-1 city, Android user. | 29, Marketing analyst, salaried, uses UPI 5–8×/day for commute, food & bills. | 56, Small business employee / parent, Tier-2 city, moderate smartphone fluency. |
| **Usage Context** | Paying ₹180 at a crowded canteen or ₹2,500 split to a friend on unstable hostel Wi-Fi. | Paying ₹1,450 grocery order or ₹12,000 rent on time-sensitive deadlines. | Sending ₹5,000 to a relative or paying an electricity bill at home. |
| **Primary Goal** | Know in 10 seconds whether to walk away or pay again. | Recover stuck funds quickly without wasting lunch breaks on chat loops. | Reassurance that his money isn't lost and a simple path to verify or call someone. |
| **Core Anxiety** | Social awkwardness + wasting limited pocket money by paying twice. | Missing rent/bill deadlines + losing track of an open ₹1,450 refund ticket. | Fear of scams or permanent loss; confusion over banking acronyms ("UTR", "RRN"). |
| **Tech Comfort** | High — searches FAQ fast, dislikes slow bots. | High — expects clean trackers and clear timelines. | Low–Medium — relies on bank SMS, large readable text, plain words. |
| **Top Design Need** | Instant status badge + clear *"Do not pay again"* warning. | Filterable history, pre-filled complaint form, transparent status timeline. | High-contrast labels, zero jargon, clear bank/helpline escalation path. |

---

## 11. Current User Journey Map (Hypothesis)

**Scenario:** User pays ₹1,250 to a merchant/contact → SMS confirms debit → Recipient says "not received" → App shows `Pending` or `Failed`.

| Stage | 1. Payment Attempt | 2. Ambiguity Hits | 3. Diagnosis Attempt | 4. Decision & Action | 5. Waiting & Uncertainty | 6. Resolution / Escalation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Actions** | Enters UPI PIN; sees spinner. | Receives bank debit SMS; recipient asks to check; opens app history. | Taps transaction; sees `Pending` or `Failed` badge and long reference IDs. | Decides whether to pay again, wait, or search for "Help". | Checks app & bank statement repeatedly over 1–5 days. | Sees auto-reversal OR chases support/bank with UTR number. |
| **Thoughts** | *"Almost done."* | *"Wait, my money left—why didn't they get it?"* | *"What does 'processing' actually mean? Is it with my bank?"* | *"Should I just pay again so I can leave? Or complain now?"* | *"Did my complaint even go anywhere? Who has my money?"* | *"Finally got it back—wish I knew what to expect earlier."* |
| **Emotions** | Neutral | Spike in anxiety / embarrassment | Confused / overwhelmed | Pressured / indecisive | Frustrated / distrustful | Relieved (or exhausted if escalated) |
| **Pain Points (Hypotheses)** | Slow network / app timeout. | Conflicting signals (SMS debit vs. app pending/failed). | Technical jargon; unclear if bank actually debited. | Fear of double payment; unclear Wait vs. Complain rule. | Opaque ticket state; no clear "when to check again". | Hard to re-locate complaint history or escalate with exact txn details. |
| **Opportunities for UPI Resolve** | Honest loading/fallback state. | Separate **Status** & **Debit** indicators immediately on Screen 2. | Plain-language "What this means" card on Screen 3. | Bold **"Do not pay again yet"** banner + contextual CTAs. | Complaint tracker with Ref #, timestamps, & notes (Screen 5). | Guided bank/NPCI/RBI escalation checklist when unresolved. |

---

## 12. Jobs To Be Done (JTBD)

> **Core Functional & Emotional Job:**  
> *"When my UPI payment shows pending or failed right after my bank debits money, help me understand **what actually happened to my money** and **the single safest next step to take**, so I can avoid paying twice, feel reassured, and resolve the issue without chasing multiple support channels."*

**Supporting Jobs:**
- *At the counter (Time-pressured):* Confirm quickly whether to wait or retry safely without embarrassing delay.
- *Post-payment (Follow-up):* Prove I raised a complaint (Ref #) and know whether I need to take any action while waiting.
- *When data is missing (Fallback):* Know what details to grab (UTR/bank SMS) before calling my bank or escalating.
