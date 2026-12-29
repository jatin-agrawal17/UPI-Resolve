# UPI Resolve — Phase 3b: UX Specification, Design System & Wireframes

> **Design Goal:** Calm, trustworthy, mobile-first Indian fintech UI. Zero decorative clutter, zero unexplained jargon, clear visual separation between official framework guidance and prototype simulations.  
> **Aligned With:** [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) | **Interactive Build:** [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html)

---

## 1. Design System

### Color Palette (WCAG 2.1 AA Verified Contrast Intent)
| Token | Hex | Usage | Contrast Intent |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F5F7FA` | Outer page / app background | Soft neutral surface |
| `--bg-surface` | `#FFFFFF` | Cards, bottom nav, inputs | Clean elevated cards |
| `--text-primary` | `#0F172A` | Headings, INR amounts, primary copy | Dark navy (>14:1 on white) |
| `--text-secondary` | `#475569` | Labels, timestamps, subtitles | Slate gray (>7:1 on white) |
| `--border-subtle` | `#E2E8F0` | Card borders & dividers | Crisp 1px hairlines |
| `--accent-primary` | `#2563EB` | Primary CTAs, active nav, focus rings | Fintech blue (>4.5:1 w/ white text) |
| `--accent-hover` | `#1D4ED8` | Primary CTA pressed/hover state | Darker blue |
| `--status-success-fg` / `bg` | `#15803D` / `#DCFCE7` | Completed / Resolved badges | Green text + icon + label |
| `--status-pending-fg` / `bg` | `#B45309` / `#FEF3C7` | Pending / Double-pay warning banner | Amber high-contrast text |
| `--status-failed-fg` / `bg` | `#B91C1C` / `#FEE2E2` | Failed / Critical validation | Red text + icon + label |
| `--status-info-fg` / `bg` | `#3730A3` / `#E0E7FF` | Needs Info / Official RBI context | Calm indigo notice |

### Typography & Spacing
- **Font Stack:** `Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif` (clean, tabular numerals `font-variant-numeric: tabular-nums` for INR amounts and IDs).
- **Scale:** Screen title `20px / 700` · Hero INR amount `28px / 700` · Section title `15px / 600` · Body `14px / 400` · Caption/Meta `12px / 500`.
- **Spacing:** 4px base grid (`8px`, `12px`, `16px`, `20px`, `24px`); card radius `14px`; button radius `12px`; touch targets minimum `44px` height.
- **Currency Formatting:** Indian numbering system via `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })` (e.g., `₹12,500.00`, `₹1,450.00`).
- **Navigation Shell:** Fixed top header (with subtle `Conceptual Prototype` badge) + sticky bottom navigation bar (`History`, `Complaints`, `Edge States`).

---

## 2. Screen-by-Screen Wireframes & Exact UI Copy

### SCREEN 1: Transaction History
*Supports: `US-01`, `FR-01`, `FR-02`, `FR-13`*

```text
+--------------------------------------+
| UPI Resolve        [Demo Prototype]  |
| Payment History                      |
+--------------------------------------+
| [ Search name, UPI ID, or Txn ID  ]  |
| [All] [Pending] [Failed] [Needs Info]|
+--------------------------------------+
| Recent Transactions (6)              |
| +----------------------------------+ |
| | (A) FreshMart Groceries  ₹1,450  | |
| |     29 Dec, 9:12 PM · P2M        | |
| |     [● Pending]  Debit confirmed | |
| +----------------------------------+ |
| | (R) Rohan Verma          ₹2,500  | |
| |     29 Dec, 6:40 PM · P2P        | |
| |     [✕ Failed]   Amount debited  | |
| +----------------------------------+ |
| | (K) Kiran Electric Co.   ₹3,200  | |
| |     28 Dec, 2:15 PM · P2M        | |
| |     [? Needs Info]               | |
| +----------------------------------+ |
+--------------------------------------+
|  [History]  [Complaints]  [States]   |
+--------------------------------------+
```

**Exact UI Copy:**
- Header: `Payment History` · Sub-note: `Tap any transaction to check status or get help.`
- Search placeholder: `Search recipient, UPI ID, or Transaction ID`
- Filter chips: `All` · `Pending` · `Failed` · `Needs Info` · `Completed`
- Prototype banner (compact): `Conceptual Prototype · Fictional data only · Not linked to NPCI or banks`

---

### SCREEN 2: Transaction Details
*Supports: `US-02`, `US-03`, `FR-03`, `FR-04`, `FR-05`*

