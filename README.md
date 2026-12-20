# Gym Membership & Operations – Excel Dashboard

## About the Project
I built this project to practice cleaning messy real-world operational records in **Microsoft Excel** and turning them into an interactive dashboard for day-to-day business tracking.

The workbook is based on gym admission and personal training logs collected across multiple months in 2026 (January–August and November 2026). Each month was originally tracked in a separate sheet with extra expense/target sections mixed in, typos, and inconsistent date formats.

Before publishing on GitHub, I removed all customer names (`Member_0001`–`Member_1169` anonymised IDs), deleted all phone numbers, and masked exact rupee figures so only operational counts, percentages, and status metrics are shared publicly (with permission to publish the anonymised dataset).

![Gym Operations Excel Dashboard](screenshots/dashboard.png)

---

## Project Overview
- **Tool Used:** Microsoft Excel (`gym_analytics_dashboard.xlsx`)
- **Dataset Size:** `1,444` cleaned transactions (`1,169` unique anonymised members)
- **Time Period:** January–August and November 2026

---

## What's Inside the Workbook
1. **`Dashboard`** — Overview with KPI cards, 4 PivotCharts, and 4 interactive slicers (**Month**, **Category**, **Transaction Type**, **Status**) so a manager can slice monthly volume, popular plans, trainer attribution, and payment modes in one click.
2. **`Pivot_Analysis`** — Underlying PivotTables summarizing monthly admissions, membership plans (`SCHEME`), trainer/referral breakdown (`REFERENCE`), payment mode `%`, and active/expired/dues counts.
3. **`Master_Data`** — Combined Excel Table (`Gym_Master_Table`) with live `STATUS` (`Active` / `Expired` / `No End Date`) formulas and conditional formatting highlighting expired memberships and `Pending Dues` accounts.

![Pivot Analysis Tables](screenshots/pivot_analysis.png)

---

## Data Cleaning Performed
One of the biggest parts of this project was preparing the raw sheets before building any charts:
- **Separated stacked tables:** Each monthly sheet had membership admissions at the top, expenses and monthly coach targets in the middle, and personal training entries at the bottom—I extracted only valid admissions and personal training rows so totals stayed accurate.
- **Fixed inconsistent headers & labels:** Merged `JULY`'s `PACKAGE` header into `SCHEME`, mapped the `SEPTEMBER` tab accurately to `November` (matching its November 2026 dates), and corrected typos like `2 MONTTHS` → `2 MONTHS`, `WITHIN 15 DYAS` → `WITHIN 15 DAYS`, and `YATHI` → `YATHIN`.
- **Standardised dates & categories:** Converted mixed text dates (`DD/MM/YYYY` strings alongside Excel serial dates) into uniform Excel dates and classified rows by `CATEGORY` and `TXN_TYPE` (`New Admission`, `Renewal`, `Balance Settlement`, `Personal Training`, `Upgrade`).
- **Protected privacy:** Deleted `CONTACT NO`, replaced member names with anonymised IDs, replaced referrer phone numbers with `Member Referral`, and excluded financial rupee columns from the public workbook.

---

## Key Findings

| Metric | Finding |
|---|---|
| **Total Transactions** | **1,444** across **1,169** unique anonymised members |
| **Membership Status** | **837** Active · **376** Expired · **231** No End Date |
| **Accounts with Pending Dues** | **137** accounts (`93` Active · `30` Expired · `14` No End Date) |
| **Peak Admission Months** | **January** (`294` transactions) and **August** (`215` transactions) |
| **Most Popular Plans** | **1 Year** (`479`), **1 Month** (`269`), **13 Months** (`230`), **3 Months** (`166`), **6 Months** (`121`) |
| **Payment Mode Split** | **95.3%** Online · **3.0%** Not Specified · **1.2%** Cash · **0.4%** Cash+Online · **0.1%** Card/Bank *(100.0% total)* |

---

## Practical Recommendations
- **Follow Up on Pending Dues:** Prioritize the **30 Expired** and **93 Active** accounts still flagged under `Pending Dues`.
- **Target Expired Members for Renewals:** Reach out to the **376 Expired** memberships with seasonal renewal offers similar to the campaigns that drove January (`294`) and August (`215`) peaks.
- **Add Input Validation:** Use Excel dropdown lists for `SCHEME` and `MODE OF PAYMENT`, plus consistent `DD/MM/YYYY` date formatting, to prevent typos during front-desk entry.
- **Audit Missing End Dates:** Review the **231** rows without end dates (such as day passes and one-off entries) to keep active headcount reporting clean.

---

## Excel Concepts Used
- **Excel Tables & `Master_Data`:** Structured table source (`Gym_Master_Table`) so PivotTables refresh cleanly.
- **PivotTables & PivotCharts:** 6 PivotTables driving monthly, plan, trainer, payment, and status visuals.
- **`GETPIVOTDATA` KPI Cards:** Used `=IFERROR(GETPIVOTDATA(...), 0)` to pull live totals (`Total Transactions`, `Active`, `Expired`, `Pending Dues`) from `Pivot_Analysis` onto `Dashboard` so KPI cards update automatically when slicers are clicked.
- **Conditional Formulas & Formatting:** Used `=IF(N2="","No End Date",IF(N2>=TODAY(),"Active","Expired"))` to compute membership status dynamically and highlighted `Expired` and `Pending Dues` rows.
- **Connected Slicers:** Linked all 4 slicers (`Month`, `Category`, `Transaction Type`, `Status`) across every PivotTable and KPI card.

---

## What I Learned
Working on this project showed me that real-world analytics starts well before building charts—most of the effort goes into spotting misaligned headers, separating mixed tables, fixing manual typos, and validating percentages so every metric reconciles cleanly.
