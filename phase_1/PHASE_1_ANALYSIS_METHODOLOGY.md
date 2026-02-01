# Phase 1: Analysis Methodology

**Purpose:** Step-by-step process for analyzing client data and creating their custom memo.

**Time Required:** 20–30 hours (first few clients), 12–15 hours (once templatized)

---

## PRE-ANALYSIS SETUP

### Step 1: Data Receipt Confirmation (30 minutes)

**Tasks:**
1. Download client data from shared link (Google Drive, Dropbox, email)
2. Create project folder: `clients/[ClientName]_[Date]/`
3. Organize files:
   - `raw_data/` (original files, untouched)
   - `clean_data/` (processed files)
   - `analysis/` (spreadsheets, calculations)
   - `deliverables/` (memo, dashboard)

**Files to expect:**
- Sales data CSV
- Inventory snapshot CSV
- COGS data (if separate)
- Category mapping (optional)

**Quality check:**
- Files open without errors?
- Date ranges correct (12+ months)?
- SKU identifiers consistent?

**If issues:** Email client immediately with specific questions.

---

### Step 2: Data Validation (1 hour)

**Create validation spreadsheet:** `data_validation_checklist.xlsx`

**Check:**

| Item | Expected | Actual | Status | Notes |
|------|----------|--------|--------|-------|
| Sales data date range | 12–24 months | [X] months | ✅/❌ | |
| Total transactions | >100 | [X] | ✅/❌ | |
| Unique SKUs | Match inventory file | [X] | ✅/❌ | |
| Missing COGS? | <20% of rows | [X]% | ✅/❌ | |
| Negative quantities? | Flagged as returns | [X] rows | ✅/❌ | |
| Date format consistent? | Yes | ✅/❌ | | |

**Red flags:**
- <6 months of data → Analysis will be limited
- >30% missing COGS → Need to estimate
- Duplicate SKU naming → Requires cleanup

**If red flags:** Discuss with client (can we proceed? Need more data?)

---

## DATA CLEANING (3–5 hours)

### Step 3: Clean Sales Data (2 hours)

**Goal:** Standardize format, handle missing data, remove duplicates

**Use Google Sheets or Excel:**

**3.1 Create Master Sales File**

File: `clean_data/sales_cleaned.xlsx`

**Columns (standardized):**
- `SKU` (text, trimmed, uppercase)
- `Date` (YYYY-MM-DD format)
- `Quantity` (number, absolute value if returns separated)
- `Revenue` (USD, 2 decimals)
- `COGS` (USD, 2 decimals — estimated if missing)

**Cleaning steps:**

```
1. Remove blank rows
2. Trim whitespace from SKU column: =TRIM(A2)
3. Standardize SKU format: =UPPER(TRIM(A2))
4. Convert dates to YYYY-MM-DD: =TEXT(B2,"YYYY-MM-DD")
5. Flag negative quantities as returns (separate or exclude)
6. Remove duplicates (Data > Remove Duplicates)
```

**Handle missing COGS:**

IF client didn't provide:
- Option A: Estimate using industry margin (e.g., 40% COGS = Revenue × 0.4)
- Option B: Ask client for average COGS % by category
- Option C: Use $0 and note limitation in memo

**Quality check:**
- Row count before/after cleaning (log difference)
- Spot-check 10 random rows (dates, SKUs, numbers look right?)

---

### Step 4: Clean Inventory Data (1 hour)

**Goal:** Match inventory SKUs to sales SKUs

**File:** `clean_data/inventory_cleaned.xlsx`

**Columns (standardized):**
- `SKU` (match sales file exactly)
- `Qty_On_Hand` (current inventory level)
- `Inventory_Value` (optional: qty × cost per unit)

**Cleaning steps:**

```
1. Standardize SKU format (same as sales: UPPER, TRIM)
2. Remove SKUs not in sales file (orphan inventory)
3. Flag SKUs in sales but not in inventory (newly discontinued?)
```

