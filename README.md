# Netflix Content Analytics (Python & Power BI)

![Netflix Content Analytics Dashboard](dashboard_preview.png)

## Project Overview
An end-to-end exploratory data analysis and interactive business intelligence dashboard built using **Python (Pandas, Matplotlib, Seaborn)** and **Power BI** to analyze Netflix's global catalog of **8,806 titles** (6,130 Movies and 2,676 TV Shows).

## Key Insights
* **Catalog Composition:** Movies make up **69.6%** (6,130 titles) of the catalog, while TV Shows account for **30.4%** (2,676 titles).
* **Top Content Producers:** The **United States** leads global production with **2,818 titles**, followed by **India** (**972 titles**) and the **United Kingdom** (**419 titles**).
* **Audience Maturity Ratings:** Content is heavily skewed toward mature and teen audiences, led by **TV-MA** (3,206 titles), **TV-14** (2,160 titles), and **TV-PG** (863 titles).
* **Catalog Growth Trend:** Content additions accelerated sharply after **2015**, peaking between **2018 and 2020** during Netflix's global expansion.

## Tech Stack & Workflow
1. **Data Cleaning & Exploratory Data Analysis (Python / Jupyter Notebook):**
   * Identified and resolved shifted duration values in `rating` (`74 min`, `84 min`, `66 min`), imputed missing values in `director`, `cast`, and `country` as `Unknown`, and removed a whitespace-duplicate record (`Consequences`) to produce a clean **8,806-row** dataset.
   * Standardized `date_added` to datetime format and extracted numeric `duration_value` and normalized `duration_unit` (`minutes` vs. `seasons`).
2. **Data Modeling & Interactive Dashboard (Power BI):**
   * Built custom DAX measures for **Total Titles**, **Total Movies**, and **Total TV Shows**.
   * Configured dynamic cross-filtering across **Type**, **Country**, and **Release Year** slicers with a custom dark-mode Netflix UI (`#000000` canvas, `#141414` elevated cards, `#E50914` Netflix Red accents).

## Repository Structure
* `netflix_titles.csv` — Raw Netflix catalog dataset
* `netflix_cleaned.csv` — Cleaned 8,806-row dataset exported from Python
* `netflix_analysis.ipynb` — Python data cleaning, validation, and EDA notebook
* `Netflix_Analysis.pbix` — Interactive Power BI dashboard file
* `dashboard_preview.png` — Dashboard preview image
