# Retail Sales Data Analysis

**Portfolio Project 01 | Data Analytics | Intermediate**

## Business scenario
A retail business wants to understand revenue, profit, product performance, regional trends, and customer purchasing behavior.

## Objectives
- Assess overall sales and profitability.
- Identify the strongest and weakest product categories.
- Compare regional performance.
- Explore monthly sales trends and seasonality.
- Understand customer purchasing patterns.
- Translate findings into practical business recommendations.

## Dataset
`data/retail_sales.csv` is a **synthetic practice dataset** created for this portfolio project. It contains 1,200 order records with order dates, customers, regions, products, quantities, prices, discounts, revenue, cost, profit, and payment methods. It is not real company data.

## Tools
- Python 3
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook
- SQL (Oracle-compatible query examples)

## Project workflow
1. Business understanding
2. Data loading and inspection
3. Data quality checks and cleaning
4. Exploratory data analysis
5. KPI and trend analysis
6. Visualizations
7. Business insights and recommendations

## Run the project
```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```
Open `notebooks/retail_sales_analysis.ipynb`.

## Key questions
- What are total revenue, total profit, and profit margin?
- Which categories and products contribute most to revenue and profit?
- Which regions perform best?
- How do sales change month by month?
- Which customers generate the most revenue?
- How do discounts relate to profitability?

## Deliverables
- Cleaned dataset and documented analysis
- Reproducible notebook
- SQL analysis queries
- Visualizations in `reports/figures/`
- Evidence-based business recommendations

## Important
All records are synthetic and intended for learning and portfolio demonstration. Clearly label them as synthetic when presenting this project to clients or employers.
