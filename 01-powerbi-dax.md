
# Power BI DAX Masterclass: AdventureWorks Sales Analysis

**Trainer Guide:** This curriculum is designed to take a beginner through data modeling and the most critical DAX functions using the AdventureWorks dataset. Each analysis includes **Suggested Visual(s)** with exact field-well placements so you can quickly demonstrate how each measure behaves on the report canvas.

---

## Phase 1: Data Connections & Modeling (The Star/Snowflake Schema)

*Before writing any DAX, you must build a solid foundation. Power BI relies on a Star/Snowflake Schema to filter data efficiently. You will connect these tables in the **Model View** of Power BI.*

### Step 1: Data Preparation (Power Query)

1. **Append Sales Data:** Since you have three separate sales files (`Sales Data 2020`, `2021`, and `2022`) with identical headers, open Power Query and use **"Append Queries as New"** to combine them into one single master table. Name this new table `Sales`.
2. **Unpivot the Demo File (Optional):** If using the `Product Category Sales (Unpivot Demo)` file, select the `Date` and `Product Category` columns, right-click, and select **"Unpivot Other Columns"** to transform the region columns into row-level data.

### Step 2: Connecting the Tables (Model View)

In Power BI, it is best practice to separate your data into **Fact Tables** (quantitative data like sales) and **Lookup (Dimension) Tables** (descriptive data). Most relationships are **One-to-Many (*:1)**.

**The Fact Tables (The "Many" side - *):**
* `Sales`
* `Returns`

**The Dimension Tables (The "One" side - 1):**
* `Products`, `Customers`, `Territories`, `Subcategories`, `Categories`

**Core Sales & Returns Connections:**
* `Sales` ➔ `Products`: Drag `ProductKey` to `ProductKey` (*:1)
* `Sales` ➔ `Customers`: Drag `CustomerKey` to `CustomerKey` (*:1)
* `Sales` ➔ `Territories`: Drag `TerritoryKey` to `SalesTerritoryKey` (*:1)
* `Returns` ➔ `Products`: Drag `ProductKey` to `ProductKey` (*:1)
* `Returns` ➔ `Territories`: Drag `TerritoryKey` to `SalesTerritoryKey` (*:1)

**The Product "Snowflake" Hierarchy:**
* `Products` ➔ `Subcategories`: Drag `ProductSubcategoryKey` to `ProductSubcategoryKey` (*:1)
* `Subcategories` ➔ `Categories`: Drag `ProductCategoryKey` to `ProductCategoryKey` (*:1)

*Trainer Note: Summary of Keys*
* **Primary Keys (Unique in Lookup Tables):** `ProductKey`, `CustomerKey`, `SalesTerritoryKey`, `ProductSubcategoryKey`, `ProductCategoryKey`.
* **Foreign Keys (Repeated in Fact Tables):** `ProductKey`, `CustomerKey`, `TerritoryKey`.

---

## Prerequisites: The Calendar Table

Before writing any time intelligence DAX, create a continuous Date table and mark it as a **Date Table** in Power BI.

```dax
Calendar = CALENDARAUTO()

```

* **Relationship:** Connect `Sales[OrderDate]` ➔ `Calendar[Date]` (Many-to-1, Active). *Also connect `Returns[ReturnDate]` ➔ `Calendar[Date]`, and `Sales[ShipDate]` ➔ `Calendar[Date]` (Inactive, used in Module 3).*

---

## Module 1: The Foundation (Aggregations & Iterators)

*Objective: Learn how to do basic math, count distinct values, and use "X" iterator functions to calculate row-by-row.*

### 1. Total Orders & Total Items Sold

Count how many unique transactions occurred and how many physical items left the warehouse.

```dax
Total Orders = DISTINCTCOUNT(Sales[OrderNumber])

```

```dax
Total Items Sold = SUM(Sales[OrderQuantity])

```

* **Suggested Visual(s):**
* **Card (new) / Multi-row Card:** Add `[Total Orders]` and `[Total Items Sold]` to **Data** for top-level KPI banners.
* **Clustered Column Chart:** **X-axis:** `'Calendar'[Year]` (or `'Calendar'[Month]`) | **Y-axis:** `[Total Orders]` | **Tooltips:** `[Total Items Sold]` — shows volume trends over time.



