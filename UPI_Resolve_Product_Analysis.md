# UPI Resolve — Competitive Analysis, Metrics, Edge Cases & Roadmap

> **Last checked:** 29 December 2026  
> **Honesty note:** Competitor details below come from **official public help pages and NPCI documentation**—not from personally instrumented testing of every live app build. Items not confirmed in public docs are marked **`Not publicly documented`** or **`Not tested directly`**. Dashboard numbers in Section 2 and the Excel workbook are **illustrative only**.

---

## 1. Competitive Analysis (Google Pay, PhonePe, Paytm & NPCI MyUPI)

Adding **NPCI MyUPI** matters here: anyone working in Indian fintech knows NPCI itself is building cross-app UPI help and complaint redressal, so pretending *UPI Resolve* is the only product offering dispute filing or tracking would be inaccurate.

| Dimension | Google Pay India | PhonePe | Paytm | NPCI MyUPI *(Adjacent Official Platform)* | UPI Resolve *(Proposed Concept)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Source type** | Official help docs (`support.google.com/pay/india`) | Official support docs (`support.phonepe.com`) | Official support pages (`paytm.com`) | Official NPCI product docs (`npci.org.in`) | Conceptual prototype (no live rails) |
| **Status visibility** | Shows status in transaction history (`processing`/pending, failed, completed); notes checking bank statement for `UPI-REV`. *(Verified)* | Shows status in the **History** tab; tapping a payment shows details. *(Verified)* | Shows status in **Balance & History** / Passbook. *(Verified)* | Designed as a unified cross-app view of UPI transactions & mandates without a separate app download. *(Verified)* | Proposes separating **Payment Status** and **Bank Debit Status** side by side, with an honest *"Could not confirm"* fallback. |
| **Getting help** | From a transaction via *Having issues?* / *Raise Dispute* (docs note Raise Dispute typically enables ~2 days after txn date). Care: `1-800-419-0157` + in-app chat. *(Verified)* | Transaction-level help over UDIR inside History, Profile → Help, web portal (`support.phonepe.com`), care lines (`080-68727374` / `022-68727374`). *(Verified)* | Profile → **Help & Support** → select UPI transaction → chat assistant / ticket flow. *(Verified)* | Centralized AI-assisted support (FiMI-based) allowing users to report stuck payments, duplicate charges, and attach screenshots. *(Verified)* | Single **Get help** button directly under the debit breakdown on Screen 2, plus a bank/MyUPI/RBI escalation checklist. |
| **Complaint tracking** | Dispute filing & Level 2 (Grievance) / Level 3 (Nodal) escalation documented. Exact live in-app milestone UI: **`Not tested directly`**. | Active ticket status appears under the specific transaction and in Profile → Help. *(Verified)* | Existing tickets visible under Profile → Help & Support and chat history. *(Verified)* | Generates a **Complaint Reference Number (CRN)** to track status with the bank/issuer. *(Verified)* | Dedicated `Complaints` bottom-nav tab with ref # search, 4-step timeline, timestamps, and bank-ready copy summary. |
| **Guidance & timelines** | Advises not repeating processing payments; cites 3–5 business days for pending/failed reversal. *(Verified)* | Advises not paying twice; mentions automated UDIR status checks & 3–5 business days typical auto-reversal. *(Verified)* | Notes pending payments may clear shortly and failed debits typically auto-refund in 3–5 business days; advises keeping UTR/RRN. *(Verified)* | Centralizes dispute filing and payee context info (helps prevent wrong/risky transfers). *(Verified)* | 4-part guide (*Meaning · Next steps · Action now · Official RBI rules*) explicitly separating `RBI/DPSS/2026-27/484` outer limits (`T+1` P2P / `T+5` P2M) from app promises. |

### Fair Takeaway
Google Pay, PhonePe, Paytm, and NPCI's **MyUPI** already handle dispute filing, backend UDIR checks, and customer support at massive real-world scale. *UPI Resolve* does **not** invent dispute tickets or tracking. Its narrower focus is **UX clarity inside those first few stressful minutes**:
1. Making *Payment Status* vs. *Bank Debit Status* unmistakable—including saying *"Could not confirm"* rather than guessing.
2. Putting a calm *"Wait before paying again"* warning right above the fold before the user taps back.
3. Giving a direct, non-chatbot plain-language explanation tied explicitly to official RBI outer limits (without sounding like a refund promise).
4. Preventing duplicate tickets and catching missing-UTR cases cleanly.