**Cross-reference check:**

Create pivot table:
- SKUs in sales but NOT in inventory → Discontinued items (exclude from reorder analysis)
- SKUs in inventory but NOT in sales → Never sold (prime dead stock candidates)

---

### Step 5: Merge & Enrich Data (2 hours)

**Goal:** Create master dataset for analysis

**File:** `analysis/master_data.xlsx`

**Tab 1: SKU Master List**

Columns:
- `SKU`
- `Description` (if provided, otherwise blank)
- `Category` (if provided, otherwise "Uncategorized")
- `Qty_On_Hand` (from inventory file)
- `Inventory_Value` (from inventory file or calculated)
- `Total_Qty_Sold_12mo` (sum from sales file)
- `Total_Revenue_12mo` (sum from sales file)
- `Total_COGS_12mo` (sum from sales file)
- `Gross_Margin_12mo` (Revenue - COGS)
- `Gross_Margin_%` (Margin / Revenue)
- `Inventory_Turn_Rate` (COGS / Avg Inventory Value)
- `Days_On_Hand` (365 / Turn Rate)
- `Last_Sale_Date` (MAX date from sales file)
- `ABC_Tier` (calculated in next step)

**Formulas:**

```
Total_Qty_Sold_12mo:
=SUMIF(sales_cleaned!A:A, SKU, sales_cleaned!C:C)

Total_Revenue_12mo:
=SUMIF(sales_cleaned!A:A, SKU, sales_cleaned!D:D)

Inventory_Turn_Rate:
=Total_COGS_12mo / Inventory_Value

Days_On_Hand:
=365 / Inventory_Turn_Rate
```

---

## ANALYSIS (8–12 hours)

### Step 6: ABC Classification (1 hour)

**Goal:** Rank SKUs by revenue contribution

**Method:**

1. Sort SKU Master List by `Total_Revenue_12mo` (descending)
2. Add column: `Cumulative_Revenue_%`
   - Formula: `=SUM($G$2:G2)/SUM($G:$G)` (drag down)
3. Add column: `ABC_Tier`
   - IF Cumulative_Revenue_% ≤ 80% → "A"
   - IF Cumulative_Revenue_% ≤ 95% → "B"
   - ELSE → "C"

**Create summary table:**

| Tier | SKU Count | % of SKUs | Revenue | % of Revenue |
|------|-----------|-----------|---------|--------------|
| A | [X] | [Y]% | $[Z] | 70–80% |
| B | [X] | [Y]% | $[Z] | 15–20% |
| C | [X] | [Y]% | $[Z] | 5–10% |

**Chart:** Pie chart of revenue by ABC tier

---

### Step 7: Dead Stock Identification (2 hours)

**Goal:** Flag SKUs for liquidation

**Criteria (adjustable based on client):**

```
Dead Stock = TRUE if:
  - Inventory_Turn_Rate < 2
  OR
  - Days_Since_Last_Sale > 180
  OR
  - Days_On_Hand > 365
```

**Add columns to SKU Master:**
- `Days_Since_Last_Sale` = TODAY() - Last_Sale_Date
- `Dead_Stock?` = IF(OR(Turn<2, Days_Since_Last_Sale>180), "Yes", "No")
- `Dead_Stock_Tier` (for liquidation strategy):
  - Tier 1: Last sale 90–180 days ago (recoverable)
  - Tier 2: Last sale 180–365 days ago (deep discount)
  - Tier 3: Last sale >365 days ago (donate/dispose)

**Create Dead Stock Summary:**

| Tier | SKU Count | Inventory Value | Recommended Discount | Est. Recovery |
|------|-----------|-----------------|----------------------|---------------|
| 1 | [X] | $[Y] | 30–50% | $[Z] (50–60% of cost) |
| 2 | [X] | $[Y] | 60–70% | $[Z] (30–40% of cost) |
| 3 | [X] | $[Y] | Donate | $[Z] (0–10% of cost) |
| **Total** | **[X]** | **$[Y]** | | **$[Z]** |

