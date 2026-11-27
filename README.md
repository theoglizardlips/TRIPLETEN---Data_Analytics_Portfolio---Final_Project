# TRIPLETEN---Data_Analytics_Portfolio---Final_Project
 End-to-end data analytics portfolio featuring operational performance decomposition, A/B test funnel evaluation, and relational SQL modeling using Python, PostgreSQL, and statistical hypothesis testing.

# TripleTen — Data Analytics Final Project

## About This Project
This repository showcases three end-to-end business analytics investigations completed as the capstone to my TripleTen Data Analytics training. Each project demonstrates how raw operational, product, and relational data can be transformed into clear business recommendations through structured data cleaning, SQL querying, exploratory analysis, and statistical hypothesis testing.

## Repository Contents

* **`CallMeMaybe — Operational Decomposition & Analysis`** *(Notebooks 1 & 4)*
  * **Business Problem:** Identify underperforming virtual telephony operators for the VoIP service *CallMeMaybe* to reduce customer wait times and improve call handling efficiency.
  * **Methodology & Findings:** Designed a 6-phase analytical plan across `telecom_clients.csv` and `telecom_dataset_new.csv`. Optimized data types, engineered performance metrics (missed incoming call rate, average waiting time, and outgoing call volume), and validated operator performance anomalies using Z-tests for proportions, Student's t-tests, and daily scoring models.
* **`Recommender System A/B Test Evaluation`** *(Notebook 2)*
  * **Business Problem:** Assess whether a new e-commerce recommender system (`recommender_system_test`) drove statistically significant conversion lifts across user cohorts.
  * **Methodology & Findings:** Evaluated user registrations, marketing calendars, and conversion funnel transitions (`login` -> `product_page` -> `product_cart` -> `purchase`). Applied two-proportion Z-tests while diagnosing sample size imbalances, Q4 holiday seasonality effects, and event-tracking anomalies that impacted test validity.
* **`Bookbook — Competitive SQL Analysis & Product Strategy`** *(Notebook 3)*
  * **Business Problem:** Extract actionable product strategy insights from a five-table PostgreSQL database (`books`, `authors`, `publishers`, `ratings`, `reviews`) to define the value proposition for a reader-focused social app.
  * **Methodology & Findings:** Executed multi-table SQL joins, subqueries, and aggregations via SQLAlchemy and Pandas to quantify post-2000 publishing trends, book review density, top-performing publishers, highest-rated authors, and power-user engagement behavior.

## Tech Stack & Tools
* **Languages:** Python 3, SQL (PostgreSQL)
* **Libraries:** `pandas`, `numpy`, `scipy.stats`, `statsmodels`, `matplotlib`, `seaborn`, `sqlalchemy`
* **Environment:** Jupyter Notebook