---

## 2. Product Metrics Framework (Revised)

> **What I changed from v1:** My first draft used a composite North Star called `UICSR` that added *"Safe wait"* and *"Valid 1st complaint"* into one percentage. After reviewing it critically, blending two very different outcomes makes it hard to tell *why* the metric moved—did more people understand their status, or did more people complain? I replaced it with a simpler, single-definition metric: **Self-Service Clarity Rate**.

### North Star Metric: Self-Service Clarity Rate
- **What it measures:** Out of all `Pending`, `Failed (Debited)`, or `Needs Info` transactions viewed by a user, what share do *not* lead to a repeat payment attempt (same payee & amount within 2 hours) **and** do *not* generate a support chat or complaint within 48 hours?
- **Why it matters:** Captures whether the screen actually calmed confusion and prevented risky retries without requiring human support.
- **Numerator:** Unique problematic transactions viewed with no repeat payment attempt (2h) and no support contact/complaint (48h).
- **Denominator:** Total unique problematic transactions viewed in-app (`txn_id` level).
- **Unit:** Percentage (`%`).
- **Data source required:** App payment events + view events + CRM/ticketing DB joined by `txn_id`.
- **Frequency:** Weekly (with daily alert on sharp drops).
- **Limitations:** Cannot see if a user paid the shopkeeper in cash or via another UPI app instead.
- **Possible unintended behaviour:** Making the "Raise a complaint" button hard to find could inflate this number artificially—so it **must** be read alongside **User Confidence** and **Abandonment** below.

---

### Primary Metrics (5)

| Metric | What It Measures | Why It Matters | Numerator | Denominator | Unit | Data Source | Freq. | Limitations | Unintended Behaviour |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **1. Double-Payment Retry Rate** | How often users retry the same payee + amount shortly after viewing an unresolved debit | Direct measure of whether the *"Wait before paying again"* warning works | Unresolved debited txns followed by same-payee/same-amount attempt within 2h | Total unresolved debited txns viewed | `%` | Payment events + view events | Daily | Misses retries on another UPI app or cash | Overly scary warnings might block legitimate retries on `Not debited` failures |
| **2. Time to Next Decision** | Median seconds from opening Screen 2 to exiting cleanly, opening Guidance, or starting Complaint | Shows whether layout & copy are quick to scan | Median(`Decision_Timestamp - Open_Details_Timestamp`) | Per viewed problematic txn | Seconds | Client event timestamps | Weekly | Fast exit can mean giving up—pair with Abandonment | Optimizing for speed might push users to skim past RBI caveats |
| **3. Support Contact Rate** | Share of problematic txns that trigger a complaint ticket or human chat | Measures leftover confusion or overdue reversals | Problematic txns generating ≥1 ticket/chat | Total problematic txns | `%` | Switch logs + CRM table | Weekly | External bank calls aren't visible | Hiding the Help button reduces this unfairly |
| **4. Repeat Complaint Rate** | Share of complained txns where the user tries to complain again while open | Tests whether Screen 5 tracking keeps users reassured | Txns with ≥2 complaint attempts (incl. blocked duplicates) | Txns with ≥1 complaint | `%` | Complaint DB + `duplicate_blocked` event | Weekly | Ignores repeat phone calls outside app | Users may email/call instead if blocked aggressively |
| **5. User Confidence Rating** | Post-guidance 1–5 score (*"How clear is your next step?"*) | Checks emotional clarity directly from users | Responses scoring 4 or 5 | Total survey responses | `%` (4–5/5) | 1-tap optional micro-survey | Monthly | Response bias (angry/relieved users reply most) | Pop-up fatigue if shown too often |

---

### Guardrail Metrics (5)

