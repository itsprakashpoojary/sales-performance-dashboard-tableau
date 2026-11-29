# Sales Performance Dashboard | Tableau

An interactive Tableau dashboard built to help business leaders compare sales performance across **two selected regions** using the Sample Superstore dataset.

<p align="center">
  <img src="images/08_dashboard_final.png" alt="Sales Performance Dashboard comparing two selected regions" width="100%">
</p>

<p align="center">
  <strong>Tools:</strong> Tableau Desktop · Sample Superstore · Calculated Fields · Parameters
</p>

---

## Business Problem

The director of a leading organization wants to compare sales between two regions. Regional operators record sales data, while upper management needs a clear visual summary to evaluate performance, identify differences and recommend improvements.

Reviewing regional performance across separate reports can make comparisons difficult. The goal of this project is to bring the key metrics and trends into one interactive dashboard, allowing management to select two regions and compare them side by side.

## Project Objective

Build a Tableau dashboard that visualizes and compares the performance of **two user-selected regions**. The dashboard should help management understand differences in sales, customers, orders and products, and use those insights to guide business decisions.

## Dataset

**Dataset:** Sample Superstore

The supplied Sample Superstore file contains **9,994 records and 21 fields**, covering orders, customers, products, geography and sales performance.

| Data area | Example fields |
|---|---|
| Orders | Order ID, Order Date, Ship Date, Ship Mode |
| Customers | Customer ID, Customer Name, Segment |
| Geography | Country, State, City, Postal Code, Region |
| Products | Product ID, Product Name, Category, Sub-Category |
| Performance | Sales, Quantity, Discount, Profit |

The dashboard uses the **Region**, **Order Date**, **Order ID**, **Customer ID**, **Product ID** and **Sales** fields for its core comparison.

> **Dataset setup:** The workbook connects to the Sample Superstore data source. If you use a different local copy, reconnect it through Tableau's **Edit Data Source** option.

## Dashboard Features

The user can select any two of the four available regions — **Central, East, South and West** — using the Primary Region and Secondary Region controls.

For both selected regions, the dashboard displays:

| KPI | What it tells management |
|---|---|
| First Order Date | The earliest recorded order date for the selected region |
| Total Sales | Overall sales generated |
| Average Sales per Order | Average sales value per distinct order |
| Number of Customers | Count of distinct customers |
| Number of Orders | Count of distinct orders |
| Number of Products | Count of distinct products sold |

The dashboard also includes:
- **Sales Comparison:** a bar chart to compare sales between the selected regions.
- **Sales Trend:** a monthly line chart to compare how sales change over time.

## Tableau Development Approach

### 1. Data connection and organisation
Connected the Sample Superstore dataset in Tableau. Used folders in the Data Source pane to organise related fields, including customer and order details, making the data easier to navigate.

### 2. Geographic hierarchy
Created a hierarchy named **Location**, starting with Country and allowing drill-down through State, City and Postal Code.

### 3. Region parameters
Created two string parameters:
- **Primary Region**
- **Secondary Region**

Both parameters contain the four available regions: Central, East, South and West.

### 4. Calculated fields
Created matching Boolean calculated fields to identify rows belonging to each selected region. These fields drive the conditional calculations used by the KPIs and charts.

### 5. First Order Date
Created calculated fields to return the earliest order date overall and for each selected region.

### 6. Dashboard assembly
Built individual worksheets for the KPIs, sales comparison and monthly sales trend, then arranged them into one dashboard with the two region selectors.

## How the Comparison Works

The parameters determine which regions are compared. Boolean calculated fields test whether each record's `[Region]` matches the selected parameter:

```tableau
[Region] = [Parameters].[Primary Region]
```

```tableau
[Region] = [Parameters].[Secondary Region]
```

The KPI calculations then use conditional aggregation. For example, Primary Region average sales per order is calculated using the sales from the selected region divided by its distinct order count:

```tableau
SUM(
    IF [Primary Region] THEN [Sales]
    END
)
/
COUNTD(
    IF [Primary Region] THEN [Order ID]
    END
)
```

Changing either parameter updates the dashboard so users can explore different region combinations without rebuilding the worksheets.

For the complete list of parameters and calculated fields, see **[Tableau Formula Reference](tableau_formulas.md)**.

## Repository Structure

```text
sales-performance-dashboard-tableau/
├── README.md
├── Sales_Performance_Dashboard.twb
├── tableau_formulas.md
├── data/
│   └── README.md
└── images/
    └── 08_dashboard_final.png
```

## Open the Workbook

1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Public](https://public.tableau.com/) desktop app.
2. Make sure the Sample Superstore data source is available. It is commonly included with Tableau Desktop under **My Tableau Repository > Datasources**.
3. Open `Sales_Performance_Dashboard.twb`.
4. If Tableau reports that the data source is missing, select **Edit Data Source** and connect to your local Sample Superstore file.
5. Open the **Sales Performance Dashboard** worksheet/tab.
6. Change the Primary Region and Secondary Region controls to compare different region pairs.

## Skills Demonstrated

- Tableau dashboard development and visual analytics
- Parameter-driven interactivity
- Calculated fields and conditional aggregation
- KPI design and comparative analysis
- Geographic hierarchies and data organisation
- Distinct counts using `COUNTD`
- Translating a business requirement into an interactive reporting solution

## Author

**Prakash Poojary**  
[GitHub](https://github.com/itsprakashpoojary) · [LinkedIn](https://www.linkedin.com/in/itsprakashpoojary)