### 2. Core Financials (Revenue, Cost, Profit)

*Trainer Note: Explain that `Sales` has Quantity sold, while `Products` has Price and Cost. We teach this in two steps to show why Iterators beat Calculated Columns.*

**Method 1: The Beginner Approach (Calculated Columns - Not Recommended)**

*Add these columns to the `Sales` table:*

```dax
Revenue Column = Sales[OrderQuantity] * RELATED('Products'[ProductPrice])

```

```dax
Cost Column = Sales[OrderQuantity] * RELATED('Products'[ProductCost])

```

```dax
Profit Column = Sales[Revenue Column] - Sales[Cost Column]

```

*Then create measures to sum them:*

```dax
Total Revenue (Basic) = SUM(Sales[Revenue Column])

```

```dax
Total Cost (Basic) = SUM(Sales[Cost Column])

```

```dax
Total Profit (Basic) = SUM(Sales[Profit Column])

```

*The Problem:* Calculated columns consume RAM and inflate file size. Across millions of rows, this slows down model refreshes and performance.

**Method 2: The Pro Approach (Iterators - Recommended)**

Instead of storing row-level math physically, `SUMX` evaluates row-by-row in memory, sums the total, and discards the temporary column.

```dax
Total Revenue = 
SUMX(
    Sales, 
    Sales[OrderQuantity] * RELATED('Products'[ProductPrice])
)

```

```dax
Total Cost = 
SUMX(
    Sales, 
    Sales[OrderQuantity] * RELATED('Products'[ProductCost])
)

```

```dax
Total Profit = [Total Revenue] - [Total Cost]

```

* **Suggested Visual(s):**
* **Card (new):** Place `[Total Revenue]`, `[Total Cost]`, and `[Total Profit]` side-by-side in the top KPI header.
* **Clustered Bar / Column Chart:** **X-axis:** `'Categories'[CategoryName]` | **Y-axis:** `[Total Revenue]`, `[Total Cost]`, `[Total Profit]` — compares financial performance across product categories.
* **Waterfall Chart:** **Category:** `'Categories'[CategoryName]` | **Y-axis:** `[Total Profit]` — highlights which categories contribute most to profit.
* **Table (Validation Check):** Place `[Total Revenue (Basic)]` next to `[Total Revenue]` by `'Categories'[CategoryName]` to prove both methods return identical numbers.



### 3. Profit Margin (Safe Division)

*Trainer Note: Use `DIVIDE` instead of `/` to handle divide-by-zero cases cleanly.*

```dax
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

```

* **Suggested Visual(s):**
* **Gauge Chart:** **Value:** `[Profit Margin %]` | **Minimum:** `0` | **Maximum:** `1` (or `0.6`) | **Target:** e.g., `0.40` (40% company margin target).
* **Line Chart:** **X-axis:** `'Calendar'[Date]` (Year/Month) | **Y-axis:** `[Profit Margin %]` — tracks whether profitability is improving or eroding over time.
* **Clustered Bar Chart:** **Y-axis:** `'Subcategories'[SubcategoryName]` | **X-axis:** `[Profit Margin %]` — identifies high-margin vs. low-margin subcategories.



### 4. Basic Statistics (MIN, MAX, AVERAGE)

```dax
Average Order Quantity = AVERAGE(Sales[OrderQuantity])

```

```dax
Most Expensive Product = MAX('Products'[ProductPrice])

```

```dax
Least Expensive Product = MIN('Products'[ProductPrice])

```

* **Suggested Visual(s):**
* **Clustered Bar Chart:** **Y-axis:** `'Subcategories'[SubcategoryName]` | **X-axis:** `[Average Order Quantity]` — reveals which product types customers buy in bulk vs. single units.
* **Multi-row Card:** Add `[Most Expensive Product]` and `[Least Expensive Product]` to display the catalog price range.
* **Table:** **Columns:** `'Categories'[CategoryName]`, `[Least Expensive Product]`, `[Most Expensive Product]` — shows price spread inside each category.



