# UPI Resolve — Project Tracker & Revision QA Log

> **Last updated:** 29 December 2026  
> **Revision:** v2 (Humanisation, Regulatory Accuracy Update & Visual Polish; v1 backed up in `_backup_v1/`)  
> **Statuses:** `Not Started` | `In Progress` | `Completed` | `Needs Validation`

---

## 1. Deliverables Status

| File | What Changed in v2 | Status |
| :--- | :--- | :---: |
| [README.md](file:///d:/UPI%20Resolve/README.md) | **New:** GitHub-ready overview with screenshots, local run steps, decisions, sources, limitations | `Completed` |
| [UPI_Resolve_Product_Foundation.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Foundation.md) | Updated to `RBI/DPSS/2026-27/484` (24 Dec 2026) + NPCI `MyUPI`; removed buzzwords & overly formal tone | `Needs Validation` *(interviews pending)* |
| [UPI_Resolve_PRD.md](file:///d:/UPI%20Resolve/UPI_Resolve_PRD.md) | Humanised prose, synced `RBI/DPSS/2026-27/484` & `MyUPI`, kept 10 testable user stories & MoSCoW | `Completed` |
| [UPI_Resolve_User_Flows.md](file:///d:/UPI%20Resolve/UPI_Resolve_User_Flows.md) | Updated copy & regulatory citations; kept all 5 Mermaid `flowchart TD` diagrams | `Completed` |
| [UPI_Resolve_UX_Specification.md](file:///d:/UPI%20Resolve/UPI_Resolve_UX_Specification.md) | Synced SVG icon style, plain copy, URL hash links, `RBI/DPSS/2026-27/484`, and `MyUPI` | `Completed` |
| [UPI_Resolve_Prototype.html](file:///d:/UPI%20Resolve/UPI_Resolve_Prototype.html) | Replaced emojis w/ inline SVGs, restrained styling, hash routing + `?embed=1`, Escape modal close, fixed `.chips` flex-shrink bug caught in screenshot review | `Completed` |
| [screenshots/](file:///d:/UPI%20Resolve/screenshots/) | **New:** 5 real mobile screenshots rendered via headless Edge & visually checked | `Completed` |
| [UPI_Resolve_Product_Analysis.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Analysis.md) | Added **NPCI MyUPI** benchmark; replaced composite `UICSR` w/ **Self-Service Clarity Rate**; expanded all metrics to 9 fields; added Sources & References | `Completed` |
| [UPI_Resolve_Product_Metrics.xlsx](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Metrics.xlsx) | Rebuilt aligned with v2 metrics & `RBI/DPSS/2026-27/484`; XML validated | `Completed` |
| [UPI_Resolve_Product_Case_Study.md](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Case_Study.md) | Rewritten in direct student voice with embedded screenshots, honest trade-offs & sources | `Completed` |
| [UPI_Resolve_Product_Case_Study.pdf](file:///d:/UPI%20Resolve/UPI_Resolve_Product_Case_Study.pdf) | Re-rendered 3-page PDF embedding real prototype screenshots; visually inspected | `Completed` |
| [UPI_Resolve_Interview_Prep.md](file:///d:/UPI%20Resolve/UPI_Resolve_Interview_Prep.md) | **New:** 90-second conversational pitch + 8 project-specific interview Q&As | `Completed` |

---

## 2. Actual Checks Performed (Honest Log)

- **Regulatory check:** Verified `RBI/DPSS/2026-27/484` (24 Dec 2026) and NPCI `MyUPI` / `CRN` via official `rbi.org.in` and `npci.org.in` search results on 29 Dec 2026.
- **Prototype JS syntax:** `node --check` passed on extracted `<script>` block (zero syntax errors).
- **Prototype visual render:** Captured and visually inspected 5 screenshots via headless Edge (`01-history` through `05-states`). Caught and fixed flex-shrinking filter chips on `History`.
- **Excel XML integrity:** Validated every XML part inside `UPI_Resolve_Product_Metrics.xlsx` with Python `ElementTree`.
- **PDF visual inspection:** Visually inspected final 3-page PDF after rendering.
- **Tests NOT performed:**
  - Opening `.xlsx` in Microsoft Excel / Google Sheets UI to confirm visual wrap/column heights.
  - Full interactive manual click-through of form submit + reload persistence inside a live desktop browser window.
  - Rendering Mermaid diagrams inside GitHub/Notion/`mermaid.live`.
  - Screen-reader (NVDA/TalkBack) testing.
  - Real user interviews (3–5 participants still pending).
  - Direct hands-on benchmarking of live Google Pay, PhonePe, Paytm, and MyUPI mobile builds.
