# UPI Resolve — Product Management Case Study
### Redesigning the Payment Issue Resolution Experience for Indian UPI Users

> **Portfolio Disclaimer:** *UPI Resolve* is a conceptual Product Management case study and clickable front-end prototype created for a PM internship portfolio. It is **not** a live banking application and is **not** integrated with NPCI, RBI, banks, or any existing UPI app. Personas, pain-point rankings, and research notes are **hypotheses pending real user validation**. No fabricated user counts, interviews, or business metrics are claimed.  
> **Official Sources Checked:** December 29, 2026 (`RBI/2019-20/67`, NPCI UDIR/DRM, Google Pay / PhonePe / Paytm public help docs).

---

## Executive Summary

When a UPI payment gets stuck between a bank debit SMS and a `Pending` or `Failed` screen, users face intense anxiety: *Did my money leave? Should I pay again? Should I wait or file a complaint?* **UPI Resolve** is a ~2-hour scoped MVP UX redesign that replaces ambiguity with calm, transparent, plain-language resolution across 6 mobile screens: separating *Payment Status* from *Bank Debit Status*, warning against accidental double payments, explaining verified RBI turnaround rules honestly, preventing duplicate complaints, and providing clear complaint tracking and error states.

**Core Artifacts Included:**
- [Phase 1: Product Foundation & Research Plan](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md)
- [Phase 2: PRD & MoSCoW Prioritization](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md)
- [Phase 3a: 5 Mermaid User Flows](file:///d:/UPI%20Resolve/UPI_Resolve_User_Flows.md)
- [Phase 3b: UX Specification, Design System & Copy](file:///d:/UPI%20Resolve/UPI_Resolve_UX_Specification.md)
- [Interactive Clickable Prototype (HTML)](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html)
- [Phase 4: Competitive Analysis, Metrics, Edge Cases & Roadmap](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Analysis.md)
- [Excel Metrics & Scoring Workbook (.xlsx)](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Metrics.xlsx)
- [Portfolio PDF Export](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Case_Study.pdf)
- [Project Completion & Consistency Tracker](file:///d:/UPI%20Resolve/UPI_Resolve_Project_Tracker.md)

---

## Key Product Decisions & Rationale

| Decision Made | Alternative Considered | Rationale |
| :--- | :--- | :--- |
| **No AI Chatbot in MVP** | LLM dispute assistant | Financial disputes demand deterministic, verified accuracy. Probabilistic AI risks hallucinated refund timelines and erodes trust. |
| **Conditional Debit Status** | Always show "Debited" or "Not Debited" | Upstream bank acknowledgments lag during timeouts. Showing *"Could not confirm"* prevents misleading users into paying twice. |
| **No Hard "Retry" on Pending** | Prominent "Pay Again" button | Immediate double-payment risk during high-anxiety counter moments outweighs marginal retry convenience. |
| **RBI TAT as Outer Limits Only** | Promising "Refund in 24–48 hours" | *UPI Resolve* cannot guarantee bank execution. Citing official `RBI/2019-20/67` outer limits (`T+1` P2P / `T+5` P2M) stays legally honest. |
| **Pre-Submit Confirmation Modal** | 1-tap instant complaint submit | Users frequently pick the wrong similar-amount transaction. A quick review screen prevents wasted bank/ops investigations. |

---

## 1. Project Overview
- **Product:** UPI Resolve (Conceptual Fintech Mobile UX)
- **Role:** Product Manager, UX Researcher (Plan), Product Designer, Business Analyst
- **Scope:** Mobile-first clickable prototype (~2 hrs hands-on MVP execution), complete PM documentation suite
- **Constraint:** No full-stack backend, no live payment rails, no AI gimmick

## 2. Problem Statement
When an Indian UPI user sends money, receives a bank debit SMS, and hears the recipient say *"not received"* while the app shows `Pending` or `Failed`, they lack clear visibility into where their money is. This drives fear of paying twice, confusion about whether to wait or raise a complaint, hard-to-find transaction-specific support, and opaque post-complaint tracking.

## 3. Why This Problem Matters
Failed or delayed digital payments strike at the exact moment trust matters most—often at a shop counter, rent deadline, or family transfer. Resolving ambiguity protects users from accidental double payments and helps PSPs/banks reduce avoidable "Where is my money?" support volume and duplicate tickets. *(No fabricated loss/ROI figures claimed.)*

## 4. Target Users
- **Primary:** Everyday Indian UPI users (ages 18–45, P2P & P2M daily payments).
- **Secondary:** Occasional / low-confidence digital payers (ages 45–65+) who depend on SMS alerts and jargon-free visual clarity.
- **Out of Scope (MVP):** Small merchants needing B2B settlement/reconciliation dashboards.

## 5. Research Approach *(Status: `Needs Validation`)*
A lightweight **15–20 minute per-user research plan** ready for 3–5 moderated interviews (5-min past incident recall using 5 non-leading questions → 10-min prototype think-aloud walkthrough → 3–5 min comprehension/confidence debrief). Includes a reusable note template and a explicit list of decisions that would change based on findings (e.g., warning strength, Hindi localization priority, complaint entry timing). **Zero interviews are fabricated.**

## 6. User Personas *(Hypotheses)*
Three composite hypothesis personas anchor UX decisions:
- **Aarav (21, Student):** Needs a 10-second answer at a crowded canteen counter to avoid double-paying.
- **Priya (29, Salaried Professional):** Needs filterable history, pre-filled complaints, and a glanceable ticket tracker.
- **Rajesh (56, Parent / Tier-2 City):** Needs high contrast, zero banking acronyms, and clear bank/helpline escalation cues.

## 7. Existing User Journey *(Hypothesis)*
`Payment Attempt` → `Ambiguity Hits (Debit SMS vs Pending/Failed)` → `Diagnosis Attempt (Jargon & IDs)` → `Decision & Action (Pay again vs Wait vs Help)` → `Waiting & Uncertainty (1–5 days)` → `Resolution / Escalation`. Full stage-by-stage table in [UPI_Resolve_Product_Foundation.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md).

## 8. Pain Points *(Prioritized Hypotheses)*
1. **P1:** Uncertainty about whether money actually left the bank.
2. **P2:** Fear of paying twice during a stuck payment.
3. **P3:** Confusion over whether to wait or raise a complaint now.
4. **P4:** Difficulty understanding status terms and jargon (`UTR`, `RRN`, `processing`).
5. **P5:** Lack of transparency once a complaint is submitted.
6. **P6:** Difficulty locating transaction-specific customer support.

## 9. Product Hypothesis
Plain-language status breakdowns + conditional debit visibility + explicit *"Wait vs. Raise Complaint"* guidance + trackable non-duplicate complaints will increase comprehension speed, lower accidental double-payment risk, and improve user confidence without driving premature duplicate tickets.

## 10. Proposed Solution
A 6-screen mobile-first resolution experience built around calm typography, color+icon+text accessibility, verified official RBI/NPCI references, a guarded complaint workflow with simulated reference numbers (`UPI-RES-2026-XXXX`), and honest handling of missing or unavailable data.

## 11. Product Goals and Non-Goals
- **Goals:** Status clarity · Double-payment prevention · Guided wait-vs-complain decisions · Transparent complaint tracking · Graceful error/empty states.
- **Non-Goals:** AI chatbot · Live banking/NPCI integration · Guaranteed refund timestamps · Merchant dashboard · Fraud investigation backend.

## 12. PRD Summary
Full PRD in [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) containing product overview, 10 user stories with acceptance criteria (`US-01`–`US-10`), 13 functional requirements (`FR-01`–`FR-13`), 7 NFR categories (security, privacy, accessibility, reliability, performance, usability, clear financial communication), constraints, dependencies, and risks.

## 13. Feature Prioritization (MoSCoW)
- **Must Have (MVP):** History + Search/Filter · Details + Conditional Debit Status · Double-Pay Warning · Resolution Guidance · Complaint Form + Confirmation + Ref # · Duplicate Guard · Complaint Tracking · All 6 Error/Empty States.
- **Should Have:** Copyable UTR/Escalation Checklist · Ref # Lookup Search · Reviewer Error-State Preview Switcher.
- **Could Have (Phase 2):** Regional Languages · Downloadable Summary Receipt · Live Bank Downtime Banner.
- **Won't Have (MVP):** Live NPCI/UDIR APIs · AI Chatbot · Payment/Refund Processing · Merchant Reconciliation Dashboard.

## 14. User Stories
All 10 user stories (`US-01` through `US-10`) follow `As a / I want / So that` with verifiable acceptance criteria in [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md).

## 15. User Flow Diagrams
All 5 Mermaid `flowchart TD` diagrams—(1) Pending, (2) Failed, (3) Raise Complaint, (4) Track Complaint, (5) Insufficient Info → Support—are documented with actions, system responses, decisions, error states, exits, and outcomes in [UPI_Resolve_User_Flows.md](file:///d:/UPI%20Resolve/UPI_Resolve_User_Flows.md).

## 16. Wireframes
Mobile-first ASCII structural wireframes and layout hierarchy for Screens 1–6 (History, Details, Resolution Guidance, Raise a Complaint, Complaint Tracking, Error & Empty States) live in [UPI_Resolve_UX_Specification.md](file:///d:/UPI%20Resolve/UPI_Resolve_UX_Specification.md).

## 17. UI Design & Clickable Prototype
Modern, calm fintech design system (`#F8FAFC` canvas, `#0F172A` navy text, `#2563EB` primary blue, green/amber/red/indigo semantic badges with icons + text, `en-IN` INR currency formatting, ≥44px tap targets). Fully clickable, self-contained HTML prototype: [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html) (desktop quick-jump sidebar + mobile frame, simulated local complaint persistence).

## 18. MVP Scope
Strictly scoped to validate core resolution comprehension and complaint flow ergonomics without backend dependencies—achievable in ~2 hours of focused hands-on work.

## 19. Edge Cases & Risks
12 edge cases documented (debited/not received, stuck pending, failed+debited, load error, duplicate submit, wrong txn selected, forgotten open ticket, missing UTR, outdated RBI copy, bad ref # lookup, suspected fraud `1930` escalation, mid-form failure) alongside risks in [UPI_Resolve_Product_Analysis.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Analysis.md).

## 20. Success Metrics
- **North Star:** *Unresolved-Issue Clarity & Safe Resolution Rate (UICSR)* — ties understanding directly to safe behavior (safe wait or valid first-time complaint).
- **Primary (5):** Self-Service Resolution Rate · Time to Understand Status · Support Contact Rate · Repeat Complaint Rate · User Confidence Score.
- **Guardrails (5):** Incorrect Guidance Rate · Complaint Submit Failure Rate · Duplicate Tickets Created · Form Abandonment Rate · Security/Privacy Incidents (target 0).
- Interactive formula sheet (with clearly labeled illustrative data): [UPI_Resolve_Product_Metrics.xlsx](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Metrics.xlsx).

## 21. Competitive Analysis
Compares publicly documented support flows of **Google Pay India**, **PhonePe**, and **Paytm** (checked 2026-12-29) across status visibility, help access, complaint tracking, and resolution guidance—marking unverified UI details explicitly and citing official help sources.

## 22. Product Roadmap
- **Phase 1 (MVP — Prototyped):** Core 6-screen issue resolution UX with simulated data.
- **Phase 2 (Post-Validation):** Regional languages, downloadable complaint receipt, bank downtime alerts, proactive milestone notifications.
- **Phase 3 (Partner Scale):** Live NPCI UDIR & PSP APIs, SLA breach escalation packets, cross-channel deduplication, merchant dashboard.

## 23. Limitations
- Zero live user interviews completed yet (`Needs Validation`).
- Simulated transaction records & local-only complaint creation (`localStorage`).
- No live bank debit confirmation, PSP/UDIR status feed, or regulatory legal sign-off.
- Competitive analysis reflects public documentation rather than a full instrumented benchmark of every live app build.

## 24. Future Improvements
Conduct 3–5 real usability sessions, refine debit-status wording and complaint entry timing based on findings, test Hindi/regional copy with Tier-2/3 users, and map API contracts for UDIR `CheckTxn` / `Complaint` flows.

## 25. Key Learnings
1. **Honesty is a UX feature in fintech:** Saying *"Could not confirm debit"* protects users far better than guessing.
2. **Restraint sharpens PM thinking:** Deliberately cutting AI chatbots and live integrations kept the MVP focused on solving P1–P3 pain points deeply.
3. **Consistency builds credibility:** Tracing every pain point → PRD requirement → user story → flow → prototype screen → metric ensures zero disconnected features.

---

## Career & Portfolio Extras

### Resume-Ready Project Description (Copy-Paste)
> **UPI Resolve — Fintech Payment Issue Resolution Case Study** *(Conceptual Product & Prototype)*  
> - Designed an end-to-end mobile UX case study addressing unclear `Pending`/`Failed` UPI payment states, double-payment risk, and fragmented complaint tracking, grounded in official RBI TAT (`RBI/2019-20/67`) and NPCI UDIR guidelines.  
> - Authored a full PRD (10 user stories, acceptance criteria, 13 FRs, NFRs), MoSCoW prioritization matrix, 5 Mermaid user flows, 12 edge-case mitigations, a 3-phase roadmap, and a North Star + 10-KPI metrics framework (Excel workbook).  
> - Built a self-contained, accessible, clickable 6-screen HTML mobile prototype featuring conditional debit transparency, duplicate complaint prevention, confirmation modals, and all 6 error/empty states.

### 2-Minute Interview Pitch
> *"Every Indian UPI user has felt that spike of panic when money gets debited, the shopkeeper says they didn't get it, and the app just says Pending or Failed. I built **UPI Resolve**, a conceptual PM case study exploring how to make that moment calm and actionable without adding gimmicks like AI chatbots. I started by grounding the problem in verified RBI turnaround rules (`T+1` P2P, `T+5` P2M outer limits) and NPCI's UDIR process, separated what's officially mandated from what's app UX, and prioritized 6 pain-point hypotheses. From there, I wrote a concise PRD with 10 user stories, mapped 5 core user flows—including a missing-info fallback—designed and coded a clickable 6-screen mobile prototype with duplicate-complaint prevention and WCAG-conscious badges, and defined a North Star metric tying clarity directly to safe user behavior rather than hiding the support button. I also kept my research strictly labeled as hypotheses with a ready-to-run 20-minute interview script instead of fabricating findings."*

### 8-Slide Portfolio Presentation Outline
1. **Title & Disclaimer:** UPI Resolve — Calm Payment Issue Resolution (Conceptual Case Study).
2. **The Moment of Doubt:** Bank debit SMS vs. `Pending`/`Failed` + why it matters.
3. **Research Plan & Hypotheses:** 3 hypothesis personas, prioritized P1–P6 pain points, 20-min validation plan.
4. **Key Product Decisions:** Why no AI chatbot, why conditional debit status, official RBI vs. UX boundary.
5. **MVP Prioritization & Flows:** MoSCoW scoring + Flow 1 (`Pending`) & Flow 3 (`Raise Complaint` + Duplicate Guard).
6. **Live Prototype Demo:** Walk through Screens 1–6 (History → Details → Guidance → Complaint → Tracker → Error States).
7. **Metrics, Guardrails & Edge Cases:** UICSR North Star, Incorrect Guidance guardrail, top 4 high-severity edge cases.
8. **Roadmap & Learnings:** Phase 1 → 2 → 3 evolution, honest limitations, and next validation steps.
