# UPI Resolve — Product Foundation & Research Plan

> **Project note:** This is an independent, conceptual Product Management case study built for my internship portfolio. *UPI Resolve* is not a live app and is not connected to NPCI, RBI, banks, or any third-party UPI provider. Personas, pain-point rankings, and journey steps below are hypotheses to be tested with real users—not completed research findings.

---

## 1. The Problem

Suppose you pay ₹1,450 at a grocery store using UPI. Seconds later, your bank sends a debit SMS, the shopkeeper checks their phone and says *"not received"*, and your payment app shows **Pending** (or **Failed**).

At that moment, most UPI users are stuck guessing three things:
1. Did my money actually leave my bank account, or is it just a temporary glitch?
2. Should I pay again right now so I can leave the counter, or will I end up paying twice?
3. Should I wait for an automatic reversal, or raise a complaint immediately—and if I raise one, where do I track it?

### Separating the Problem, Opportunity, and Idea

- **User problem:** When a bank SMS and the app status appear to disagree, users lack a plain-language answer about what happened, what is safe to do next, and how to follow up if they complain.
- **Business opportunity:** For a real UPI app or PSP bank, clearer status screens and self-service guidance can cut down avoidable *"where is my money?"* support chats, reduce duplicate tickets, and keep users from abandoning the app after a bad payment failure. *(I am not claiming specific savings or retention percentages since no real product data exists.)*
- **Proposed idea:** *UPI Resolve*—a small, mobile-first issue resolution flow that separates **Payment Status** from **Bank Debit Status** (when supported by data), warns clearly against paying twice, explains official RBI timelines honestly, blocks duplicate complaints, and shows a trackable complaint view.

---

## 2. Regulatory Context (Verified 29 December 2026)

A payment passes through several systems in seconds: your app (TPAP/PSP), your bank (remitter), the NPCI switch, and the receiver's bank (beneficiary). If one confirmation times out, your bank can debit the account before the final status returns.

Two official frameworks govern how failed UPI transactions are handled in India. These are **rules for banks and payment operators**, not promises made by *UPI Resolve*:

| Official Source | What It Covers | Key Detail |
| :--- | :--- | :--- |
| **Reserve Bank of India (Digital Payments – Customer Protection) Directions, 2026** (`RBI/DPSS/2026-27/484`, dated **24 December 2026**, effective immediately; consolidates earlier TAT rules including `RBI/2019-20/67`) | Harmonised Turnaround Time (TAT), auto-reversal, and automatic compensation for failed domestic digital transactions not caused by the customer. | **T+1 calendar day** outer limit for failed **UPI P2P** transfers (debited, beneficiary not credited). **T+5 calendar days** outer limit for failed **UPI P2M** merchant payments (debited, confirmation not received at merchant). Delays beyond TAT attract **₹100/day** *suo motu* (automatic) compensation without the user filing a separate claim. |
| **NPCI UDIR, MyUPI & Dispute Redressal** (`npci.org.in`) | Automated backend dispute handling (**UDIR**), centralized cross-app user support (**MyUPI** / UPI Help), and escalation path. | Users normally raise complaints in their UPI app (or via supported MyUPI/bank channels) first, then escalate to their bank, NPCI's dispute mechanism, and finally the **RBI Integrated Ombudsman Scheme** (`cms.rbi.org.in`) if unresolved after 30 days. |

*Accuracy note:* Exact clause-level applicability can differ across transaction sub-types (for example, merchant refunds vs. technical timeouts vs. wrong-account transfers). Any real product would need legal and compliance sign-off on the exact wording against the full official text of `RBI/DPSS/2026-27/484`.

---

## 3. Prioritising the Pain Points (Hypotheses)

Not every issue hurts equally at the moment a payment gets stuck. Before designing screens, I ranked the six likely pain points by how urgent they feel and how much a UI change can actually help:

| Priority | Pain Point (Hypothesis) | Why It Matters Most Right Now |
| :---: | :--- | :--- |
| **P1** | Not knowing whether money actually left the account | Everything else—waiting, retrying, complaining—depends on this answer. |
| **P2** | Risk of paying twice | Especially stressful at a store counter or on a deadline; immediate money impact. |
| **P3** | Not knowing whether to wait or raise a complaint | Drives both premature tickets and unnecessary anxiety. |
| **P4** | Confusing banking terms (`UTR`, `RRN`, `processing`) | Hard to read under stress, especially for older or occasional users. |
| **P5** | No clear visibility after raising a complaint | Forces people to keep checking or submitting follow-up tickets. |
| **P6** | Hard to find transaction-specific help | Makes users search generic FAQs instead of starting from the problem payment. |

