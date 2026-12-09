# Online Retail Analytics Lab

Customer analytics on the public [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail): about a year of transactions (Dec 2010 to Dec 2011) from a UK-based online retailer. Two notebooks cover the questions a growth or CRM team asks first: *how is the business trending?* and *what is each customer worth?*

## Notebooks

### 1. [Key business metrics](Key_business_metrics.ipynb)
Builds a monthly KPI view around a North Star metric (revenue = active customers × order count × average revenue per order):

- Monthly revenue and month-on-month growth
- Monthly active customers, order count and average order value (UK customers)
- New vs existing customers: revenue split and new-customer ratio
- Monthly retention rate and a cohort-based retention table

Follows the structure of Barış Karaman's *Data Driven Growth with Python* tutorial series. Interactive charts are built with Plotly.

### 2. [Customer lifetime value prediction](Customer%20Lifetime%20Value%20Prediction.ipynb)
Predicts six-month customer lifetime value with probabilistic models from the [`lifetimes`](https://github.com/CamDavidsonPilon/lifetimes) library:

1. **Cleaning:** removes cancelled invoices, zero or negative quantities and prices, and rows without a customer ID. Caps outliers at the 5th and 95th percentiles.
2. **RFM-T summary:** frequency, recency, customer age (T) and average monetary value per customer, for repeat buyers.
3. **BG/NBD model:** predicts each customer's expected number of purchases over the next 180 days.
4. **Gamma-Gamma model:** predicts average transaction value, after checking that frequency and monetary value are only weakly correlated.
5. **CLV and segmentation:** combines the two into a 6-month CLV and splits customers into quartile segments (Champions, Loyal Customers, Need Attention, Hibernating) for targeting.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Both notebooks read [`OnlineRetail.xlsx`](OnlineRetail.xlsx) from the repository root.

## Stack

Python · pandas · NumPy · lifetimes (BG/NBD, Gamma-Gamma) · Plotly · Matplotlib · seaborn · Jupyter
