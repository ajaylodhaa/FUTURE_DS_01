# FUTURE_DS_01
Sales performance analysis of business data using Python: revenue trends, top products, categories and regional performance. Data Science & Analytics internship task at Future Interns.
# Business Sales Performance Analytics

Task 1 of my Data Science & Analytics internship at Future Interns. I analyzed four years of retail sales data (2014 to 2017) to find what drives revenue and where profit is being lost.

## Dataset
[Superstore dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final): 9,994 rows and 21 columns, with no missing values or duplicate rows.

## Tools
Python, pandas, Matplotlib, Jupyter Notebook

## Key Numbers
- Total sales: about USD 2.30M
- Total profit: about USD 286K

## Findings

### Sales trend
Sales grew by about 51% from 2014 to 2017. September, November and December are strong months, while January and February are the weakest.

![Monthly sales trend](monthly_sales_trend.png)

### Categories
Technology and Office Supplies earn margins of about 17%, but Furniture earns only 2.5%. Tables lose about USD 17.7K.

![Profit by sub-category](profit_by_subcategory.png)

### Discounts
Sales discounted above 20% lost about USD 135K in total.

![Margin by discount level](margin_by_discount.png)

### Regions
West performs best. Central has the lowest margin (7.9%) and the highest average discount (24%).

![Sales and profit by region](sales_profit_by_region.png)

### Products
The Canon imageCLASS 2200 Copier is the top product. Three of the top 10 sellers lose money.

![Top products](top_products.png)

## Recommendations
1. Cap regular discounts at 20%, testing the change on a few products first.
2. Review pricing and costs for Tables and Bookcases.
3. Look at discounting in the Central region.
4. Plan stock ahead of the September to December peak.

## Files
- `sales_analysis.ipynb`: full analysis with code and insights

## Author
Ajay Lodha
CIN: FIT/DEC26/DS24996