---

## Module 2: Context Modifiers (`CALCULATE`)

*Objective: Learn the most powerful function in DAX. `CALCULATE` modifies the filter context of a measure.*

### 5. Demographic Analysis: High-Income Customers

```dax
Revenue (High Income) = 
CALCULATE(
    [Total Revenue], 
    'Customers'[AnnualIncome] >= 100000
)

```

* **Suggested Visual(s):**
* **Donut Chart:** **Values:** `[Revenue (High Income)]` alongside a companion "Rest of Revenue" measure (`[Total Revenue] - [Revenue (High Income)]`) to show share of total revenue.
* **Clustered Column Chart:** **X-axis:** `'Categories'[CategoryName]` | **Y-axis:** `[Total Revenue]`, `[Revenue (High Income)]` — highlights which categories appeal most to high-income buyers.



### 6. Geographical Analysis: North America vs. Rest of World

```dax
Revenue (North America) = 
CALCULATE(
    [Total Revenue], 
    'Territories'[Continent] = "North America"
)

```

```dax
Revenue (Europe & Pacific) = 
CALCULATE(
    [Total Revenue], 
    'Territories'[Continent] IN {"Europe", "Pacific"}
)

```

* **Suggested Visual(s):**
* **Filled Map / Azure Map:** **Location:** `'Territories'[Country]` | **Color / Bubble Size:** `[Total Revenue]` — visualizes global sales footprint.
* **Clustered Bar Chart:** **Y-axis:** `'Calendar'[Year]` | **X-axis:** `[Revenue (North America)]`, `[Revenue (Europe & Pacific)]` — compares regional growth side-by-side over time.



### 7. Managing Filter Context (`ALL`, `ALLSELECTED`, `ALLEXCEPT`)

**Example A: % of Grand Total Revenue (`ALL`)**

```dax
% of All Revenue = 
DIVIDE(
    [Total Revenue], 
    CALCULATE([Total Revenue], ALL('Sales'))
)

```

**Example B: % of Selected Revenue (`ALLSELECTED`)**

```dax
% of Selected Revenue = 
DIVIDE(
    [Total Revenue], 
    CALCULATE([Total Revenue], ALLSELECTED('Sales'))
)

```

**Example C: Retaining Specific Filters (`ALLEXCEPT`)**

```dax
Category Total Revenue = 
CALCULATE(
    [Total Revenue],
    ALLEXCEPT('Products', 'Products'[CategoryName])
)

```

* **Suggested Visual(s):**
* **Matrix Visual (Best for Comparison):** **Rows:** `'Categories'[CategoryName]` ➔ `'Subcategories'[SubcategoryName]` | **Values:** `[Total Revenue]`, `[% of All Revenue]`, `[% of Selected Revenue]`, `[Category Total Revenue]`. Add a **Year Slicer** on the page and click a single year so trainees can watch `[% of All Revenue]` stay anchored to the all-time total while `[% of Selected Revenue]` recalculates to 100% of the selected year.
* **100% Stacked Bar Chart:** **Y-axis:** `'Calendar'[Year]` | **X-axis:** `[Total Revenue]` | **Legend:** `'Categories'[CategoryName]` — visually mirrors the percentage breakdown.



---

## Module 3: Time Intelligence (Cumulative & Period-over-Period)

*Objective: Analyze trends over time. Requires the `Calendar` table.*

### 8. Cumulative Sales (YTD, QTD, MTD)

```dax
Revenue YTD = TOTALYTD([Total Revenue], 'Calendar'[Date])

```

```dax
Revenue QTD = TOTALQTD([Total Revenue], 'Calendar'[Date])

```

```dax
Revenue MTD = TOTALMTD([Total Revenue], 'Calendar'[Date])

```