**Sort dead stock by $ value (descending):** Focus liquidation on highest-value SKUs first.

---

### Step 8: Reorder Point Analysis (3 hours)

**Goal:** Calculate when to reorder top SKUs

**8.1 Calculate Sales Velocity**

Add columns:
- `Avg_Daily_Sales` = Total_Qty_Sold_12mo / 365
- `StdDev_Daily_Sales` = STDEV of daily sales (requires daily aggregation — see below)

**Daily sales aggregation (intermediate step):**

Create tab: `daily_sales_by_sku`

Columns:
- Date
- SKU
- Qty_Sold (that day)

Use pivot table from sales_cleaned → Group by Date + SKU → Sum Quantity

Then calculate:
- `Avg_Daily_Sales` = AVERAGE(Qty_Sold)
- `StdDev_Daily_Sales` = STDEV(Qty_Sold)

---

**8.2 Estimate Lead Time**

If client didn't provide:
- Use industry benchmarks:
  - Domestic suppliers: 7–21 days
  - International (China): 30–60 days
  - Local/regional: 3–10 days

**Ask client:** "What's typical lead time for your top vendors?"

Add column: `Lead_Time_Days` (manual input or default 14)

---

**8.3 Calculate Reorder Point**

Formula:
```
ROP = (Avg_Daily_Sales × Lead_Time_Days) + Safety_Stock

Safety_Stock = Z-score × StdDev_Daily_Sales × SQRT(Lead_Time_Days)
```

**Z-score by service level:**
- 95% = 1.65
- 99% = 2.33

**Recommendation:** Use 95% for most SKUs, 99% for critical best-sellers.

Add columns:
- `Safety_Stock_95` = 1.65 × StdDev × SQRT(Lead_Time)
- `ROP_95` = (Avg_Daily_Sales × Lead_Time) + Safety_Stock_95
- `Reorder_Needed?` = IF(Qty_On_Hand < ROP_95, "YES", "No")

---

**8.4 Calculate Economic Order Quantity (EOQ)**

**Goal:** How much to order (balancing order frequency vs. carrying cost)

Formula:
```
EOQ = SQRT((2 × Annual_Demand × Order_Cost) / Holding_Cost_Per_Unit)
```

Where:
- Annual_Demand = Total_Qty_Sold_12mo
- Order_Cost = fixed cost per order (estimate $50–$200)
- Holding_Cost_Per_Unit = (Unit_Cost × 25%) (annual carrying cost)

**Simplified approach (if above is too complex):**

Order enough to cover 30–90 days of sales:
```
Order_Qty = Avg_Daily_Sales × 60 days
```

Add column: `Recommended_Order_Qty`

---

**8.5 Create Reorder Priority List**

Filter SKUs where `Reorder_Needed? = YES`

Sort by:
1. ABC Tier (A first)
2. Days until stockout (Qty_On_Hand / Avg_Daily_Sales)

**Output table:**

| SKU | Description | On Hand | ROP | Days to Stockout | Order Qty | Est. Cost |
|-----|-------------|---------|-----|------------------|-----------|-----------|
| SKU-101 | [Product] | 15 | 60 | 5 days | 100 | $3,000 |
| SKU-102 | [Product] | 8 | 50 | 4 days | 80 | $2,400 |

**Include top 20–30 in memo, full list in Excel appendix.**

---

### Step 9: Carrying Cost Analysis (1 hour)

**Goal:** Calculate $ wasted on slow inventory

**9.1 Total Carrying Cost**

```
Total_Carrying_Cost_Annual = Inventory_Value × 25%
Monthly = Total / 12
```

**9.2 Carrying Cost by Turn Rate Tier**

