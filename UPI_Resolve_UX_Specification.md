# UPI Resolve — UX Specification & Wireframes

> Companion to [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) and [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html).  
> Updated 29 Dec 2026 to match refined prototype icons, restrained visual styling, URL hash links, and `RBI/DPSS/2026-27/484`.

---

## 1. Visual Design System

Intent: calm, everyday Indian fintech UI—readable on a small phone screen at a busy store counter, with zero flashy gradients or noisy cards.

| Token | Hex | Purpose |
| :--- | :--- | :--- |
| `--bg-app` | `#F8FAFC` | Light neutral app canvas |
| `--bg-surface` | `#FFFFFF` | Cards, inputs, header, bottom nav |
| `--text-primary` | `#0F172A` | Dark navy headings, amounts, body |
| `--text-secondary` | `#475569` | Labels, timestamps, supporting text |
| `--border` | `#E2E8F0` | Subtle 1px dividers |
| `--accent` | `#1D4ED8` | Primary fintech blue (AA contrast with white text) |
| `--success-fg / bg` | `#166534 / #DCFCE7` | Completed / safe-to-retry notices |
| `--pending-fg / bg` | `#92400E / #FEF3C7` | Pending badges & *"Wait before paying again"* warning |
| `--failed-fg / bg` | `#991B1B / #FEE2E2` | Failed badges & form validation errors |
| `--info-fg / bg` | `#3730A3 / #E0E7FF` | Needs Info state & official regulatory notes |

- **Typography:** System sans-serif stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) with `font-variant-numeric: tabular-nums` on every INR amount, date, Transaction ID, and UTR.
- **Currency:** `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })` (e.g., `₹1,450.00`, `₹3,200.00`).
- **Iconography:** Simple, uniform inline SVG stroke icons (no mixed OS emojis inside the mobile frame).
- **Spacing & Targets:** 4px grid; cards `12px` radius; buttons `10px` radius; minimum `44px` tap target height for interactive controls.
- **Accessibility:** Colour is never the only cue (every badge pairs icon + text + colour); visible `:focus-visible` outlines; Escape closes modals and restores focus; semantic `<header>`, `<main>`, `<nav>`, `role="alert"`, `role="dialog"`.

---

## 2. Screen Wireframes & Copy

### Screen 1: Transaction History (`#history`)
```text
+--------------------------------------+
| Payment History               [Demo] |
| UPI Resolve · Tap a payment for help |
+--------------------------------------+
| [ Search name, UPI ID, or Txn ID  ]  |
| [All] [Pending] [Failed] [Needs Info]|
+--------------------------------------+
| Recent (6)                           |
| +----------------------------------+ |
| | FM  FreshMart Groceries  ₹1,450  | |
| |     29 Dec, 9:12 PM · Merchant   | |
| |     [Pending]  Debit confirmed   | |
| +----------------------------------+ |
| | RV  Rohan Verma          ₹2,500  | |
| |     29 Dec, 6:40 PM · Person     | |
| |     [Failed]   Debit confirmed   | |
| +----------------------------------+ |
+--------------------------------------+
|   History    Complaints    States    |
+--------------------------------------+
```
- **Copy note:** Uses plain words (*Merchant* / *Person* with `P2M`/`P2P` in details) and marks open tickets with a subtle `Ticket open` pill.

### Screen 2: Transaction Details (`#details:<txnId>`)
- Hero amount + recipient + UPI ID + payment type (`Merchant Payment · P2M` or `Person-to-Person · P2P`).
- Conditional warning banner on `Pending` or `Failed (Debited)`:  
  **`Wait before paying again`** — *"Your bank record shows this amount was debited. Paying again now could charge you twice."*
- Payment Breakdown rows: `Payment status`, `Bank debit status` (only confirmed wording when data supports it, otherwise *"Could not confirm — check bank SMS or statement"*), `Bank account` (masked), `Date & time`, `Transaction ID` (`Copy`), `UTR / 12-digit Ref` (`Copy` or `Unavailable`).
- Primary button: **`Get Help`**. Secondary button: **`Raise a Complaint`** (swaps to **`Track Existing Complaint`** when an open ticket exists).

