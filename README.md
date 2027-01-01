# 📦 From Stockouts to Action | Inventory Optimization Dashboard

A three-page Power BI report built for the **ZoomCharts Inventory Optimization Challenge (December 2026)**. It follows one question: *we are losing sales to empty shelves, so what should we order, from whom and how urgently?*

> **Live report:** [Interactive Link](https://app.powerbi.com/view?r=eyJrIjoiOGMwYmMxYTQtMjc1Ny00MWNkLTllOGUtN2NjZDY5MGI0NWVjIiwidCI6IjQ2NTRiNmYxLTBlNDctNDU3OS1hOGExLTAyZmU5ZDk0M2M3YiIsImMiOjl9)

> **Author:** Crystal | [LinkedIn](https://www.linkedin.com/in/crystal-andrea-dsouza-641196286)

Page 1: Inventory Overview

<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/3400d755-1bb4-458d-ad18-2f841da58561" />

Page 2: Reorder Priorities

<img width="1280" height="720" alt="Slide2" src="https://github.com/user-attachments/assets/10669ed8-b6b5-450e-86ef-e18b780b4cc4" />

Page 3: Supplier Performance

<img width="1280" height="720" alt="Slide3" src="https://github.com/user-attachments/assets/363cc0d5-d11a-4b86-8477-412bf7dfa486" />

---

## Key findings

| Finding | Number |
|---|---|
| Lost sales at list price | €5.63M (121,562 units) |
| Fill rate vs 95% target | 88.0% |
| Peak month for lost sales | November 2025, €983K |
| Electronics share of lost sales | 57% |
| Vistula Hub share of lost sales | 32% |
| Share of lost sales from the top 5 products | 36% |
| Lanes to reorder on 31 December | 196, of which 13 are out of stock |
| Suggested order | 14,218 units, €446K |
| Out-of-stock lanes with an overdue purchase order | 7 of 13 |
| Supplier OTIF vs 90% target | 81.6% |
| Late receipts | 12.3%, averaging 5.2 days late |
| Meridian Imports | 52% OTIF, yet 35% of the suggested order value |

A *lane* is one product at one warehouse.

---

## Report pages and charts

### Page 1: Inventory Overview
*Where are we losing sales?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | Lost sales, fill rate, stock value, lanes to reorder, supplier OTIF | The line under each number gives the change, target gap or action needed |
| Lost sales and fill rate by month | Drill Down Combo PRO | Lost sales (columns) and fill rate (line) | November is the worst month: the highest column and the lowest fill rate (73.4%) |
| Lost sales by category | Drill Down Donut PRO | Category, then subcategory | Electronics is more than half the problem |
| Lost sales by warehouse | Drill Down Combo Bar PRO | Lost sales per hub | Vistula Hub is well ahead of the rest |
| Top 5 products | Table | Lost sales, fill rate, days of cover | Data bars show size, colours flag weak fill rate and low cover |

### Page 2: Reorder Priorities
*What should we order now?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | Lanes to reorder, stockouts, order units, order value, margin at risk | The size of today's ordering job |
| Action list | Table | Each lane with priority, cover, stock, open orders, purchase order follow-up, extra units to order and value | Sorted by margin at risk, so work from the top. A slicer filters by priority |
| Order value by supplier | Drill Down Combo Bar PRO | Where the order money goes | Meridian Imports and Pacific Link take the most |
| Order value by category | Drill Down Donut PRO | Restock budget split | Electronics needs 54% |

### Page 3: Supplier Performance
*Which suppliers need attention?*

| Visual | Type | What it shows | How to read it |
|---|---|---|---|
| KPI cards | Card | OTIF, on time, in full, average lead days, delay on late receipts | Overall delivery health |
| Lead time vs OTIF | Drill Down Scatter PRO | One bubble per supplier | Lower and further right is worse: slower and less reliable |
| Supplier scorecard | Table | Rating rules, delivery measures, late share and affected lanes | *Escalate* suppliers need a conversation first |
| Monthly OTIF | Drill Down Combo PRO | Delivery performance over time with a 90% target line | The 90% target was missed in all 12 months |
| Stock and unmet demand | Drill Down Combo PRO | Stock at period end against unmet demand | Click a month to drill into warehouses, then products |

**Slicers on every page:** Country, Warehouse, Lifecycle, with a reset button.

---

## Dynamic titles

Chart headlines are measures, so they change with the filters and state the point of the chart.

| Chart | Example title |
|---|---|
| Monthly trend | `Lost sales peaked in Nov 2025 at €983K` |
| Category donut | `Electronics drives 57% of lost sales` |
| Warehouse bars | `Vistula Hub leads with 32% of all lost sales` |
| Action list | `196 to reorder, ranked by margin at risk` |
| Scatter | `Meridian Imports is least reliable: 52% OTIF, 14-day lead time` |
| Scorecard | `2 of 8 suppliers need escalation` |
| Stock trend | `Nov 2025: 21.8K units unmet while 20.2K sat in stock` |

---

## Data model

Star schema, with single-direction, many-to-one relationships.

```mermaid
erDiagram
    DimDate ||--o{ FactInventoryDaily : DateKey
    DimProduct ||--o{ FactInventoryDaily : ProductKey
    DimWarehouse ||--o{ FactInventoryDaily : WarehouseKey
    DimSupplier ||--o{ FactInventoryDaily : SupplierKey
```

Supporting tables: `_Measures` and a disconnected `Priority List` for the priority slicer.

**Calculated columns and table**

```dax
Month Year = FORMAT ( DimDate[Date], "mmm yyyy" )      -- sorted by YearMonthKey
Month Name = FORMAT ( DimDate[Date], "mmm" )           -- sorted by Month

Priority List =
DATATABLE (
    "Priority", STRING,
    "Order", INTEGER,
    { { "Out of stock", 1 }, { "At risk", 2 }, { "Reorder", 3 } }
)
```

---

## Assumptions
These are my own choices and can be changed:
- **Reorder point** = daily demand rate × (planned lead days + review days) + safety stock
- **Order quantity** = the gap to the reorder point, rounded up to pack size, at least the minimum order quantity
- **Margin at risk** = expected shortfall during lead time × unit margin
- **Targets:** fill rate 95%, OTIF 90%
- Stock figures are taken at the last date in the selected period

---

## Measures
All measures are organised in display folders. Click a folder to expand it.

<details>
<summary><b>📁 01 Sales & Service</b> (7)</summary>

| Measure | What it does |
|---|---|
| `Demand Units` | Units customers wanted |
| `Sold Units` | Units actually sold |
| `Lost Units` | Demand that could not be met |
| `Fill Rate %` | Sold units as a share of demand |
| `Sales EUR` | Sales at list price |
| `Lost Sales EUR` | Value of lost units at list price |
| `Lost Margin EUR` | Margin missed on lost units |

```dax
Demand Units = SUM ( FactInventoryDaily[DemandUnits] )

Sold Units = SUM ( FactInventoryDaily[SoldUnits] )

Lost Units = SUM ( FactInventoryDaily[LostUnits] )

Fill Rate % = DIVIDE ( [Sold Units], [Demand Units] )

Sales EUR = SUMX ( FactInventoryDaily, FactInventoryDaily[SoldUnits] * RELATED ( DimProduct[UnitPriceEUR] ) )

Lost Sales EUR = SUMX ( FactInventoryDaily, FactInventoryDaily[LostUnits] * RELATED ( DimProduct[UnitPriceEUR] ) )

Lost Margin EUR =
SUMX (
    FactInventoryDaily,
    FactInventoryDaily[LostUnits]
        * ( RELATED ( DimProduct[UnitPriceEUR] ) - RELATED ( DimProduct[UnitCostEUR] ) )
)
```

</details>

<details>
<summary><b>📁 02 Trend</b> (2)</summary>

| Measure | What it does |
|---|---|
| `Lost Sales PM EUR` | Lost sales in the previous month |
| `Lost Sales MoM %` | Latest month in view vs the month before |

```dax
Lost Sales PM EUR = CALCULATE ( [Lost Sales EUR], DATEADD ( DimDate[Date], -1, MONTH ) )

Lost Sales MoM % =
VAR LastDay = MAX ( DimDate[Date] )
VAR Cur =
    CALCULATE ( [Lost Sales EUR], DATESBETWEEN ( DimDate[Date], EOMONTH ( LastDay, -1 ) + 1, EOMONTH ( LastDay, 0 ) ) )
VAR Prior =
    CALCULATE ( [Lost Sales EUR], DATESBETWEEN ( DimDate[Date], EOMONTH ( LastDay, -2 ) + 1, EOMONTH ( LastDay, -1 ) ) )
RETURN
    DIVIDE ( Cur - Prior, Prior )
```

</details>

<details>
<summary><b>📁 03 Stock Position</b> (6)</summary>

| Measure | What it does |
|---|---|
| `Snapshot Date Key` | Last date in the selected period |
| `Closing Units` | Stock on hand at that date |
| `Open PO Units` | Units already on order |
| `Stock Value EUR` | Stock on hand at cost |
| `Daily Demand Rate` | 28-day demand rate |
| `Days of Cover` | Days the stock will last |

```dax
Snapshot Date Key = MAX ( DimDate[DateKey] )

Closing Units =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, FactInventoryDaily[DateKey] = d ),
        FactInventoryDaily[ClosingUnits]
    )

Open PO Units =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, FactInventoryDaily[DateKey] = d ),
        FactInventoryDaily[OpenPOUnits]
    )

Stock Value EUR =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, FactInventoryDaily[DateKey] = d ),
        FactInventoryDaily[ClosingUnits] * RELATED ( DimProduct[UnitCostEUR] )
    )

Daily Demand Rate =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE ( FactInventoryDaily, FactInventoryDaily[DateKey] = d ),
        FactInventoryDaily[DemandRate28]
    )

Days of Cover = DIVIDE ( [Closing Units], [Daily Demand Rate] )
```

</details>

<details>
<summary><b>📁 04 Reorder</b> (9)</summary>

| Measure | What it does |
|---|---|
| `Reorder Point Units` | Stock level that triggers an order |
| `Suggested Order Units` | Quantity to order, respecting pack size and minimum |
| `Suggested Order Value EUR` | Order quantity at cost |
| `Lanes to Reorder` | Lanes at or below reorder point |
| `Stockout Lanes` | Lanes with no stock |
| `Margin at Risk EUR` | Margin exposed during lead time |
| `Priority` | Out of stock, At risk or Reorder |
| `PO Due Date` | Due date of the open order |
| `PO Follow Up` | Chase overdue orders or show the due date |

```dax
Reorder Point Units =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE (
            FactInventoryDaily,
            FactInventoryDaily[DateKey] = d,
            FactInventoryDaily[IsOrderable] = 1
        ),
        VAR Pos = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR ROP =
            FactInventoryDaily[DemandRate28]
                * ( FactInventoryDaily[PlannedLeadDays] + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        RETURN
            ROP
    )

Suggested Order Units =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE (
            FactInventoryDaily,
            FactInventoryDaily[DateKey] = d,
            FactInventoryDaily[IsOrderable] = 1
        ),
        VAR Pos = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR ROP =
            FactInventoryDaily[DemandRate28]
                * ( FactInventoryDaily[PlannedLeadDays] + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        VAR Pack = RELATED ( DimProduct[PackSize] )
        VAR MOQ = RELATED ( DimProduct[MinOrderQty] )
        RETURN
            IF ( Pos <= ROP, MAX ( MOQ, CEILING ( ROP - Pos, Pack ) ) )
    )

Suggested Order Value EUR =
SUMX (
    SUMMARIZE ( FactInventoryDaily, DimProduct[ProductKey], DimProduct[UnitCostEUR] ),
    [Suggested Order Units] * DimProduct[UnitCostEUR]
)

Lanes to Reorder =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE (
            FactInventoryDaily,
            FactInventoryDaily[DateKey] = d,
            FactInventoryDaily[IsOrderable] = 1
        ),
        VAR Pos = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR ROP =
            FactInventoryDaily[DemandRate28]
                * ( FactInventoryDaily[PlannedLeadDays] + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        RETURN
            IF ( Pos <= ROP, 1 )
    )

Stockout Lanes =
VAR d = [Snapshot Date Key]
RETURN
    COUNTROWS (
        CALCULATETABLE (
            FactInventoryDaily,
            FactInventoryDaily[DateKey] = d,
            FactInventoryDaily[IsOrderable] = 1,
            FactInventoryDaily[ClosingUnits] = 0
        )
    )

Margin at Risk EUR =
VAR d = [Snapshot Date Key]
RETURN
    SUMX (
        CALCULATETABLE (
            FactInventoryDaily,
            FactInventoryDaily[DateKey] = d,
            FactInventoryDaily[IsOrderable] = 1
        ),
        VAR Pos = FactInventoryDaily[ClosingUnits] + FactInventoryDaily[OpenPOUnits]
        VAR ROP =
            FactInventoryDaily[DemandRate28]
                * ( FactInventoryDaily[PlannedLeadDays] + FactInventoryDaily[ReviewDays] )
                + FactInventoryDaily[SafetyStockUnits]
        VAR Short =
            MAX ( 0, FactInventoryDaily[DemandRate28] * FactInventoryDaily[PlannedLeadDays] - Pos )
        RETURN
            Short
                * ( RELATED ( DimProduct[UnitPriceEUR] ) - RELATED ( DimProduct[UnitCostEUR] ) )
    )

Priority =
IF (
    NOT ISBLANK ( [Lanes to Reorder] ),
    SWITCH (
        TRUE (),
        [Closing Units] = 0, "Out of stock",
        [Margin at Risk EUR] > 0, "At risk",
        "Reorder"
    )
)

PO Due Date =
VAR d = [Snapshot Date Key]
RETURN
    CALCULATE (
        MIN ( FactInventoryDaily[OpenPODueDate] ),
        FactInventoryDaily[DateKey] = d,
        FactInventoryDaily[OpenPOUnits] > 0
    )

PO Follow Up =
VAR Due = [PO Due Date]
VAR AsOf = MAX ( DimDate[Date] )
RETURN
    IF (
        NOT ISBLANK ( [Lanes to Reorder] ),
        SWITCH (
            TRUE (),
            ISBLANK ( Due ), "No open order",
            Due < AsOf, "Chase: " & INT ( AsOf - Due ) & "d late",
            "Due " & FORMAT ( Due, "d mmm" )
        )
    )
```

</details>

<details>
<summary><b>📁 05 Supplier</b> (9)</summary>

| Measure | What it does |
|---|---|
| `Receipt Lines` | Deliveries received |
| `On Time %` | Share delivered on time |
| `In Full %` | Share delivered complete |
| `OTIF %` | Share on time and in full |
| `Avg Lead Days` | Average actual lead time |
| `Avg Late Days` | Average delay |
| `Supplier Rating` | Reliable, Watch or Escalate |
| `Late Receipts %` | Share of receipts that arrived late |
| `Days Late When Late` | Average delay of late receipts only |

```dax
Receipt Lines = SUM ( FactInventoryDaily[ReceiptLines] )

On Time % = DIVIDE ( SUM ( FactInventoryDaily[OnTimeReceiptLines] ), [Receipt Lines] )

In Full % = DIVIDE ( SUM ( FactInventoryDaily[InFullReceiptLines] ), [Receipt Lines] )

OTIF % = DIVIDE ( SUM ( FactInventoryDaily[OTIFReceiptLines] ), [Receipt Lines] )

Avg Lead Days = DIVIDE ( SUM ( FactInventoryDaily[ActualLeadDays] ), [Receipt Lines] )

Avg Late Days = DIVIDE ( SUM ( FactInventoryDaily[LateDays] ), [Receipt Lines] )

Supplier Rating =
SWITCH (
    TRUE (),
    ISBLANK ( [OTIF %] ), BLANK (),
    [OTIF %] >= [OTIF Target], "Reliable",
    [OTIF %] >= [OTIF Target] - 0.1, "Watch",
    "Escalate"
)

Late Receipts % =
DIVIDE ( [Receipt Lines] - SUM ( FactInventoryDaily[OnTimeReceiptLines] ), [Receipt Lines] )

Days Late When Late =
DIVIDE ( SUM ( FactInventoryDaily[LateDays] ), [Receipt Lines] - SUM ( FactInventoryDaily[OnTimeReceiptLines] ) )
```

</details>

<details>
<summary><b>📁 06 Titles</b> (17)</summary>

| Measure | What it does |
|---|---|
| `Title Period` | Date range in view |
| `Title Scope` | Warehouse and category in view |
| `Page Subtitle` | Line under each page title |
| `T Lost Trend` | Peak month headline |
| `T Lost Category` | Top category headline |
| `T Lost Warehouse` | Top warehouse headline |
| `T Top Products` | Top 5 share headline |
| `T Order List` | Action list headline |
| `T Order Supplier` | Top supplier by order value |
| `T Order Category` | Top category by order value |
| `T Supplier Scatter` | Least reliable supplier |
| `T Supplier Delivery` | Suppliers needing escalation |
| `T OTIF Trend` | Months below target |
| `T Stock Trend` | Peak month for lost units |
| `Reorder Subtitle` | Dated subtitle for the Reorder page |
| `Stock Trend Subtitle` | Drill instruction |
| `Rating Rules` | Explains supplier ratings |

```dax
Title Period =
VAR a = MIN ( DimDate[Date] )
VAR b = MAX ( DimDate[Date] )
RETURN
    IF (
        FORMAT ( a, "yyyymm" ) = FORMAT ( b, "yyyymm" ),
        FORMAT ( b, "mmm yyyy" ),
        FORMAT ( a, "mmm yyyy" ) & " to " & FORMAT ( b, "mmm yyyy" )
    )

Title Scope = SELECTEDVALUE ( DimWarehouse[Warehouse], "All warehouses" ) & " | " & SELECTEDVALUE ( DimProduct[Category], "All categories" )

Page Subtitle = [Title Scope] & " | " & [Title Period]

T Lost Trend =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimDate[Month Year] ), "@v", [Lost Sales EUR] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR TopName = MAXX ( Best, DimDate[Month Year] )
VAR TopValue = MAXX ( Best, [@v] )
RETURN
    "Lost sales peaked in " & TopName & " at " & "€" & FORMAT ( TopValue / 1000, "0" ) & "K"

T Lost Category =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimProduct[Category] ), "@v", [Lost Sales EUR] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR TopName = MAXX ( Best, DimProduct[Category] )
VAR TopValue = MAXX ( Best, [@v] )
VAR Share = DIVIDE ( TopValue, SUMX ( T, [@v] ) )
RETURN
    IF ( COUNTROWS ( T ) = 1, TopName & " lost sales total " & "€" & FORMAT ( TopValue / 1000, "0" ) & "K", TopName & " drives " & FORMAT ( Share, "0%" ) & " of lost sales" )

T Lost Warehouse =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimWarehouse[Warehouse] ), "@v", [Lost Sales EUR] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR TopName = MAXX ( Best, DimWarehouse[Warehouse] )
VAR TopValue = MAXX ( Best, [@v] )
VAR Share = DIVIDE ( TopValue, SUMX ( T, [@v] ) )
RETURN
    IF ( COUNTROWS ( T ) = 1, TopName & " lost " & "€" & FORMAT ( TopValue / 1000, "0" ) & "K" & " in sales", TopName & " leads with " & FORMAT ( Share, "0%" ) & " of all lost sales" )

T Top Products =
VAR P = ALL ( DimProduct[Product] )
VAR Top5 = SUMX ( TOPN ( 5, P, [Lost Sales EUR] ), [Lost Sales EUR] )
VAR Total = CALCULATE ( [Lost Sales EUR], P )
RETURN
    "Just 5 products cause " & FORMAT ( DIVIDE ( Top5, Total ), "0%" ) & " of lost sales"

T Order List =
FORMAT ( [Lanes to Reorder] + 0, "#,0" ) & " to reorder, ranked by margin at risk"

T Order Supplier =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimSupplier[Supplier] ), "@v", [Suggested Order Value EUR] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR TopName = MAXX ( Best, DimSupplier[Supplier] )
VAR TopValue = MAXX ( Best, [@v] )
VAR Share = DIVIDE ( TopValue, SUMX ( T, [@v] ) )
RETURN
    IF ( COUNTROWS ( T ) = 1, TopName & " order value is " & "€" & FORMAT ( TopValue / 1000, "0" ) & "K", TopName & " takes " & FORMAT ( Share, "0%" ) & " of the order value" )

T Order Category =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimProduct[Category] ), "@v", [Suggested Order Value EUR] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR TopName = MAXX ( Best, DimProduct[Category] )
VAR TopValue = MAXX ( Best, [@v] )
VAR Share = DIVIDE ( TopValue, SUMX ( T, [@v] ) )
RETURN
    IF ( COUNTROWS ( T ) = 1, TopName & " restock needs " & "€" & FORMAT ( TopValue / 1000, "0" ) & "K", TopName & " needs " & FORMAT ( Share, "0%" ) & " of the restock budget" )

T Supplier Scatter =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimSupplier[Supplier] ), "@v", [OTIF %] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], ASC )
VAR TopName = MAXX ( Best, DimSupplier[Supplier] )
VAR TopValue = MAXX ( Best, [@v] )
VAR _Lead = CALCULATE ( [Avg Lead Days], DimSupplier[Supplier] = TopName )
RETURN
    TopName & IF ( COUNTROWS ( T ) > 1, " is least reliable: ", ": " )
        & FORMAT ( TopValue, "0%" ) & " OTIF, " & FORMAT ( _Lead, "0" ) & "-day lead time"

T Supplier Delivery =
VAR S = VALUES ( DimSupplier[Supplier] )
VAR Bad = COUNTROWS ( FILTER ( S, [Supplier Rating] = "Escalate" ) ) + 0
VAR Total = COUNTROWS ( FILTER ( S, NOT ISBLANK ( [OTIF %] ) ) ) + 0
RETURN
    Bad & " of " & Total & " suppliers need escalation"

T OTIF Trend =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimDate[Month Year] ), "@v", [OTIF %] ), NOT ISBLANK ( [@v] ) )
VAR Missed = COUNTROWS ( FILTER ( T, [@v] < [OTIF Target] ) ) + 0
RETURN
    SELECTEDVALUE ( DimSupplier[Supplier], "OTIF" ) & " missed target in "
        & Missed & " of " & COUNTROWS ( T ) & " months"

T Stock Trend =
VAR T =
    FILTER ( ADDCOLUMNS ( VALUES ( DimDate[Month Year] ), "@v", [Lost Units] ), NOT ISBLANK ( [@v] ) )
VAR Best = TOPN ( 1, T, [@v], DESC )
VAR PeakMonth = MAXX ( Best, DimDate[Month Year] )
VAR Unmet = MAXX ( Best, [@v] )
VAR Stock = CALCULATE ( [Closing Units], DimDate[Month Year] = PeakMonth )
RETURN
    PeakMonth & ": " & FORMAT ( Unmet / 1000, "0.0" ) & "K units unmet while "
        & FORMAT ( Stock / 1000, "0.0" ) & "K sat in stock"

Reorder Subtitle = "Stock as of " & FORMAT ( MAX ( DimDate[Date] ), "d mmm yyyy" ) & "  |  " & [Title Scope]

Stock Trend Subtitle = "Click a month to drill into warehouses, then products"

Rating Rules = "OTIF: Reliable ≥ 90%  •  Watch 80% to under 90%  •  Escalate < 80%"
```

</details>

<details>
<summary><b>📁 06 Titles / KPI subtitles</b> (6)</summary>

| Measure | What it does |
|---|---|
| `Sub Lost Sales` | Monthly change and units lost |
| `Sub Fill Rate` | Gap to fill rate target |
| `Sub Stock Value` | Days of cover |
| `Sub Reorder` | Lanes out of stock |
| `Sub OTIF` | Gap to OTIF target |
| `Sub Late Days` | Share of late receipts |

```dax
Sub Lost Sales =
VAR LastDay = MAX ( DimDate[Date] )
VAR MonthSales =
    CALCULATE ( [Lost Sales EUR], DATESBETWEEN ( DimDate[Date], EOMONTH ( LastDay, -1 ) + 1, EOMONTH ( LastDay, 0 ) ) )
VAR Change = [Lost Sales MoM %]
RETURN
    FORMAT ( LastDay, "mmmm" ) & " lost: €" & FORMAT ( MonthSales / 1000, "0" ) & "K"
        & IF (
            NOT ISBLANK ( Change ),
            "  •  " & IF ( Change > 0, "▲ ", "▼ " ) & FORMAT ( ABS ( Change ), "0%" )
                & " vs " & FORMAT ( EOMONTH ( LastDay, -1 ), "mmmm" )
        )

Sub Fill Rate =
VAR Gap = ( [Fill Rate %] - [Fill Rate Target] ) * 100
RETURN
    IF (
        NOT ISBLANK ( [Fill Rate %] ),
        IF ( Gap >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( Gap ), "0.0" ) & " pts vs "
            & FORMAT ( [Fill Rate Target], "0%" ) & " target"
    )

Sub Stock Value =
"⏱ " & FORMAT ( [Days of Cover], "0.0" ) & " days cover  •  as of " & FORMAT ( MAX ( DimDate[Date] ), "d mmm yyyy" )

Sub Reorder =
"⚠ " & FORMAT ( [Stockout Lanes] + 0, "#,0" ) & " out of stock  •  as of " & FORMAT ( MAX ( DimDate[Date] ), "d mmm yyyy" )

Sub OTIF =
VAR Gap = ( [OTIF %] - [OTIF Target] ) * 100
RETURN
    IF (
        NOT ISBLANK ( [OTIF %] ),
        IF ( Gap >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( Gap ), "0.0" ) & " pts vs "
            & FORMAT ( [OTIF Target], "0%" ) & " target"
    )

Sub Late Days = FORMAT ( [Late Receipts %], "0.0%" ) & " of receipts arrived late"
```

</details>

<details>
<summary><b>📁 07 Targets & Colours</b> (11)</summary>

| Measure | What it does |
|---|---|
| `Fill Rate Target` | 95% target |
| `OTIF Target` | 90% target |
| `CF Fill Rate` | Conditional formatting colour |
| `CF OTIF` | Conditional formatting colour |
| `CF On Time` | Conditional formatting colour |
| `CF In Full` | Conditional formatting colour |
| `CF Days of Cover` | Conditional formatting colour |
| `CF MoM` | Conditional formatting colour |
| `CF Priority` | Conditional formatting colour |
| `CF Rating` | Conditional formatting colour |
| `CF PO` | Flags overdue orders |

```dax
Fill Rate Target = 0.95

OTIF Target = 0.90

CF Fill Rate =
SWITCH (
    TRUE (),
    ISBLANK ( [Fill Rate %] ), BLANK (),
    [Fill Rate %] >= [Fill Rate Target], "#67E8F9",
    [Fill Rate %] >= [Fill Rate Target] - 0.1, "#C4B5FD",
    "#F9A8D4"
)

CF OTIF =
SWITCH (
    TRUE (),
    ISBLANK ( [OTIF %] ), BLANK (),
    [OTIF %] >= [OTIF Target], "#67E8F9",
    [OTIF %] >= [OTIF Target] - 0.1, "#C4B5FD",
    "#F9A8D4"
)

CF On Time =
SWITCH (
    TRUE (),
    ISBLANK ( [On Time %] ), BLANK (),
    [On Time %] >= [OTIF Target], "#67E8F9",
    [On Time %] >= [OTIF Target] - 0.1, "#C4B5FD",
    "#F9A8D4"
)

CF In Full =
SWITCH (
    TRUE (),
    ISBLANK ( [In Full %] ), BLANK (),
    [In Full %] >= [OTIF Target], "#67E8F9",
    [In Full %] >= [OTIF Target] - 0.1, "#C4B5FD",
    "#F9A8D4"
)

CF Days of Cover =
SWITCH (
    TRUE (),
    ISBLANK ( [Days of Cover] ), "#F9A8D4",
    [Days of Cover] <= 3, "#F9A8D4",
    [Days of Cover] <= 7, "#C4B5FD",
    "#E0E7FF"
)

CF MoM = IF ( [Lost Sales MoM %] > 0, "#F9A8D4", "#67E8F9" )

CF Priority =
SWITCH (
    [Priority],
    "Out of stock", "#F9A8D4",
    "At risk", "#C4B5FD",
    "Reorder", "#67E8F9"
)

CF Rating =
SWITCH (
    [Supplier Rating],
    "Reliable", "#67E8F9",
    "Watch", "#C4B5FD",
    "Escalate", "#F9A8D4"
)

CF PO = IF ( LEFT ( [PO Follow Up], 5 ) = "Chase", "#F9A8D4", "#E0E7FF" )
```

</details>

<details>
<summary><b>📁 Priority List table</b> (1)</summary>

| Measure | What it does |
|---|---|
| `Priority Filter` | Connects the priority slicer to the action table |

```dax
Priority Filter =
IF (
    NOT ISFILTERED ( 'Priority List'[Priority] ),
    1,
    IF ( [Priority] IN VALUES ( 'Priority List'[Priority] ), 1, 0 )
)
```

</details>

---

## Design and build techniques
- **Dark glass theme** with a custom canvas background on a 1920 x 1080 layout
- **Colour logic:** cyan is good, lavender means watch, pink means act
- **TMDL view** to create relationships and organise measures into folders
- **Page navigator**, reset buttons and KPI icons

## Acknowledgements
Thank you to **ZoomCharts** for the challenge.

#PowerBI #ZoomCharts #DAX #TMDL
