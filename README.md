# S&P 500 Stock Segmentation and Business Intelligence

## Project Overview

This project analyses 494 S&P 500 shares using historical market data from 2021 to 2024. Agglomerative and K-means clustering are applied to identify stock segments based on risk-return characteristics and adapted RFM metrics.

## Project Tasks

- **Task 1 – Data Preparation and Feature Engineering:** Data acquisition, validation and calculation of weekly returns, weekly beta and RFM metrics.
- **Task 2 – Stock Segmentation and Sensitivity Analysis:** Feature standardization, clustering, cluster evaluation, correlation analysis and Monetary removal.
- **Task 3 – Business Intelligence and Critical Review:** Data mart design, cluster interpretation, sector analysis, stakeholder applications and critical evaluation.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- SciPy
- yfinance

## Data Sources

- [Yahoo Finance](https://finance.yahoo.com/)
- [S&P 500 Constituents](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies)


## Key Findings

- K-means achieved higher silhouette scores than Agglomerative clustering.
- Risk-return and RFM segmentation revealed complementary stock characteristics.
- Removing Monetary retained 98.99% of cluster memberships in the selected Ward solution.

