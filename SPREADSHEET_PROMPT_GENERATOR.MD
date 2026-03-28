# Spreadsheet Prompt Generator
## Budget Tracker: Freelancer & Side Hustle Financial Command Center

---

## CONCEPT OVERVIEW

**Tracker Type:** Freelancer & Side Hustle Financial Command Center  
**Platform:** Google Sheets  
**Target User:** Freelancers, solopreneurs, and side hustlers with variable income from multiple clients/projects  
**Style Inspiration:** Haye Creatives "Ultimate Budget" — clean minimal layout, warm cream background, bold typography, vibrant category color badges

---

## DETAILED GENERATION PROMPT

```
Create a comprehensive Google Sheets budget tracker called "Freelance HQ" for freelancers
and side hustlers. The spreadsheet must include the following sheets and features:

---

### GLOBAL STYLE RULES

- Background color for all sheets: #F7F3ED (warm cream/off-white)
- All data entry areas: white (#FFFFFF) card-style sections with a subtle border (#E8E2D9)
- Primary heading font: Bold, size 32–40, color #1A1A1A (near-black), no fill
- Sub-heading font: Bold, size 14–16, color #1A1A1A
- Body font: Regular, size 11, color #3D3D3D
- Category color palette (used as cell background badges with white text):
  - Income:              #F0B429  (golden yellow)
  - Business Expenses:   #E07B39  (warm orange)
  - Tax Savings:         #3B82F6  (blue)
  - Debts:               #EF4444  (red)
  - Savings/Investments: #10B981  (green)
  - Personal Expenses:   #EC4899  (pink)
- Accent/highlight color: #F0B429 (gold) for key metrics, borders, progress bars
- No heavy gridlines — use white space and subtle card borders to separate sections
- Rounded corners on charts and section containers where possible
- All currency cells formatted as: $ #,##0.00
- All percentage cells formatted as: 0.0%
- Charts: minimal style, no chart borders, legend below, matching color palette above

---

### SHEET 1: DASHBOARD

Title cell A1: "Freelance HQ" — font size 40, bold, color #1A1A1A  
Subtitle: Budget period (e.g., "1 Apr '26 – 30 Jun '26"), size 14, color #888888  

**Section 1 — Top KPI Bar (row 4, spanning full width, 5 cards side by side):**
- Card 1: Total Income (Actual vs Planned) with % achieved
- Card 2: Total Expenses (Actual vs Planned) with % spent
- Card 3: Tax Saved (Actual vs Target) with % saved
- Card 4: Net Profit (Income − All Expenses) highlighted in gold if positive, red if negative
- Card 5: Unpaid Invoices outstanding total, highlighted amber

Each KPI card: white background, thin gold border (#F0B429), bold metric value size 22,
label below in size 10 gray.

**Section 2 — Planned vs. Actual Horizontal Bar Chart:**
Categories: Income | Business Expenses | Tax Savings | Debts | Personal Expenses
Two bars per row: Planned (light shade) vs Actual (solid color from palette)
Show percentage label at end of each bar.

**Section 3 — Left To Spend Donut Chart:**
Center label: Current Available Balance (large, bold)
Outer ring: % of budget period spent (gold used, gray remaining)
Below: "X% of budget used" label

**Section 4 — Rolling 90-Day Balance Line Chart:**
Line chart showing daily projected balance
Dashed line for projected future balance based on planned transactions
Solid line for actual historical balance
X-axis: dates, Y-axis: dollar amounts

**Section 5 — Cash Flow Summary Table:**
Columns: Group | Planned | Actual | Left
Rows: Start Balance | + Income | − Business Expenses | − Tax Savings | − Personal Expenses
       − Debts | = Net Left
Color-code each row label using the category palette.

**Section 6 — Account Balances Table:**
Columns: Account | Start | +/− | Current | Type
Pre-fill example rows: Business Checking | Personal Checking | Tax Savings Account |
                        Emergency Fund | Credit Card #1
Checkbox column to toggle which accounts show in the balance chart.
Highlight current balance in gold if above target, red if below.

**Section 7 — Upcoming Planned Transactions (next 14 days):**
Columns: Date | Description | Category | Amount | Account | Status (Paid/Pending)
Color dot in Status column: green = paid, amber = pending, red = overdue

---

### SHEET 2: INCOME TRACKER

Title: "Income" — size 32, bold
Subtitle: "Track every payment, client, and invoice"

**Section 1 — Income Summary Cards (top row):**
- This Period Income | YTD Income | Avg Monthly Income | Largest Single Payment

**Section 2 — Income Log Table:**
Columns: Date | Client / Source | Project | Invoice # | Amount | Status | Account Deposited | Notes
Status dropdown: Paid | Pending | Overdue | Cancelled
Conditional formatting: Paid = green badge | Pending = amber | Overdue = red | Cancelled = gray
Allow 200 rows.

**Section 3 — Income by Client Bar Chart:**
Horizontal bar chart sorted by total income descending.
Color: golden yellow (#F0B429).

**Section 4 — Monthly Income Trend Line Chart:**
Line per year (current year solid, previous year dashed).
X-axis: Jan–Dec, Y-axis: total monthly income.

---

### SHEET 3: EXPENSES LOG

Title: "Expenses" — size 32, bold

**Section 1 — Expense Summary Cards:**
- Total Business Expenses | Total Personal Expenses | Tax-Deductible Total | Largest Expense Category

**Section 2 — Expenses Log Table:**
Columns: Date | Merchant / Description | Category | Subcategory | Amount | Tax Deductible? |
         Account | Receipt? | Notes
Category dropdown (using palette colors): Business Expenses | Personal Expenses | Subscriptions |
                                           Travel | Equipment | Marketing | Meals | Utilities | Other
Tax Deductible?: Yes/No dropdown — "Yes" highlights row with a subtle green left border.
Allow 500 rows.

**Section 3 — Spending by Category Donut Chart:**
Segments colored by category palette. Legend on right.

**Section 4 — Monthly Spending Trend Stacked Bar Chart:**
Stacked bars by month, each segment = a category, using palette colors.

---

### SHEET 4: TAX TRACKER

Title: "Tax Tracker" — size 32, bold
Subtitle: "Stay ahead of quarterly estimated taxes"

**Section 1 — Tax Settings (user inputs):**
- Self-Employment Tax Rate (default 15.3%)
- Federal Income Tax Rate (user fills)
- State Income Tax Rate (user fills)
- Effective Total Tax Rate (auto-calculated)
- Tax Year Start Date

**Section 2 — Quarterly Estimated Tax Schedule:**
Table: Quarter | Due Date | Estimated Tax Owed | Amount Saved | Amount Paid | Difference
Rows: Q1 (Apr 15) | Q2 (Jun 15) | Q3 (Sep 15) | Q4 (Jan 15)
Conditional formatting: if Amount Saved >= Estimated Tax Owed → green; else → red.

**Section 3 — YTD Tax Savings Progress Bar:**
Horizontal progress bar: Saved so far vs. Total Estimated Tax for the year.
Label: "$X saved of $Y target (Z%)"

**Section 4 — Monthly Tax Contribution Table:**
Columns: Month | Gross Income | Tax Rate Applied | Recommended Set-Aside | Actual Set-Aside | Variance
Auto-calculate Recommended Set-Aside = Gross Income × Effective Total Tax Rate.

---

### SHEET 5: CLIENT & PROJECT TRACKER

Title: "Projects" — size 32, bold

**Section 1 — Active Projects Summary Cards:**
- Active Projects Count | Total Contracted Value | Invoiced To Date | Outstanding Balance

**Section 2 — Project Table:**
Columns: Project Name | Client | Status | Start Date | End Date | Rate Type (Hourly/Fixed) |
         Rate | Est. Hours | Actual Hours | Contracted Value | Invoiced | Paid | Remaining
Status dropdown: Active | On Hold | Completed | Cancelled
Conditional formatting by status: Active = green | On Hold = amber | Completed = blue | Cancelled = gray

**Section 3 — Project Revenue Bar Chart:**
Grouped bars: Contracted vs. Invoiced vs. Paid, per project.
Colors: gray (contracted) | gold (invoiced) | green (paid).

---

### SHEET 6: ANNUAL OVERVIEW

Title: "Annual" — size 32, bold
Subtitle: auto-show current year (e.g., "2026 Overview")

**Section 1 — Annual KPI Cards:**
- Total YTD Income | Total YTD Expenses | Net Profit YTD | Savings Rate % | Best Month | Worst Month

**Section 2 — Monthly Summary Table:**
Columns: Month | Income | Business Exp. | Personal Exp. | Tax Saved | Net Profit | Savings Rate %
Rows: Jan–Dec + Totals row
Conditional formatting on Net Profit: gradient green (high) → red (negative).

**Section 3 — Annual Income vs. Expenses Grouped Bar Chart:**
Grouped bars per month: Income (gold) | Expenses (orange) | Net Profit (green).

**Section 4 — Savings Rate Trend Line Chart:**
Line chart showing monthly savings rate % across the year.
Target savings rate reference line (dashed, user-defined).

---

### SHEET 7: NET WORTH TRACKER

Title: "Net Worth" — size 32, bold

**Section 1 — Net Worth Summary Cards:**
- Total Assets | Total Liabilities | Current Net Worth | YoY Change
Net Worth card: large bold number, gold if positive, red if negative.

**Section 2 — Assets Table:**
Columns: Asset Name | Category | Current Value | Last Updated | Notes
Category dropdown: Cash & Savings | Investments | Real Estate | Vehicles | Business | Other

**Section 3 — Liabilities Table:**
Columns: Liability Name | Category | Balance Owed | Interest Rate | Min Payment | Notes
Category dropdown: Credit Card | Student Loan | Auto Loan | Mortgage | Business Loan | Other

**Section 4 — Net Worth Over Time Line Chart:**
X-axis: months (rolling 24 months), Y-axis: dollar amount
Three lines: Assets (green) | Liabilities (red) | Net Worth (gold, thicker)

---

### SHEET 8: BILL CALENDAR

Title: "Bill Calendar" — size 32, bold

**Section 1 — Month Selector:**
Dropdown to select month/year. Calendar auto-updates.

**Section 2 — Calendar Grid:**
7-column grid (M–Su), 5–6 rows per month.
Each day cell shows: day number + any bills/income due that day as colored chips.
Chip colors match category palette.
Days with overdue items highlighted with red cell background.

**Section 3 — Bills & Recurring Transactions Table (data source for calendar):**
Columns: Name | Category | Amount | Frequency | Due Day | Account | Auto-Pay? | Active?
Frequency dropdown: Weekly | Bi-Weekly | Monthly | Quarterly | Annual
Rows flagged Auto-Pay = Yes get a small checkmark icon.

---

### SHEET 9: NO SPEND TRACKER (BONUS)

Title: "No Spend" — size 32, bold
Subtitle: "Track your no-spend streaks and build better habits"

**Section 1 — Settings:**
- Start Week On: dropdown (Monday / Sunday)
- Exclude Categories (multi-select): Bills & Subscriptions | Groceries | Fuel | Medical
  (These excluded categories do NOT trigger a spend day)

**Section 2 — Annual Calendar Grid:**
12 mini-month calendars arranged in a 4×3 grid.
Each day cell colored:
  - No spend day: #10B981 (green)
  - Spend day (non-excluded): #EF4444 (red/orange)
  - Excluded spend day: #F0B429 (amber)
  - Future day: #E8E2D9 (light gray)
Calendar auto-populates by reading the Expenses Log sheet.

**Section 3 — Streak Summary:**
- Current No-Spend Streak | Longest No-Spend Streak | No-Spend Days This Month | No-Spend Days This Year

---

### FORMULAS & AUTOMATION REQUIREMENTS

1. All Dashboard KPIs pull live from Income Tracker, Expenses Log, and Account Balances
   using SUMIF / SUMIFS formulas referencing named ranges.
2. Tax Tracker auto-calculates Recommended Set-Aside each month from the Income Tracker.
3. Annual Overview auto-aggregates monthly totals using SUMPRODUCT with date filters.
4. Bill Calendar chips auto-generate from the Recurring Transactions table using
   a helper column with day-of-month matching logic.
5. No Spend Tracker reads each day's expenses from the Expenses Log, applies exclusion
   filters, and color-codes via conditional formatting rules.
6. Net Worth chart data pulls from a hidden helper sheet that logs net worth snapshots
   with a timestamp each time the sheet is opened (using a simple Apps Script trigger).
7. Account balances auto-update: each transaction in the Expenses Log or Income Tracker
   that has an Account assigned adjusts that account's running balance on the Dashboard.
8. All dropdown data validation lists are defined in a hidden sheet called "_Config"
   so they can be updated in one place.

---

### APPS SCRIPT FEATURES

1. **onOpen trigger:** Auto-log today's net worth snapshot to the helper sheet.
2. **Auto-status updater:** Daily trigger that marks invoices as "Overdue" if the due date
   has passed and status is still "Pending".
3. **Monthly rollover helper:** Button on Dashboard labeled "Start New Budget Period" that:
   - Copies current period totals to the Annual Overview
   - Resets Planned values for the new period
   - Prompts user for new period start/end dates
4. **Tax reminder:** If it's within 14 days of a quarterly tax due date and the saved
   amount is below the estimated amount, show a pop-up reminder.
5. **Export to PDF button:** On the Dashboard, exports a clean print-ready summary PDF
   of the current period.

---

### SAMPLE DATA TO PRE-FILL (for demonstration)

Pre-fill the spreadsheet with one full month of realistic freelancer sample data:

Income:
- Client A – Web Design Project: $3,500 (Paid)
- Client B – Monthly Retainer: $1,500 (Paid)
- Client C – Logo Design: $800 (Pending)
- Side hustle – Etsy shop: $245 (Paid)

Business Expenses:
- Adobe Creative Cloud: $54.99/mo
- Notion Pro: $16/mo
- Canva Pro: $12.99/mo
- Google Workspace: $12/mo
- Laptop replacement fund: $150/mo
- Accountant consultation: $200 (one-time)
- Home office supplies: $78.50

Tax Savings:
- Q2 estimated set-aside: $1,200

Personal Expenses:
- Rent: $1,400
- Groceries: $380
- Dining out: $145
- Streaming services (Netflix, Spotify): $27
- Gym: $45
- Fuel: $90

---

### FINAL CHECKLIST BEFORE DELIVERY

- [ ] All 9 sheets present and named correctly
- [ ] Global style rules applied consistently across all sheets
- [ ] All formulas tested with sample data producing correct outputs
- [ ] All dropdowns working via _Config sheet
- [ ] Charts present on all required sheets with correct data ranges
- [ ] Apps Script functions created and triggers set
- [ ] Sheet tabs color-coded: Dashboard=gold | Income=green | Expenses=orange |
      Tax=blue | Projects=purple | Annual=teal | NetWorth=dark green |
      BillCalendar=pink | NoSpend=red | _Config=gray (hidden)
- [ ] Protected ranges set: _Config sheet locked, formula columns locked
- [ ] Print area set on Dashboard for PDF export
- [ ] File shared as "Anyone with the link can view" with a copy link for users
```

---

## STYLE REFERENCE SUMMARY

| Element | Value |
|---|---|
| Background | #F7F3ED (warm cream) |
| Card background | #FFFFFF |
| Card border | #E8E2D9 |
| Heading color | #1A1A1A |
| Body text | #3D3D3D |
| Accent / Income | #F0B429 (gold) |
| Business Expenses | #E07B39 (orange) |
| Tax Savings | #3B82F6 (blue) |
| Debts | #EF4444 (red) |
| Savings | #10B981 (green) |
| Personal Expenses | #EC4899 (pink) |
| Heading font size | 32–40pt bold |
| Body font size | 11pt |

---

## WHY THIS TRACKER?

Existing budget spreadsheets target salaried employees with predictable monthly income.
Freelancers and side hustlers face unique challenges:

- **Variable income:** No fixed paycheck — must track by client and project
- **Self-employment taxes:** Need to set aside ~25–30% proactively each month
- **Business vs. personal mixing:** Easy to lose track of what's deductible
- **Invoice follow-up:** Outstanding payments directly impact cash flow planning
- **Irregular expenses:** Equipment purchases, software subscriptions, travel costs vary widely

This tracker solves all of the above in one place, styled to be as beautiful and
motivating to use as the best consumer budget tools on the market.
