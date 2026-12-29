# Diwali Sales Analysis

Exploratory data analysis of **11,000+ Diwali festive-season sales records** in **Python** (Pandas, Matplotlib, Seaborn) to find which customers spend the most and what they buy.

📓 [Notebook](diwali_sales_analysis.ipynb)

---

## Goal

Help a retailer plan its Diwali marketing and stock by finding the customer groups and product categories that bring in the most sales.

## Steps

1. **Load and inspect** the data (11,251 rows, 15 columns).
2. **Clean:** dropped two empty columns, removed 12 rows with a missing amount, and converted `Amount` to integers.
3. **Explore** purchases and total spend by gender, age group, state, marital status, occupation and product category, plus the top 10 products.

## Key findings

| Area | Finding |
|---|---|
| Gender | Women make about 70% of purchases and spend ₹7.43 Cr vs ₹3.19 Cr for men |
| Age group | 26–35 buys and spends the most (₹4.26 Cr) |
| State | Uttar Pradesh, Maharashtra and Karnataka lead in both orders and amount |
| Marital status | Single customers make more purchases and spend more than married ones |
| Occupation | IT, healthcare and aviation workers buy and spend the most |
| Product category | **Food earns the most (₹3.39 Cr); clothing has the most purchases and orders** |

**Conclusion:** women aged 26–35 from Uttar Pradesh, Maharashtra and Karnataka, working in IT, healthcare and aviation, are the most likely to buy, mostly from the food, clothing and electronics categories.

![Gender](images/gender.png)

![Age group](images/age_group.png)

![State](images/state.png)

![Product category](images/product_category.png)

## Repository contents

```
├── diwali_sales_analysis.ipynb   Cleaning and analysis, with outputs
├── data/
│   └── diwali_sales_data.csv     Raw data
├── images/                       Charts
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook diwali_sales_analysis.ipynb
```

In Google Colab, upload `diwali_sales_data.csv` with the notebook, then **Runtime → Run all**.

## Data source

Diwali sales dataset from Rishabh Mishra's tutorial repository (originally shared on Kaggle).
