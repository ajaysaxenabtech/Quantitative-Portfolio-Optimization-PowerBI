# Quantitative Portfolio Optimization Engine (Power BI)

This project is an interactive, dynamic Portfolio Risk & Sharpe Ratio Optimization Engine built entirely in Power BI using DAX and M-Query. It bridges the gap between Modern Portfolio Theory (MPT) and business intelligence, allowing finance professionals to run real-time scenario analysis without relying on static Excel models.

## 📊 Financial Models Implemented
Instead of importing pre-calculated risk metrics, this engine computes quantitative finance formulas from raw daily NAV data in-memory:
* **Sample Covariance Matrix:** Built dynamically using DAX table functions (`GENERATE`, `CROSSJOIN`) to calculate how every selected fund moves relative to every other fund.
* **Portfolio Variance & Standard Deviation:** $\sigma_p = \sqrt{ w^{\,T}\,\Sigma\,w }$
* **Time-Weighted & Annualized Returns:** Including geometric CAGR calculations.
* **Sharpe Ratio:** Annualized Return vs. Annualized Risk (Standard Deviation).

## ⚙️ Technical Architecture
* **Disconnected Tables (M-Query):** Used for the `DurationDays` slicer (lookback windows: 30, 90, 180, 365 days) and the `FundWeights` table, allowing users to manually input custom allocation weights.
* **Dynamic Filtering (DAX):** An `Is_Fund_Selected` measure acts as a virtual relationship, ensuring the disconnected weight table reacts perfectly to the main fund slicer.
* **In-Memory Joins:** Bypasses `NATURALINNERJOIN` limitations by using `CROSSJOIN` paired with `FILTER` conditions for robust, lineage-safe table joins inside DAX variables.

## 🚀 How to Use
1. Download the `.pbix` file and `mock_data.csv` from this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the **Fund Slicer** to select mutual funds/ETFs.
4. Use the **Duration Slicer** to select the historical lookback window (e.g., 365 days for realistic annualized figures).
5. Adjust the **Weight** column in the table visual to test different portfolio allocations.
6. Watch the **Portfolio Risk**, **CAGR**, and **Sharpe Ratio** cards update instantly to find the optimal risk-adjusted portfolio.

## 📈 Financial Theory & Limitations
* **Historical vs. Implied:** This model uses historical standard deviation. In future iterations, this could be upgraded to EWMA (Exponentially Weighted Moving Average) to give more weight to recent volatility.
* **Risk-Free Rate:** The model uses a dynamic disconnected slicer for the Risk-Free Rate to calculate the Sharpe Ratio under different macroeconomic conditions.

## 🛠️ Tech Stack
* Power BI Desktop
* DAX (Data Analysis Expressions)
* Power Query (M-Query)