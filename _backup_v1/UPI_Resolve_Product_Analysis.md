# UPI Resolve — Phase 4: Competitive Analysis, Metrics, Edge Cases & Roadmap

> **Verification Date:** December 29, 2026  
> **Integrity Notice:** Competitor facts below reflect **publicly documented help-center and support information** retrieved on 2026-12-29. Any item not directly verified in official documentation is explicitly labeled **`Unverified`**. No baselines, conversion lifts, or fabricated metrics are claimed.  
> **Aligned With:** [UPI_Resolve_Product_Foundation.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md) | [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md)

---

## 1. Competitive Analysis (Publicly Documented Support Experiences)

*Purpose:* Identify practical UX opportunities during high-anxiety payment failures—**not** to claim *UPI Resolve* is universally superior to mature production apps that operate full banking/UDIR infrastructure.

| Dimension | Google Pay India | PhonePe | Paytm | UPI Resolve (Proposed Concept) |
| :--- | :--- | :--- | :--- | :--- |
| **Transaction Status Visibility** | Displays transaction status inside history (`processing`/`pending`, failed, completed); notes checking bank statement for entries like `UPI-REV`. *(Verified)* | Displays transaction status (`Pending`, `Failed`, `Success`) in the **History** tab; clicking a transaction reveals details & status. *(Verified)* | Displays status (`Pending`, `Failed`, `Success`) under **Balance & History** / Passbook. *(Verified)* | **Proposed:** Visually separates *Payment Status* from *Bank Debit Status* (only when supported) with explicit unknown-debit fallback. |
| **Access to Help** | Via transaction detail → **Having issues?** / **Raise Dispute** (help docs note Raise Dispute option typically unlocks after ~2 days from txn date). Toll-free care `1-800-419-0157` & in-app chat via Profile → Get help. *(Verified)* | Transaction-level support inside History, plus Profile → Help/Contact Us, web portal (`support.phonepe.com`), and care numbers (`080-68727374` / `022-68727374`). *(Verified)* | Profile → **Help & Support** → select problematic UPI txn → raise ticket via assistant/support flow. *(Verified)* | **Proposed:** Single prominent **Get Help** button directly below the debit breakdown on Screen 2, plus built-in external bank/NPCI/RBI escalation checklist. |
| **Complaint Tracking** | Support ticket/dispute generation documented; exact live milestone timeline UI inside current app build: **`Unverified`** (requires hands-on current app inspection). Escalation Level 2 (Grievance) & Level 3 (Nodal Officer) documented. | Active ticket status & updates appear under the specific transaction details page and under Profile → Help/Contact Us. *(Verified)* | Existing tickets / active complaints dashboard visible under Profile → Help & Support (and active chat history). *(Verified)* | **Proposed:** Dedicated bottom-nav **Complaints** tab with Ref # search, 4-step vertical timeline, timestamps, and plain-language notes. |
| **Resolution Guidance** | Advises **not** repeating a processing payment; cites **3–5 business days** for pending/failed auto-reversal; Level 2/3 & RBI Ombudsman escalation documented. *(Verified)* | Advises **not** paying twice during pending state; cites **24–48 hrs** pending update & **3–5 business days** typical auto-reversal; advises bank follow-up with 12-digit UTR. *(Verified)* | Advises typical **3–5 business days** auto-refund for failed debited payments; recommends checking UTR/RRN with bank if delayed. *(Verified)* | **Proposed:** Structured 4-question card (*Meaning · Next Steps · Action Needed Now? · When to Check Again*), explicitly citing official RBI `T+1` (P2P) / `T+5` (P2M) outer limits separately from app advice. |
| **UX Opportunity (Hypothesis)** | Earlier plain-language explanation *before* the ~48-hr dispute button unlocks could reassure users faster. *(To validate with users)* | Unifying complaint tracking into a single glanceable cross-transaction list with copy-ready bank packet. *(To validate with users)* | Reducing reliance on chat-assistant loops when a user simply wants the 10-second debit vs. credit answer. *(To validate with users)* | Conceptual reference UX — lacks real PSP/UDIR live status sync that all three competitors operate in production. |

