# UPI Resolve — Phase 3a: Product User Flows

> **Aligned With:** [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) (`US-01` through `US-10`, `FR-01` through `FR-13`)  
> **Note:** All Mermaid diagrams below use standard `flowchart TD` syntax with quoted labels to guarantee clean rendering.

---

## Flow 1: User Opens a Pending Transaction and Understands Its Status
*Maps to: `US-01`, `US-02`, `US-03`, `US-04` | Screens: 1 → 2 → 3*

```mermaid
flowchart TD
    A["Start: User opens Transaction History (Screen 1)"] --> B["Optional: Search or tap Pending filter chip"]
    B --> C["User taps a Pending transaction"]
    C --> D{"Did transaction details load?"}
    D -- "No" --> E["Error State: Unable to load details + Retry CTA"]
    E -->|"Tap Retry"| D
    E -->|"Back to History"| A
    D -- "Yes" --> F["Screen 2: Show Payment Status = Pending"]
    F --> G{"Is Bank Debit Status available?"}
    G -- "Yes (Debited)" --> H["Show Debit Status = Debited + Double-Payment Warning Banner"]
    G -- "No / Unknown" --> I["Show: Could not confirm debit — check bank SMS + Wait Warning"]
    H --> J["User taps Get Help / View Guidance"]
    I --> J
    J --> K["Screen 3: Resolution Guidance (What Pending means, Wait vs Complain, RBI Outer Limits)"]
    K --> L{"User understands & accepts waiting?"}
    L -- "Yes" --> M["Exit: User waits safely without paying twice"]
    L -- "No / Needs escalation" --> N["Route to Flow 3 (Raise Complaint) or Bank Checklist"]
```

| Dimension | Detail |
| :--- | :--- |
| **User Action** | Opens app history, filters or locates the stuck `Pending` payment, opens details, reads warning & guidance. |
| **System Response** | Displays separated *Payment Status* and *Bank Debit Status* (only when confirmed), renders bold `"Wait before paying again"` banner, hides premature "Retry Payment" CTA, presents plain-language guidance with verified RBI context (`T+1` P2P / `T+5` P2M outer limits). |
| **Decision Points** | (1) Did details load? (2) Is bank debit confirmed? (3) Does user feel reassured waiting or need to escalate? |
| **Error States** | Unable to load transaction details (recoverable via `Retry`); unconfirmed debit status disclosed honestly. |
| **Exit Conditions** | User returns to History after deciding to wait, OR proceeds to Raise a Complaint / Bank Escalation Checklist. |
| **Expected User Outcome** | User understands why status is `Pending`, avoids accidental double payment, and knows when to check again. |

---

## Flow 2: User Opens a Failed Transaction and Receives Next-Step Guidance
*Maps to: `US-02`, `US-03`, `US-04`, `US-06` | Screens: 1 → 2 → 3 → (4 or 5)*

```mermaid
flowchart TD
    A["Start: User opens a Failed transaction from History (Screen 1)"] --> B{"Was Bank Debit confirmed?"}
    B -- "No (Not Debited)" --> C["Screen 2: Failed + Not Debited badge"]
    C --> D["Screen 3: Guidance — No money left account; safe to retry or check SMS once"]
    D --> E["Exit: Reassured user can retry payment or close"]
    B -- "Yes (Debited)" --> F["Screen 2: Failed + Money Debited badge + Double-Payment Warning"]
    F --> G["User taps Get Help / What Happens Next"]
    G --> H["Screen 3: Show auto-reversal guidance + RBI Outer Limits (T+1 P2P / T+5 P2M)"]
    H --> I{"Has an open complaint already been raised?"}
    I -- "Yes" --> J["Show Existing Complaint Card + Track Complaint CTA (Flow 4)"]
    I -- "No" --> K{"Does user want to raise a complaint now?"}
    K -- "Wait for auto-reversal" --> L["Exit: User checks bank statement later using Txn ID/UTR"]
    K -- "Raise a Complaint" --> M["Route to Flow 3 (Raise a Complaint, Screen 4)"]
```

| Dimension | Detail |
| :--- | :--- |
| **User Action** | Selects a `Failed` transaction from history and reviews next-step options. |
| **System Response** | Branches guidance cleanly based on whether money actually left the account (`Not Debited` vs. `Debited`). Prevents duplicate complaints if one already exists. |
| **Decision Points** | (1) Confirmed debit vs. no debit? (2) Open complaint already exists? (3) User chooses to wait vs. file complaint? |
| **Error States** | If debit status is unavailable, treat conservatively as `Insufficient Info` (routes to Flow 5) rather than falsely promising "Not Debited". |
| **Exit Conditions** | User safely retries (only when not debited), waits for bank auto-reversal, tracks existing complaint, or files a new complaint. |
| **Expected User Outcome** | Clear differentiation between harmless failures and debited failures needing monitoring or dispute. |

---

## Flow 3: User Raises a Complaint and Receives a Reference Number
*Maps to: `US-05`, `US-06`, `US-07` | Screens: 2/3 → 4 → (5)*