```text
+--------------------------------------+
| <- Back         Transaction Details  |
+--------------------------------------+
|             [● Pending]              |
|              ₹1,450.00               |
|         FreshMart Groceries          |
|         freshmart@okaxis · P2M       |
+--------------------------------------+
| ! Wait before paying again           |
|   Your bank shows this amount was    |
|   debited. Retrying now may charge   |
|   you twice.                         |
+--------------------------------------+
| Payment Breakdown                    |
| Payment Status       Pending         |
| Bank Debit Status    Debited *       |
| Bank Account         HDFC •••• 4821  |
| Date & Time          29 Dec, 9:12 PM |
| Transaction ID       TXN2612.. [Copy]|
| UTR / Ref Number     636412..  [Copy]|
+--------------------------------------+
| Next Step: Check what this status    |
| means before raising a complaint.    |
| [   Get Help & Resolution Guide   ]  |
| [     Raise a Complaint (sec)     ]  |
+--------------------------------------+
```

**Exact UI Copy (Conditional Debit Status):**
- When confirmed debited: `Debited from your bank account`
- When confirmed not debited: `Not debited (no money left your account)`
- When unavailable: `Could not confirm — please check your bank SMS or statement`
- Double-payment warning (Pending or Debited Failed):  
  Headline: `Wait before paying again`  
  Body: `Paying again right now could result in a double payment. Wait for the status to update or confirm with your bank first.`
- Primary CTA: `Get Help` · Secondary CTA (hidden if duplicate exists, replaced by `Track Existing Complaint`): `Raise a Complaint`

---

### SCREEN 3: Resolution Guidance
*Supports: `US-04`, `FR-06`, `FR-11`*

```text
+--------------------------------------+
| <- Back         Resolution Guidance  |
+--------------------------------------+
| [● Pending]  ₹1,450.00 · FreshMart   |
|                                      |
| What this status means               |
| The payment request left your bank   |
| but final confirmation has not yet   |
| reached the recipient's bank.        |
|                                      |
| What you should do next              |
| 1. Do not pay again right now.       |
| 2. Ask the recipient to check once.  |
| 3. Check your bank SMS/statement.    |
|                                      |
| Do you need to act right now?        |
| [No immediate action — wait first]   |
|                                      |
| Official RBI Context (Outer Limits)  |
| Under RBI circular RBI/2019-20/67    |
| (Sept 2019), failed UPI P2M payments |
| must be auto-reversed within T+5     |
| calendar days (T+1 for P2P).         |
| *Note: These are official outer      |
| limits for banks, not a guarantee    |
| from this prototype.*                |
|                                      |
| [    Raise a Complaint Instead    ]  |
| [ View Bank / NPCI Escalation Steps ]|
+--------------------------------------+
```

**Scenario-Specific Copy Matrix:**
| Scenario | What this means | Action needed now? | When to check again |
| :--- | :--- | :--- | :--- |
| **Pending (Debited)** | Money left your bank, confirmation is delayed between banks. | Wait — avoid duplicate payment. | Check status & bank SMS again before escalating; official RBI outer limit for failed P2M is T+5 calendar days (T+1 for P2P). |
| **Failed (Debited)** | Payment did not go through, even though your account was debited. | Monitor bank statement for auto-reversal. | If not reversed within official RBI outer limits (P2P: T+1, P2M: T+5 calendar days), raise a complaint or contact your bank. |
| **Failed (Not Debited)** | Payment failed before money left your account. | Optional — check SMS once, then safe to retry. | Immediate; no refund needed. |
| **Completed** | Payment succeeded according to this record. | Share UTR if recipient can't find it. | Ask recipient to check bank statement with 12-digit UTR. |
| **Needs Info** | Record is incomplete (missing confirmation or debit status). | Check your bank SMS/statement first. | Immediately collect UTR/timestamp before contacting support. |

**External Escalation Checklist (Collapsible Card):**
1. Copy Transaction ID & 12-digit UTR.
2. Contact your bank's official customer support (or raise via app first).
3. If unresolved, check NPCI Dispute Redressal Mechanism (`npci.org.in`).
4. If unresolved after **30 days**, escalate via RBI Integrated Ombudsman (`cms.rbi.org.in`).
5. *Suspected fraud/unauthorized payment only:* Call **1930** or visit `cybercrime.gov.in`.

---

### SCREEN 4: Raise a Complaint
*Supports: `US-05`, `US-06`, `FR-07`, `FR-08`, `FR-09`*

**Flow States:**
1. **Duplicate Intercept:** If transaction already has an open complaint → show amber/indigo card: *"A complaint is already open for this transaction (`UPI-RES-2026-1042`). Submitting again won't speed up review."* with CTA `Track Existing Complaint`.
2. **Form State:**
   - Locked Transaction Card (Recipient, Amount, Date, Txn ID) + `Change` link.
   - `Issue Category` (Dropdown/Radio):
     - *Money debited, recipient didn't receive*
     - *Payment stuck on Pending*
     - *Failed payment not reversed*
     - *Accidentally paid twice*
     - *Missing transaction details / Other*
   - Checkbox: `My bank SMS / statement confirms the amount was debited`
   - Textarea: `Describe what happened` *(min 10 characters; counter & inline error)*
   - CTA: `Review Complaint`
