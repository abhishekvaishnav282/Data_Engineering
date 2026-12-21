# Power Query M for Fabric lessons 35–42

These queries match the latest Fabric retake videos. In `DF_Retail_Orders`, create a separate blank query for each code block. Paste the block into the Advanced Editor and give the query the exact name in its heading. Create the queries in the order shown.

## 35\. `Orders_January`

The embedded January sample has eight rows, including the duplicate order `1006` and the cancelled order `1007`.

```powerquery
let
    CsvText = "OrderID,OrderDate,ProductID,Region,Quantity,UnitPrice,Status#(lf)1001,2026-01-03,"" p100 "","" north "",2,12.50,"" Complete ""#(lf)1002,2026-01-05,P200,South,1,25.00,Complete#(lf)1003,2026-01-08,p300,NORTH,3,8.00,complete#(lf)1004,2026-01-12,P400,West,2,40.00,Complete#(lf)1005,2026-01-17,P500,South,4,15.00,Complete#(lf)1006,2026-01-23,P200,West,2,25.00,Complete#(lf)1006,2026-01-23,P200,West,2,25.00,Complete#(lf)1007,2026-01-29,P100,North,1,12.50,Cancelled",
    Source = Csv.Document(Text.ToBinary(CsvText), [Delimiter = ",", Columns = 7, Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true])
in
    Headers
```

&nbsp;

## 36\. `Orders_February`

The embedded February sample has six rows.

```powerquery
let
    CsvText = "OrderID,OrderDate,ProductID,Region,Quantity,UnitPrice,Status#(lf)2001,2026-02-02,P100,North,1,12.50,Complete#(lf)2002,2026-02-06,P300,South,5,8.00,Complete#(lf)2003,2026-02-11,P400,West,1,40.00,Complete#(lf)2004,2026-02-16,P500,North,2,15.00,Complete#(lf)2005,2026-02-21,P200,South,3,25.00,Complete#(lf)2006,2026-02-26,P400,South,2,40.00,Complete",
    Source = Csv.Document(Text.ToBinary(CsvText), [Delimiter = ",", Columns = 7, Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Headers = Table.PromoteHeaders(Source, [PromoteAllScalars = true])
in
    Headers
```

&nbsp;

### 36\. `Products`

In the video, Power Query creates this query when you select **Warehouse → RetailTrainingWarehouse → dbo.DemoProducts** in Navigator. Select that table and rename the generated query `Products`. The merge uses `ProductID`, `ProductName`, and `Category`.

## 37\. `Orders_January_Clean`

This query converts the column types, normalizes the text, keeps completed orders, and removes duplicate order IDs. Six rows remain.

```powerquery
let
    Source = Orders_January,
    Typed = Table.TransformColumnTypes(Source, {
        {"OrderID", Int64.Type}, {"OrderDate", type date},
        {"Quantity", Int64.Type}, {"UnitPrice", Currency.Type}
    }, "en-US"),
    Normalized = Table.TransformColumns(Typed, {
        {"ProductID", each Text.Upper(Text.Trim(_)), type text},
        {"Region", each Text.Upper(Text.Trim(_)), type text},
        {"Status", each Text.Upper(Text.Trim(_)), type text}
    }),
    Completed = Table.SelectRows(Normalized, each [Status] = "COMPLETE"),
    UniqueOrders = Table.Distinct(Completed, {"OrderID"})
in
    UniqueOrders
```

&nbsp;

## 38\. `RetailOrderDetails`

This query prepares February, appends January, joins the product lookup on `ProductID`, and calculates `LineRevenue`. The result has 12 rows and 10 columns.

```powerquery
let
    FebruaryTyped = Table.TransformColumnTypes(Orders_February, {
        {"OrderID", Int64.Type}, {"OrderDate", type date},
        {"Quantity", Int64.Type}, {"UnitPrice", Currency.Type}
    }, "en-US"),
    FebruaryNormalized = Table.TransformColumns(FebruaryTyped, {
        {"ProductID", each Text.Upper(Text.Trim(_)), type text},
        {"Region", each Text.Upper(Text.Trim(_)), type text},
        {"Status", each Text.Upper(Text.Trim(_)), type text}
    }),
    Appended = Table.Combine({Orders_January_Clean, FebruaryNormalized}),
    Merged = Table.NestedJoin(Appended, {"ProductID"},
        Products, {"ProductID"}, "Product", JoinKind.LeftOuter),
    Expanded = Table.ExpandTableColumn(Merged, "Product",
        {"ProductName", "Category"}, {"ProductName", "Category"}),
    WithRevenue = Table.AddColumn(Expanded, "LineRevenue",
        each [Quantity] * [UnitPrice], Currency.Type)
in
    WithRevenue
```

&nbsp;

## 39\. `RetailCategorySummary`

This query groups the orders by category. The retake uses Decimal number (`type number`) for `Revenue` before the Warehouse load.

```powerquery
let
    Source = RetailOrderDetails,
    Grouped = Table.Group(Source, {"Category"}, {
        {"OrderCount", each Table.RowCount(_), Int64.Type},
        {"Units", each List.Sum([Quantity]), Int64.Type},
        {"Revenue", each List.Sum([LineRevenue]), type number}
    }),
    Sorted = Table.Sort(Grouped, {{"Category", Order.Ascending}})
in
    Sorted
```

&nbsp;

| Category | OrderCount | Units | Revenue |
| :---- | ----: | ----: | ----: |
| Home | 5 | 11 | 290.00 |
| Office | 4 | 11 | 101.50 |
| Technology | 3 | 6 | 150.00 |
| **Total** | **12** | **28** | **541.50** |

## 40\. `RetailOrderDetails_Lakehouse`

In the edited retake, **Reference** creates this query from `RetailOrderDetails`. The Lakehouse destination and column mapping are set in the Fabric UI.

```powerquery
let
    Source = RetailOrderDetails
in
    Source
```

&nbsp;

## 41\. Warehouse destination

Reuse `RetailCategorySummary` from lesson 39\. Configure `RetailTrainingWarehouse` as its data destination. The Warehouse validation statements shown in the video are T-SQL.

The earlier recording added a **Changed column type** step after `Sorted` with the formula `Table.TransformColumnTypes(Sorted, {{"Revenue", type number}})`. The edited retake sets `Revenue` to `type number` in lesson 39\.

## 42\. Run from a pipeline

The `Refresh_Retail_Orders` Dataflow activity in `PL_Refresh_Retail_Dataflow` runs `DF_Retail_Orders` with the existing M queries.