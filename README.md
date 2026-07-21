# AR-1-ESTIMATION-MONTE-CARLO-AND-SOBOL-S-SENSITIVITY-ANALSYSIS-OF-NIGERIAN-DISCOS-REVENUE-
Monte Carlo Revenue Forecasting for Nigeria's Electricity Distribution Companies (DISCOs)
Overview
This repository contains the complete Python implementation of a cluster-based Monte Carlo simulation framework for forecasting electricity distribution revenue in Nigeria. The workflow integrates unsupervised machine learning, time-series econometrics, and stochastic simulation to quantify future revenue uncertainty across electricity distribution company (DISCO) archetypes.
Rather than forecasting each DISCO independently, the methodology first identifies operational archetypes using K-Means clustering and subsequently models revenue dynamics at the cluster level. This approach enables more robust risk assessment while accounting for structural similarities among distribution companies.
The repository accompanies a research study on revenue forecasting, operational risk assessment, and electricity market performance using publicly available Nigerian Electricity Regulatory Commission (NERC) monthly market data.

Study Objectives
The workflow was developed to:
* Identify operational archetypes among Nigerian DISCOs.
* Compare historical (Stage A) and contemporary (Stage B) operational regimes.
* Aggregate monthly revenue by operational cluster.
* Model cluster-specific revenue dynamics using AR(1) processes.
* Generate 50,000 Monte Carlo simulation paths for each cluster.
* Estimate Value-at-Risk (VaR), confidence envelopes, and forecast distributions.
* Evaluate forecast uncertainty over a 24-month horizon.

Methodological Workflow
The notebook is organised into sequential analytical phases.
Phase I – Operational Clustering
* Data preprocessing
* Feature engineering
* Standardisation
* Correlation analysis
* Multicollinearity assessment (VIF)
* K-Means clustering
* Elbow analysis
* Silhouette validation
* Stage A (2015–2023) cluster construction
* Stage B (2021–2023) cluster construction
* Cluster centroid analysis
* Cluster transition assessment

Phase II – Revenue Time-Series Construction
* Merge Stage B cluster assignments with monthly revenue
* Aggregate revenue at cluster level
* Construct balanced monthly panel
* Log transformation
* First-difference transformation
* Stationarity testing (ADF)
* Model diagnostics

Phase III – Time-Series Modelling
For each operational cluster:
* Autocorrelation Function (ACF)
* Partial Autocorrelation Function (PACF)
* AR(1) estimation
* AIC/BIC/HQIC comparison
* Ljung–Box residual diagnostics
* ARCH-LM heteroskedasticity test
* Jarque–Bera normality test

Phase IV – Monte Carlo Simulation
The stochastic simulation framework includes:
* Cluster-specific AR(1) parameter estimation
* Innovation variance estimation
* Recursive revenue simulation
* 50,000 Monte Carlo paths
* 24-month forecasting horizon
* Revenue back-transformation
* Simulation diagnostics

Phase V – Risk Quantification
Outputs include:
* Value-at-Risk (5th percentile)
* Median revenue forecasts
* 95th percentile forecasts
* 90% confidence envelopes
* Revenue distribution estimation
* Forecast fan charts
* Probability density estimation
* Revenue uncertainty analysis

Dataset
The analysis uses publicly available monthly electricity market statistics published by the Nigerian Electricity Regulatory Commission (NERC).
Study Period
* Stage A: January 2015 – December 2023
* Stage B: January 2021 – December 2023
* Forecast Horizon: January 2024 – December 2025
Variables
The clustering framework uses:
* Metering Ratio
* Revenue per kWh
* Estimated Billing Ratio
* Energy per Customer (kWh)
* Revenue per Customer
The forecasting model uses:
* Monthly Revenue Collected (Million NGN)

Statistical Methods
Clustering
* K-Means
* Euclidean Distance
* Elbow Method
* Silhouette Analysis
Time-Series Analysis
* Log Transformation
* First Differencing
* Augmented Dickey-Fuller Test
* Autocorrelation Function (ACF)
* Partial Autocorrelation Function (PACF)
Model Selection
* Akaike Information Criterion (AIC)
* Bayesian Information Criterion (BIC)
* Hannan–Quinn Information Criterion (HQIC)
Diagnostic Tests
* Ljung–Box Test
* ARCH-LM Test
* Jarque–Bera Test
Forecasting
* AR(1) Process
* Monte Carlo Simulation (50,000 paths)
* Forecast Confidence Envelopes
* Value-at-Risk (VaR)

Repository Outputs
The notebook produces:
* Cluster membership tables
* Cluster centroid summaries
* Cluster transition analysis
* Revenue aggregation tables
* Stationarity results
* Model diagnostics
* AR(1) parameter estimates
* Monte Carlo simulation diagnostics
* Revenue forecast distributions
* Fan charts
* Value-at-Risk tables
* Confidence interval tables
* Revenue forecast figures

Software
* Python 3.x
Major Libraries
* pandas
* numpy
* scipy
* statsmodels
* scikit-learn
* matplotlib

Reproducibility
The simulation is fully reproducible through the use of:
* Fixed random seed
* Standardised preprocessing pipeline
* Deterministic clustering workflow
* Cluster-level aggregation procedure
* Documented analytical sequence
