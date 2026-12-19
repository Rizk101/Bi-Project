# Phase 3: Power BI Executive Dashboard Build Guide

Because `.pbix` binary models and report PNG snapshots are authored inside **Microsoft Power BI Desktop**, use this step-by-step blueprint to assemble `Retail_Sales_Dashboard.pbix` and export the PNG snapshot cleanly.

---

## 1. Import Data & Apply Theme
1. Open **Power BI Desktop** (`C:\Program Files\Microsoft Power BI Desktop\bin\PBIDesktop.exe`).
2. Click **Get Data -> Text/CSV** and select:
   `D:\CSIS 4\BI\BiProject\data\superstore_cleaned.csv`
3. Verify column types in Power Query (especially `Order Date` = Date, `Ship Date` = Date, `Postal Code` = Text, `Sales` = Decimal Number, `Shipping Days` = Whole Number) and click **Close & Apply**.
4. Go to **View -> Themes -> Browse for themes** and load `powerbi/executive_theme.json`.

---

## 2. Create DAX Measures
Create a dedicated measures table (or add directly to `superstore_cleaned`) using the formulas in `powerbi/dax_measures.dax`:
- `Total Sales` (format: `$#,##0.00`)
- `Total Orders` (format: `#,##0`)
- `Total Customers` (format: `#,##0`)
- `Average Order Value` (format: `$#,##0.00`)
- `Avg Shipping Days` (format: `0.00 "days"`)

---

## 3. Recommended Executive Dashboard Layout (16:9 Canvas)

### Top Bar — Title & Interactive Slicers
- **Title Text Box:** `Retail Sales & Revenue Intelligence — Executive Dashboard`
- **4 Slicers (Horizontal / Dropdown):**
  1. `Order Year` (2015–2018)
  2. `Region` (West, East, Central, South)
  3. `Category` (Technology, Furniture, Office Supplies)
  4. `Segment` (Consumer, Corporate, Home Office)

### Row 1 — KPI Cards (5 Cards Across)
1. **Total Sales** (`$2.26M`)
2. **Total Orders** (`4,922`)
3. **Total Customers** (`793`)
4. **Average Order Value** (`$459.42`)
5. **Avg Shipping Days** (`3.96 days`)

### Row 2 — Sales Trend & Category Analysis
- **Line Chart (Left, ~50% width):** *Monthly Sales Trend*
  - X-Axis: `Order Date` (Year / Month hierarchy)
  - Y-Axis: `[Total Sales]`
- **Stacked / Clustered Bar Chart (Center, ~25% width):** *Sales by Category*
  - Y-Axis: `Category`
  - X-Axis: `[Total Sales]`
- **Horizontal Bar Chart (Right, ~25% width):** *Top Sub-Categories by Sales*
  - Y-Axis: `Sub-Category` (Top N = 10 by `[Total Sales]`)
  - X-Axis: `[Total Sales]`

### Row 3 — Regional, Customer Segment & Shipping Analysis
- **Bar Chart or Filled Map (Left, ~34% width):** *Regional & State Sales*
  - Location / Axis: `Region` (or `State` with `[Total Sales]` color saturation)
- **Donut Chart (Center, ~33% width):** *Sales by Customer Segment*
  - Legend: `Segment`
  - Values: `[Total Sales]`
- **Combo / Clustered Bar Chart (Right, ~33% width):** *Shipping Mode Performance*
  - Y-Axis: `Ship Mode`
  - X-Axis: `[Total Orders]` and `[Avg Shipping Days]` (or Tooltip / Data label)

---

## 4. Analytical Comment Text Boxes (Paste onto Canvas)
Add 2–3 short **Text Box** callouts on the dashboard:
- **Growth & Seasonality:** *"Revenue grew +50.6% from 2015 (\$479.6K) to 2018 (\$722.1K), with strong recurring Q4 peaks in Nov–Dec."*
- **Category & Geography:** *"Technology leads revenue (\$827.5K); West and East generate 61% of total sales, led by California and New York."*
- **Customers & Shipping:** *"Consumers represent 50.8% of revenue; Standard Class handles 60% of shipments averaging 5.01 delivery days."*

---

## 5. Save & Export Snapshot
1. Save the Power BI file as:
   `D:\CSIS 4\BI\BiProject\powerbi\Retail_Sales_Dashboard.pbix`
2. Export the dashboard view as a PNG image (via **File -> Export -> PDF** or high-resolution screenshot / Snipping Tool) and save it to:
   `D:\CSIS 4\BI\BiProject\images\dashboard\dashboard_overview.png`
