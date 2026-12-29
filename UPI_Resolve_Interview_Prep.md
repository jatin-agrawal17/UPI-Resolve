# UPI Resolve — Interview Preparation Notes

> Use these as talking points—keep answers conversational and honest about what is conceptual vs. validated.

---

## 90-Second Project Pitch

> "I built a conceptual PM case study called **UPI Resolve** around a frustration almost every Indian UPI user has felt: you get a bank debit SMS, the shopkeeper says they didn't receive the money, and the app just says Pending or Failed.
>
> I wanted to keep the scope realistic—no backend, no AI chatbot—and focus on making those first few minutes clearer. I checked current RBI directions (the December 2026 *Digital Payments – Customer Protection Directions*, which consolidate the older 2019 TAT rules) and NPCI's UDIR and MyUPI docs, then mapped the main pain points, wrote a concise PRD with 10 user stories, drew 5 flows, and built a clickable HTML mobile prototype.
>
> The prototype separates Payment Status from Bank Debit Status—saying *'Could not confirm'* when data is missing—adds a clear *'Wait before paying again'* warning, blocks duplicate complaints, and includes a confirmation modal before submission so people don't report the wrong payment. I also caught a flaw in my own v1 North Star metric and simplified it to a cleaner per-transaction metric. The next step I haven't done yet is running the 20-minute interview script with 3–5 real users to test my wording."

---

## 8 Realistic Interview Questions & Honest Answers

### 1. *"Why didn't you include an AI chatbot?"*
"On money disputes, a slightly wrong or vague answer hurts trust immediately—for example, promising a refund in 24 hours when the RBI outer limit for merchant payments is T+5 calendar days. Plain, fixed rules tied to actual status are safer, easier to review with compliance, and cheaper to build for an MVP."

### 2. *"How is this different from Google Pay, PhonePe, Paytm, or NPCI's MyUPI?"*
"Honestly, it doesn't invent dispute filing or tracking—all four already have that at massive scale, and NPCI's MyUPI even brings history across apps together. Where I focused was specifically the UX clarity right inside the transaction detail moment: separating payment status from debit status, refusing to guess when debit confirmation is missing, placing a clear wait warning above the fold, and citing official RBI outer limits without sounding like a refund promise."

### 3. *"Why did you change your North Star metric from UICSR to Self-Service Clarity Rate?"*
"In my first draft, I added two different things into the same numerator: people who waited safely *and* people who filed a valid first complaint. That blended two opposite outcomes—if the rate went up, you wouldn't know whether clarity improved or more things broke. Splitting it into a clean per-transaction *Self-Service Clarity Rate*, paired with *User Confidence* and *Abandonment* guardrails so you can't game it by hiding the Help button, made way more sense."

### 4. *"What trade-off did the confirmation modal introduce?"*
"It adds one extra tap, which usually increases form abandonment slightly. I still kept it because in a payment app, users often have two similar transactions on the same day—say ₹500 to the same shop or friend. One extra confirmation step is cheaper than investigating the wrong dispute for days."

### 5. *"What happens if the bank hasn't confirmed whether money was debited?"*
"Instead of assuming *Not debited*—which would push someone to pay twice—the UI displays *Could not confirm — check bank SMS or statement* and shows the *Wait* warning. In fintech, admitting you don't know yet is much safer than guessing wrong."

### 6. *"Your research says 'Needs Validation.' What would you test first with real users?"*
"Three things: (1) do people actually notice and trust the *Wait before paying again* banner at a store counter, (2) does the phrase *Could not confirm debit* calm them down or confuse them, and (3) do older users struggle with any remaining words like `UTR` or `P2M`—which would tell me how fast to prioritize Hindi or regional language copy."

### 7. *"What's the single biggest gap in your prototype vs. a real UPI product?"*
"Data truth. My prototype reads static JSON and saves complaints in `localStorage`. In a real app, the hardest engineering and PM problem is reconciling delayed status updates across the remitter bank, NPCI switch, UDIR, and beneficiary bank—plus keeping every line of regulatory wording signed off by compliance."

### 8. *"If you had 2 more weeks, what would you do next?"*
"First, run 5 real usability interviews and fix copy based on what actually confuses people. Second, benchmark the live screens in Google Pay, PhonePe, Paytm, and MyUPI hands-on instead of relying only on public help docs. Third, design a Hindi version and map how real UDIR statuses would translate into plain user-facing timeline steps."