### Sources Cited (Checked 2026-12-29)
1. **Google Pay India Help Center** (`support.google.com/pay/india`): Pending/failed transaction handling, `UPI-REV`, Raise Dispute flow, care line `1-800-419-0157`, Level 2/3 Grievance & Nodal escalation.
2. **PhonePe Support Portal & Help Pages** (`support.phonepe.com`): History status check, pending/failed auto-reversal guidance, ticket tracking, customer care numbers.
3. **Paytm Support Pages** (`paytm.com`): Balance & History status, Help & Support ticket flow, UTR/RRN guidance, existing ticket tracking.
4. **RBI Circular `RBI/2019-20/67`** (`rbi.org.in`): *Harmonisation of Turn Around Time (TAT) and customer compensation for failed transactions*, dated Sept 20, 2019 (`T+1` P2P, `T+5` P2M, ₹100/day *suo motu*).
5. **NPCI UDIR & DRM** (`npci.org.in`): Official dispute redressal hierarchy & UDIR automation.

> **Important Note on Public Docs vs. Live Apps:** Mobile app UIs evolve frequently and vary by OS/version/bank. This comparison reflects publicly documented flows on 2026-12-29; hands-on usability benchmarking inside live app builds is recommended during Phase 1 validation.

---

## 2. Product Metrics Framework

> **Honesty Rule:** Zero baseline values or projected percentage gains are invented. Production telemetry would be required to establish baselines before setting numeric targets.

### North Star Metric (NSM)
**Unresolved-Issue Clarity & Safe Resolution Rate (UICSR)**  
*(Operational proxy: % of users who view a `Pending`, `Failed (Debited)`, or `Needs Info` transaction and achieve a confident outcome—either safely waiting with no duplicate retry/unnecessary ticket, or submitting a complete, non-duplicate complaint—within one session.)*

- **Why it reflects user value:** Unlike raw ticket count (which drops if you hide the support button) or time-on-screen (ambiguous), this metric ties **understanding** directly to **safe user behavior** (no double-payment, no duplicate complaint, clear outcome).
- **Formula:** `(Sessions ending in Safe Wait [no retry/dup within 24h] + Sessions ending in Valid First-Time Complaint) ÷ Total Sessions viewing Problematic Transaction × 100`
- **Data Required:** Session event stream (`view_problem_txn`, `view_guidance`, `retry_same_payee_amount_24h`, `submit_complaint`, `duplicate_blocked`), matched by anonymized user + txn ID.
- **Limitations:** Cannot directly observe if the user paid via *another* UPI app or cash; pair with in-app micro-survey for confidence.

---

### Primary Metrics (5)

| Metric | Definition | Formula | What It Indicates | How Team Improves It | Data Required | Limitations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Self-Service Resolution Rate** | Share of problematic-txn sessions where users read guidance and do *not* contact human support or file a premature ticket for 48 hrs. | `Problematic-Txn Sessions w/ Guidance & No Support Contact (48h) ÷ Total Problematic-Txn Sessions × 100` | Whether Screen 2 & 3 resolve confusion without needing agent intervention. | Simplify status copy; surface debit status earlier; clarify RBI `T+1`/`T+5` context. | Analytics events + support CRM ticket join by Txn ID. | Users might switch channels (call bank directly) without our app knowing. |
| **2. Time to Understand Transaction Status** | Median time from opening Transaction Details to reaching comprehension signal (closing calmly, tapping correct next step, or passing usability check). | `Median(Timestamp_Outcome_Action - Timestamp_Open_Screen2)` (validated in tests via comprehension check) | Scannability and cognitive load of Screen 2 & 3. | Tighten hierarchy, bold debit line, reduce copy length, place warning above fold. | Event timestamps + moderated usability test stopwatch/recall. | Short time *alone* could mean immediate bounce—must cross-check with abandonment. |
| **3. Support Contact Rate** | Percentage of `Pending` / `Failed` / `Needs Info` transactions that generate a human support chat/call or complaint ticket. | `Transactions Generating Ticket or Agent Contact ÷ Total Problematic Transactions × 100` | Residual anxiety or unresolved ambiguity requiring human help. | Fix unclear statuses, add proactive bank-downtime notices, improve complaint tracking notes. | Payment switch logs + CRM/ticketing table. | External bank escalations are invisible; overly strict gating can artificially lower rate. |
| **4. Repeat Complaint Rate** | Share of transactions receiving ≥ 2 complaint attempts (including blocked duplicates or follow-up tickets) while an open issue exists. | `Transactions w/ ≥2 Complaint Attempts ÷ Transactions w/ ≥1 Complaint × 100` | Trust & transparency of Screen 5 complaint tracking. | Better status timeline timestamps, clear plain-language notes, proactive update pings. | Complaint DB + `duplicate_blocked` client event. | Doesn't capture users calling support repeatedly instead of tapping the form. |
| **5. User Confidence Score** | Post-guidance self-reported confidence (1–5 scale: *"How clear are you on what to do next?"*). | `Sum(Confidence Ratings) ÷ Total Survey Responses` (or % scoring 4–5) | Emotional reassurance and perceived clarity. | Rewrite confusing terms tested in qualitative interviews; add reassuring next-check dates. | Optional 1-tap micro-survey on Screen 3/5. | Response bias (very frustrated or very relieved users respond disproportionately). |

