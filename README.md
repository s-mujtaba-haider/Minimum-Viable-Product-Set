# Minimal Product Portfolio Optimization

## Project Overview

This project aims to identify the smallest possible product portfolio capable of supporting a new business launch under capital constraints.

Starting from a catalog of nearly 6,000 SKUs (1,900+ parent products), the objective was to determine a lean and data-driven product set that preserves strong commercial performance while significantly reducing initial investment requirements.

The final result is a carefully selected set of 20 essential child products supported by revenue performance, order frequency, company coverage, and demand stability metrics.

---

## Business Context

Launching the business with the full catalog was not financially feasible. The key challenge was to determine:

What is the minimum number of products required to generate sustainable revenue and serve a meaningful portion of the customer base?

The objective was not simply to select the highest revenue products, but to build a balanced and resilient portfolio capable of supporting stable operations.

---

## Dataset Summary

The analysis is based on 2025 transactional data:

* 37,458 total orders
* 19,975 companies
* €7,561,539 total revenue
* 1,919 parent products
* 5,875 child SKUs

The dataset exhibits strong long-tail characteristics, with revenue distributed across a wide range of products.

---

## Methodology

Each child product was evaluated using a composite scoring model based on the following criteria:

* Revenue contribution
* Number of orders
* Company coverage (unique customers served)
* Quantity sold
* Demand stability (low seasonality)
* Exclusion of personalized products

Metrics were normalized and weighted to produce a final score that ranks products by overall commercial strength and operational sustainability.

---

## Key Results

### 100-Product Simulation

* 53.3% of total revenue preserved
* 25.5% company coverage
* 5,096 companies fully served

This demonstrated that a significantly reduced catalog can still maintain strong commercial performance.

### Final Lean Portfolio (Top 20 Child Products)

The top 20 ranked child products:

* Show strong recurring demand
* Serve a broad base of companies
* Demonstrate stable monthly performance
* Reduce reliance on complex cross-selling dynamics

This portfolio represents a lean but commercially viable starting foundation.

---

## Strategic Insights

* Revenue is widely distributed; no single product dominates the business.
* Certain product families exhibit strong scalability and recurring demand.
* A focused portfolio can preserve meaningful revenue while minimizing risk.
* Data-driven selection reduces capital exposure and improves launch clarity.

---

## Business Impact

This analysis enables:

* Reduced initial inventory investment
* Simplified operational structure
* Improved purchasing and inventory planning
* A phased and controlled growth strategy

Instead of launching with thousands of SKUs, the business can begin with a concentrated, high-performing core and expand progressively.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Data aggregation and scoring models
* Exploratory data analysis

---

## Conclusion

This project demonstrates how structured data analysis can transform a complex product catalog into a focused, scalable, and financially sustainable starting portfolio.
