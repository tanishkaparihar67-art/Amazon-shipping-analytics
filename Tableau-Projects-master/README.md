# 📦 Amazon Shipping Analytics

<p align="center">
  <img src="Screenshots/Amazon_Logo.png" alt="Amazon logo" width="170">
</p>

<h3 align="center">A Tableau and Excel Case Study for Monitoring Order Processing and Shipping Performance</h3>

<p align="center">
  <b>Business Intelligence • Shipping Operations • Order Tracking • Data Analysis</b>
</p>

---

## 📌 Project Overview

The **Amazon Shipping Analytics** project explores order-processing and shipping performance through an interactive Tableau dashboard supported by structured CSV datasets and Excel-based data inspection.

The project is designed around a shipping manager's need to monitor order activity over time, identify orders that are still awaiting shipment, and understand the destinations of pending orders. The analysis focuses on turning operational order data into information that can support day-to-day shipping oversight and better operational decisions.

> **Dataset transparency:** The files supplied with this project are based on the **Northwind sample database** and are used here as a case study for an Amazon Shipping Analytics scenario. They should not be interpreted as verified Amazon operational data.

## 🎯 Business Objective

To develop a clear view of order-processing and shipping activity that enables a shipping manager to:

- Monitor the number of orders processed and shipped each month.
- Identify orders that remain unshipped on a selected date.
- Review the destinations of pending orders to understand where shipments are outstanding.
- Analyse order activity across selected months and years.
- Use the resulting information to support shipping follow-up and operational planning.

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Tableau** | Build and explore the shipping analytics dashboard using the supplied Tableau packaged workbook. |
| **Microsoft Excel** | Support data inspection, review, and basic validation of the CSV datasets. |
| **CSV files** | Provide the relational sample data used in the case study. |
| **Mermaid** | Document the dataset relationships and the project workflow. |

## 📂 Repository Structure

The project files are organised as follows:

```text
Amazon-shipping-analytics/
└── Tableau-Projects-master/
    └── Amazon Shipping Analytics/
        ├── README.md
        ├── Project Objective.txt
        ├── Amazon Shipping Workbook.twbx
        ├── Amazon Shipping PDF.pdf
        ├── Screenshots/
        │   ├── Amazon Shipping Analytics Image.PNG
        │   └── Amazon_Logo.png
        └── Shipping Analytics csv files/
            ├── README.md
            ├── categories.csv
            ├── customers.csv
            ├── employee_territories.csv
            ├── employees.csv
            ├── order_details.csv
            ├── orders.csv
            ├── products.csv
            ├── regions.csv
            ├── shippers.csv
            ├── suppliers.csv
            └── territories.csv
```

## 📊 Dashboard Preview

The repository includes an image of the Amazon Shipping Analytics dashboard.

![Amazon Shipping Analytics Dashboard](Screenshots/Amazon%20Shipping%20Analytics%20Image.PNG)

**Dashboard file:** [Amazon Shipping Workbook.twbx](Amazon%20Shipping%20Workbook.twbx)  
**Dashboard PDF:** [Amazon Shipping PDF.pdf](Amazon%20Shipping%20PDF.pdf)

The project objective describes monthly order monitoring, identification of unshipped orders, and review of pending-shipment destinations. Month and year selection are part of the documented dashboard use case.

## 🗃️ Dataset Overview

The project contains **11 CSV files** with **3,308 records** in total. Together, they represent customers, employees, orders, order line items, products, suppliers, categories, shippers, territories, and regions.