---

### Guardrail Metrics (5) — *Must NOT Degrade*

| Guardrail Metric | Definition | Formula | What It Protects Against | Action if Breached | Data Required | Limitations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Incorrect Guidance Rate** | Share of cases where guidance shown contradicted actual settlement/debit truth (e.g., showed "Not debited" when account was actually debited). | `Contradicted Guidance Cases ÷ Audited Sample or Reconciled Problematic Txns × 100` | Financial misinformation & double-payment harm. | Fall back immediately to *"Could not confirm debit"* copy; audit PSP sync lag. | Post-settlement bank reconciliation logs + QA ticket tags. | Requires delayed reconciliation feed (T+1/T+5) to spot contradictions. |
| **2. Complaint Submission Failure Rate** | Share of confirmed complaint submissions that fail due to client/API errors. | `Failed Submit Attempts ÷ Total Confirmed Submit Attempts × 100` | Lost user effort & escalating frustration. | Preserve form draft, expose retry queue, alert on-call engineering. | API 4xx/5xx telemetry + client submit events. | Simulated in prototype; requires backend instrumentation in production. |
| **3. Duplicate Complaint Rate (Created)** | Share of complaints actually persisted in backend as duplicates for the same Txn ID. | `Duplicate Tickets Created ÷ Total Tickets Created × 100` | Backend waste & conflicting agent responses. | Enforce server-side idempotency key (`txn_id + open_status`) in addition to UI guard. | Ticketing DB grouped by `txn_id`. | Users may file across two channels (app + email) bypassing single-key check. |
| **4. User Abandonment Rate** | Share of users who start Screen 4 (Complaint Form) or Screen 2 (`Needs Info`) and exit without completing or choosing a next step. | `Sessions Starting Flow w/ No Exit Outcome ÷ Total Sessions Starting Flow × 100` | Friction, confusing fields, or dead-end error states. | Shorten form inputs, clarify validation messages, improve missing-info guidance. | Funnel analytics (`complaint_start` → `confirm_view` → `submit_ok`). | Benign exit occurs if user paused to open bank SMS app—check 24h return rate. |
| **5. Security / Privacy Incidents** | Count of incidents where sensitive data (UPI PIN, OTP, unmasked account, wrong-user txn) is requested, exposed, or logged. | `Count(Verified Severity-1/2 Security or Privacy Events)` | Regulatory violation & irreversible trust loss. | Target strictly **0**; immediate incident freeze & remediation. | Security audit logs, DLP scans, bug bounty/CS reports. | Silent leaks require periodic pen-testing & automated log scrubbing. |

---

### Illustrative Metrics Dashboard Structure *(Hypothetical Sample Data Only — Clearly Not Real)*

> **WARNING:** All numbers in the table below are **purely hypothetical examples** to demonstrate dashboard layout and tracking cadence (Excel version with live formulas provided in [UPI_Resolve_Product_Metrics.xlsx](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Metrics.xlsx)).

