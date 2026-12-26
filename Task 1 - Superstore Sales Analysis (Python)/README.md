# Task 1: Superstore Sales Analysis

## Project Overview

This project analyses the Superstore sales dataset to evaluate business performance, understand profitability, and identify factors affecting profit. The analysis covers sales transactions from 2015 to 2018, with particular attention to sales trends, product categories, regional performance, customer segments, and the relationship between discounts and profit.

## Objectives

- Examine overall sales and profit performance.
- Identify sales and profit trends over time.
- Compare performance across product categories, sub-categories, regions, and customer segments.
- Identify loss-making products and transactions.
- Investigate the relationship between discounts and profitability.
- Develop data-driven recommendations to improve business performance.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Preparation

The original dataset contained 10,800 rows. After separating the lookup information from the sales records, 9,994 sales records were retained for analysis.

Key preparation activities included:

- Converting date columns into appropriate date formats.
- Creating a Year-Month field for monthly trend analysis.
- Checking for duplicate records and duplicate Row IDs.
- Identifying 11 missing postal codes, all associated with Burlington, Vermont. These values were retained as missing rather than replaced with assumptions.
- Retaining repeated Order IDs because individual orders can contain multiple product lines.

## Analysis Performed

The analysis covered:

1. Overall sales, profit, order volume, and profit margin.
2. Yearly sales and profit performance.
3. Monthly sales trends.
4. Sales and profitability by product category and sub-category.
5. Regional performance.
6. Customer segment performance.
7. Loss-making products and transactions.
8. Discount levels and their relationship with profitability.

## Key Findings

- Total sales amounted to **$2,297,201**, with total profit of **$286,397** and an overall profit margin of approximately **12.5%**.
- Sales increased substantially in 2017 and 2018.
- Technology recorded the highest category profit, while Furniture had a considerably lower profit margin.
- Tables, Bookcases, and Supplies recorded losses.
- The West region generated the highest sales and profit, while Central had the lowest regional profit margin.
- Transactions receiving discounts above 20% collectively generated a negative profit of approximately **$135,376**.
- The correlation between discount and profit was approximately **-0.22**, indicating a weak negative relationship. This does not establish causation.

## Recommendations

- Introduce stricter approval procedures for discounts above 20%.
- Review the pricing and cost structure of loss-making sub-categories.
- Investigate the low profitability of Furniture, particularly in the Central region.
- Prioritise profitable products such as Copiers, Phones, and Accessories.
- Use monthly sales patterns to support inventory and staffing decisions.
- Monitor profit margins alongside sales growth when evaluating business performance.

## Conclusion

The analysis shows that the Superstore experienced overall sales growth and remained profitable between 2015 and 2018. However, high discounts and weak profitability in certain product areas reduced its overall profit potential. Better discount control and closer monitoring of product and regional profitability could help improve business performance.
