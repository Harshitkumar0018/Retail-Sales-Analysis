# Retail Sales Analysis

An exploratory data analysis project using the Sample Superstore retail dataset. The project investigates sales, profit, discounts, product performance, regional performance, and customer behaviour using Python.

## Project status

- [x] Dataset included
- [x] Python / Jupyter analysis notebook included
- [x] Cleaned CSV export included
- [ ] Power BI dashboard — not created yet; this folder is reserved for the future `.pbix` file and dashboard screenshot.

## Tools and technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository structure

```text
Retail-Sales-Analysis/
├── Dataset/
│   ├── Sample-Superstore.csv
│   └── Retail_Sales_Cleaned.csv
├── Python-Analysis/
│   └── Retail_Sales_Analysis.ipynb
├── PowerBI-Dashboard/
│   └── (Power BI files will be added after the dashboard is built)
├── README.md
└── requirements.txt
```

## Dataset

The dataset contains **9,994 rows and 21 columns**, including order dates, shipping details, customer information, product categories, sales, quantity, discount, and profit.

## Analysis performed

1. Data loading and exploration (`head`, `tail`, `shape`, `info`, `describe`)
2. Missing-value and duplicate checks
3. Sales and profit summary
4. Sales by region
5. Sales contribution by category
6. Monthly sales trend
7. Profit by category and sub-category
8. Discount-level versus average sales and profit
9. Top customers by sales and profit
10. Repeat-customer order counts
11. KPI summary: sales, profit, orders, customers, and average order value

## Key findings

Based on the included Sample Superstore dataset:

- Total sales: **$2,297,200.86**
- Total profit: **$286,397.02**
- Unique orders: **5,009**
- Unique customers: **793**
- The **West** region has the highest total sales and profit.
- **Technology** has the highest total profit among the three product categories.
- **Tables** is the most loss-making sub-category (approximately **-$17,725.48**).
- **Copiers** is the most profitable sub-category (approximately **$55,617.82**).
- In the notebook's discount bands, medium and high discount groups have negative average profit. This is an observed association, not proof that discount alone causes losses.

## How to run

1. Download or clone this repository.
2. Open the `Python-Analysis` folder in Jupyter Notebook or JupyterLab.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `Retail_Sales_Analysis.ipynb` and run the cells from top to bottom.

The notebook loads the dataset using a relative path, so keep the repository folder structure unchanged.

## Future improvement

Build an interactive Power BI report with KPI cards, regional sales, category contribution, monthly sales trend, sub-category profitability, customer analysis, and slicers for region, category, segment, and date.
