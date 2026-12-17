# Customer 360° & Customer Value Analytics | Retail Banking (Power BI)

A Power BI report that helps a retail bank understand who its customers are, how valuable they are, and which customers may leave.

## Report preview

### Customer Value & Segmentation
![Customer Value and Segmentation dashboard](images/customer_value_segmentation.png)

### Customer Risk & Retention
![Customer Risk and Retention dashboard](images/customer_risk_retention.png)

The full 4-page report is available as a PDF: [Customer360_Report.pdf](Customer360_Report.pdf)

## Business problem

A retail bank wants to know who its customers are, how valuable they are, and which customers may leave, so it can protect revenue and plan retention actions.

## Objectives

- Build a 360° customer view across accounts, transactions, loans, cards and complaints
- Segment customers by Recency and Frequency
- Find at-risk customers and the risks behind them

## Data

Synthetic banking data generated with Python: 500 customers, 810 accounts, 2,000 transactions (Oct 2025 to Sep 2026), 153 loans, 254 credit cards and 199 complaints. Amounts are in rupees (₹).

## Approach

1. Generated the dataset with Python
2. Cleaned and validated it in Power Query
3. Built the data model with a date table
4. Wrote DAX measures and a customer segmentation column
5. Designed two dashboards, plus summary and conclusion pages

## The report (4 pages)

| Page | What it answers |
|---|---|
| Project Summary | Business problem, data and approach |
| Customer Value & Segmentation | Who are our customers, and how much value do they hold? KPIs: Total Customers, Total Balance, Total Transactions, Total Txn Amount, Avg Balance. Filters: City, Channel, Income Band |
| Customer Risk & Retention | Who may leave, and which risks need action? KPIs: At-Risk Customers, Retention Rate, Unresolved Complaints, Avg Complaint Rating, Loans at Risk. Includes a Win-Back list of the top 10 At-Risk customers |
| Conclusion & Recommendation | Key findings, recommendations, limitations and next steps |

## Key findings

| Area | Finding |
|---|---|
| Value | ₹259.49M balance across 500 customers, about ₹5.2 lakh each. Mumbai holds the most (₹65M) |
| Concentration | The top 10 customers hold about 19% of the total balance |
| Segments | 21% Champions, 25% Loyal, 7% Low Activity, 20% At Risk, 27% Lost |
| Retention | Only 53% of customers are still active. 47% (235) are At Risk or Lost |
| Service | 55 of 199 complaints are unresolved (28%), with an average rating of 3.4 out of 5 |
| Credit risk | 35 of 153 loans (23%) are delayed or defaulted |

## Recommendations

1. Win back the 100 At-Risk customers, starting with the highest balances (see the Win-Back list)
2. Resolve open complaints within a fixed time, starting with Card Issue, the largest unresolved category
3. Offer EMI support to customers with delayed loans before they default
4. Protect top customers with a relationship manager and loyalty offers
5. Re-engage Low Activity customers with targeted product offers

## Limitations and next steps

- The data is synthetic, so the findings illustrate the method and are not real banking results
- Segmentation uses Recency and Frequency only. Adding Monetary scoring would sharpen it
- Next: add churn prediction, customer lifetime value and monthly retention tracking

## How to open the report

Download `Customer360_Value_Analytics_Banking.pbix` and open it in Power BI Desktop (free for Windows). You can also read the report without Power BI in Customer360_Report.pdf.

## Tools

Power BI Desktop, DAX, Power Query

## Author

**Navjyot Kaluram Masane** | Data Analyst | Karjat, Maharashtra

Built during the Data Science & Analytics with AI program at Itvedant.

[LinkedIn](https://www.linkedin.com/in/navjyotmasane/)