* **Suggested Visual(s):**
* **Area Chart / Line Chart:** **X-axis:** `'Calendar'[Date]` (Year ➔ Month) | **Y-axis:** `[Revenue YTD]` — clearly shows the cumulative ramp-up and the January reset each year.
* **Line and Clustered Column Chart:** **X-axis:** `'Calendar'[Date]` | **Column Y-axis:** `[Total Revenue]` (monthly bars) | **Line Y-axis:** `[Revenue YTD]` (running total line).
* **KPI Visual:** **Value:** `[Revenue YTD]` | **Trend Axis:** `'Calendar'[Month]`.



### 9. Year-over-Year (YoY) Comparison

```dax
Revenue Same Period Last Year (SPLY) = 
CALCULATE(
    [Total Revenue], 
    SAMEPERIODLASTYEAR('Calendar'[Date])
)

```

```dax
Revenue YoY Growth $ = [Total Revenue] - [Revenue Same Period Last Year (SPLY)]

```

```dax
Revenue YoY Growth % = DIVIDE([Revenue YoY Growth $], [Revenue Same Period Last Year (SPLY)], 0)

```

* **Suggested Visual(s):**
* **Line and Clustered Column Chart:** **X-axis:** `'Calendar'[Month]` | **Column Y-axis:** `[Total Revenue]` (Current Year) | **Line Y-axis:** `[Revenue Same Period Last Year (SPLY)]` — instantly compares this year vs. last year.
* **KPI Visual:** **Value:** `[Total Revenue]` | **Target:** `[Revenue Same Period Last Year (SPLY)]` | **Trend Axis:** `'Calendar'[Month]`.
* **Card (new):** Display `[Revenue YoY Growth %]` with conditional formatting (green if > 0, red if < 0).



### 10. Month-over-Month (MoM) Comparison

```dax
Revenue Previous Month = 
CALCULATE(
    [Total Revenue], 
    PREVIOUSMONTH('Calendar'[Date])
)

```

```dax
Revenue MoM Growth % = 
DIVIDE(
    ([Total Revenue] - [Revenue Previous Month]), 
    [Revenue Previous Month], 
    0
)

```

* **Suggested Visual(s):**
* **Matrix:** **Rows:** `'Calendar'[Year]` ➔ `'Calendar'[Month]` | **Values:** `[Total Revenue]`, `[Revenue Previous Month]`, `[Revenue MoM Growth %]` — ideal for validating the month-to-month shift.
* **Clustered Column Chart:** **X-axis:** `'Calendar'[Month]` | **Y-axis:** `[Revenue MoM Growth %]` — highlights seasonal spikes and dips.



### 11. Trailing Twelve Months (TTM)

```dax
Revenue TTM (Trailing 12 Months) = 
CALCULATE(
    [Total Revenue],
    DATESINPERIOD('Calendar'[Date], MAX('Calendar'[Date]), -1, YEAR)
)

```

* **Suggested Visual(s):**
* **Line Chart:** **X-axis:** `'Calendar'[Date]` (Year/Month) | **Y-axis:** `[Revenue TTM (Trailing 12 Months)]` (optionally add `[Total Revenue]` as a dashed line to show how TTM smooths out monthly seasonality).



### 12. Role-Playing Dimensions (`USERELATIONSHIP`)

```dax
Revenue by Ship Date = 
CALCULATE(
    [Total Revenue],
    USERELATIONSHIP('Sales'[ShipDate], 'Calendar'[Date])
)

```

* **Suggested Visual(s):**
* **Clustered Column Chart:** **X-axis:** `'Calendar'[Month]` (filtered to a single year) | **Y-axis:** `[Total Revenue]` (Order Date) and `[Revenue by Ship Date]` — clearly exposes fulfillment lag between order placement and shipping.



---

## Module 4: Advanced Product & Customer Analytics

*Objective: Combine multiple concepts to generate deep business insights.*

### 13. Average Order Value (AOV)

```dax
Average Order Value (AOV) = DIVIDE([Total Revenue], [Total Orders], 0)

```

* **Suggested Visual(s):**
* **Card (new):** Top-line KPI for executive overview.
* **Line Chart:** **X-axis:** `'Calendar'[Date]` (Year/Month) | **Y-axis:** `[Average Order Value (AOV)]` — tracks whether basket sizes are growing over time.



### 14. Return Rate %

