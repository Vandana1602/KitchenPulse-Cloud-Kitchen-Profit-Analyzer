# KitchenPulse – Cloud Kitchen Profit & Commission Analyzer

An Excel project I built to answer one question: **when a cloud kitchen sells ₹100 on Zomato or Swiggy, how much does the owner actually keep?**

Most small food businesses look at total sales and feel good. But discounts, platform commission, food cost and packaging eat a big part of it. This workbook breaks that down so the real profit is easy to see.

## Why I picked this

I wanted something more useful than a basic expense tracker. Cloud kitchens depend heavily on delivery apps that charge 20-25% commission, so this felt like a real problem where Excel can actually help a small owner make decisions.

## What's inside

The workbook has 4 sheets:
What it does :-

Dashboard => KPI tiles, 6 charts, and the summary tables behind them |
Orders=> 900 sample orders (Aug-Oct 2026). Columns A-F are typed in, the rest are formulas |
Menu => 12 dishes with selling price and food cost |
Settings => Commission % per platform, packaging cost, monthly fixed costs, target margin |

## Excel skills used

- `SUMIFS`, `COUNTIFS`, `COUNTIF`, `SUM`, `AVERAGE`
- `INDEX` + `MATCH` for lookups between sheets
- `IF` and `IFERROR`
- `RANK` to find the top 5 dishes
- `DATE`, `YEAR`, `MONTH`, `EDATE`, `TEXT` for month and weekday columns
- Data validation (dropdowns for platform and dish)
- Conditional formatting (loss orders in red, status colours)
- Filters and freeze panes
- 6 charts: clustered column, column with labels, pie, 2 horizontal bars, weekday column chart

## What the data showed

(The data is sample data I created, but the numbers below come straight from the workbook.)

- Gross sales were ₹2.87 lakh, but the owner's **true profit was only ₹8,909 (3.5%)** after fixed costs.
- Platform commission took about 20% of net sales.
- **Direct WhatsApp orders had a 60% margin** vs 32.5% on Zomato. Pushing direct orders would help a lot.
- August was a loss-making month; September and October were barely above the line.
- Friday to Sunday brought in around 58% of all orders.
- All 13 loss-making orders were **Chicken Biryani sold with a 30% discount** on Zomato or Swiggy. The dish is popular but its food cost is too high for that discount.

## How to use it

1. Download `KitchenPulse_Cloud_Kitchen_Profit_Analyzer.xlsx` and open it in Excel.
2. Go to Settings and change commission, rent, salaries etc. to match your own kitchen.
3. Add new orders at the bottom of **Orders** (only fill the blue columns, copy the formula columns down).
4. Open Dashboard to see everything update.

If you add rows beyond row 904 on the Orders sheet, extend the ranges in the Dashboard formulas.

## Things to know

- All orders, prices and costs are made-up sample data, and the commission rates are assumptions. Change them to real numbers before using this for an actual business.
- Fixed costs are a flat amount per month.

## What I'd add next

- A wastage sheet for unsold food
- A pivot table version of the platform summary
- Break-even orders per day

---
Built by Vandana Kumari | LinkedIn link => https://www.linkedin.com/in/vandana-kumari/
