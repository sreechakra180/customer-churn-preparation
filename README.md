# Customer Churn Preparation

Prepares customer data for predicting who might leave the bank.

<!-- demo:start -->
[![Watch the demo of Customer Churn Preparation](./demo-thumbnail.jpg)](https://drive.google.com/file/d/1MIjGtF5yCu5JottjPIY7ATDsbcDxIfOb/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/1MIjGtF5yCu5JottjPIY7ATDsbcDxIfOb/view)** (2:54, AI voice) · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Report only - static walkthrough
<!-- demo:end -->

## The problem

Keeping a customer is cheaper than finding a new one, but the data about customers is spread over many sheets.

## What it does

- Three data sheets joined
- Missing values and outliers checked
- Charts of age and spending
- Features ready for a model

## How it works

```mermaid
flowchart LR
    n00["Demographics<br/>Customers"]
    n01["Transactions<br/>Spending"]
    n02["Service<br/>Contacts"]
    n10["Merge<br/>By CustomerID"]
    n20["Cleaning<br/>Outliers"]
    n30["Features<br/>Scaled and encoded"]
    n00 --> n10
    n01 --> n10
    n02 --> n10
    n10 --> n20
    n20 --> n30
```

## Components

| Part | Where | What it does |
|---|---|---|
| Report | `Customer_Churn_Report.docx` | Full write-up |
| PDF | `Customer_Churn_Report.pdf` | Same report |

## Design decisions

- Outliers are capped, not deleted, so no customer is lost

## Run it

```
Open Customer_Churn_Report.pdf
```

## Built with

Python, pandas, scikit-learn, Word

## Known limits

- Virtual job simulation, not employment at the company
- Ticket status was used in place of real churn
- Code and data are not in the folder

## Not in this repository

- The customer data, which came with the virtual job simulation
