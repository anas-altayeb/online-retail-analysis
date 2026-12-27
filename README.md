
# Online Retail: Revenue, Customers, and the Returns That Weren't

An end-to-end analysis of 541,909 transactions from a UK online retailer, 1 December 2010 to 9 December 2011. Cleaning, revenue, customer behaviour, markets, products, shipping and fees, and returns.

## The data

UCI Machine Learning Repository, Online Retail (CC BY 4.0). One year of transactions from a UK-based online retailer, most of it wholesale trade.

- Raw rows: 541,909
- Rows after cleaning: 534,128
- Sales rows: 531,236
- Fees rows: 2,892
- Invoices: 23,195
- Products: 3,817
- Customers identified: 4,362
- Countries: 38
- Trading days: 305

## Cleaning decisions, and why

**Keep rows with no CustomerID in every revenue total, and exclude them from every customer figure.** Without an ID a row cannot be attributed to anyone, so it cannot support a statement about customer behaviour. It still produced money, so it stays in revenue. 135,080 rows are in this position.

**Keep cancellations as negative rows instead of deleting them.** A cancellation is a sale that came back. Delete it and the original sale stays standing, which overstates revenue. Keeping both directions means every figure here is already net.

**Drop rows with a unit price of zero or below.** Free items, damaged stock and manual corrections. They are not transactions, and they distort average order value.

**Drop duplicate rows.** 5,268 rows are identical across all eight columns, so they are the same line recorded twice.

**Move POST, DOT, M and the other non-product codes into their own table.** These are postage, fees and manual adjustments, not products. Leaving them in inflates product revenue, but deleting them loses real money: DOT alone carries +206,245 and AMAZONFEE carries -221,520. They get their own table and their own dashboard page.

## Revenue

- Net revenue: 9,772,003.97, after returns and cancellations of 475,901.16 against gross sales of 10,247,905.13
- Average order value: 421.30 across 23,195 invoices
- Revenue climbs through the year. The last two months are the strongest, at roughly 55,000 per trading day
- December 2011 ends on 9 December, so the final month holds eight days of data, not a month

## Customers

- 4,362 customers can be identified. 3,035 of them bought more than once, and 1,327 bought once
- 80.08% of all revenue comes from customers who bought more than once
- Measured only against customers who can be identified, that share is 94.68%. The lower number is the honest one, because it is measured against the whole business
- 15.4% of revenue (1,506,527.04) has no customer attached at all

## Markets

- The UK is 84.75% of revenue, at 8,282,076.17
- The largest non-UK markets are the Netherlands (283,480), EIRE (259,380), Germany (200,620) and France (182,077)
- 38 countries trade at all, but outside the UK the business is thin and concentrated

## Products

- 3,817 products across 531,236 sales lines
- The top products by revenue are dominated by a handful of bulk orders rather than steady sellers. The highest-revenue line in the whole dataset is a single order of 80,995 units

## Shipping and fees

- Kept separate from product revenue, because none of it is a product
- 2,892 lines, netting -34,934.96
- Shipping collected: 279,460. Fees and adjustments: -314,400
- This is why there is a third dashboard page. Folding it into product revenue would make the product numbers wrong in both directions

## Returns: the finding that changes a number

The return rate usually reported for this dataset is 4.64%. It isn't.

Every negative line looks the same: a quantity with a minus in front of it. Treated as one thing, they come to 475,901, or 4.64% of gross sales, and the monthly rate swings between 1.2% and 28.3% with no pattern.

They are not one thing. Checking each negative line against the sales of the same day, 2,766 of them (31.9%) match a sale of the same product and the same quantity. Those are cancelled invoices, and their money nets back to zero against the sale they cancel. They are worth 338,048, which is 71% of the total.

The remaining 5,902 lines, worth 137,853, have no matching sale. Those are real returns: 1.35% of gross sales, and they hold within half a point of that all year.

The clearest example is also the largest line in the dataset. On 9 December 2011, 80,995 units of PAPER CRAFT LITTLE BIRDIE were invoiced at 09:15 and cancelled at 09:27. Twelve minutes later, same quantity. The month containing that cancellation shows a 28.3% return rate, and 0.63% once cancellations are separated out.

This matters because a return rate is used to set returns policy, price return shipping and judge product quality. Built on 4.64%, each of those decisions is made on a number more than three times too large.

## The dashboard

Three pages in Power BI, built on a Power Query model with DAX measures:

- **Revenue and Customers** - the headline figures, top products, markets, monthly revenue
- **What Looked Like Returns** - the two rates side by side, and what actually came back
- **Shipping and Fees** - what sits outside product revenue

## Files

- `online_retail_analysis.ipynb` - the analysis notebook, cleaning through to the dashboard model
- `dashboard.pdf` - the three-page Power BI dashboard

The two cleaned CSVs are generated by the notebook from the UCI source file and are not committed.


<img width="1200" height="672" alt="Screenshot 2026-12-27 182020" src="https://github.com/user-attachments/assets/07ae9d7d-9bee-4227-a015-a7fc41991f25" />
<img width="1200" height="672" alt="Screenshot 2026-12-27 181518" src="https://github.com/user-attachments/assets/695cc9a2-d53d-48fd-a765-adc8e375995a" />
<img width="1198" height="675" alt="Screenshot 2026-12-27 181250" src="https://github.com/user-attachments/assets/0d37240c-0d0c-4c47-ac8e-3c47368a4b9b" />



## Tools

Python with pandas for cleaning, validation and the returns split. Power BI with Power Query and DAX for the dashboard.