| Turn Rate Tier | Inventory Value | Carrying Cost (25%/year) |
|----------------|-----------------|--------------------------|
| Fast (>4x) | $[X] | $[Y]/year |
| Moderate (2–4x) | $[X] | $[Y]/year |
| Slow (<2x) | $[X] | $[Y]/year (OPPORTUNITY) |

**Savings from liquidating slow stock:**

```
Carrying_Cost_Savings = (Dead_Stock_Value × 25%) × (% Liquidated)
```

Example:
- Dead stock value: $50K
- Liquidate 80% → $40K freed
- Savings: $40K × 25% = $10K/year

---

### Step 10: ROI Calculation (1 hour)

**Goal:** Prove 3x ROI guarantee

**ROI Components:**

**A. Cash Recovery (One-Time)**
- Dead stock liquidated: $[X]
- Recovery rate: [Y]%
- **Cash recovered: $[Z]**

**B. Carrying Cost Savings (Annual)**
- Dead stock value liquidated: $[X]
- Carrying cost rate: 25%
- **Annual savings: $[Y]**

**C. Revenue Gain (Annual)**

**Method 1: Stockout reduction**
- Current stockout frequency: [X]/month (ask client or estimate)
- Avg lost sale per stockout: $[Y] (ask client or estimate $500–$2,000)
- Monthly lost revenue: $[Z]
- Reduce stockouts by 50% (via better stocking) → $[A]/year recovered

**Method 2: Sales velocity increase**
- If reallocating $[X] to fast movers with [Y]x turn rate
- Additional revenue: $[X] × [Y] turn rate = $[Z]/year
- At [margin]% → $[profit]/year

Use conservative estimate (lower of two methods).

---

**Total Year 1 Benefit:**

```
= Cash Recovery + Carrying Savings + Revenue Gain
= $[A] + $[B] + $[C]
= $[TOTAL]
```

**ROI vs. Engagement Fee:**

```
= Total Benefit / Engagement Fee
= $[TOTAL] / $[FEE]
= [X]x
```

**Must be ≥3x to meet guarantee.**

---

### Step 11: Seasonality Analysis (1–2 hours, if applicable)

**Goal:** Identify monthly patterns

**Create pivot table:**
- Rows: Month (from sales data)
- Values: SUM of Revenue

**Chart:** Line chart (monthly revenue over 12–24 months)

**Calculate:**
- Peak months: Top 3 months by revenue
- Trough months: Bottom 3 months
- Seasonality index: (Month Revenue / Avg Monthly Revenue)

**Interpretation:**

```
IF Seasonality Index >1.5 for any month:
  → "Highly seasonal business"
  → Recommend pre-season inventory build-up
  → Adjust ROP for peak months
```

**Include in memo if relevant.**

---

## DELIVERABLE CREATION (6–8 hours)

### Step 12: Build Excel Dashboard (3 hours)

**File:** `deliverables/[ClientName]_Inventory_Dashboard.xlsx`

**Tab 1: All SKUs**

Copy SKU Master List with key columns:
- SKU, Description, Category
- Qty On Hand, Inventory Value
- Revenue, COGS, Margin, Margin %
- Turn Rate, Days On Hand
- Last Sale Date, ABC Tier
- Reorder Point, Reorder Needed?

**Freeze top row, add filters to all columns**

---

**Tab 2: Dead Stock**

Filter where `Dead_Stock? = Yes`

Sort by Inventory Value (descending)

Add columns:
- Liquidation Tier (1/2/3)
- Recommended Discount
- Est. Recovery Value

**Conditional formatting:**
- Tier 1 = Yellow highlight
- Tier 2 = Orange highlight
- Tier 3 = Red highlight

---

**Tab 3: Reorder Needed**

Filter where `Reorder_Needed? = YES`

Sort by Days to Stockout (ascending)

Include:
- SKU, On Hand, ROP, Days to Stockout
- Recommended Order Qty, Est. Cost