| Metric Category | KPI | Hypothetical Numerator | Hypothetical Denominator | Example Computed Value | Status Tag (Example) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **North Star** | UICSR *(Illustrative)* | 720 sessions | 1,000 sessions | 72.0% | Example Only |
| **Primary** | Self-Service Resolution Rate | 610 sessions | 1,000 sessions | 61.0% | Example Only |
| **Primary** | Support Contact Rate | 240 txns | 1,000 txns | 24.0% | Example Only |
| **Primary** | Repeat Complaint Rate | 28 txns | 240 txns | 11.7% | Example Only |
| **Primary** | User Confidence (4–5/5) | 152 responses | 200 responses | 76.0% | Example Only |
| **Guardrail** | Incorrect Guidance Rate | 2 cases | 1,000 txns | 0.2% | Example Only |
| **Guardrail** | Complaint Submit Failure Rate | 4 attempts | 244 attempts | 1.6% | Example Only |
| **Guardrail** | Duplicate Tickets Created | 0 tickets | 240 tickets | 0.0% | Example Only |
| **Guardrail** | Complaint Form Abandonment | 35 starts | 275 starts | 12.7% | Example Only |
| **Guardrail** | Security / Privacy Incidents | 0 events | — | 0 | Zero Tolerance |

---

## 3. Edge Cases & Product Risk Matrix (12 Scenarios)

| # | Scenario | User Risk | Product Response | Severity | Related Requirement / Flow |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | **Account debited, recipient has not received payment** | Panic, embarrassment at counter, paying twice. | Show separated Payment Status & Debit Status + *"Wait before paying again"* banner + plain-language guidance. | **High** | `FR-04`, `FR-05`, `FR-06` / Flow 1–2 |
| **2** | **Transaction stuck on `Pending`** | User retries prematurely or submits impatient duplicate tickets. | Hide "Retry Payment" CTA; explain inter-bank delay; advise waiting & checking SMS; note RBI outer limits if it fails. | **High** | `FR-05`, `FR-06` / Flow 1 |
| **3** | **Marked `Failed`, but debit SMS is visible** | User trusts `Failed` alone and thinks money disappeared or pays twice. | Display `Failed` + `Debited` separately; show auto-reversal guidance & official RBI `T+1`/`T+5` context. | **High** | `FR-04`, `FR-06` / Flow 2 |
| **4** | **Transaction details temporarily unavailable (load error)** | User thinks money vanished because screen failed to load. | Show *"Couldn't load details — your money is not affected by this screen error"* + working `Retry` button. | **Medium** | `FR-12` / Flow 1 |
| **5** | **User submits the same complaint twice** | Creates duplicate tickets, slowing ops & causing conflicting replies. | Pre-check active tickets by `txnId`; block duplicate submit; route straight to `Track Existing Complaint`. | **Medium** | `FR-09`, `FR-12` / Flow 3 |
| **6** | **User selects the wrong transaction** | Investigation targets the wrong payment; real issue misses timeline. | Lock summary card with Amount, Recipient, Date, Txn ID + require explicit Confirmation Review Modal before submit. | **High** | `FR-07` / Flow 3 |
| **7** | **Complaint already raised earlier (user forgot)** | User feels ignored because they can't see past submission. | Surface `"Ticket Open"` pill directly on History row + Existing Complaint banner on Screen 2 + dedicated `Complaints` tab. | **Medium** | `FR-09`, `FR-10` / Flow 4 |
| **8** | **No valid UTR / Transaction Reference available** | Support/bank can't trace payment; user gets stuck in dead end. | Render `Needs Info` state listing missing fields + bank SMS checklist before optional manual inquiry. | **High** | `FR-04`, `FR-12` / Flow 5 |
| **9** | **Resolution guidance / RBI circular becomes outdated** | Financial misinformation or incorrect escalation advice. | Tag official regulatory box with circular ID & verification date; require compliance sign-off process in production. | **High** | NFR (Clear Fin. Comm.) / PRD §5 |
| **10** | **User cannot find complaint tracking page / bad Ref #** | Repeat support calls and loss of trust. | Sticky `Complaints` bottom-nav tab + forgiving `Complaint Not Found` state with format hint (`UPI-RES-2026-XXXX`). | **Medium** | `FR-10`, `FR-12` / Flow 4 |
| **11** | **Suspected unauthorized / fraudulent transfer** | User waits passively for `T+5` auto-reversal instead of reporting fraud immediately. | Dedicated escalation note clearly calling out **1930 / `cybercrime.gov.in`** for *suspected fraud only*. | **Critical** | `FR-11` / Screen 3 |
| **12** | **Simulated submission failure / network drop mid-form** | User loses typed description and abandons complaint flow. | Retain all form inputs in state, display clear inline retry banner without wiping fields. | **Medium** | NFR (Reliability) / Flow 3 |

