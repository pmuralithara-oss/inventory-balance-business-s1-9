# Phase 0: Data Intake Form & Instructions

**Purpose:** Guide client through exporting the data needed for inventory analysis.

**Goal:** Make data export as painless as possible (2–4 hours total client time).

---

## Welcome!

Thank you for partnering with us on your Inventory Balance Analysis. This document will guide you through exporting the data we need to deliver your memo.

**What you'll need to export:**
1. Sales data (12–24 months)
2. Purchase orders / inventory receipts (12–24 months)
3. Current inventory snapshot

**Time required:** 2–4 hours (depending on your system familiarity)

**Questions?** Email us at [your email] or Slack us at [workspace]. We're here to help!

---

## Data Export Checklist

### Required Data (Must Have)

✅ **Sales Data (12–24 months)**
- SKU identifier
- Transaction date
- Quantity sold
- Revenue per transaction

✅ **Current Inventory Snapshot**
- SKU identifier
- Quantity on hand (current)

### Helpful but Optional

📊 **Cost of Goods Sold (COGS) per SKU**
- Helps us calculate margin and profitability
- If not available, we'll estimate based on industry benchmarks

📊 **Purchase Orders / Receipts**
- SKU identifier
- Purchase date
- Quantity received
- Cost per unit

📊 **Product Categories**
- How you group SKUs (e.g., "Women's Tops", "Plumbing Fixtures", "Dog Toys")
- Helps us segment analysis

---

## Export Instructions by Platform

### Shopify (Ecom)

**Sales Data:**
1. Log in to Shopify admin
2. Go to **Analytics > Reports**
3. Select **Sales by product variant**
4. Set date range: Last 12 months (or 24 months if available)
5. Click **Export** → Choose CSV
6. Save file as `shopify_sales_12mo.csv`

**Current Inventory:**
1. Go to **Products > All products**
2. Click **Export**
3. Choose **Current page** or **All products**
4. Select **Plain CSV file**
5. Save as `shopify_inventory_current.csv`

