# Sales Performance Analysis (2015–2018)

A business-focused exploratory analysis of **four years of US retail sales**, written in plain Python with `pandas`, `matplotlib`, and `seaborn`.

The goal is simple: turn a raw order file into clear answers about **growth, product mix, geography, customers, and delivery** — and finish with practical recommendations.

The analysis is in `Sales_Data_Analysis.ipynb`, the data is `sales.csv`, and the summary deck is `Sales_Data_Analysis_Presentation.pptx`.

## Business questions

1. How much did the company sell, and how did sales change year over year?
2. When during the year does the business peak?
3. Which categories and sub-categories drive revenue?
4. Where are the strongest regions and states?
5. Which customer segments matter most?
6. How fast are orders delivered, and does shipping mode change that?
7. Which products and customers are the biggest accounts?

## Dataset

`sales.csv` contains **9,800 rows and 18 columns**. Each row is one product line inside an order, so a single order can appear several times.

| Column | Description |
| --- | --- |
| `Row ID` | Row number (dropped) |
| `Order ID` | Order identifier |
| `Order Date`, `Ship Date` | Dates stored as day-first text |
| `Ship Mode` | Standard Class, Second Class, First Class, Same Day |
| `Customer ID`, `Customer Name` | Customer details |
| `Segment` | Consumer, Corporate, Home Office |
| `Country`, `City`, `State` | US location |
| `Postal Code` | Postal code, 11 missing (dropped) |
| `Region` | West, East, Central, South |
| `Product ID`, `Product Name` | Product details |
| `Category`, `Sub-Category` | Product hierarchy |
| `Sales` | Line revenue in USD |

The file covers **3 January 2015 to 30 December 2018**. It only has revenue — no profit, cost, discount, or quantity columns.

## Data cleaning

| Step | Result |
| --- | --- |
| Missing values | Only `Postal Code` (11 rows); dropped with the column |
| Duplicate rows | None in the raw file (`Row ID` made each row unique) |
| Duplicate line items | **1** exact duplicate found after dropping `Row ID`, removed |
| Date parsing | `Order Date` and `Ship Date` converted with `dayfirst=True` |
| New columns | `Delivery Days`, `Year`, `Month`, `Month Name` |
| Final shape | **9,799 rows × 20 columns** |

`Delivery Days` is the gap between order and shipment. No order has a negative delivery time.

## Key figures

| Metric | Value |
| --- | ---: |
| Total sales | **$2,261,255** |
| Orders | 4,922 |
| Customers | 793 |
| Products | 1,861 |
| Average order value | **$459.42** |
| Average delivery time | **3.96 days** |

### Sales by year

| Year | Sales | Share | Change |
| --- | ---: | ---: | ---: |
| 2015 | $479,575 | 21.2% | — |
| 2016 | $459,436 | 20.3% | −4.2% |
| 2017 | $600,193 | 26.5% | +30.6% |
| 2018 | $722,052 | 31.9% | +20.3% |

Sales in **2018 were 50.6% higher than in 2015**, and the business grew every year after 2016.

### Seasonality

Revenue is strongly seasonal. **September (13.3%), November (15.5%), and December (14.2%)** together produce **43% of all sales**, while February is the quietest month at 2.6%.

### Categories

| Category | Sales | Share | Orders |
| --- | ---: | ---: | ---: |
| Technology | $827,456 | 36.6% | 1,519 |
| Furniture | $728,377 | 32.2% | 1,727 |
| Office Supplies | $705,422 | 31.2% | 3,676 |

Top sub-categories: **Phones ($328K)**, **Chairs ($323K)**, **Storage ($219K)**, **Tables ($203K)**, **Binders ($200K)**.

### Regions and states

| Region | Sales | Share |
| --- | ---: | ---: |
| West | $710,220 | 31.4% |
| East | $669,237 | 29.6% |
| Central | $492,647 | 21.8% |
| South | $389,151 | 17.2% |

**California ($446K)** and **New York ($306K)** are the two largest states and together account for **33.3% of all sales**.

### Customer segments

| Segment | Share of sales |
| --- | ---: |
| Consumer | 50.8% |
| Corporate | 30.4% |
| Home Office | 18.8% |