```dax
Total Returns = SUM('Returns'[ReturnQuantity])

```

```dax
Return Rate % = DIVIDE([Total Returns], [Total Items Sold], 0)

```

* **Suggested Visual(s):**
* **Scatter Chart:** **Details:** `'Subcategories'[SubcategoryName]` | **X-axis:** `[Total Revenue]` | **Y-axis:** `[Return Rate %]` | **Size:** `[Total Returns]` — immediately flags high-revenue products suffering from quality/return issues (top-right quadrant).
* **Card (new):** Display `[Return Rate %]` as an operational health KPI.



### 15. Dynamic Ranking & Top 3 Analysis (`RANKX` & `TOPN`)

```dax
Product Rank by Revenue = 
RANKX(ALL('Products'[ProductName]), [Total Revenue], , DESC, Dense)

```

```dax
Revenue of Top 3 Products = 
CALCULATE(
    [Total Revenue],
    TOPN(3, ALL('Products'[ProductName]), [Total Revenue], DESC)
)

```

* **Suggested Visual(s):**
* **Table (for `RANKX`):** **Columns:** `'Products'[ProductName]`, `[Total Revenue]`, `[Product Rank by Revenue]`. Sort ascending by rank or add a visual-level filter (`Product Rank by Revenue <= 10`) to build a leaderboard.
* **Card (new) / Donut Chart (for `TOPN`):** Display `[Revenue of Top 3 Products]` in a KPI card, or pair it with `[Total Revenue] - [Revenue of Top 3 Products]` in a Donut Chart to show revenue concentration.



### 16. Advanced Trend: 30-Day Moving Average

```dax
Revenue 30D Moving Avg = 
AVERAGEX(
    DATESINPERIOD(
        'Calendar'[Date], 
        LASTDATE('Calendar'[Date]), 
        -30, 
        DAY
    ),
    [Total Revenue]
)

```

* **Suggested Visual(s):**
* **Line and Clustered Column Chart:** **X-axis:** `'Calendar'[Date]` (Daily) | **Column Y-axis:** `[Total Revenue]` | **Line Y-axis:** `[Revenue 30D Moving Avg]` — makes daily volatility easy to read alongside the smoothed trend line.



---

## Module 5: Customer Demographics & Behavior

### 17. Customer Age & Age Buckets (Calculated Columns)

**Approach 1: Two Separate Columns**

```dax
Age = DATEDIFF('Customers'[BirthDate], DATE(2022, 12, 31), YEAR)

```

```dax
Age Bucket = 
SWITCH(
    TRUE(),
    'Customers'[Age] < 30, "Under 30",
    'Customers'[Age] >= 30 && 'Customers'[Age] <= 45, "30 - 45",
    'Customers'[Age] > 45 && 'Customers'[Age] <= 60, "46 - 60",
    "Over 60"
)

```

**Alternative: Single Column using Variables (`VAR`)**

```dax
Age Bucket (Single Column) = 
VAR CurrentAge = DATEDIFF('Customers'[BirthDate], DATE(2022, 12, 31), YEAR)
RETURN
    SWITCH(
        TRUE(),
        CurrentAge < 30, "Under 30",
        CurrentAge >= 30 && CurrentAge <= 45, "30 - 45",
        CurrentAge > 45 && CurrentAge <= 60, "46 - 60",
        "Over 60"
    )

```

* **Suggested Visual(s):**
* **Clustered Column Chart (Histogram):** **X-axis:** `'Customers'[Age Bucket]` | **Y-axis:** `[Total Revenue]` (or `[Active Customers]`) — identifies core buying demographics.
* **100% Stacked Bar Chart:** **Y-axis:** `'Categories'[CategoryName]` | **X-axis:** `[Total Revenue]` | **Legend:** `'Customers'[Age Bucket]` — shows which age groups prefer which product categories.



### 18. Active Customers & Revenue Per Customer

```dax
Active Customers = DISTINCTCOUNT(Sales[CustomerKey])

```

```dax
Revenue per Customer = DIVIDE([Total Revenue], [Active Customers], 0)

```

