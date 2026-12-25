# Architecture: Customer Churn Preparation

## Overview

Keeping a customer is cheaper than finding a new one, but the data about customers is spread over many sheets. Prepares customer data for predicting who might leave the bank.

## Diagram

```mermaid
flowchart LR
  n0["Demographics<br/><small>Customers</small>"]
  n1["Transactions<br/><small>Spending</small>"]
  n2["Service<br/><small>Contacts</small>"]
  n3["Merge<br/><small>By CustomerID</small>"]
  n4["Cleaning<br/><small>Outliers</small>"]
  n5["Features<br/><small>Scaled and encoded</small>"]
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Report | `Customer_Churn_Report.docx` | Full write-up |
| PDF | `Customer_Churn_Report.pdf` | Same report |

## Data flow

1. Load three sheets
2. Join by CustomerID
3. Check missing values and outliers
4. Scale and encode

## Key design decisions

- Outliers are capped, not deleted, so no customer is lost

## Limitations and current status

**Status:** Report only - static walkthrough

- Virtual job simulation, not employment at the company
- Ticket status was used in place of real churn
- Code and data are not in the folder
- The report says that the groups differ in age and spending, but its own charts show almost no difference
- One customer can appear many times after joining (5,204 rows, customer numbers up to 988)