| Metric | What It Measures | Why It Matters | Numerator | Denominator | Unit | Data Source | Freq. | Limitations | Unintended Behaviour |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **1. Incorrect Guidance Rate** | Guidance contradicting reconciled bank reality (e.g., said *Not debited* when debited) | Prevents direct financial harm | Contradicted guidance cases | Audited / reconciled problematic txns | `%` | Bank recon feed + QA ticket tags | Weekly | Reconciled truth arrives T+1 to T+5 later | Over-using *"Could not confirm"* makes app feel less helpful if sync is merely slow |
| **2. Complaint Submit Failure Rate** | Confirmed complaint attempts failing due to UI/API errors | Protects user effort and trust | Failed confirmed submits | Total confirmed submit attempts | `%` | API 4xx/5xx + client logs | Daily | Simulated in prototype; needs backend in prod | Silent retries without user feedback could hide outages |
| **3. Duplicate Tickets Created** | Duplicate tickets actually saved in backend for same `txn_id` | Stops wasted ops work & conflicting answers | Duplicate open tickets created | Total tickets created | `%` | Ticketing DB grouped by `txn_id` | Daily | Cross-channel duplicates (app + email) | Blocking legitimate *new* issues (e.g., refund later reversed back) |
| **4. Form Abandonment Rate** | Users starting Screen 4 who leave without confirming or submitting | Spots confusing inputs or friction | Started form w/ no submit (24h) | Total form starts | `%` | Funnel events | Weekly | Some exits are benign (opening bank SMS to check UTR) | Removing confirmation modal drops abandonment but raises wrong-txn disputes |
| **5. Security / Privacy Incidents** | Verified events requesting/exposing UPI PIN, OTP, or unmasked PII | Zero-tolerance safety boundary | Count of verified Sev-1/2 incidents | — | Count | Security logs, pen-tests, support escalations | Continuous | Silent bugs need proactive audits | None (strictly target 0) |

---

### Illustrative Example Dashboard *(Hypothetical Numbers Only — Not Real Data)*

*All figures below are placeholders to show how the tracker spreadsheet computes rates once real telemetry exists.*

| Type | Metric | Example Num. | Example Denom. | Example Value | Note |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **North Star** | Self-Service Clarity Rate | 610 | 1,000 | `61.0%` | Illustrative only |
| **Primary** | Double-Payment Retry Rate | 42 | 1,000 | `4.2%` | Illustrative only |
| **Primary** | Support Contact Rate | 240 | 1,000 | `24.0%` | Illustrative only |
| **Primary** | Repeat Complaint Rate | 28 | 240 | `11.7%` | Illustrative only |
| **Primary** | User Confidence (4–5/5) | 152 | 200 | `76.0%` | Illustrative only |
| **Guardrail** | Incorrect Guidance Rate | 2 | 1,000 | `0.2%` | Illustrative only |
| **Guardrail** | Submit Failure Rate | 4 | 244 | `1.6%` | Illustrative only |
| **Guardrail** | Duplicate Tickets Created | 0 | 240 | `0.0%` | Illustrative only |
| **Guardrail** | Form Abandonment Rate | 35 | 275 | `12.7%` | Illustrative only |
| **Guardrail** | Security / Privacy Incidents | 0 | — | `0` | Target strictly 0 |

---

## 3. Edge Cases & Risk Assessment (12 Cases)

| # | Scenario | User Risk | How the Product Handles It | Severity | Requirement / Flow |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | Debited, receiver says not received | Panic, paying twice | Separate Payment vs. Debit status + *"Wait before paying again"* banner | High | `FR-04`, `FR-05` / F1–F2 |
| 2 | Stuck on `Pending` | Retrying too early | Hide retry button, explain inter-bank delay, advise checking SMS | High | `FR-05`, `FR-06` / F1 |
| 3 | `Failed` on app, debit SMS arrived | Thinks money vanished | Show `Failed` + `Debited` separately; auto-reversal + RBI outer limit | High | `FR-04`, `FR-06` / F2 |
| 4 | Detail screen fails to load | Assumes money is lost | Reassure *"money is not affected by this error"* + `Retry` button | Medium | `FR-12` / F1 |
| 5 | Same complaint submitted twice | Duplicate tickets, slow reply | Open-ticket check blocks duplicate & links to tracker | Medium | `FR-09`, `FR-12` / F3 |
| 6 | Wrong transaction picked | Wrong dispute raised | Locked summary + Confirmation Modal before submit | High | `FR-07` / F3 |
| 7 | User forgot an open complaint | Feels ignored | `Ticket open` badge on History + notice on Screen 2 | Medium | `FR-09`, `FR-10` / F4 |
| 8 | Missing UTR / debit status | Dead end or wrong guess | `Needs Info` state listing missing fields + bank SMS checklist | High | `FR-04`, `FR-12` / F5 |
| 9 | Outdated regulatory text | Misleading timelines | Stamp source & verification date (`RBI/DPSS/2026-27/484`, 24 Dec 2026); compliance review in prod | High | NFR / PRD §5 |
| 10 | Bad reference # search | Can't find ticket | `Complaint not found` state with `UPI-RES-2026-XXXX` hint + reset | Medium | `FR-10`, `FR-12` / F4 |
| 11 | Suspected fraud / unauthorized debit | Waits for auto-reversal instead of reporting fast | Separate note pointing **only fraud cases** to `1930` / `cybercrime.gov.in` | Critical | `FR-11` / Screen 3 |
| 12 | Error during form submission | Loses typed complaint | Keep draft intact + clear retry message | Medium | NFR (Reliability) / F3 |

