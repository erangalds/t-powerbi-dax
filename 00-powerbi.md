
---

## Part 0: Getting Started with Power BI (Single Flat File)

*Objective: Introduce absolute beginners to Power BI Desktop using a single, pre-joined Excel/CSV table (`AdventureWorks_Part0_Flat.csv`). Trainees will load data, understand **implicit measures** (automatic aggregations), build their first interactive visuals, and see why flat files eventually require a Star Schema.*

### Step 1: Import the Flat File

1. Open **Power BI Desktop**.
2. On the **Home** ribbon, select **Get data** ➔ **Text/CSV**.
3. Select `AdventureWorks_Part0_Flat.csv` and click **Load** (no Power Query transformations needed yet).
4. Point out the **Data** pane on the right: every column with a **Σ** (sigma) icon is numeric and can be aggregated automatically.

> **Trainer Note — Watch Out for Keys:** Notice that `ProductKey`, `CustomerKey`, and `TerritoryKey` also show a **Σ** icon. Explain to trainees that Power BI guesses numeric columns should be summed—so later in Phase 1, we will turn off summarization on ID/Key columns.

### Step 2: What is an Implicit Measure?

An **implicit measure** is created automatically when you drag a numeric column (like `SalesAmount` or `OrderQuantity`) into a visual's **Values** or **Y-axis** well. Power BI wraps it in a default aggregation (`Sum`, `Average`, `Count`, `Min`, or `Max`) without requiring any DAX formula.

*To change the aggregation:* Click the small downward arrow next to the field inside the visual well and switch between **Sum**, **Average**, **Count (Distinct)**, etc.

### Step 3: Build 4 Quick Starter Visuals

#### 1. Executive KPI Cards (Implicit `Sum` & `Count Distinct`)

* **Visual:** **Card (new)**
* **Drag to Data:** `SalesAmount` (defaults to *Sum of SalesAmount*), `Profit` (*Sum of Profit*), `OrderQuantity` (*Sum of OrderQuantity*).
* **Bonus Card:** Drag `OrderNumber` into a card, click its dropdown arrow, and choose **Count (Distinct)** to show total unique orders.

#### 2. Sales by Product Category (Implicit `Sum`)

* **Visual:** **Clustered Column Chart**
* **X-axis:** `CategoryName` (optionally add `SubcategoryName` underneath to demonstrate **Drill Down**)
* **Y-axis:** `SalesAmount` (*Sum of SalesAmount*)
* **Tooltips:** `Profit` (*Sum of Profit*)

#### 3. Sales Trend Over Time (Auto Date Hierarchy)

* **Visual:** **Line Chart**
* **X-axis:** `OrderDate` (Power BI automatically creates a `Year ➔ Quarter ➔ Month ➔ Day` hierarchy)
* **Y-axis:** `SalesAmount` (*Sum of SalesAmount*)
* **Legend:** `Continent`

#### 4. Regional & Customer Breakdown (Interactive Cross-Filtering)

* **Visual A — Donut Chart:** **Legend:** `Continent` | **Values:** `SalesAmount`
* **Visual B — Clustered Bar Chart:** **Y-axis:** `Occupation` | **X-axis:** `SalesAmount`
* **Visual C — Slicer:** **Field:** `CategoryName` (or `HomeOwner`)
* *Trainer Action:* Have trainees click **"Bikes"** on the slicer and watch every card, column, line, and donut chart instantly cross-filter.

### Step 4: The Bridge to Phase 1 (Why We Outgrow Flat Files)

Before moving into Phase 1 (Data Modeling), highlight the three limitations trainees just experienced with this single flat table:

1. **Duplicate Data / Bloated Size:** Every sales row repeats the customer's email, phone number, and product name—across millions of rows, this wastes memory.
2. **Inconsistent Logic:** Implicit measures can't be reused across visuals or easily shared; switching from `Sum` to `Average` has to be done manually in every chart.
3. **Limited Analytics:** You cannot build Year-over-Year comparisons, rolling 12-month totals, or multi-table return rate calculations without a proper **Star Schema** and explicit **DAX measures** (starting in Phase 1).