---

## 4. Target Users

- **Primary — Regular UPI users (roughly 18–45):** Students, young professionals, and salaried adults using UPI several times a day for groceries, metro/auto rides, bills, and splitting costs with friends. They use apps fast and don't want to decode banking terms when something fails.
- **Secondary — Less frequent / cautious users (roughly 45–65+):** Parents or family members who lean heavily on bank SMS alerts, larger readable text, and clear reassurance before trusting an on-screen message.
- **Out of scope for MVP — Small merchants:** Shopkeepers need settlement and soundbox reconciliation tools, which is a separate product problem.

---

## 5. Product Vision, Goals, and Non-Goals

**Vision:** When a UPI payment goes wrong, the app should explain what happened in plain words, protect the user from paying twice, and make follow-up straightforward.

**Product hypothesis:**  
If users can see Payment Status and Bank Debit Status separately, read a clear *"wait before paying again"* warning when appropriate, follow step-by-step guidance tied to official RBI outer limits, and track a single non-duplicate complaint, they will understand their situation faster and feel less pressure to retry blindly or file repeat tickets. *(This hypothesis has not been tested yet.)*

**Goals**
- Make `Pending`, `Failed`, and `Needs Info` states easy to understand without jargon.
- Reduce accidental double payments by warning clearly before users retry unresolved debits.
- Help users decide between waiting, checking their bank SMS/statement, or submitting a complaint.
- Keep complaint filing simple, linked to the right transaction, and trackable via a reference number.
- Handle missing or failed data honestly instead of showing blank screens or guessing.

**Non-goals (deliberately excluded from MVP)**
- **No AI chatbot:** On money disputes, guessed or vague answers are worse than clear fixed rules.
- **No live banking or NPCI APIs:** This prototype cannot check real balances, pull live UDIR status, or trigger refunds.
- **No guaranteed refund dates:** Official RBI timelines are outer limits for banks, not guarantees this UI can make.
- **No fraud investigation system:** For suspected unauthorized transfers, the app simply points users to **1930** and `cybercrime.gov.in`.
- **No merchant dashboard:** Focus stays on the person sending the payment.

---

## 6. Key Assumptions & Risks

| Item | Type | Risk if Wrong | How to Check / Handle |
| :--- | :--- | :--- | :--- |
| Users read a short status explanation before calling support or paying again | Assumption | Users ignore the banner and tap straight through | Watch actual behaviour during think-aloud testing |
| Showing Payment Status and Bank Debit Status separately reduces confusion | Assumption | Two labels side by side might confuse users if worded badly | Test wording with 3–5 real users and revise if needed |
| Real bank debit confirmation is sometimes unavailable right away | Risk | Showing "Not debited" when money actually left causes double payment | Only show confirmed debit status when data exists; otherwise say *"Could not confirm — check your bank SMS"* |
| Guidance text goes out of date when RBI updates rules | Risk | Misleads users on timelines or escalation steps | Cite the circular/direction date clearly and require compliance review in a live product |

---

## 7. Research Plan (15–20 Minutes per Interview)

**Status:** `Needs Validation` — I have not conducted these interviews yet.

**Who to speak with:** 3–5 Indian UPI users (for example: 2 college students, 1–2 working professionals, and 1 parent/older family member who uses UPI occasionally).

**Session flow (~20 min total):**
1. **Past experience (5 min):** Ask the 5 questions below before showing any screen.
2. **Prototype walkthrough (10 min):** Ask them to think aloud while opening a *Pending* payment, a *Failed (debited)* payment, raising a complaint, and checking the tracker.
3. **Wrap-up (3–5 min):** Ask what felt clearest, what felt confusing, and rate clarity from 1 to 5.

**5 Interview Questions**
1. *"Think of the last time a UPI payment got stuck or showed pending after money left your account. What happened right after you entered your PIN?"*
2. *"When the receiver says they didn't get the money, what do you check first—and how do you decide whether to wait or pay again?"*
3. *"If you've ever tried to complain or get help for a payment issue, what part felt annoying or confusing?"*
4. *"After raising a complaint, what details would you want to see so you don't feel like you have to keep checking or messaging support again?"*
5. *"Are there any words or status messages in UPI apps that confuse you or make you nervous?"*