---

**Tab 4: ABC Analysis**

Summary table + pie chart (revenue by A/B/C tier)

---

**Tab 5: Seasonality** (if applicable)

Monthly revenue chart + table

---

**Tab 6: Summary Metrics**

Dashboard view:

```
INVENTORY HEALTH SCORECARD

Total Inventory Value:        $[X]
Total SKUs:                   [Y]
Avg Turn Rate:                [Z]x/year

Dead Stock:                   $[X] ([Y]% of total)
Reorder Needed (Top 20):      $[X]

Year 1 ROI Opportunity:       $[X]
ROI Multiple:                 [Y]x
```

**Add simple charts:**
- Inventory by turn rate (bar chart)
- Working capital by ABC tier (pie chart)

---

### Step 13: Write Memo (3–5 hours)

**Use PHASE_1_MEMO_TEMPLATE.md as base**

**Fill in all bracketed fields:**
- [Client Name]
- [X SKUs], [$Y inventory]
- All data-driven findings

**Customize language:**
- Reference their specific products/categories
- Use their terminology (not generic "SKU" if they say "item" or "product")
- Include 2–3 specific SKU examples (with permission, or anonymize)

**Sections to complete:**

1. **Executive Summary** (1 page)
   - Write LAST (after all analysis done)
   - Distill top 3–5 findings
   - Lead with $ impact

2. **Section 1: Current State** (3–5 pages)
   - Inventory overview, ABC analysis, turn rates
   - Include 3–4 charts from Excel

3. **Section 2: Dead Stock** (3–5 pages)
   - Dead stock summary, liquidation plan
   - Top 20 dead stock table
   - Tactics (flash sale, bundle, donate)

4. **Section 3: Reorder Optimization** (3–5 pages)
   - Reorder point recommendations
   - Top priority SKUs table
   - Working capital reallocation

5. **Section 4: Action Plan** (2–3 pages)
   - 90-day timeline (week-by-week)
   - Success metrics
   - Contingency plans

6. **Appendix A: Methodology** (2 pages)
   - Data sources, formulas, assumptions

7. **Appendix B: Dashboard Reference** (1 page)
   - How to use Excel file

**Formatting:**
- Export to PDF (locked, professional)
- Include page numbers
- Add your logo/branding (if you have it)

---

## QUALITY CONTROL (1 hour)

### Step 14: Review Checklist

Before delivery:

✅ **Numbers validated:**
- Spot-check 5 random SKUs (calcs correct?)
- ROI ≥3x engagement fee?
- No obvious errors (negative turn rates, etc.)

✅ **Client-specific:**
- Company name correct everywhere?
- SKU descriptions accurate (if you have them)?
- Language matches their business?

✅ **Formatting:**
- Charts display correctly in PDF?
- Tables aligned, readable?
- Page breaks in logical places?

✅ **Deliverables complete:**
- PDF memo
- Excel dashboard
- Both filenames: `[ClientName]_Inventory_Memo_[Date].pdf`

✅ **Email draft ready:**
- Subject: "Your Inventory Balance Analysis — [ClientName]"
- Body: Brief overview, next steps (review call)
- Attachments: PDF + Excel

---

## DELIVERY & REVIEW CALL (2 hours)

### Step 15: Send Deliverables

**Email template:**

```
Subject: Your Inventory Balance Analysis — [ClientName]

Hi [Name],

Attached is your Inventory Balance Economics Memo. Here's what's included:

1. **PDF Memo (25 pages):**
   - Executive summary (page 2)
   - Dead stock identification & liquidation plan (pages 8–12)
   - Reorder optimization (pages 13–17)
   - 90-day action plan (pages 18–20)

2. **Excel Dashboard:**
   - All SKUs (sortable, filterable)
   - Dead stock view
   - Reorder priority list

KEY FINDINGS (Quick Preview):
• $[X] in working capital tied up in slow stock
• $[Y] recoverable via liquidation
• [Z]x ROI vs. our engagement fee

NEXT STEPS:
1. Review the memo (give it 30–60 minutes)
2. Prepare any questions
3. Join our review call: [Date/Time, Zoom link]

Looking forward to walking you through this!

[Your Name]
```