Consumer customers are the largest group, but business customers still make up **49.2%** of revenue.

### Shipping

| Ship Mode | Sales | Share | Avg. delivery |
| --- | ---: | ---: | ---: |
| Standard Class | $1,340,550 | 59.3% | 5.0 days |
| Second Class | $449,914 | 19.9% | 3.2 days |
| First Class | $345,572 | 15.3% | 2.2 days |
| Same Day | $125,219 | 5.5% | 0.0 days |

### Top products and customers

- Top product: **Canon imageCLASS 2200 Advanced Copier — $61,600**
- Top customer: **Sean Miller — $25,043**
- The top 10 products generate **10.8%** of sales and the top 10 customers **6.8%**, so revenue is spread across a wide base.

## Key insights

1. **Growth is real.** Sales rose from $480K in 2015 to $722K in 2018 (+50.6%).
2. **Q4 is the season.** September, November, and December generate 43% of annual revenue.
3. **Technology leads revenue (36.6%)**, driven by Phones and Copiers.
4. **Office Supplies leads volume.** It has the most orders (3,676) but the lowest revenue share (31.2%), so average item value is lower.
5. **Revenue is geographically concentrated.** California and New York alone produce a third of all sales.
6. **Business customers matter.** Corporate and Home Office together bring 49.2% of revenue.
7. **Standard Class dominates.** It carries 59.3% of sales and is also the slowest option at 5 days.

## Recommendations

1. **Plan inventory and marketing around the Q4 peak** (September–December), when demand is highest.
2. **Protect and expand Technology**, especially Phones, Copiers, and Machines.
3. **Grow business accounts** with bundles and account-level offers for Corporate and Home Office customers.
4. **Reduce Standard Class delivery time**, the slowest and most used option.
5. **Lift average order value** by bundling low-cost Office Supplies with Technology or Furniture purchases.
6. **Retain top customers** with a loyalty or account-management programme.
7. **Collect profit and discount data** to separate high-revenue products from genuinely profitable ones.

## Notebook structure

| # | Section | What it does |
| --- | --- | --- |
| 1 | Setup | Imports, chart style, colour palette |
| 2 | Load the data | Reads `sales.csv`, previews rows and types |
| 3 | Clean the data | Dates, delivery days, time helpers, duplicate removal |
| 4 | Key performance indicators | Headline totals for the four years |
| 5 | Sales over time | Yearly bars and monthly trend line |
| 6 | Sales by category | Revenue and order mix by category |
| 7 | Best-selling sub-categories | Top 10 sub-categories |
| 8 | Sales by region and state | Regional bars and top-10 states |
| 9 | Customer segments | Revenue split by segment |
| 10 | Shipping performance | Sales and delivery time by ship mode |
| 11 | Top products and customers | Two ranked tables |
| 12 | Key insights | Seven findings with numbers |
| 13 | Recommendations | Business actions |
| 14 | Conclusion | Summary and next steps |

**38 cells (16 code, 22 markdown)** and **6 charts**, with no machine learning — just clean analysis and clear visuals.

## Requirements

Python 3.10+ with:

```bash
pip install pandas matplotlib seaborn jupyter
```

Tested with pandas **3.1.1**, matplotlib **3.11.2**, and seaborn **0.13.2**.

## How to run

1. Keep `sales.csv` in the same folder as the notebook.
2. Open `Sales_Data_Analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
3. Run all cells from top to bottom (a few seconds).

## Project files

| File | Description |
| --- | --- |
| `Sales_Data_Analysis.ipynb` | Full analysis notebook with outputs and charts |
| `sales.csv` | Raw sales dataset |
| `Sales_Data_Analysis_Presentation.pptx` | 14-slide summary deck for clients |
| `README.md` | Project overview and results |

## Notes

- Dates are parsed **day-first** (`08/11/2017` = 8 November 2017), matching the source file.
- One duplicate line item is removed so totals are not inflated. All figures in this README come from the cleaned data.
- The dataset has no cost or discount columns, so the analysis covers revenue and operations only, not profitability.
- The notebook is intentionally simple and readable: it is a portfolio and client sample, not a production pipeline.
