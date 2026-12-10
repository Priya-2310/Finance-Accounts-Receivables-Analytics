# Finance & Accounts – Accounts Receivable Analytics

## Project Overview
This project analyzes accounts receivable and customer payment performance using SQL Server and Power BI. It helps monitor invoicing, collections, outstanding receivables, overdue invoices, and customer payment behavior.

## Business Problem
The finance team needs visibility into:
- How much has been invoiced and collected?
- How much money is still outstanding?
- Which customers have the highest outstanding balances?
- Which invoices are overdue?
- What are the customer collection rates?
- Which payment methods are most commonly used?

## Tools & Technologies
- SQL Server
- SQL
- Power BI
- DAX
- Power Query
- Microsoft Excel

## Dataset
The project uses four tables:

| Table | Description |
|---|---|
| customers | Customer details and customer type |
| invoices | Invoice dates, due dates, amounts and status |
| payments | Payment dates, amounts and payment methods |
| expenses | Expense dates, categories and amounts |

## Dashboard Pages

### 1. Accounts Receivable Overview
- Total invoiced
- Total collected
- Outstanding amount
- Collection rate
- Customer-wise outstanding analysis
- Monthly invoicing and collection trends
- Aging analysis

### 2. Payment Method Analysis
- Collections by payment method
- Customer-wise collection rate
- Outstanding amount vs collection rate
- Customer outstanding summary
- Overdue invoice details

### 3. Key Insights
A summary of the major findings from the analysis.

## Key Business Insights
- Total invoiced amount: ₹48,41,000
- Total collected amount: ₹38,94,000
- Outstanding receivables: ₹9,47,000
- Overall collection rate: 80.44%
- Royal Distributors has the highest outstanding balance of ₹2,05,000.
- Delta Distributors has the second-highest outstanding balance of ₹2,00,000.
- 13 outstanding invoices fall into the 90+ days aging bucket based on the current aging calculation.
- Bank Transfer is the most commonly used payment method by collection value.

## SQL Analysis
SQL was used to analyze:
- Customer-wise invoice and payment totals
- Outstanding and overdue invoices
- Receivable aging
- Monthly invoicing and collections
- Payment method performance
- Customer collection rates
- Average payment days and late payments
- Expense category analysis

## Project Objective
The objective of this project is to demonstrate practical data analytics skills by transforming finance and accounts data into meaningful business insights that support collection monitoring and decision-making.