**Main product risks:** (1) *Financial misinformation* from stale rules or implied refund promises, (2) *False reassurance* when upstream bank data lags, (3) *Privacy/security* (never collect PIN/OTP; follow DPDP Act, 2023 in prod), and (4) *Regulatory dependency* on legal sign-off before shipping live copy.

---

## 4. Product Roadmap (3 Phases)

| Phase | Scope | User Value | Dependencies | Risks | How Success Looks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1: MVP** *(Prototyped)* | 6 core mobile screens, search/filter, conditional debit status, double-pay warning, RBI context, simulated complaint & tracker, 6 edge states | Clearer first response, fewer accidental retries, simple simulated tracking | Mock data, prototype, 3–5 real usability interviews | Unvalidated hypotheses; simulated vs. real bank latency | Clear comprehension in interviews; zero confusing terms left unaddressed |
| **Phase 2: Better UX** *(Post-Validation)* | Regional languages (Hindi + major Indian languages), downloadable complaint receipt, bank downtime banner, proactive milestone pings | Works better for Tier-2/3 and older users; fewer repeat checks | Translation QA, notification infra, baseline telemetry from pilot | Mistranslated financial terms; notification noise | Higher confidence scores & lower repeat complaints vs. pilot baseline |
| **Phase 3: Live Integrations** *(Production Scale)* | NPCI UDIR / MyUPI & PSP bank APIs, automated TAT breach reminders, Ombudsman packet helper, cross-channel deduplication | Authoritative live status, zero manual re-keying, SLA accountability | Licensed PSP/TPAP access, NPCI certification, DPDP/security audits, CRM | Upstream bank downtime; heavy compliance overhead | Near-zero Incorrect Guidance Rate; reliable automated status sync |

---

## 5. Sources and References (Checked 29 December 2026)

1. **Reserve Bank of India (Digital Payments – Customer Protection) Directions, 2026** — Notification `RBI/DPSS/2026-27/484`, dated **24 December 2026** (effective immediately; consolidates earlier TAT/compensation instructions including `RBI/2019-20/67`). Official site: [rbi.org.in](https://www.rbi.org.in/)
2. **RBI Circular `RBI/2019-20/67`** (*DPSS.CO.PD No.629/02.01.014/2019-20*, Sept 20, 2019) — Original *Harmonisation of Turn Around Time (TAT) and customer compensation for failed transactions* circular, retained for historical traceability. Official site: [rbi.org.in](https://www.rbi.org.in/)
3. **NPCI — MyUPI, UPI Help & Dispute Redressal / UDIR** — Official product & dispute documentation: [npci.org.in](https://www.npci.org.in/)
4. **RBI Integrated Ombudsman Scheme (CMS Portal)** — Official escalation portal: [cms.rbi.org.in](https://cms.rbi.org.in/)
5. **Google Pay India Help Center** — Pending/failed payments, `UPI-REV`, Raise Dispute, care `1-800-419-0157`, L2/L3 escalation: [support.google.com/pay/india](https://support.google.com/pay/india)
6. **PhonePe Support Portal & Help** — History status, UDIR dispute flow, care numbers (`080-68727374` / `022-68727374`): [support.phonepe.com](https://support.phonepe.com/)
7. **Paytm Support Pages** — Balance & History status, Help & Support ticket flow, UTR/RRN guidance: [paytm.com](https://paytm.com/)
8. **National Cyber Crime Reporting Portal** — Suspected fraud helpline `1930`: [cybercrime.gov.in](https://cybercrime.gov.in/)
