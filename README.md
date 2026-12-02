# Sales Analytics Dashboard (Power BI)

An interactive Power BI report that analyses sales performance across products, customers, regions and time. It is built on a star-schema data model and has page navigation, slicers and a range of visuals.

## Dashboard Pages

| Page | What it shows |
|------|---------------|
| **Sales Executive Overview** | KPI cards (Total Sales, Total Orders, Total Quantity), sales by customer, sales by month and category, category share donut, sales by category and product, Year/Month slicer |
| **Sales Analysis** | Sales by category, by state/region (map), by quarter and by region |
| **Product Analysis** | Sales trend over time (Year, Quarter, Month, Day) |
| **Customer Analysis** | Orders and sales by customer and segment, customer distribution by city (funnel), customer breakdown charts |
| **Regional Analysis** | Region comparison (waterfall and column charts) and a time-based region view |
| **Customer Overview** | City slicer with a detail table: customer, segment, quantity, discount %, total sales, total orders |

Pages are linked with navigation buttons for easy movement between reports.

## Data Model

The model is a star schema with one fact table and four dimension tables.

**Fact table**
- `FactSales.csv` (100 rows): SalesID, OrderDate, Year, MonthNo, ProductKey, CustomerKey, RegionKey, Quantity, UnitPrice, DiscountPct, SalesAmount

**Dimension tables**
- `DimCustomer.csv`: CustomerKey, CustomerName, Segment, City
- `DimProduct.csv`: ProductKey, ProductName, Category, Brand
- `DimRegion.csv`: RegionKey, RegionName, State, Zone
- `DimDate.csv`: DateKey, Date, Year, MonthNo, MonthName, Quarter

Relationships (one-to-many, single direction from dimension to fact):

```
DimCustomer (CustomerKey) ──┐
DimProduct  (ProductKey)  ──┼──► FactSales
DimRegion   (RegionKey)   ──┤
DimDate     (DateKey)     ──┘
```

## Key Measures

- **Total Sales**: sum of `SalesAmount`
- **Total Orders**: count of `SalesID`
- **Total Quantity**: sum of `Quantity`

## Tools Used

- Microsoft Power BI Desktop
- Power Query (data loading and shaping)
- DAX (measures)
- CSV source files

## Repository Structure

```
├── data/
│   ├── FactSales.csv
│   ├── DimCustomer.csv
│   ├── DimDate.csv
│   ├── DimProduct.csv
│   └── DimRegion.csv
├── screenshots/
│   └── (dashboard page images)
├── SalesDashboard.pbix
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `SalesDashboard.pbix` in Power BI Desktop.
3. If prompted, update the data source path: **Home → Transform data → Data source settings**, and point it to the `data/` folder.
4. Click **Refresh** and use the navigation buttons and slicers to explore.

## Screenshots

Add your dashboard images to the `screenshots/` folder and reference them here:

```
![Sales Executive Overview](screenshots/sales-executive-overview.png)
![Sales Analysis](screenshots/sales-analysis.png)
![Product Analysis](screenshots/product-analysis.png)
![Customer Analysis](screenshots/customer-analysis.png)
![Regional Analysis](screenshots/regional-analysis.png)
![Customer Overview](screenshots/customer-overview.png)
```

## Author

**Your Name**
GitHub: [your-username](https://github.com/your-username)
LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)
