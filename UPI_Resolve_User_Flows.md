# UPI Resolve — User Flows

> Aligned with [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) (`US-01`–`US-10`, `FR-01`–`FR-13`) and the clickable prototype [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html).  
> Regulatory copy updated for **RBI (Digital Payments – Customer Protection) Directions, 2026** (`RBI/DPSS/2026-27/484`, 24 Dec 2026).

---

## Flow 1: Checking a Pending Transaction
*Covers `US-01`, `US-02`, `US-03`, `US-04` · Screens 1 → 2 → 3*

```mermaid
flowchart TD
    A["Start: User opens History (Screen 1)"] --> B["Optional: Search or tap Pending chip"]
    B --> C["User taps Pending transaction"]
    C --> D{"Did details load?"}
    D -- "No" --> E["Error: Unable to load details + Retry"]
    E -->|"Tap Retry"| D
    E -->|"Back"| A
    D -- "Yes" --> F["Screen 2: Payment Status = Pending"]
    F --> G{"Is bank debit status confirmed?"}
    G -- "Yes (Debited)" --> H["Show Debit = Debited + Wait warning banner"]
    G -- "No / Unknown" --> I["Show Could not confirm debit + Wait warning"]
    H --> J["User taps Get Help"]
    I --> J
    J --> K["Screen 3: Plain-language guidance + RBI Directions (2026)"]
    K --> L{"Wait or escalate?"}
    L -- "Wait" --> M["Exit: User avoids paying twice & checks later"]
    L -- "Escalate" --> N["Flow 3 (Raise Complaint) or Bank/MyUPI Checklist"]
```

- **User action:** Finds the pending payment, opens details, checks debit line, opens guidance.
- **System response:** Splits Payment Status from Bank Debit Status, shows the *"Wait before paying again"* banner, hides any premature retry button, and explains what to expect without guaranteeing a date.
- **Decisions:** Details loaded? Debit confirmed? Wait vs. escalate?
- **Error state:** Temporary load failure (retryable without losing place) or unconfirmed debit status disclosed honestly.
- **Exit / outcome:** User leaves knowing whether money likely left and avoids paying twice.

---

## Flow 2: Checking a Failed Transaction
*Covers `US-02`, `US-03`, `US-04`, `US-06` · Screens 1 → 2 → 3 → (4 or 5)*

```mermaid
flowchart TD
    A["Start: User opens Failed transaction (Screen 1)"] --> B{"Was money debited?"}
    B -- "No (Not debited)" --> C["Screen 2: Failed + Not debited"]
    C --> D["Screen 3: Quick SMS check, then safe to retry"]
    D --> E["Exit: User can retry safely"]
    B -- "Yes (Debited)" --> F["Screen 2: Failed + Debited + Wait warning"]
    F --> G["User taps Get Help"]
    G --> H["Screen 3: Auto-reversal guide + RBI T+1 P2P / T+5 P2M"]
    H --> I{"Open complaint already exists?"}
    I -- "Yes" --> J["Show existing Ref # + Track Complaint (Flow 4)"]
    I -- "No" --> K{"Wait or raise complaint?"}
    K -- "Wait" --> L["Exit: Monitor bank statement for reversal"]
    K -- "Complain" --> M["Flow 3 (Screen 4)"]
```

- **User action:** Opens a failed payment to see whether money left and what to do next.
- **System response:** Gives completely different advice depending on debit status—safe to retry when not debited, monitor/auto-reversal guidance when debited.
- **Decisions:** Debited or not? Already has open ticket? Wait or complain?
- **Error state:** If debit status is missing, falls back to *Needs Info* (Flow 5) instead of assuming "Not debited".
- **Exit / outcome:** User knows immediately whether a refund applies or retrying is safe.

---

## Flow 3: Raising a Complaint & Getting a Reference Number
*Covers `US-05`, `US-06`, `US-07` · Screens 2/3 → 4 → 5*