```mermaid
flowchart TD
    A["Start: User taps Raise a Complaint from Screen 2/3 or Complaints Tab"] --> B{"Open complaint already exists for this Txn ID?"}
    B -- "Yes" --> C["Error State: Duplicate Complaint Prevented"]
    C --> D["Show existing Ref # + Tap Track Existing Complaint (Flow 4)"]
    B -- "No" --> E["Screen 4: Complaint Form (Pre-linked Txn Card, Category, Description, SMS Toggle)"]
    E --> F["User selects category & enters issue description"]
    F --> G{"Form valid? (Category chosen & description >= 10 chars)"}
    G -- "No" --> H["Inline validation error highlighting missing field"]
    H --> F
    G -- "Yes" --> I["Confirmation Review Modal (Verify Amount, Recipient, Date, Category)"]
    I --> J{"User action in confirmation?"}
    J -- "Edit / Cancel" --> E
    J -- "Confirm & Submit" --> K{"Simulated submission succeeds?"}
    K -- "No (Simulated error)" --> L["Show inline retry message without clearing form"]
    L --> I
    K -- "Yes" --> M["Success State: Display Simulated Ref # (UPI-RES-2026-XXXX) + Prototype Badge"]
    M --> N["User taps Track Complaint (Flow 4) or Back to History"]
```

| Dimension | Detail |
| :--- | :--- |
| **User Action** | Initiates complaint, confirms transaction details, selects issue category, writes brief description, reviews confirmation summary, submits. |
| **System Response** | Blocks duplicates up front, pre-fills transaction metadata (with option to change transaction), validates inputs inline, shows review modal to prevent wrong-transaction complaints, generates simulated Reference Number (`UPI-RES-2026-XXXX`). |
| **Decision Points** | (1) Active complaint already exists? (2) Form fields valid? (3) User confirms or edits review modal? (4) Submission succeeds? |
| **Error States** | Duplicate complaint prevented; inline validation error; simulated submission failure retaining entered input. |
| **Exit Conditions** | User saves/copies Reference Number and opens Complaint Tracking or returns to History. |
| **Expected User Outcome** | Fast, error-resistant complaint filing with honest prototype labeling and immediate reference ID. |

---

## Flow 4: User Tracks an Existing Complaint
*Maps to: `US-07`, `US-09` | Screens: Nav/4/6 → 5*

```mermaid
flowchart TD
    A["Start: User taps Complaints Tab or Track CTA from Screen 2/4"] --> B["Screen 5: List of Complaints + Search by Ref #"]
    B --> C{"Are there matching complaints?"}
    C -- "No (Empty search or invalid Ref #)" --> D["Error State: Complaint Not Found + Clear Search / Browse History"]
    D -->|"Reset"| B
    C -- "Yes" --> E["User selects a complaint card"]
    E --> F["Detail View: Ref #, Linked Txn, Current Status, Submitted & Last Updated Dates"]
    F --> G["Display Timeline Steps + Plain-Language Resolution Notes + Prototype Notice"]
    G --> H{"Does user need further help?"}
    H -- "No" --> I["Exit: User leaves reassured with current update"]
    H -- "Yes" --> J["Expand Support Options: Copy Details for Bank / NPCI DRM / RBI Ombudsman"]
    J --> K["Exit: User uses verified external escalation path"]
```

| Dimension | Detail |
| :--- | :--- |
| **User Action** | Navigates to Complaints tab or clicks Track from confirmation/duplicate alert; optionally searches by Reference Number; opens complaint details. |
| **System Response** | Renders Reference Number, current status badge, submission/update timestamps, milestone timeline, resolution notes, and support/escalation checklist. |
| **Decision Points** | (1) Complaint exists / matches search? (2) User satisfied or needs external escalation? |
| **Error States** | Complaint Not Found (with guidance to double-check `UPI-RES-YYYY-XXXX` format or return to full list). |
| **Exit Conditions** | User finishes checking status or copies transaction + complaint info for bank/NPCI follow-up. |
| **Expected User Outcome** | Full visibility into what happened after submitting a complaint without re-contacting support. |

---

## Flow 5: Insufficient Transaction Information → Appropriate Support Path
*Maps to: `US-08`, `US-09` | Screens: 1 → 2 → 6 (Missing Info) → Support/Complaint*

```mermaid
flowchart TD
    A["Start: User opens a Needs Info transaction OR searches missing Txn ID"] --> B{"Was any transaction record found?"}
    B -- "No" --> C["Error State: Transaction Not Found (Screen 6) + Tips to check SMS/Bank App"]
    C --> D["CTA: Clear Search or Follow Bank Support Checklist"]
    B -- "Yes (Partial Record)" --> E["Screen 2: Payment Status = Needs Info / Unconfirmed"]
    E --> F["Screen 6/Info Card: Clearly list unavailable fields (e.g., UTR, Debit Status, Payee Confirmation)"]
    F --> G["Provide Bank Verification Checklist (Check SMS, 12-digit UTR, exact timestamp, bank app)"]
    G --> H{"Does user have debit confirmation from Bank SMS?"}
    H -- "Not yet" --> I["Exit: User checks bank SMS/statement first"]
    H -- "Yes, money debited" --> J["User taps Submit Manual Inquiry / Escalate (Screen 4)"]
    J --> K["Screen 4 pre-marks Missing Info note + warns bank verification will be required"]
```

| Dimension | Detail |
| :--- | :--- |
| **User Action** | Attempts to check a payment whose record is incomplete or missing from app history. |
| **System Response** | Honestly discloses which fields are missing instead of showing fabricated values; equips user with an exact checklist of facts to retrieve from bank SMS/statement; offers clear manual inquiry or bank escalation route. |
| **Decision Points** | (1) Record missing vs. partial? (2) Has user verified debit in bank SMS yet? |
| **Error States** | Transaction Not Found; Missing Information (partial record). |
| **Exit Conditions** | User exits to check bank SMS/statement, OR initiates a clearly flagged manual inquiry on Screen 4, OR escalates to their bank. |
| **Expected User Outcome** | Zero dead ends and zero misleading guesses; user leaves knowing the exact details needed to resolve the issue. |
