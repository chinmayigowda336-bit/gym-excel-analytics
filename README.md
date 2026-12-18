# Gym Membership & Operations Excel Dashboard (2026)

Interactive **Microsoft Excel** analytics workbook built from real multi-month gym admission & personal training logs (Jan–Aug & Nov 2026).  
All customer names, phone numbers, and exact rupee revenue figures were removed or anonymized (`Member_0001`–`Member_1169`, `0` PII, financials masked) before publishing.

![Gym Operations Excel Dashboard](screenshots/dashboard.png)

---

## Project Overview

- **File:** [`gym_analytics_dashboard.xlsx`](gym_analytics_dashboard.xlsx)
- **Dataset Size:** `1,444` cleaned transactions (`1,169` unique anonymized members) across 9 monthly tabs
- **Tabs Included:**
  - **`Dashboard`** — Executive KPI cards (`GETPIVOTDATA`), 4 interactive PivotCharts, and 4 connected Slicers (`Month`, `Category`, `Transaction Type`, `Status`)
  - **`Pivot_Analysis`** — PivotTables summarizing monthly admission volume, membership plans, trainer/referral attribution, payment mode `%`, and expiry/dues counts
  - **`Master_Data`** — Combined Excel Table (`Gym_Master_Table`) with live `STATUS` (`Active` / `Expired`) formula and conditional highlighting for expired and unpaid (`Pending Dues`) accounts

---

## Data Cleaning Performed

Before building PivotTables, the raw monthly sheets required several real-world fixes:
1. **Separated stacked tables:** Isolated valid **Membership Admissions** and bottom-block **Personal Training** transactions while excluding mid-sheet `EXPENSES`, `MONTHLY TARGETS`, `ACCOUNT OPENING`, and summary payout rows.
2. **Removed PII & Financials:** Deleted `CONTACT NO`, anonymized customer `NAME` into consistent IDs (`Member_XXXX` / `WalkIn_DayPass`), replaced phone numbers in `REFERENCE` with `Member Referral`, and excluded raw rupee columns for business confidentiality.
3. **Standardized headers & categories:** Merged `JULY`'s `PACKAGE` header into `SCHEME`, labeled the `SEPTEMBER` tab accurately as `November` (matching its November 2026 dates), fixed typos (`2 MONTTHS` → `2 MONTHS`, `WITHIN 15 DYAS` → `WITHIN 15 DAYS`, `YATHI` → `YATHIN`), and parsed mixed text date formats into Excel dates.

---

## Key Operational Findings

| Metric | Result |
|---|---|
| **Total Transactions Analyzed** | **1,444** across **1,169** unique anonymized members |
| **Accounts with Pending Dues** | **137** accounts (`93` Active · `30` Expired · `14` No End Date) |
| **Membership Status** | **837** Active · **376** Expired · **231** No End Date |
| **Peak Admission Months** | **January** (`294` txns) and **August** (`215` txns) |
| **Most Popular Plans (`SCHEME`)** | **1 Year** (`479` txns), **1 Month** (`269`), **13 Months** (`230`), **3 Months** (`165`), **6 Months** (`121`) |
| **Payment Mode Split** | **95.3%** Online (by transactions) · **1.2%** Cash · **0.4%** Cash+Online |

---

## Actionable Recommendations
- **Priority Dues Recovery:** Follow up first on the **30 Expired memberships** and **93 Active accounts** flagged under `Pending Dues`.
- **Renewal Outreach:** Target the **376 Expired memberships** with seasonal renewal campaigns similar to the offers driving January and November peaks.
- **Standardize Data Entry:** Enforce Excel Data Validation dropdowns for `SCHEME`, `MODE OF PAYMENT`, and `DD/MM/YYYY` date formatting to avoid manual typos at admission.