**Simple Interview Note Template**

```text
Participant: P-01  |  Age / Group: [Student / Working / Parent]  |  Main App: ______  |  Date: ______

Q1 (Last stuck payment):
Q2 (Wait vs pay again):
Q3 (Support/complaint friction):
Q4 (What helps after complaining):
Q5 (Confusing words/statuses):

Prototype observations:
- Explained Pending vs Debit status correctly? [Yes / Partly / No] —
- Said they would pay again on Pending? [Yes / No] —
- Found complaint form & reference number easily? [Yes / No] —
- Clarity rating (1–5): ___

Surprises / quotes:
What I should change:
```

**Decisions that could change after talking to users**
- If users still plan to pay again despite the amber banner, make the warning harder to miss (or require acknowledgment before leaving).
- If *"Could not confirm debit"* sounds alarming, rewrite it to mention bank SMS more directly.
- If people want to raise a complaint immediately on `Pending` payments instead of waiting, refine the explanation of *why* waiting usually helps first.
- If older users struggle with English wording even when simplified, move Hindi / regional language support ahead of other Phase 2 items.

---

## 8. Hypothesis Personas

*These three profiles are starting hypotheses based on everyday Indian UPI usage—not real interviewees.*

| | Rohan, 21 *(Hypothesis)* | Sneha, 28 *(Hypothesis)* | Arvind, 55 *(Hypothesis)* |
| :--- | :--- | :--- | :--- |
| **Background** | Final-year engineering student in a hostel/PG, pays daily via Android. | Product analyst in Bengaluru, pays 5–8 times a day for commute, food, and rent. | Salaried employee in a Tier-2 city, uses UPI mostly for bills and family transfers. |
| **Typical stuck moment** | Paying ₹180 at a busy canteen or splitting ₹2,500 on patchy college Wi-Fi. | Paying ₹1,450 for groceries or ₹12,000 rent right before a cutoff. | Sending ₹5,000 to a relative and getting a debit SMS without instant confirmation. |
| **What they want** | A 10-second answer: *leave the counter or pay again?* | A quick complaint form with pre-filled details and a clear tracker. | Simple words, large readable labels, and a clear way to contact their bank if needed. |
| **What worries them** | Awkward wait at the counter and losing pocket money to a double payment. | Losing track of an open refund ticket during a busy workday. | Thinking money is lost permanently or being tricked by scams; terms like `RRN`/`UTR`. |

---

## 9. Current User Journey (Hypothesis)

*Scenario:* User pays ₹1,450 → bank SMS confirms debit → merchant says *"not received"* → app shows `Pending` or `Failed`.

| Stage | What the User Does | How It Feels | Main Friction (Hypothesis) | Where UPI Resolve Helps |
| :--- | :--- | :--- | :--- | :--- |
| **1. Payment** | Enters UPI PIN; waits for confirmation screen. | Neutral | Slow network or app timeout. | Honest status screen if record is incomplete. |
| **2. Conflicting signals** | Sees bank debit SMS; merchant asks to check again. | Suddenly anxious / awkward | App status doesn't clearly mention debit state. | Shows Payment Status and Debit Status separately. |
| **3. Checking details** | Opens transaction history, stares at `Pending` and long IDs. | Confused | Technical labels (`UTR`, `processing`) without explanation. | Plain-language card explaining what the status means. |
| **4. Deciding** | Chooses between paying again, waiting, or hunting for Help. | Pressured | Unsure if retrying is safe; support buried under profile menu. | *"Wait before paying again"* banner + direct **Get Help** button. |
| **5. Waiting** | Re-checks app and bank statement over 1–5 days. | Frustrated | Little visibility into progress or when to escalate. | Complaint tracker with reference #, timestamps, and notes. |
| **6. Follow-up** | Sees reversal, or contacts bank/NPCI with UTR. | Relieved or tired | Has to copy/re-explain details across channels. | One-tap copyable summary + escalation checklist. |

---

## 10. Jobs To Be Done (JTBD)

> **Main job:** *"When my UPI payment looks pending or failed after my bank already debited the money, help me quickly understand what actually happened and the safest next step—so I don't accidentally pay twice or waste time chasing multiple support menus."*

- **At the counter:** Tell me in seconds whether it's safe to wait or retry.
- **After complaining:** Give me a reference number and honest status updates so I don't keep opening duplicate tickets.
- **When data is missing:** Tell me what's missing and what to grab from my bank SMS before I call anyone.