| Dataset | Records | Description |
|---|---:|---|
| `categories.csv` | 8 | Product category details. |
| `customers.csv` | 91 | Customer and delivery-contact information. |
| `employee_territories.csv` | 49 | Mapping between employees and assigned territories. |
| `employees.csv` | 9 | Employee information and reporting relationships. |
| `order_details.csv` | 2,155 | Product-level details for each order, including quantity, unit price, and discount. |
| `orders.csv` | 830 | Order dates, required dates, shipping dates, freight, shipper, and destination information. |
| `products.csv` | 77 | Product, category, supplier, price, and inventory information. |
| `regions.csv` | 4 | Region reference data. |
| `shippers.csv` | 3 | Shipping-company details. |
| `suppliers.csv` | 29 | Supplier and contact information. |
| `territories.csv` | 53 | Territory descriptions and their region mapping. |
| **Total** | **3,308** | **All 11 CSV datasets.** |

### 🔗 Dataset Relationships – ER Diagram

The datasets are related through primary and foreign-key fields. The diagram below illustrates the main relationships represented in the supplied CSV structure.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    EMPLOYEES ||--o{ ORDERS : handles
    ORDERS ||--|{ ORDER_DETAILS : contains
    PRODUCTS ||--o{ ORDER_DETAILS : appears_in
    CATEGORIES ||--o{ PRODUCTS : groups
    SUPPLIERS ||--o{ PRODUCTS : supplies
    SHIPPERS ||--o{ ORDERS : ships
    EMPLOYEES ||--o{ EMPLOYEE_TERRITORIES : assigned
    TERRITORIES ||--o{ EMPLOYEE_TERRITORIES : assigned_to
    REGIONS ||--o{ TERRITORIES : contains

    CUSTOMERS {
        string customerID PK
        string companyName
        string contactName
        string country
    }
    ORDERS {
        int orderID PK
        string customerID FK
        int employeeID FK
        date orderDate
        date requiredDate
        date shippedDate
        int shipVia FK
        decimal freight
        string shipCountry
    }
    ORDER_DETAILS {
        int orderID PK, FK
        int productID PK, FK
        decimal unitPrice
        int quantity
        decimal discount
    }
    EMPLOYEES {
        int employeeID PK
        string firstName
        string lastName
        int reportsTo FK
    }
    PRODUCTS {
        int productID PK
        string productName
        int supplierID FK
        int categoryID FK
        decimal unitPrice
        int unitsInStock
    }
    CATEGORIES {
        int categoryID PK
        string categoryName
    }
    SUPPLIERS {
        int supplierID PK
        string companyName
        string country
    }
    SHIPPERS {
        int shipperID PK
        string companyName
    }
    EMPLOYEE_TERRITORIES {
        int employeeID PK, FK
        string territoryID PK, FK
    }
    TERRITORIES {
        string territoryID PK
        string territoryDescription
        int regionID FK
    }
    REGIONS {
        int regionID PK
        string regionDescription
    }
```

### 🧾 Dataset Details & Download Links

Each link opens the corresponding CSV file in this repository.

| Dataset | File |
|---|---|
| Categories | [categories.csv](Shipping%20Analytics%20csv%20files/categories.csv) |
| Customers | [customers.csv](Shipping%20Analytics%20csv%20files/customers.csv) |
| Employee Territories | [employee_territories.csv](Shipping%20Analytics%20csv%20files/employee_territories.csv) |
| Employees | [employees.csv](Shipping%20Analytics%20csv%20files/employees.csv) |
| Order Details | [order_details.csv](Shipping%20Analytics%20csv%20files/order_details.csv) |
| Orders | [orders.csv](Shipping%20Analytics%20csv%20files/orders.csv) |
| Products | [products.csv](Shipping%20Analytics%20csv%20files/products.csv) |
| Regions | [regions.csv](Shipping%20Analytics%20csv%20files/regions.csv) |
| Shippers | [shippers.csv](Shipping%20Analytics%20csv%20files/shippers.csv) |
| Suppliers | [suppliers.csv](Shipping%20Analytics%20csv%20files/suppliers.csv) |
| Territories | [territories.csv](Shipping%20Analytics%20csv%20files/territories.csv) |
| CSV folder notes | [Shipping Analytics CSV README](Shipping%20Analytics%20csv%20files/README.md) |

## 🔄 Project Workflow

The workflow below summarises how the supplied data can be reviewed and used for shipping analysis.

```mermaid
flowchart TD
    A[Northwind sample CSV datasets] --> B[Inspect tables and fields]
    B --> C[Review data quality]
    C --> D[Validate dates, identifiers and relationships]
    D --> E[Prepare data for analysis]
    E --> F[Connect and explore data in Tableau]
    F --> G[Review order and shipping measures]
    G --> H[Analyse monthly and yearly activity]
    H --> I[Identify pending orders and destinations]
    I --> J[Use findings for shipping follow-up]
```

## 🧹 Data Review & Cleaning Considerations

The supplied CSV files were reviewed for record counts, fields, and missing values. The following items are important when preparing the data for analysis:

- Check for duplicate customer, employee, product, order, and reference IDs.
- Validate date fields such as `orderDate`, `requiredDate`, and `shippedDate`.
- Check that order, customer, employee, product, shipper, supplier, category, and territory keys match their related records.
- Review numeric fields such as `quantity`, `unitPrice`, `discount`, and `freight` for invalid or unexpected values.
- Standardise date and numeric formats before combining or analysing data.
- Retain records with a missing `shippedDate` when analysing pending orders; these records may represent orders that have not yet shipped and should not be removed automatically.
- Treat missing optional contact or location details carefully rather than assuming that every missing value should be replaced.

### Missing-value observations

The following missing values were identified in the inspected CSV data:

| Dataset | Field | Missing records |
|---|---|---:|
| Customers | `region` | 60 |
| Customers | `postalCode` | 1 |
| Customers | `fax` | 22 |
| Employees | `region` | 4 |
| Employees | `reportsTo` | 1 |
| Orders | `shippedDate` | 21 |
| Orders | `shipRegion` | 507 |
| Orders | `shipPostalCode` | 19 |
| Suppliers | `region` | 20 |
| Suppliers | `fax` | 16 |
| Suppliers | `homePage` | 24 |

**Important:** Missing `shippedDate` values are operationally meaningful for this project because they can identify orders that have not yet been shipped. They should be retained and handled as pending/unshipped records where appropriate.

## 📈 KPIs & Business Metrics

The following metrics can be calculated from the supplied CSV data to understand order and shipping performance.

| KPI / Metric | Meaning |
|---|---|
| Total Orders | Total number of order records. |
| Shipped Orders | Orders with a recorded shipping date. |
| Pending / Unshipped Orders | Orders without a recorded shipping date. |
| Late Shipments | Shipped orders with a `shippedDate` later than the `requiredDate`. |
| Late Shipment Rate | Late shipments as a percentage of shipped orders. |
| Average Order-to-Ship Time | Average number of days between order date and shipping date for shipped orders. |
| Total Freight | Sum of freight charges recorded in the orders table. |
| Order Line Count | Number of product line records in the order-details table. |
| Estimated Net Order-Line Sales | Sum of `unitPrice × quantity × (1 − discount)` across order lines. |
| Monthly Orders Processed | Number of orders grouped by order month. |
| Monthly Orders Shipped | Number of orders grouped by shipment month. |
| Pending Orders by Destination | Unshipped orders grouped by shipping destination fields. |

### Dataset-derived Snapshot

The following values were calculated from the supplied CSV files. They are source-data calculations and are not independently verified against the internal worksheets or PDF pages of the packaged Tableau workbook.

| Metric | Calculated value |
|---|---:|
| Total orders | **830** |
| Shipped orders | **809** |
| Pending / unshipped orders | **21** |
| Late shipments | **37** |
| Late shipment rate (of shipped orders) | **4.6%** |
| Average order-to-shipment time | **8.49 days** |
| Order-detail records | **2,155** |
| Products | **77** |
| Estimated net order-line sales | **1,265,793.04** |
| Total freight | **64,942.69** |
| Order date range | **4 July 1996 – 6 May 1998** |

*The currency for the sales and freight totals is not specified in the supplied project context. The estimated net order-line sales calculation uses unit price × quantity × (1 − discount); it does not represent a separately verified accounting revenue figure.*

## 💡 Key Observations

Based on the supplied CSV records:

1. **Most orders have a recorded shipment date:** 809 of 830 orders have a `shippedDate`.
2. **Some orders remain unshipped:** 21 orders have no recorded shipping date and should be reviewed as pending orders.
3. **Late shipments are present:** 37 shipped orders have a shipping date later than their required date.
4. **The late-shipment rate is relatively small but operationally relevant:** late shipments represent approximately 4.6% of shipped orders.
5. **Shipment timing can be monitored:** the average order-to-shipment interval is approximately 8.49 days for shipped orders.
6. **Destination data needs careful handling:** many orders have no `shipRegion` value, so destination analysis should use available fields such as ship city and country where appropriate.

These observations are based on the CSV data and are not claims about current Amazon shipping performance.

## 📁 Project Files & Resources

| Resource | Description |
|---|---|
| [Tableau Packaged Workbook](Amazon%20Shipping%20Workbook.twbx) | Supplied Tableau workbook (`.twbx`). |
| [Dashboard PDF](Amazon%20Shipping%20PDF.pdf) | PDF output included with the project. |
| [Dashboard Screenshot](Screenshots/Amazon%20Shipping%20Analytics%20Image.PNG) | Dashboard preview image. |
| [Amazon Logo](Screenshots/Amazon_Logo.png) | Logo image included in the project folder. |
| [Project Objective](Project%20Objective.txt) | Original project objective and business requirements. |
| [CSV Folder README](Shipping%20Analytics%20csv%20files/README.md) | Notes included with the CSV dataset folder. |

## ⚠️ Limitations

- The data is based on the Northwind sample database and is not verified Amazon company data.
- The supplied data covers a historical period from July 1996 to May 1998; it does not describe current shipping operations.
- Several location and contact fields contain missing values, which may limit some destination-level analysis.
- The packaged Tableau workbook and PDF are included as project resources, but the figures in the KPI snapshot above were calculated from the CSV files rather than extracted from verified workbook worksheet outputs.
- The currency for calculated sales and freight totals is not specified in the available project context.
- The analysis is limited to the tables and fields supplied in the repository.

## 🚀 Future Improvements

- Add a clear data dictionary describing each field and its business meaning.
- Add automated checks for duplicate IDs, missing keys, invalid dates, and inconsistent numeric values.
- Improve destination analysis by validating and standardising city, region, postal-code, and country fields.
- Add a dedicated pending-orders view for operational follow-up.
- Compare order and shipment trends by month and year to identify periods with higher shipping activity.
- Add shipper-level comparisons where the available data supports a reliable comparison.
- Refresh the analysis with a current, verified shipping dataset if the project is extended beyond this sample-data case study.
- Document dashboard calculations and definitions so that KPI results can be reproduced consistently.

## ✅ Conclusion

The Amazon Shipping Analytics case study demonstrates how structured order and shipping data can be organised into useful operational measures. By reviewing processed orders, shipped orders, pending shipments, delivery timing, freight, and destination information, the project provides a foundation for monitoring shipping activity and identifying records that may require attention.

Using Tableau for dashboard exploration and Excel for supporting data review helps present the data in a more accessible format. The project also highlights the importance of data quality and transparent dataset documentation when interpreting business analytics results.

---

## 🔗 Quick Links

- [Open the project folder](.)
- [View the Tableau workbook](Amazon%20Shipping%20Workbook.twbx)
- [View the dashboard PDF](Amazon%20Shipping%20PDF.pdf)
- [View the dashboard screenshot](Screenshots/Amazon%20Shipping%20Analytics%20Image.PNG)
- [Browse all CSV datasets](Shipping%20Analytics%20csv%20files/)
- [View the original project objective](Project%20Objective.txt)

<p align="center">
  <i>Built as a business analytics case study using sample order and shipping data.</i>
</p>