```mermaid
flowchart TD
    A["Start: User taps Raise a Complaint"] --> B{"Open ticket already exists for Txn ID?"}
    B -- "Yes" --> C["Blocked: Duplicate Complaint Prevented"]
    C --> D["Show existing Ref # + Track Existing (Flow 4)"]
    B -- "No" --> E["Screen 4: Form (Pre-linked Txn, Category, SMS check, Description)"]
    E --> F["User picks category & writes note"]
    F --> G{"Description >= 10 chars?"}
    G -- "No" --> H["Inline validation error"]
    H --> F
    G -- "Yes" --> I["Confirmation Modal: Verify Amount, Payee, Date, Txn ID"]
    I --> J{"Confirm or edit?"}
    J -- "Edit / Esc" --> E
    J -- "Confirm & Submit" --> K{"Simulated submit succeeds?"}
    K -- "No" --> L["Inline error; form text kept intact"]
    L --> I
    K -- "Yes" --> M["Success: Simulated Ref # (UPI-RES-2026-XXXX)"]
    M --> N["Track Complaint (Flow 4) or Back to History"]
```

- **User action:** Opens form, verifies linked transaction (can switch if wrong), enters description, checks review modal, submits.
- **System response:** Blocks duplicate tickets up front, validates inline, catches wrong-transaction errors via modal, generates simulated reference #, saves to browser `localStorage`.
- **Decisions:** Duplicate ticket? Valid form? Confirmed in modal? Submit succeeds?
- **Error states:** Duplicate blocked, description too short, simulated network/submit error without wiping user input.
- **Exit / outcome:** User gets a copyable reference number clearly tagged as a prototype simulation.

---

## Flow 4: Tracking an Existing Complaint
*Covers `US-07`, `US-09` · Bottom Nav / Screen 4 → Screen 5*

```mermaid
flowchart TD
    A["Start: User opens Complaints tab or taps Track"] --> B["Screen 5: Complaint list + Ref # search"]
    B --> C{"Matches found?"}
    C -- "No" --> D["Error: Complaint not found + Show All button"]
    D -->|"Reset"| B
    C -- "Yes" --> E["User taps complaint card"]
    E --> F["Show Ref #, Status, Dates, 4-step timeline & Notes"]
    F --> G{"Need further escalation?"}
    G -- "No" --> H["Exit: User checks back later"]
    G -- "Yes" --> I["Copy Ref & Txn summary for bank / MyUPI / RBI Ombudsman"]
```

- **User action:** Opens Complaints tab, optionally searches a reference number, reads progress timeline and notes.
- **System response:** Shows status badge, timestamps, 4-step timeline, plain resolution notes, and copyable summary for bank follow-up.
- **Error state:** `Complaint Not Found` with format hint (`UPI-RES-2026-XXXX`) and one-tap reset.
- **Exit / outcome:** User knows ticket state without opening another duplicate complaint.

---

## Flow 5: Insufficient Information → Support Path
*Covers `US-08`, `US-09` · Screens 1 → 2 → 6 → Support/Complaint*

```mermaid
flowchart TD
    A["Start: User opens Needs Info record or searches missing ID"] --> B{"Record found?"}
    B -- "No" --> C["Error: Transaction not found + SMS tips"]
    C --> D["Clear search & return to History"]
    B -- "Yes (Partial)" --> E["Screen 2: Needs Info status"]
    E --> F["List exact missing fields (UTR, debit status, payee reply)"]
    F --> G["Show bank SMS / statement checklist"]
    G --> H{"Debit confirmed in bank SMS?"}
    H -- "Not yet" --> I["Exit: Check bank SMS / app first"]
    H -- "Yes" --> J["Submit Manual Inquiry (Screen 4, flagged incomplete)"]
```

- **User action:** Looks up a payment that has missing fields or doesn't appear in search.
- **System response:** Refuses to guess missing data; clearly states what's missing and what to check in the bank app/SMS before contacting support.
- **Error states:** Transaction Not Found; Missing Information.
- **Exit / outcome:** User avoids blind guesses and brings the right details if escalating.