**Send second invoice (50% balance) with this email.**

---

### Step 16: Review Call (60 minutes)

**Agenda:**

**0–5 min: Intro & Framing**
- "Thanks for joining. Goal today: Walk through findings, answer questions, and make sure you have a clear action plan."

**5–20 min: Executive Summary**
- Share screen (PDF or Excel)
- Walk through key findings (dead stock, reorder needs, ROI)
- Pause for questions

**20–35 min: Deep Dive**
- Section 2: Show top 20 dead stock SKUs, discuss liquidation tactics
- Section 3: Show reorder priority list, discuss timing

**35–45 min: Action Plan**
- Go week-by-week through 90-day plan
- Assign ownership (who does what?)
- Set check-in date (30 days out)

**45–55 min: Q&A**
- Open floor for questions
- Clarify any confusion
- Offer to walk through Excel dashboard (if needed)

**55–60 min: Next Steps**
- Confirm they have everything they need
- Remind of 30-day email support
- Ask about case study permission (if applicable)
- Thank them!

**Post-call:**
- Send recap email (action items, timeline)
- Request payment if not yet received
- Add to follow-up calendar (30 days, 90 days)

---

## POST-DELIVERY (Ongoing)

### Step 17: Follow-Up Support (30 days)

**Week 1:**
- Check in: "How's liquidation launch going?"
- Answer any tactical questions (email/Slack)

**Week 2–3:**
- Available for questions (respond within 24 hours)

**Week 4:**
- Final check-in: "How much have you recovered so far?"
- Document results (for case study if applicable)

---

### Step 18: Case Study Request (60–90 days post-delivery)

**If results are strong (ROI hit 5x+), ask:**

```
Hi [Name],

Quick question: Would you be open to us creating a short case study about 
your results?

We'd keep it anonymous ([Your industry] business in [region], no company name) 
and focus on the $ impact (cash recovered, turn rate improvement, etc.).

In return, I'm happy to send you a final "progress report" showing before/after 
metrics.

Let me know!
```

**If yes:** Use CASE_STUDY_TEMPLATE.md to draft.

**If no:** Thank them, ask for testimonial instead (LinkedIn, website).

---

## PROCESS IMPROVEMENT (After 5 clients)

### Step 19: Templatize & Automate

**What to automate:**
- Excel formulas (turn rate, ROP, ABC classification)
- Dashboard tabs (copy template, paste new data)
- Memo sections (reuse language, just update numbers)

**Tools to consider:**
- Google Sheets templates (pre-formatted, formula-heavy)
- Python script for data cleaning (if you know how)
- Airtable for project tracking

**Goal:** Reduce analysis time from 20 hours → 12 hours by client #10.

---

## TROUBLESHOOTING

### Common Issues & Solutions

**Issue: Client data is too messy (50%+ missing COGS)**
- Solution: Estimate COGS at industry average (40–60%), note limitation in memo, offer discount or extended timeline

**Issue: ROI calculation doesn't hit 3x**
- Solution: Re-check assumptions (recovery rate too conservative? Missing revenue gain?), if still <3x, discuss with client (partial refund per guarantee)

**Issue: Client disagrees with dead stock classification**
- Solution: Adjust criteria (use 1.5x turn rate instead of 2x), offer to recalculate, ultimately their call on what to liquidate

**Issue: Reorder point formulas too complex for client to maintain**
- Solution: Simplify to "Order when you hit X units on hand" (no formula), create simple reorder checklist

---

**Next Step:** Apply this methodology to your first pilot client. Track time spent per step to refine estimates.
