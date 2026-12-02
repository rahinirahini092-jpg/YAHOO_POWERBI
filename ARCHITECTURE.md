# Architecture & DAX Strategy

## 1. Architecture Overview

```
CSV sources ──► Power Query (clean, type, validate) ──► Star-schema data model ──► DAX measures ──► Report pages
```

| Layer | Purpose | Notes |
|-------|---------|-------|
| Source | 5 CSV files | `FactSales` (100 rows) + 4 dimensions |
| Transform | Power Query | Set data types, trim text, remove duplicates, check key integrity |
| Model | Star schema | One fact table, four dimensions, one-to-many, single direction |
| Logic | DAX | All calculations live in a dedicated `_Measures` table |
| Presentation | 6 report pages | Navigation buttons and slicers sync across pages |

## 2. Data Model

### Relationships (all one-to-many, dimension → fact, single direction)

| From (one side) | To (many side) | Active |
|-----------------|----------------|--------|
| `DimCustomer[CustomerKey]` | `FactSales[CustomerKey]` | Yes |
| `DimProduct[ProductKey]` | `FactSales[ProductKey]` | Yes |
| `DimRegion[RegionKey]` | `FactSales[RegionKey]` | Yes |
| `DimDate[Date]` | `FactSales[OrderDate]` | Yes |

Note: `FactSales` has no `DateKey` column, so the date relationship uses `DimDate[Date]` to `FactSales[OrderDate]`. Mark `DimDate` as a date table on the `Date` column.

### Modeling rules
- Never relate dimensions to each other. Always filter through the fact table.
- Keep `Year` and `MonthNo` in `DimDate` only. Hide the duplicate `Year` and `MonthNo` columns in `FactSales`.
- Hide all key columns (`CustomerKey`, `ProductKey`, `RegionKey`, `SalesID`) from report view so they cannot be dragged into visuals.
- Sort `MonthName` by `MonthNo`.
- Put every measure in an empty `_Measures` table.

## 3. Why the Current Report Shows Repeated Values

Every customer, category and month shows the same total (2.27M), which means the dimension tables are not filtering the fact table. Check in this order:

1. **Model view:** confirm all four relationships exist, are active, and point from the dimension to the fact.
2. **Key data types:** both sides of each relationship must have the same type.
3. **Key integrity:** make sure every `FactSales` key exists in its dimension. Missing keys show up as blank rows.
4. **Visual fields:** use fields from the dimension tables (for example `DimCustomer[Segment]`), not from the fact table.
5. **Measures, not implicit sums:** replace "Sum of CustomerKey" and "Sum of RegionKey" visuals with real measures (Section 4).

Also reconcile the totals: the overview shows 2.27M and 50 orders, but the customer table shows 42,82,830 and 100 orders. The same measure should give the same figure everywhere once the model is fixed.

## 4. DAX Strategy

### Principles
- Use explicit measures only. Do not rely on implicit "Sum of ..." aggregations.
- Build base measures first, then layer derived measures on top of them.
- Use variables (`VAR`) for readability and performance.
- Use `DIVIDE()` instead of `/` to avoid divide-by-zero errors.
- Format each measure (currency, %, whole number) in the measure itself.

### 4.1 Base measures

```dax
Total Sales = SUM ( FactSales[SalesAmount] )

Total Quantity = SUM ( FactSales[Quantity] )

Total Orders = DISTINCTCOUNT ( FactSales[SalesID] )

Gross Sales = SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPrice] )

Total Discount Amount = [Gross Sales] - [Total Sales]

Avg Discount % = AVERAGE ( FactSales[DiscountPct] )

Avg Order Value = DIVIDE ( [Total Sales], [Total Orders] )

Customer Count = DISTINCTCOUNT ( FactSales[CustomerKey] )
```

Check that `SalesAmount` equals `Quantity * UnitPrice * (1 - Discount)`. If `DiscountPct` is stored as 13 instead of 0.13, divide by 100 in the calculation. Confirm which one applies before building discount measures.

### 4.2 Time intelligence (needs the marked date table)

```dax
Sales YTD = TOTALYTD ( [Total Sales], DimDate[Date] )

Sales QTD = TOTALQTD ( [Total Sales], DimDate[Date] )

Sales PY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( DimDate[Date] ) )

Sales YoY % = DIVIDE ( [Total Sales] - [Sales PY], [Sales PY] )

Sales MoM % =
VAR PrevMonth = CALCULATE ( [Total Sales], DATEADD ( DimDate[Date], -1, MONTH ) )
RETURN DIVIDE ( [Total Sales] - PrevMonth, PrevMonth )
```

The data runs from January 2025 into late 2026, so year-over-year comparisons only work for the overlapping months.

### 4.3 Share and ranking

```dax
Sales % of Total =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALL ( FactSales ) ) )

Category Share % =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALL ( DimProduct[Category] ) ) )

Product Rank =
RANKX ( ALL ( DimProduct[ProductName] ), [Total Sales], , DESC, DENSE )

Customer Rank =
RANKX ( ALL ( DimCustomer[CustomerName] ), [Total Sales], , DESC, DENSE )

Top 3 Products Sales =
CALCULATE ( [Total Sales], TOPN ( 3, ALL ( DimProduct[ProductName] ), [Total Sales] ) )
```

### 4.4 Optional helper measures

```dax
Selected Period Label =
SELECTEDVALUE ( DimDate[MonthName], "Multiple months" )

Sales vs Average =
[Total Sales] - CALCULATE ( [Total Sales] / DISTINCTCOUNT ( DimDate[Date] ), ALL ( DimDate ) )
```

## 5. Page-to-Measure Mapping

| Report page | Replace this | With these measures and fields |
|-------------|--------------|--------------------------------|
| Sales Executive Overview | Sales by customer name (all equal) | `Total Sales` by `DimCustomer[Segment]`; cards for `Total Sales`, `Total Orders`, `Total Quantity` |
| Sales Analysis | Category/region pies | `Total Sales` and `Sales % of Total` by `DimProduct[Category]`, `DimRegion[State]`, `DimDate[Quarter]` |
| Product Analysis | Trend area chart | `Total Sales` and `Sales YoY %` by `DimDate[Date]`; add `Product Rank` for a top-products visual |
| Customer Analysis | "Sum of CustomerKey" visuals | `Total Sales`, `Total Orders`, `Avg Order Value`, `Customer Rank` by customer and segment |
| Regional Analysis | "Sum of RegionKey" visuals | `Total Sales`, `Sales % of Total` by `DimRegion[RegionName]`; waterfall of sales by region |
| Customer Overview | Detail table | `Total Sales`, `Total Orders`, `Total Quantity`, `Avg Discount %` by customer; City slicer from `DimCustomer[City]` |

## 6. Validation Checklist

- [ ] All four relationships are active and one-to-many.
- [ ] `Total Sales` on every page equals the sum of `FactSales[SalesAmount]`.
- [ ] Total orders matches the row count of `FactSales` (100) unless an order spans several lines.
- [ ] Slicing by segment, category, region or month changes the numbers.
- [ ] No blank category appears, which would indicate unmatched keys.
- [ ] Date table is marked and time-intelligence measures return values.
- [ ] Key columns are hidden from report view.

## 7. Performance & Governance Notes

- Data is small (100 fact rows), so Import mode is the right choice.
- Keep Power Query steps minimal and named clearly.
- Use consistent naming: `Dim` for dimensions, `Fact` for facts, plain business names for measures.
- Keep measures in display folders (Base, Time Intelligence, Ranking) once the list grows.
