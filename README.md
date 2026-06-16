# ISM2411 — Class Datasets (Summer B 2026)

Public datasets for **ISM2411: Python for Business** (Summer B 2026). The course
notebooks load these files **directly over the web** — no download step — so they
run unchanged in Google Colab or any Jupyter environment.

## How the notebooks use this repo

Each notebook points `DATA_URL` at its week folder, then reads files by name with
`pandas.read_csv`:

```python
import pandas as pd

DATA_URL = "https://raw.githubusercontent.com/prof-tcsmith/2411sum26-class/main/data/week05"

stores = pd.read_csv(f"{DATA_URL}/stores.csv")
stores.head()
```

Any file here loads the same way — set `DATA_URL` to the right week folder and
read the file by name.

## Layout

```text
data/
  week04/   From Arrays to DataFrames (NumPy essentials → pandas foundations)
    store_revenue.csv      lecture demo — store, region, revenue, staff
    products.csv           practice exercises — product, category, price, units
    regional_stores.csv    integrative assignment — regional store performance
  week05/   Analyze & Visualize (groupby, merge, missing values, charts)
    stores.csv             store master (region, manager, …)
    customers.csv          customer master
    transactions.csv       transaction-level sales (~3,000 rows)
    orders.csv             orders
    employees.csv          staff roster
    inventory.csv          on-hand inventory
    retail_sales.csv       retail sales facts
    jan_revenue.csv        monthly revenue — January
    feb_revenue.csv        monthly revenue — February
    mar_revenue.csv        monthly revenue — March
    practice_customers.csv  customers for the practice assignment
```

Weeks 1–3 use no external data (their examples are small in-notebook literals).

## License / use

These are synthetic teaching datasets created for this course. You're welcome to
reuse them for educational purposes.