### Brief Product Risk Assessment
- **Financial Misinformation:** *Mitigation:* Never guarantee refund dates; separate official RBI/NPCI framework facts from proposed app guidance and stamp verification dates.
- **User Trust:** *Mitigation:* Honest `Prototype Simulation` labels in the demo; honest *"Could not confirm debit"* copy instead of guessing in production.
- **Privacy & Security:** *Mitigation:* Never ask for UPI PIN, OTP, CVV, or bank passwords; mask bank account numbers (`•••• 4821`); align production data flows with India's DPDP Act, 2023.
- **Regulatory Dependencies:** *Mitigation:* Production deployment requires legal/compliance review of every copy block against live RBI/NPCI circulars and operating guidelines.
- **Incorrect Transaction Status:** *Mitigation:* Graceful `Needs Info` fallback whenever upstream switch or bank acknowledgment is delayed or inconsistent.

---

## 4. Three-Phase Product Roadmap

> **Scope Boundary:** Only **Phase 1 (MVP)** is prototyped in this case study. Phases 2 & 3 represent realistic future evolution inside a licensed UPI TPAP or bank app—zero live banking APIs exist in the student MVP.

| Phase | Core Features | Expected User Value | Key Dependencies | Primary Risks | Success Criteria (Directional — No Fake Targets) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1: MVP** *(Prototyped Concept — ~2 hrs)* | • Transaction History + Search/Filter<br>• Details w/ Conditional Debit Status<br>• Double-Payment Warning<br>• Plain-Language Guidance (RBI context)<br>• Complaint Form + Confirmation + Dup Guard<br>• Simulated Tracking + 6 Error/Empty States | Faster understanding of `Pending`/`Failed`, reduced double-pay risk, calm & trackable simulated complaint loop. | Static mock dataset, design system, 3–5 moderated usability interviews. | Hypotheses unvalidated until real user tests; simulated states differ from real bank latency. | High task-completion & comprehension in 3–5 user tests; zero major jargon confusions; full PRD-to-prototype consistency. |
| **Phase 2: Improved Resolution Experience** *(Post-Validation)* | • Regional language toggle (Hindi + major Indian languages)<br>• Downloadable PDF/image complaint summary receipt<br>• Contextual bank-downtime notice banner<br>• Proactive in-app/SMS milestone status notifications<br>• Validated micro-survey ("Was this clear?") | Accessible to Tier-2/3 & older users; lowers repeat app-checking anxiety; easier offline record sharing. | Localization QA, notification service, legal copy review, real baseline telemetry from Phase 1 pilot. | Translation nuance errors in financial terms; notification fatigue. | Measurable improvement in User Confidence Score & reduction in Repeat Complaint Rate vs. Phase 1 baseline. |
| **Phase 3: Partner Integrations & Advanced Support** *(Production Scale)* | • Live NPCI UDIR & PSP bank reconciliation APIs<br>• Automated SLA breach reminders & guided RBI Ombudsman escalation packets<br>• Smart deduplication across chat, email, and app<br>• Separate Merchant Reconciliation Dashboard | Real-time authoritative status, zero manual re-keying, automated accountability when banks exceed TAT. | Licensed TPAP/PSP partnership, NPCI certification, bank core SLAs, DPDP/security audits, CRM integration. | Upstream bank downtime & stale API states; high regulatory compliance overhead. | Near-zero Incorrect Guidance Rate, automated UDIR sync reliability, full compliance with RBI TAT norms. |