* **Suggested Visual(s):**
* **Line Chart:** **X-axis:** `'Calendar'[Date]` (Year/Month) | **Y-axis:** `[Active Customers]` — tracks customer acquisition and retention trends.
* **Scatter Chart:** **Details:** `'Territories'[Region]` | **X-axis:** `[Active Customers]` | **Y-axis:** `[Revenue per Customer]` — compares high-volume regions against high-spend-per-customer regions.



---

## Module 6: Inventory & Fulfillment Analysis

### 19. Days in Stock (Calculated Column)

```dax
Days in Stock = DATEDIFF(Sales[StockDate], Sales[OrderDate], DAY)

```

### 20. Average Days in Stock (Measure)

```dax
Avg Days in Stock = AVERAGE(Sales[Days in Stock])

```

* **Suggested Visual(s):**
* **Table (for Calculated Column):** **Columns:** `Sales[OrderNumber]`, `Sales[StockDate]`, `Sales[OrderDate]`, `Sales[Days in Stock]` — validates the row-level math.
* **Clustered Bar Chart (for Measure):** **Y-axis:** `'Categories'[CategoryName]` (drill down to `'Subcategories'[SubcategoryName]`) | **X-axis:** `[Avg Days in Stock]` — pinpoints slow-moving inventory.
* **Line Chart:** **X-axis:** `'Calendar'[Date]` (Year/Month) | **Y-axis:** `[Avg Days in Stock]` — monitors fulfillment efficiency over time.



---

## Best Practices for the Trainee

1. **Measure Folders:** Group measures into folders in the Model View (e.g., `1. Core`, `2. Time Intelligence`, `3. Customers`).
2. **Formatting:** Use the ribbon to set proper data types (Currency, Percentage, Whole Number).
3. **Commenting:** Use `//` for inline documentation.

---

## Module 7: Common DAX Functions Reference

*(All functions, examples, `KEEPFILTERS` vs. normal filtering, and `CROSSFILTER()` deep dives remain unchanged—see earlier modules for full visual recommendations on the core measures.)*

### Category: Date & Time Functions

* **`CALENDAR`**: `Calendar = CALENDAR(DATE(2020,1,1), DATE(2022,12,31))`
* **`CALENDARAUTO`**: `Calendar = CALENDARAUTO()`
* **`DATEDIFF`**: `DaysToShip = DATEDIFF(Sales[OrderDate], Sales[ShipDate], DAY)`
* **`DATE`**: `Start2022 = DATE(2022, 1, 1)`
* **`YEAR` / `MONTH` / `DAY`**: `OrderYear = YEAR(Sales[OrderDate])`
* **`WEEKDAY`**: `DayOfWeek = WEEKDAY('Calendar'[Date], 2)`
* **`TODAY` / `NOW`**: `TodayDate = TODAY()`
* **`EDATE`**: `NextMonth = EDATE(Sales[OrderDate], 1)`

### Category: Logical Functions

* **`IF`**: `IsHighValue = IF([Total Revenue] > 100, "Yes", "No")`
* **`SWITCH`**: `RegionName = SWITCH('Territories'[Country], "USA", "North America", "Canada", "North America", "Other")`
* **`AND` / `OR` / `NOT`**: `Eligible = IF(AND([Age] > 18, [HomeOwner] = "Y"), 1, 0)`
* **`IFERROR`**: `SafeResult = IFERROR([Val1]/[Val2], 0)`
* **`COALESCE`**: `DisplayName = COALESCE('Customers'[Prefix], "Mr./Ms.")`

### Category: Mathematical & Trigonometric Functions

* **`SUM`**: `TotalQty = SUM(Sales[OrderQuantity])`
* **`SUMX`**: `TotalRev = SUMX(Sales, Sales[OrderQuantity] * RELATED('Products'[ProductPrice]))`
* **`DIVIDE`**: `Margin = DIVIDE([Profit], [Revenue], 0)`
* **`ROUND` / `UP` / `DOWN`**: `RoundedPrice = ROUND('Products'[ProductPrice], 0)`
* **`INT` / `ABS`**: `WholeNumber = INT(4.9)`
* **`PRODUCT` / `PRODUCTX`**: `CompoundGrowth = PRODUCTX(GrowthTable, [GrowthRate] + 1)`

