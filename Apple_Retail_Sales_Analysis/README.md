# Apple Retail Sales & Business Intelligence Analysis

## Project Overview

This project explores retail sales performance, product demand, store-level activity, and warranty claims using **Python (Pandas), MySQL, and Tableau**. Data exploration, cleaning, transformation, and analysis will be performed **independently in Python and MySQL** using the same raw inputs. The outputs will then be compared for consistency before building interactive Tableau dashboards.

**Status:** In progress. All five source CSV files have been documented. Data preparation and analysis are planned.

> **Dataset disclosure:** The [Apple Retail Sales Dataset on Kaggle](https://www.kaggle.com/datasets/amangarg08/apple-retail-sales-dataset) is **synthetically generated** for analytics practice. It is not actual Apple Inc. transaction data, and conclusions should not be presented as findings about Apple's real operations.

## Technologies

- **Python / Pandas:** Independent data profiling, cleaning, transformations, and analysis.
- **MySQL:** Relational schema, import, cleaning, joins, aggregations, CTEs, and window functions.
- **Tableau:** Interactive dashboards based on validated analytical outputs.
- **GitHub:** Source code, reproducibility instructions, results, and documentation.

## Dataset Inventory

The following descriptions are based on all five supplied CSV files. Row counts refer to the provided versions.

| Source file | Rows | Columns | Grain (one row represents) | Primary identifier |
|---|---:|---:|---|---|
| `category.csv` | 10 | 2 | One product category | `category_id` |
| `products.csv` | 89 | 5 | One product record | `Product_ID` |
| `sales.csv` | 1,040,200 | 5 | One recorded sale | `sale_id` |
| `stores.csv` | 75 | 4 | One store record | `Store_ID` |
| `warranty.csv` | 30,000 | 4 | One warranty claim | `claim_id` |

### 1. `category.csv` — Product Categories

Contains 10 unique categories used to classify products.

| Column | Suggested MySQL type | Meaning | Role |
|---|---|---|---|
| `category_id` | `VARCHAR(10)` | Category identifier, e.g., `CAT-1` | Primary key candidate |
| `category_name` | `VARCHAR(100)` | Category label, e.g., `Laptop` | Attribute |

**Categories:** Laptop, Audio, Tablet, Smartphone, Wearable, Streaming Device, Desktop, Subscription Service, Smart Speaker, Accessories.

### 2. `products.csv` — Product Catalog

Contains 89 product records across the 10 categories. Product names are not guaranteed unique; use `Product_ID` as the identifier.

| Column | Suggested MySQL type | Meaning | Role |
|---|---|---|---|
| `Product_ID` | `VARCHAR(10)` | Product identifier, e.g., `P-1` | Primary key candidate |
| `Product_Name` | `VARCHAR(150)` | Product name | Attribute |
| `Category_ID` | `VARCHAR(10)` | Product's category identifier | Foreign key candidate → `category.category_id` |
| `Launch_Date` | `DATE` | Recorded product launch date, formatted `YYYY-MM-DD` | Date attribute |
| `Price` | `DECIMAL(10,2)` | Listed product price in the synthetic catalog | Numeric attribute |

**Interpretation note:** `Price` is a catalog value, not a verified transaction-level selling price. Any revenue calculation using `quantity × Price` will be labeled **estimated sales value**, subject to the assumption that the catalog price applied at the time of sale. The synthetic launch dates should also be checked for consistency with sales dates before using them in lifecycle analysis.

### 3. `sales.csv` — Sales Transactions

Contains **1,040,200** distinct sale IDs. The recorded dates run from **2020-01-01 to 2024-11-12**, and quantities range from **1 to 10**. The source date strings use `DD-MM-YYYY` and must be parsed explicitly when importing into MySQL.

| Column | Suggested MySQL type | Meaning | Role |
|---|---|---|---|
| `sale_id` | `VARCHAR(20)` | Unique sale identifier, e.g., `YG-8782` | Primary key candidate |
| `sale_date` | `DATE` | Date of sale, source format `DD-MM-YYYY` | Date attribute |
| `store_id` | `VARCHAR(10)` | Store where the sale was recorded | Foreign key candidate → pending store table |
| `product_id` | `VARCHAR(10)` | Product sold | Foreign key candidate → `products.Product_ID` |
| `quantity` | `INT` | Number of units sold | Numeric measure |

**Important:** `sales.csv` has no customer ID, discount, transaction price, or explicit revenue field. It supports units sold, transaction counts, and estimated sales value after joining to the product catalog. It does **not** support customer retention, customer segmentation, or verified actual revenue.

### 4. `stores.csv` — Retail Store Directory

Contains **75 store records** spanning **19 country labels** and **47 city labels**. Store IDs are unique, but store names are **not** unique, so joins must use `Store_ID` rather than `Store_Name`.

| Column | Suggested MySQL type | Meaning | Role |
|---|---|---|---|
| `Store_ID` | `VARCHAR(10)` | Unique store identifier, e.g., `ST-1` | Primary key candidate |
| `Store_Name` | `VARCHAR(150)` | Display name of the retail location | Attribute; not unique |
| `City` | `VARCHAR(100)` | City assigned to the store | Geographic attribute |
| `Country` | `VARCHAR(100)` | Country assigned to the store | Geographic attribute |

**Use in analysis:** Join `stores.Store_ID` to `sales.store_id` to compare sales activity and estimated sales value by store, city, or country. The file does not contain store opening dates, employee counts, or operating costs.

### 5. `warranty.csv` — Warranty Claims

Contains **30,000 distinct warranty claims**, dated **2024-01-01 through 2024-11-12**. Each claim references a sale in `sales.csv`.

| Column | Suggested MySQL type | Meaning | Role |
|---|---|---|---|
| `claim_id` | `VARCHAR(20)` | Unique warranty claim identifier, e.g., `CL-58750` | Primary key candidate |
| `claim_date` | `DATE` | Date the warranty claim was recorded; source format `YYYY-MM-DD` | Date attribute |
| `sale_id` | `VARCHAR(20)` | Identifier of the associated original sale | Foreign key candidate → `sales.sale_id` |
| `repair_status` | `VARCHAR(30)` | Recorded outcome or processing state of the claim | Categorical attribute |

**Observed repair statuses:** `Completed`, `In Progress`, `Pending`, and `Rejected`.

**Use in analysis:** Join claims to sales, then to products and stores, to calculate claims by product, category, store, and claim status. A claim rate can be defined as **claims ÷ sales records** over a clearly specified eligible cohort; this is not necessarily a per-unit product failure rate, because each sale record can contain multiple units.

**Data-quality caution:** **2,687 claims have a `claim_date` earlier than their associated `sale_date`**. These records need investigation or exclusion from time-to-claim calculations. The data also does not include repair cost, resolution date, or warranty expiration date, so repair turnaround time and actual warranty eligibility cannot be established.

## Relationships and Join Keys

The five files form the following relational structure:

1. `category.category_id` **1 → many** `products.Category_ID`
2. `products.Product_ID` **1 → many** `sales.product_id`
3. `stores.Store_ID` **1 → many** `sales.store_id`
4. `sales.sale_id` **1 → zero or one observed** `warranty.sale_id` in this supplied snapshot (the data model may allow multiple claims per sale in other datasets)

**Join paths:**

- Product/category sales: `sales` → `products` → `category`
- Geographic sales: `sales` → `stores`
- Warranty analysis: `warranty` → `sales` → `products` / `category` / `stores`

**Initial integrity checks:** All five files have no blank cells and no fully duplicated rows. Each observed sales product ID and store ID matches its corresponding reference table; every product category ID matches a category; and all warranty sale IDs match a sale. Primary key candidates are unique within their files. These checks will be reproduced independently in MySQL and Python.

## Business Questions

### Sales and Time Trends

- How do monthly and quarterly units sold change over time?
- How does estimated sales value change month over month?
- Which periods show the highest or lowest transaction activity?

### Product and Category Performance

- Which products and categories lead in units sold?
- Which products and categories contribute most to estimated sales value?
- How do category sales patterns vary over time?

### Store and Geographic Performance

- Which stores have the highest sales activity and estimated sales value?
- How does performance differ across locations and regions?

### Warranty Claims

- Which products and stores have the most warranty claims?
- How do claim-to-sale ratios and valid time-to-claim intervals vary by product or location?
- How are claims distributed across `Completed`, `In Progress`, `Pending`, and `Rejected` statuses?

## Project Workflow

### Phase 1 — Data Acquisition and Exploration

Load the original CSVs independently into Pandas and MySQL. Profile row counts, unique keys, missing values, date ranges, numeric distributions, and join coverage.

### Phase 2 — Data Cleaning and Transformation

Independently standardize dates, validate identifiers, handle any quality issues, and construct equivalent analytical tables in Python and MySQL. Preserve raw inputs.

### Phase 3 — Data Analysis

Answer the same business questions using Pandas operations and MySQL queries, including joins, grouping, date calculations, CTEs, and window functions as appropriate.

### Phase 4 — Cross-Tool Validation

Compare row counts, join coverage, units sold, estimated sales value, and other calculated outputs. Document any differences and their resolution.

### Phase 5 — Tableau Dashboards

Develop interactive views for executive sales trends, product/category performance, store/geographic performance, and warranty activity, with documented assumptions and exclusions for anomalous warranty dates.

### Phase 6 — Documentation and Results

Publish Python and SQL scripts, setup instructions, validation results, dashboard screenshots and links, and evidence-based business findings.

## Planned Deliverables

- Reproducible MySQL database setup and SQL analysis scripts
- Independent Python/Pandas exploration, cleaning, and analysis scripts
- Comparison of matching Python and MySQL analytical results
- Interactive Tableau dashboard(s)
- Final findings, limitations, and data dictionary updates

## Source

[Aman Garg, *Apple Retail Sales Dataset*, Kaggle](https://www.kaggle.com/datasets/amangarg08/apple-retail-sales-dataset). Synthetic educational dataset; not affiliated with Apple Inc.
