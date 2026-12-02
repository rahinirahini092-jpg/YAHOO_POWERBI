# User Guide: Sales Analytics Dashboard

This guide explains how to open, navigate and read the Power BI sales dashboard. No technical knowledge is needed to use the report.

## 1. What This Dashboard Does

The dashboard helps you answer questions such as:
- How much did we sell, and how many orders and units does that represent?
- Which product categories and products sell the most?
- Which customers, segments and cities contribute the most?
- Which regions perform best, and how do sales change over time?

## 2. Getting Started

**Requirements**
- Power BI Desktop (free from Microsoft), or the Power BI Service if the report has been published.
- The files from this repository: `SalesDashboard.pbix` and the `data/` folder.

**Opening the report**
1. Download or clone the repository.
2. Double-click `SalesDashboard.pbix` to open it in Power BI Desktop.
3. If you see a data-source error, go to **Home → Transform data → Data source settings**, choose **Change Source**, and point each file to the `data/` folder on your computer.
4. Click **Refresh** on the Home tab to load the data.

## 3. Navigating the Report

The report has six pages. Use the buttons on each page to move between them, or the page tabs at the bottom of the window.

| Page | Use it to |
|------|-----------|
| **Sales Executive Overview** | Get a quick summary: total sales, total orders, total quantity and the main breakdowns |
| **Sales Analysis** | Compare sales by category, region/state and quarter |
| **Product Analysis** | See how sales change over time; use the buttons here to jump to Customer or Regional analysis |
| **Customer Analysis** | Compare customers, segments and cities |
| **Regional Analysis** | Compare regions and see regional activity over time |
| **Customer Overview** | Look up individual customers in a table, filtered by city |

## 4. Using Filters and Slicers

- **Year / Month slicer** (Executive Overview): tick a year to expand it, then pick months. All visuals on the page update.
- **City slicer** (Customer Overview): tick one or more cities to show only those customers in the table. Clear all ticks to see everyone.
- **Click a chart element** (a bar, slice or segment) to highlight it and filter the other visuals on that page. Click it again, or click empty space, to clear the selection.
- **Hover over any visual** to see exact values in a tooltip.
- **Reset everything:** use the **Reset** option from the View tab, or press **Ctrl + click** on a highlighted item to deselect it.

## 5. Reading the Visuals

| Visual | How to read it |
|--------|----------------|
| **KPI cards** | Single headline numbers: Total Sales, Total Orders, Total Quantity |
| **Bar / column charts** | Longer bars mean higher sales for that item |
| **Donut / pie charts** | Each slice shows its share of the total, with the percentage labelled |
| **Stacked bar chart** | Shows how each category breaks down into its products |
| **Area chart (trend)** | Shows sales over time; peaks are high-sales days or periods |
| **Map** | Shows sales by state/region; hover for details |
| **Funnel** | Ranks cities from highest to lowest |
| **Waterfall** | Shows how each region adds up to the total |
| **Table** | Shows customer-level detail, with totals at the bottom |

## 6. Key Terms

| Term | Meaning |
|------|---------|
| **Total Sales** | Sum of the sales amount, after discounts |
| **Total Orders** | Number of distinct sales orders |
| **Total Quantity** | Total units sold |
| **Segment** | Customer type: Consumer, Corporate or Small Business |
| **Discount %** | Discount applied to the sale |
| **Category** | Product group: Accessories, Electronics or Furniture |

## 7. The Data Behind It

| File | Contents |
|------|----------|
| `FactSales.csv` | Each sale: date, product, customer, region, quantity, price, discount, sales amount |
| `DimCustomer.csv` | Customer name, segment, city |
| `DimProduct.csv` | Product name, category, brand |
| `DimRegion.csv` | Region name, state, zone |
| `DimDate.csv` | Calendar date, year, month, quarter |

To update the data, replace the CSV files in the `data/` folder with new versions using the same column names, then click **Refresh**.

## 8. Troubleshooting

| Problem | What to try |
|---------|-------------|
| "Can't find file" error on opening | Update the data source path (Section 2, step 3) |
| Numbers look the same for every customer, category or month | The table relationships may be missing; see `ARCHITECTURE.md`, Section 3 |
| Total Sales or Orders differs between pages | Check that all visuals use the same measure; see `ARCHITECTURE.md` |
| A slicer shows nothing selected | That is normal; no tick means no filter |
| Visuals don't update after changing data | Click **Refresh** on the Home tab |
| Map is blank | Make sure maps are enabled in Power BI options and the location fields are set correctly |

## 9. Tips

- Use **Focus mode** (the icon at the top right of a visual) to enlarge a chart.
- Use **Export data** from a visual's **More options (...)** menu to save the underlying numbers to a file.
- Take screenshots of each page for your report or presentation.

## 10. Support

For questions or suggestions, open an issue in this repository or contact the project author.
