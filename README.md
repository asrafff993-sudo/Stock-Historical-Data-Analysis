Stock Historical Data Analysis Project
Overview
This repository contains the group project for Finance Course 401 at the University of Rajshahi, submitted to MD. Shibley Sadique, Professor, Department of Finance. The project conducts a comprehensive econometric analysis of stock performance and risk assessment for four companies listed on the Dhaka Stock Exchange (DSEX): Bangladesh Finance (BDFinance) (Financial Institution), Daffodil Computers Limited (DFCL) (Information Technology), Apex Footwear Limited (APEX) (Footwear), and ENVO Textile (ENVO) (Textile & Apparel). The analysis evaluates their risk-return characteristics, portfolio performance, and relationship with the broader market indices (DSEX and DSE30).
Data Sources

Stock Prices and Indices: Sourced from Investing.com and Dhaka Stock Exchange (DSE).
Call Money Rate: Obtained from the Bangladesh Bank website, used as a proxy for the risk-free rate.
Additional Resources: Definitions and concepts referenced from Investopedia, YouTube, and other online sources.

Timeframe
The dataset covers 36 weeks from May 12, 2024, to January 12, 2025, with data points representing the first day (Sunday) of each week to reflect weekly Bangladesh stock market conditions.
Project Structure
The Excel file is organized into multiple sheets, each addressing a specific aspect of the analysis:

Cover Page: Details the project title, course (Finance 401), contributors, and submission information.
Raw Data: Weekly stock prices for BDFinance, DFCL, APEX, ENVO, DSEX, and DSE30 (Excel serial dates: 45424 to 45669).
Part 1: 
Discrete and Continuous Returns: Calculated as:
Discrete: ( R_t = \frac{P_t - P_{t-1}}{P_{t-1}} )
Continuous: ( R_t = \ln\left(\frac{P_t}{P_{t-1}}\right) )


Discrete returns indicate price increase (positive), decrease (negative), or no change (zero). Continuous returns use logarithms for seamless assessment, ideal for high-frequency or long-term strategies.
Covariance and Correlation: Analyzes relationships between stock pairs and with DSEX/DSE30.
BDFinance: Positive correlation with ENVO, DFCL, APEX, and DSEX (0.3693, moderate); negative with DSE30 (-0.0102, slight inverse).
DFCL: Positive with DSE30 (0.3118, moves with elite companies); negative with DSEX, largely independent of market fluctuations.
ENVO: Weak correlation with DSEX (0.0003) and DSE30 (0.1455), suggesting near-zero relationship; high covariance with DSE30 (0.0032) indicates possible blue-chip alignment.
APEX: Weak negative correlation with DSE30 (-0.0263) and DSEX (-0.2027), indicating minimal relationship.


Summary Statistics: Mean return and standard deviation for each stock and indices.
Risk-Return Chart: Shows higher standard deviation with negative returns, signaling potential capital loss and the need for strategic investment decisions (e.g., stop-loss orders, fundamental analysis).


Part 2: 
Portfolio Analysis: Constructed with equal weights (1/3 each) for DFCL, APEX, and ENVO.
Weekly Returns: Computed as the weighted sum of individual stock returns.
Portfolio Variance: Calculated using Excel’s MMULT function for matrix multiplication of transposed weights, variance-covariance matrix, and weights:( \text{Variance} = \text{MMULT}(\text{MMULT}(\text{TRANSPOSE}(\text{Weights}), \text{Var-Cov Matrix}), \text{Weights}) ).
Mean portfolio return: -0.143%.


Part 3: 
Excess Returns: Calculated by subtracting the call money rate (risk-free proxy) from discrete returns for each stock, portfolio, and DSEX.
Variance of Excess Returns: Quantifies risk relative to the risk-free rate.


Regression Analysis (BDFIN RA, DFCL RA, APEX RA, ENVO RA, Portfolio RA): 
Security Characteristic Line (SCL): Regresses stock/portfolio returns against DSEX to compute:
Jensen’s Alpha (intercept, average return when market return is zero).
Beta (market sensitivity).
R-Square: Proportion of stock price variation explained by the market.


Results:
BDFinance: R² = 0.54, Beta = 1.028 (aggressive), Alpha = -0.0092.
DFCL: R² = 0.60, Beta = 0.711, Alpha = -0.0058.
APEX: R² = 0.50, Beta = 0.665, Alpha = -0.0010.
ENVO: R² = 0.51, Beta = 0.856, Alpha = 0.0044 (positive, potential outperformance).
Portfolio: R² = 0.65, Beta = 0.744, Alpha = -0.0008.


Total risk decomposed into systematic (market-driven) and unsystematic (diversifiable) components.


Conclusion: 
Risk Breakdown:
BDFinance: Total = 0.0129, Systematic = 0.0063, Unsystematic = 0.0066.
DFCL: Total = 0.0054, Systematic = 0.0030, Unsystematic = 0.0024.
ENVO: Total = 0.0125, Systematic = 0.0074, Unsystematic = 0.0051.
APEX: Total = 0.0059, Systematic = 0.0027, Unsystematic = 0.0031.
Portfolio: Total = 0.0055, Systematic = 0.0033, Unsystematic = 0.0022 (lowest, showing diversification benefits).


Diversification reduces unsystematic risk, with the portfolio exhibiting the lowest total risk.



Key Findings

Mean Returns:
BDFinance: -0.0116
DFCL: -0.0062
APEX: -0.0011
ENVO: 0.0031
DSEX: -0.0023
DSE30: 0.0298


Portfolio Performance: Mean weekly return of -0.143% with a variance of 0.0013, benefiting from diversification.
Risk Insights: High standard deviation with negative returns indicates potential capital loss, suggesting stop-loss orders or fundamental analysis for investment decisions.
Regression Insights: BDFinance is the most market-sensitive (Beta = 1.028), while ENVO’s positive Alpha (0.0044) suggests potential outperformance. The portfolio’s moderate Beta (0.744) and high R² (0.65) indicate balanced market alignment.
Diversification: The portfolio’s low unsystematic risk (0.0022) highlights the effectiveness of combining DFCL, APEX, and ENVO to mitigate diversifiable risk.

Recommendations

Risk Management: Investors should assess risk tolerance and consider stop-loss orders to protect against capital loss, especially for high-risk stocks like BDFinance.
Fundamental Analysis: Evaluate long-term feasibility of stocks to complement this quantitative analysis.
Short-Term Trading: Use stop-loss strategies in trading journals for short-term gains.

Usage

The Excel file can be opened in Microsoft Excel or compatible software.
Dates in the "Raw Data" sheet are in Excel serial format (e.g., 45424). Convert to readable dates using Excel’s date functions.
The analysis assumes familiarity with financial concepts like CAPM, portfolio theory, and regression analysis.

Notes

The project highlights vulnerabilities in Bangladesh’s stock market, emphasizing the need for smart portfolio decisions to minimize capital loss.
For collaboration or inquiries, contact the contributors via LinkedIn or GitHub.

License
This project is licensed under the MIT License. Feel free to use and share with attribution.