### Category: Statistical Functions

* **`AVERAGE` / `AVERAGEX`**: `AvgOrderValue = AVERAGEX(VALUES(Sales[OrderNumber]), [Total Revenue])`
* **`COUNT` / `COUNTA`**: `OrderCount = COUNT(Sales[OrderNumber])`
* **`COUNTROWS`**: `TotalCustomers = COUNTROWS('Customers')`
* **`DISTINCTCOUNT`**: `UniqueProductsSold = DISTINCTCOUNT(Sales[ProductKey])`
* **`MIN` / `MAX`**: `MinPrice = MIN('Products'[ProductPrice])`
* **`MINX` / `MAXX`**: `MaxProfitByCat = MAXX('Categories', [Total Profit])`
* **`STDEV.S` / `VAR.S`**: `SalesVariance = VAR.S(Sales[OrderQuantity])`

### Category: Text Functions

* **`CONCATENATE` / `&`**: `FullName = 'Customers'[FirstName] & " " & 'Customers'[LastName]`
* **`UPPER` / `LOWER`**: `UpperEmail = UPPER('Customers'[EmailAddress])`
* **`FORMAT`**: `MonthLabel = FORMAT('Calendar'[Date], "MMM YYYY")`
* **`LEFT` / `RIGHT` / `MID`**: `AreaCode = LEFT('Customers'[Phone], 3)`
* **`LEN` / `TRIM`**: `CleanName = TRIM('Customers'[FirstName])`
* **`SUBSTITUTE` / `REPLACE`**: `CleanPhone = SUBSTITUTE('Customers'[Phone], "-", "")`
* **`SEARCH` / `FIND`**: `HasBike = IFERROR(SEARCH("Bike", 'Products'[ProductName]), 0)`

### Category: Time Intelligence Functions

* **`TOTALYTD`**: `SalesYTD = TOTALYTD([Total Revenue], 'Calendar'[Date])`
* **`TOTALQTD` / `TOTALMTD`**: `SalesMTD = TOTALMTD([Total Revenue], 'Calendar'[Date])`
* **`SAMEPERIODLASTYEAR`**: `SalesLY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Calendar'[Date]))`
* **`DATEADD`**: `PrevQuarter = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, QUARTER))`
* **`DATESINPERIOD`**: `RollingYear = CALCULATE([Total Revenue], DATESINPERIOD('Calendar'[Date], MAX('Calendar'[Date]), -1, YEAR))`
* **`PREVIOUSMONTH` / `NEXTMONTH`**: `LastMonthSales = CALCULATE([Total Revenue], PREVIOUSMONTH('Calendar'[Date]))`
* **`PARALLELPERIOD`**: `FullLastYear = CALCULATE([Total Revenue], PARALLELPERIOD('Calendar'[Date], -1, YEAR))`
* **`LASTDATE` / `FIRSTDATE`**: `LastSale = LASTDATE(Sales[OrderDate])`

### Category: Filter & Table Functions

* **`CALCULATE`**: `BikesRevenue = CALCULATE([Total Revenue], 'Categories'[CategoryName] = "Bikes")`
* **`FILTER`**: `ExpensiveProducts = FILTER('Products', 'Products'[ProductPrice] > 2000)`
* **`ALL`**: `TotalModelSales = CALCULATE([Total Revenue], ALL(Sales))`
* **`ALLEXCEPT`**: `CategorySales = CALCULATE([Total Revenue], ALLEXCEPT('Products', 'Categories'[CategoryName]))`
* **`ALLSELECTED`**: `VisibleSales = CALCULATE([Total Revenue], ALLSELECTED(Sales))`
* **`VALUES` / `DISTINCT`**: `CustomerList = VALUES('Customers'[CustomerKey])`
* **`RELATED`**: `Price = Sales[OrderQuantity] * RELATED('Products'[ProductPrice])`
* **`RELATEDTABLE`**: `HasReturns = IF(COUNTROWS(RELATEDTABLE('Returns')) > 0, "Yes", "No")`
* **`TOPN`**: `Top5Revenue = CALCULATE([Total Revenue], TOPN(5, ALL('Products'[ProductName]), [Total Revenue], DESC))`
* **`RANKX`**: `ProductRank = RANKX(ALL('Products'[ProductName]), [Total Revenue])`
* **`KEEPFILTERS`**: `StrictFilter = CALCULATE([Total Revenue], KEEPFILTERS('Territories'[Country] = "France"))`
* **`USERELATIONSHIP`**: `ShippedRevenue = CALCULATE([Total Revenue], USERELATIONSHIP('Sales'[ShipDate], 'Calendar'[Date]))`