**COGS (if using Shopify's cost tracking):**
1. Go to **Products > All products**
2. Export as above (CSV will include "Cost per item" column)

**Video Tutorial:** [Shopify: How to Export Product Data](https://help.shopify.com/en/manual/products/import-export)

---

### Square (Retail POS)

**Sales Data:**
1. Log in to Square Dashboard
2. Go to **Reports > Sales**
3. Select **Items** report
4. Set date range: Last 12 months
5. Click **Export** (top right) → CSV
6. Save as `square_sales_12mo.csv`

**Current Inventory:**
1. Go to **Items & Orders > Items**
2. Click **...** (three dots) → **Export Items**
3. Save as `square_inventory_current.csv`

**COGS:**
- If you've set cost per item in Square, it's included in the export
- If not, we'll estimate

**Video Tutorial:** [Square: Export Reports](https://squareup.com/help/us/en/article/5068-export-reports-from-square-dashboard)

---

### Amazon Seller Central (FBA/FBM)

**Sales Data:**
1. Log in to Seller Central
2. Go to **Reports > Business Reports**
3. Select **Detail Page Sales and Traffic by Child Item** (gets SKU-level data)
4. Set date range: Last 12 months
5. Download report
6. Save as `amazon_sales_12mo.csv`

**Current Inventory:**
1. Go to **Inventory > Manage Inventory**
2. Click **Download Inventory Report** (or **Manage FBA Inventory** for FBA)
3. Save as `amazon_inventory_current.csv`

**COGS:**
- Not automatically tracked in Amazon
- Export your purchase orders from supplier or manufacturer
- Or provide an average COGS per product (we can work with estimates)

**Video Tutorial:** [Amazon: Download Business Reports](https://sellercentral.amazon.com/help/hub/reference/G200932330)

---

### QuickBooks (Accounting Software)

**Sales Data:**
1. Go to **Reports > Sales**
2. Select **Sales by Product/Service Detail**
3. Set date range: Last 12 months
4. Click **Export** → Excel or CSV
5. Save as `quickbooks_sales_12mo.csv`

**Current Inventory:**
1. Go to **Reports > Inventory**
2. Select **Inventory Valuation Summary** or **Inventory Valuation Detail**
3. Export as CSV
4. Save as `quickbooks_inventory_current.csv`

**COGS:**
- Should be included in Sales by Product report (column: "Cost")
- If not, export **Purchases by Product/Service Detail**

**Video Tutorial:** [QuickBooks: Run and Export Reports](https://quickbooks.intuit.com/learn-support/en-us/reports/how-to-run-and-export-reports/00/215253)

---

### Lightspeed (Retail/Restaurant POS)

**Sales Data:**
1. Log in to Lightspeed Back Office
2. Go to **Reports > Sales Reports > Sales by Item**
3. Set date range: Last 12 months
4. Export to Excel/CSV
5. Save as `lightspeed_sales_12mo.csv`

**Current Inventory:**
1. Go to **Reports > Inventory Reports > Inventory Count**
2. Export to Excel/CSV
3. Save as `lightspeed_inventory_current.csv`

**COGS:**
- Included in Sales by Item report (if you've set item costs in Lightspeed)

---

### Other Systems (Toast, Clover, Cin7, etc.)

**General steps:**
1. Find your **sales report** or **item sales report**
2. Set date range: 12–24 months
3. Export as CSV or Excel
4. Find your **inventory report** or **stock on hand report**
5. Export as CSV or Excel

**Not sure how?** Email us the name of your system and we'll send specific instructions.

---

## Data Format Requirements

### What We Need (Column Headers)

**Sales Data Columns:**
- `SKU` or `Product ID` or `Product Name` (unique identifier)
- `Date` (MM/DD/YYYY or YYYY-MM-DD)
- `Quantity` (units sold)
- `Revenue` (total $ for that transaction)
- `COGS` (optional: cost of goods sold per unit or total)

**Inventory Data Columns:**
- `SKU` or `Product ID` or `Product Name`
- `Quantity On Hand` (current stock level)
- `Inventory Value` (optional: current $ value)

**Example Sales Data:**

| SKU | Date | Quantity | Revenue | COGS |
|-----|------|----------|---------|------|
| SHIRT-BLK-M | 2024-01-15 | 2 | $60.00 | $24.00 |
| MUG-WHT-001 | 2024-01-15 | 1 | $15.00 | $6.00 |

**Example Inventory Data:**

| SKU | Quantity On Hand | Inventory Value |
|-----|------------------|-----------------|
| SHIRT-BLK-M | 45 | $900.00 |
| MUG-WHT-001 | 120 | $720.00 |

---

## Data Cleaning Tips

### Common Issues & Fixes

**Issue 1: Multiple SKUs for Same Product**
- *Problem:* "Blue T-Shirt" sold as `BLU-SHIRT`, `SHIRT-BLU`, `Blue-Tee`
- *Fix:* Standardize SKU naming if possible, or send us a "SKU mapping" file

**Issue 2: Bundled Products**
- *Problem:* Sold "Gift Set" (3 items bundled), but inventory tracks individual items
- *Fix:* Note which SKUs are bundles, we'll adjust analysis

**Issue 3: Returns/Refunds Included**
- *Problem:* Sales data shows negative quantities (returns)
- *Fix:* That's fine! We'll account for it. Just let us know.

**Issue 4: Missing COGS**
- *Problem:* Your system doesn't track cost per item
- *Fix:* Provide an average COGS % (e.g., "Our average COGS is 40% of revenue") and we'll estimate

**Issue 5: Partial Data**
- *Problem:* Only have 6 months of sales data
- *Fix:* We can work with it, but results will be less accurate. 12+ months is ideal.

---

## How to Send Us Your Data

### Step 1: Organize Files

Create a folder with these files:
- `sales_data.csv` (or `shopify_sales_12mo.csv`, etc.)
- `inventory_current.csv`
- `cogs_data.csv` (if separate from sales data)
- `sku_categories.csv` (optional: SKU, Category)

### Step 2: Upload

**Option A: Google Drive**
1. Upload folder to Google Drive
2. Share link with us (set to "Anyone with link can view")
3. Email link to [your email]

**Option B: Dropbox**
1. Upload folder to Dropbox
2. Create shareable link
3. Email link to [your email]

**Option C: Email**
- If files are small (<10MB total), you can email directly
- Zip files if needed

**Option D: WeTransfer**
1. Go to wetransfer.com
2. Upload files
3. Send to [your email]

---

### Step 3: Confirm Receipt

We'll confirm within 24 hours that we received your data and let you know if anything is missing or unclear.

---

## Data Security & Privacy

**How we handle your data:**
- ✅ Stored securely (encrypted Google Drive or local drive)
- ✅ Only accessed by analyst working on your project
- ✅ Never shared with third parties
- ✅ Deleted within 90 days of project completion (unless you request otherwise)

**Anonymization:**
- If we create a case study (with your permission), all company-specific details are redacted
- Example: "A boutique in Texas" instead of "[Your Store Name]"

---

## FAQ

### Q: What if I don't have 12 months of data?

**A:** We can work with 6–9 months, but results will be less reliable (seasonality may be missed). If you've been in business <6 months, this analysis may be premature.

---

### Q: What if my data is messy (missing dates, duplicate rows, etc.)?

**A:** No problem! We'll clean it as part of the analysis. Just send what you have and note any known issues.

---

### Q: Can you help me export the data?

**A:** Absolutely. We can schedule a 30-min screen-share call where we walk through the export together. Just ask!

---

### Q: What if I use a custom system or spreadsheet?

**A:** As long as you have sales-by-SKU and current inventory, we can work with it. Send us a sample and we'll confirm.

---

### Q: Do I need to clean/format the data before sending?

**A:** Nope! Send raw exports. We'll handle the cleaning. (Though if you want to, feel free!)

---

### Q: What if I have multiple locations/warehouses?

**A:** Send separate inventory snapshots for each location (or one combined file with a "Location" column). We'll analyze each location separately.

---

### Q: What if some SKUs are consignment (not owned by us)?

**A:** Note which SKUs are consignment, and we'll exclude them from the analysis (or analyze separately).

---

## Timeline After Data Receipt

**Week 1:**
- Data cleaning and validation
- We'll reach out with any clarifying questions (respond within 2 business days if possible)

**Week 2:**
- Analysis (turn rates, margins, dead stock identification, reorder modeling)

**Week 3:**
- Memo writing and dashboard creation
- Delivery (email PDF + Excel file)

**Week 3–4:**
- Schedule and complete 60-minute review call

---

## Need Help?

**Stuck on exporting?** Email us at [your email] or Slack us.

**Questions about what to send?** Reply to this doc with questions.

**Want a screen-share walkthrough?** Let us know and we'll set it up.

---

**Thank you for your partnership! We're excited to help you optimize your inventory and free up working capital.**

— [Your Name / Company Name]

---

## Appendix: Sample Data Files

### Sample Sales Data (CSV)

```
SKU,Date,Quantity,Revenue,COGS
SHIRT-BLK-S,2024-01-05,1,30.00,12.00
SHIRT-BLK-M,2024-01-05,2,60.00,24.00
MUG-WHT-001,2024-01-06,3,45.00,18.00
JEANS-BLU-32,2024-01-07,1,80.00,35.00
```

### Sample Inventory Data (CSV)

```
SKU,Quantity_On_Hand,Inventory_Value
SHIRT-BLK-S,25,300.00
SHIRT-BLK-M,45,540.00
MUG-WHT-001,120,720.00
JEANS-BLU-32,15,525.00
```

### Sample Category Mapping (CSV) — Optional

```
SKU,Category
SHIRT-BLK-S,Apparel
SHIRT-BLK-M,Apparel
MUG-WHT-001,Home Goods
JEANS-BLU-32,Apparel
```

---

**End of Data Intake Instructions**