### Screen 3: Resolution Guidance (`#guidance:<txnId>`)
Four direct blocks:
1. **What this status means** — 1–2 plain sentences tailored to the exact scenario.
2. **What to do next** — 2–3 short numbered actions.
3. **Do you need to act right now?** — clear highlight (`Wait & monitor`, `Safe to retry`, `Check bank SMS first`, or `Verify with receiver`).
4. **Official RBI rules (when relevant)** — cites **RBI (Digital Payments – Customer Protection) Directions, 2026** (`RBI/DPSS/2026-27/484`, dated 24 December 2026; consolidates earlier TAT rules including `RBI/2019-20/67`): **T+1 calendar day** outer limit for failed P2P and **T+5 calendar days** outer limit for failed P2M, with **₹100/day** *suo motu* compensation for delays beyond TAT. Explicitly notes these are *outer limits for banks, not refund guarantees from this prototype*.
- Collapsible **Bank, NPCI & RBI escalation steps**: app first → bank with Txn ID & UTR → NPCI **MyUPI** / Dispute Redressal Mechanism (`npci.org.in`) → **RBI Integrated Ombudsman** (`cms.rbi.org.in`) after 30 days → **1930 / `cybercrime.gov.in`** *for suspected fraud only*.
- Buttons: `Raise a Complaint` (or `Submit Manual Inquiry` / `Track Existing Complaint`) + `Copy summary for bank`.

### Screen 4: Raise a Complaint (`#complaint:<txnId>`)
- Short notice banner: simulated local complaint only.
- Selected transaction summary with `Change` button (opens transaction picker modal).
- Issue category select, *"My bank SMS confirms debit"* checkbox, description textarea (min 10 chars, inline validation, explicit reminder **not** to enter UPI PIN/OTP/password).
- **Confirmation modal** before submission showing Recipient, Amount, Date, Txn ID, Category — reduces wrong-transaction mistakes.
- **Success screen** with copyable simulated Reference # (`UPI-RES-2026-XXXX`) and `Track This Complaint` / `Back to History`.

### Screen 5: Complaint Tracking (`#complaints` & `#complaint_detail:<ref>`)
- Search box (`Search Ref #, payee, or Txn ID`).
- Detail view: status badge + `Simulated` tag, copyable Reference #, linked transaction details, submitted & last-updated timestamps, 4-step vertical timeline (`Submitted`, `Under Review`, `Bank / PSP Reconciliation`, `Resolved`), plain-language resolution notes, user's own note, `Copy details for bank`, and `View Linked Transaction`.

### Screen 6: Error & Empty States (`#states` & `#error:<key>`)
All 6 states use the same calm structure: simple icon, clear headline, 1–2 sentence explanation, and a direct recovery button.

| State | Headline | Recovery Action |
| :--- | :--- | :--- |
| Transaction not found | `We couldn't find this transaction` | `Clear search & filters` / `Back to history` |
| Complaint not found | `No complaint matches this reference` | `Show all complaints` |
| Unable to load details | `Couldn't load transaction details` | `Retry` (reassures user money is unaffected by screen error) |
| Duplicate complaint blocked | `A complaint is already open` | `Track existing complaint` |
| Missing / insufficient info | `Some transaction details are unavailable` | Bank SMS/UTR checklist + `Open partial record` |
| No transaction history | `No transactions to show yet` | `Restore demo data` |

---

## 3. Running & Deep-Linking the Prototype
Open [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html) directly in any browser (no server needed). Useful hash URLs:
- `#history` — Transaction list
- `#details:TXN26122901` — Pending (debited)
- `#details:TXN26122902` — Failed (debited)
- `#details:TXN26122803` — Needs Info (missing UTR)
- `#details:TXN26122705` — Failed (not debited)
- `#guidance:TXN26122901` — Resolution guidance
- `#complaints` — Complaint tracker
- `#complaint_detail:UPI-RES-2026-1042` — Open sample complaint
- `#states` — All 6 error & empty states + simulated error toggle + reset button