3. **Confirmation Modal (Before Submit):**
   - Headline: `Confirm complaint details`
   - Summary rows: Amount · Recipient · Date · Transaction ID · Issue Category
   - Notice: `Prototype notice: Submitting simulates ticket creation locally. No real complaint is sent to banks or NPCI.`
   - Buttons: `Go Back` | `Confirm & Submit`
4. **Success State:**
   - Check icon + `Simulated Complaint Submitted`
   - Badge: `Prototype Simulation`
   - Large copyable Reference Number: `UPI-RES-2026-XXXX`
   - Body: `Save this reference number to check updates anytime in the Complaints tab.`
   - Buttons: `Track This Complaint` | `Back to History`

---

### SCREEN 5: Complaint Tracking
*Supports: `US-07`, `FR-10`, `FR-11`*

```text
+--------------------------------------+
| Complaints & Tracking                |
| [ Search Ref # (UPI-RES-2026-...) ]  |
+--------------------------------------+
| +----------------------------------+ |
| | UPI-RES-2026-1042  [Under Review]| |
| | ₹2,500.00 · Rohan Verma          | |
| | Submitted: 29 Dec, 7:05 PM       | |
| | Updated:   29 Dec, 8:20 PM       | |
| +----------------------------------+ |
| | Vertical Timeline:               | |
| | (✓) Submitted · 29 Dec, 7:05 PM  | |
| | (●) Under Review · 29 Dec, 8:20  | |
| | ( ) Bank / PSP Check             | |
| | ( ) Resolved                     | |
| +----------------------------------+ |
| | Resolution Notes (Simulated):    | |
| | Complaint logged with sample txn | |
| | details. A real app would await  | |
| | bank/UDIR reconciliation updates.| |
| +----------------------------------+ |
| [ Copy Ref & Txn Details for Bank ]  |
+--------------------------------------+
```

---

### SCREEN 6: Error and Empty States (All 6 Required)
*Supports: `US-08`, `US-09`, `FR-12`*

| State Name | Headline | Exact Plain-Language Body Copy | Primary Recovery CTA |
| :--- | :--- | :--- | :--- |
| **1. Transaction Not Found** | `We couldn't find this transaction` | `Check the spelling, name, or Transaction ID and try again. If you just paid, check your bank SMS for the latest status.` | `Clear Search` |
| **2. Complaint Not Found** | `No complaint matches this reference` | `Please double-check your reference number (format: UPI-RES-2026-XXXX). Only complaints submitted in this session appear here.` | `Show All Complaints` |
| **3. Unable to Load Details** | `Couldn't load transaction details` | `There was a temporary issue loading this record. Your money isn't affected by this screen error—please try again.` | `Retry` |
| **4. Duplicate Complaint Blocked** | `A complaint is already open` | `You already reported this payment on [Date]. Tracking your existing ticket avoids duplicate delays.` | `Track Existing Complaint` |
| **5. Missing / Insufficient Info** | `Some transaction details are unavailable` | `We couldn't retrieve full confirmation or debit status for this payment. Please verify your bank SMS or statement before paying again or escalating.` | `View Bank Checklist` / `Submit Manual Inquiry` |
| **6. No Transaction History** | `No transactions to show yet` | `When you make UPI payments, they'll appear here with clear status updates and help options.` | `Restore Demo Data` (prototype helper) |

---

## 3. Accessibility & Content Audit Checklist
- [x] **No color-only meaning:** Every badge uses color + symbol/icon + text (`Pending`, `Failed`, `Completed`, `Needs Info`).
- [x] **Minimum contrast:** Primary text `#0F172A` on white (>14:1); buttons `#FFFFFF` on `#2563EB` (>5.1:1); amber text `#92400E` on `#FEF3C7` (>6.2:1).
- [x] **Touch targets:** All buttons, filter chips, back links, and bottom nav items ≥ `44px` height.
- [x] **Acronym clarity:** `UTR` explained as *"12-digit bank reference"*, `P2P` as *"Person-to-Person"*, `P2M` as *"Merchant Payment"*.
- [x] **Financial honesty:** Zero promises of exact refund duration; explicit `Prototype Simulation` label on generated complaints.
- [x] **Keyboard & Screen Reader Support:** Proper `<header>`, `<nav>`, `<main>`, `aria-label`, `role="status"`, `role="dialog"`, visible `:focus-visible` outlines.

---

## 4. How to Run the Clickable Prototype
Open [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html) directly in any modern browser (Chrome, Edge, Safari, Firefox). No server, build step, or internet connection is required.
- Use the **History** tab to search/filter transactions and walk through `Pending`, `Failed (Debited)`, `Failed (Not Debited)`, `Completed`, and `Needs Info` scenarios.
- Use the **Complaints** tab to search/track existing or newly submitted simulated complaints.
- Use the **States** tab to inspect all 6 Error & Empty states in one click.
- Use the subtle **Reset Demo** button in the States tab to clear simulated complaints and restore defaults.
