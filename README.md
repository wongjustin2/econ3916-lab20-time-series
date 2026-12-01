# Decomposing Economic Time Series

## Objective
I split U.S. retail sales into trend, seasonal and residual parts, tested real GDP for stationarity and looked for structural breaks in GDP growth.

## Methodology
- I used fredapi to pull U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months), and real GDP (GDPC1, quarterly from 1990) from FRED.
- I ran a classical multiplicative decomposition of retail sales, which gives each calendar month one fixed seasonal factor.
- I ran STL on log retail sales with outliers downweighted, which lets the seasonal pattern change from year to year.
- I tested GDP for stationarity with the ADF and KPSS tests in levels and after first-differencing and read the result from the 2x2 decision table at the 5% level.
- I looked for structural breaks in quarterly GDP growth with PELT from the ruptures library, using the rbf cost model and a penalty of 1.
- I finished a function, `seasonal_index()`, that rebuilds the classical seasonal factors with pandas, and used it to compare December in 2000-2009 and 2015-2024.

## Key Findings
- December had the highest seasonal factor at 1.1465 and February had the lowest at 0.8885.
- The residual standard deviation was 0.0236 for STL and 0.0204 for the classical decomposition.
- The 2x2 table said GDP is non-stationary (difference it) in levels and stationary (model it as it is) after first-differencing.
- PELT found structural breaks in GDP growth at 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01.
- December's seasonal factor from `seasonal_index()` was 1.1637 in 2000-2009 and 1.1274 in 2015-2024, so the December peak got smaller.