---

### Comparison: Normal Filtering vs. KEEPFILTERS

* **Normal Filtering (Overwrite):** `CALCULATE([Measure], Table[Column] = "Value")` performs an implicit `ALL(Table[Column])` before applying the new filter—ideal for fixed KPIs.
* **`KEEPFILTERS` (Intersect):** `CALCULATE([Measure], KEEPFILTERS(Table[Column] = "Value"))` layers the new filter on top of existing slicers and visual rows using AND logic—ideal for respecting row labels in a matrix or table.

### Managing Relationships: Using CROSSFILTER()

* **Enable `Both` temporarily:** `Unique Products Sold = CALCULATE(COUNTROWS('Products'), CROSSFILTER('Sales'[ProductKey], 'Products'[ProductKey], Both))`
* **Disable temporarily (`None`):** `All-Time Customer Revenue = CALCULATE([Total Revenue], CROSSFILTER('Sales'[OrderDate], 'Calendar'[Date], None))`
* **Dimension-to-Dimension:** `Customers Who Bought Bikes = CALCULATE(DISTINCTCOUNT('Customers'[CustomerKey]), 'Categories'[CategoryName] = "Bikes", CROSSFILTER('Sales'[CustomerKey], 'Customers'[CustomerKey], Both))`

---

## Module 8: Practice Exercises

**Exercise 1: Basic Filtering (`Revenue (Clothing)`)**

* **Suggested Visual:** **Card (new)** for the KPI figure, or **Clustered Column Chart** (`'Calendar'[Year]` on X-axis, `[Revenue (Clothing)]` on Y-axis).

**Exercise 2: Advanced Time Intelligence (`Profit SPLY` & `Profit YoY Growth %`)**

* **Suggested Visual:** **Line and Clustered Column Chart** (`'Calendar'[Month]` on X-axis, `[Total Profit]` as columns, `[Profit SPLY]` as line) paired with a **KPI Visual** for `[Profit YoY Growth %]`.

**Exercise 3: Iterators (`Total Promo Cost`)**

* **Suggested Visual:** **Stacked Column Chart** (`'Calendar'[Year]` on X-axis, `[Total Cost]` and `[Total Promo Cost]` stacked on Y-axis) to visualize promo cost impact.

**Exercise 4: Cross-Filtering (`Territories Selling Accessories`)**

* **Suggested Visual:** **Card (new)** showing the distinct count, or a **Filled Map** (`'Territories'[Country]` on Location, `[Territories Selling Accessories]` on Color saturation) to highlight active markets.

### Answer Key

```dax
// Exercise 1
Revenue (Clothing) = 
CALCULATE([Total Revenue], 'Categories'[CategoryName] = "Clothing")

// Exercise 2
Profit SPLY = 
CALCULATE([Total Profit], SAMEPERIODLASTYEAR('Calendar'[Date]))

Profit YoY Growth % = 
DIVIDE(([Total Profit] - [Profit SPLY]), [Profit SPLY], 0)

// Exercise 3
Total Promo Cost = 
SUMX(Sales, Sales[OrderQuantity] * 5.00)

// Exercise 4
Territories Selling Accessories = 
CALCULATE(
    DISTINCTCOUNT('Territories'[SalesTerritoryKey]),
    'Categories'[CategoryName] = "Accessories",
    CROSSFILTER('Sales'[TerritoryKey], 'Territories'[SalesTerritoryKey], Both)
)

```

