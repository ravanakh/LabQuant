# LabQuant

### Understand the risk. Explore the return.

Quantitative stock simulation, risk analysis, and portfolio optimization explained in plain English.


**[Launch LabQuant](https://labquant.streamlit.app)** · [Screenshots](#a-look-inside) · [Methodology](#methodology-overview)

<p align="center">
  <img src="showcase-assets/dashboard.jpg" alt="Stock Analysis showing simulated gains, losses and a range of ending values from synthetic data" width="900">
</p>

**LabQuant** is an interactive quantitative finance research dashboard that turns historical stock prices into possible future scenarios. It brings simulation, downside-risk analysis and portfolio diversification together with explanations designed for people without a quantitative-finance background.

> **This is the public showcase repository. The application source code is maintained in a separate private repository and is not included here.**

## What you can do

**LabQuant helps people explore a stock’s potential returns and risks using historical prices.** It shows a range of possible outcomes rather than how much someone is guaranteed to earn.

Users can:

- **Choose a stock and historical period** to analyze.
- **Set an investment amount and future horizon**, such as investing $10,000 for one year.
- **Compare five simulation models**, including Monte Carlo and historical sampling.
- **See average and median simulated returns**, along with a range of possible ending investment values.
- **Understand downside risk**, including the modeled chance of losing money, adverse scenarios, volatility and drawdowns.
- **Compare portfolios of 2–5 assets** to explore how diversification changes estimated risk and return.

For example:

> *If I invest $10,000 in Apple for one year, what outcomes do these models suggest, and how much could I gain or lose?*

LabQuant uses real historical prices for stock analysis. A synthetic sample mode is also available for demonstration. Results depend on the selected historical period and model assumptions, so they should be treated as educational scenarios rather than reliable forecasts.

## Recent additions

- **Check past ranges** in Compare models. Each model uses 252 earlier price changes to estimate the next 21. Compare how often returns finished below, inside or above each range. Download the periods as a CSV.
- **Compare a watchlist** of up to five tickers with SPY, QQQ or a selected ticker on matching dates. A stock can beat a falling benchmark and still lose value.
- **Save your research** with an optional Google sign-in. Explicitly save portfolio configurations, watchlists and stock summaries, or use a guest backup file.


- **A simpler starting point:** guided questions help new users explore stock ideas; direct research tools remain available when needed.
- **Portfolio Builder for 2–12 assets:** compare equal-weight and minimum-volatility allocations, with results organized into Allocation, Risk checks, Scenarios and Reports.
- **Historical backtesting and stress testing:** examine allocation rules through time, including trading costs, or explore explicit shocks and historical windows.
- **Deeper diversification checks:** compare relationships across all days and reference-down days, with sample counts and uncertainty estimates.
- **Historical reference exposure:** explore each holding’s sensitivity to a selected reference asset, check the relationship on later data, and inspect how it changes over time.
- **Clearer research workflows:** saved session inputs, outdated-result notices, explicit Run actions, and layouts checked on desktop and phones in light and dark themes.

These additions support research, not automated trading or guaranteed-return recommendations. The guided shortlist screens a defined stock universe; it is not a whole-market search or an assessment of political/news impact.

## A look inside

These screens use synthetic prices for demonstration. The labels identify the stock or ETF being explored.

![Home with guided discovery, ticker search and saved work](showcase-assets/home.png)

### Portfolio Builder

Compare how much money goes into each holding with how much estimated risk it contributes.

![Portfolio weights and estimated risk contributions for six assets and cash](showcase-assets/portfolio.jpg)

<details>
<summary><strong>Compare a watchlist against a benchmark</strong></summary>

![Four example stocks and SPY, starting on the same date](showcase-assets/watchlist.jpg)

</details>

<details>
<summary><strong>Check simulated ranges against later returns</strong></summary>

The diamonds show the observed returns in the demo series. Each bar spans the middle 90% of simulations. This check needs at least 505 daily prices and covers roughly one trading month per period. It cannot establish which model will work best in the future.

![Historical range coverage and observed outcomes across non-overlapping periods](showcase-assets/ranges.jpg)

</details>

## Features

- Select a stock or ETF and choose the historical period to study.
- Set a separate future horizon and compare five simulation models.
- Explore percentile bands, simulated returns and the probability of a loss.
- Inspect Value at Risk, expected shortfall, volatility, Sharpe ratio and historical drawdown.
- Compare portfolio allocations along an efficient frontier for two to five assets.
- Review correlations to understand diversification.
- Import daily-price CSVs and export reproducible reports.
- Use synthetic sample mode without an account or a paid data connection.
- Optionally request free historical data and view a separate TradingView reference chart.
- Read short explanations and limitations beside the results.


The **private GitHub repository** contains the Python application, quantitative models, tests and dependencies. Streamlit Community Cloud deploys that repository as a **public website**, while the source code remains private. This public showcase repository contains documentation and presentation assets only.

## Tech stack

| Layer | Technology |
| --- | --- |
| Application | Python, Streamlit |
| Numerical analysis | NumPy, pandas, SciPy |
| Interactive charts | Plotly |
| Optional historical data | yfinance / Yahoo Finance |
| Reference market chart | TradingView widget |
| Optional accounts | Supabase Auth and PostgreSQL |
| Reports | PDF, CSV and JSON |
| Quality checks | pytest, Streamlit AppTest |
| Hosting | Streamlit Community Cloud |
| Source hosting | Separate private GitHub repository |

No paid hosting, database or paid API is required for the sample/CSV experience. Free market-data availability and data-use rights are separate considerations.

## Methodology overview

**Monte Carlo / geometric Brownian motion** explores randomized price paths based on historical average daily movement and volatility. It is an interpretable baseline, but its stable-distribution assumptions are strong.

**Historical bootstrap** rearranges sampled days from the selected history. It reflects the sample's observed distribution but cannot invent daily shocks that are absent from it.

**Block bootstrap** resamples short stretches of history to retain some short-term dependence and periods of market turbulence.

**Student-t stress scenarios** explore heavier-tailed shocks. The model's average terminal price is unstable; median and percentile outcomes are more informative than its finite-run mean.

**GARCH-style volatility scenarios** allow risk to change after shocks. This version uses illustrative fixed parameters, not a statistically fitted GARCH forecast.

**Efficient frontier analysis** estimates the lowest-volatility, fully invested, long-only portfolio at each target return. It uses shared historical dates and estimated correlations. The reported highest-Sharpe allocation is selected from the displayed frontier points.

**Diversification diagnostics** compare asset-pair correlations across all observed days and days when a selected reference fell. Shared losses are measured separately; neither statistic is the probability that an entire portfolio will lose money.

**Reference exposure** fits a single-reference relationship on earlier daily returns and checks its frozen coefficients on a later period. Uncertainty intervals and trailing-window sensitivity charts help show estimation limits. The later-period check uses realized same-day reference returns: it is not an advance forecast, causal explanation, or full economic-factor model.

All models are conditional on their inputs and assumptions. Agreement between models is not independent evidence: they reuse the same history. Percentile bands describe simulated variability, not certainty about future stock performance.

## Roadmap / Future updates

- [x] Python/Streamlit research dashboard
- [x] Five simulation models and model explanations
- [x] Downside-risk measures and interactive charts
- [x] Efficient frontier, allocations and correlations
- [x] CSV import, reproducible reports and numerical tests
- [x] Publish the first public Streamlit deployment
- [x] Historical walk-forward backtesting and explicit stress scenarios
- [x] Down-market diversification checks and reference-exposure uncertainty
- [x] Guided discovery and beginner-focused navigation
- [ ] Broaden out-of-sample validation and model-uncertainty analysis
- [x] Compare fitted GARCH and GJR-GARCH risk estimates on later observations
- [x] Check model ranges and export the results
- [x] Optional account saving and watchlist comparisons
- [ ] Expand currency and corporate-action handling
- [ ] Improve accessible chart summaries and data-quality diagnostics

## Data and privacy

Cloud saving is optional and manual. Raw prices, uploaded files and simulation paths stay out of account storage. Synthetic sample data is explicitly labeled. CSVs are processed in app-server session memory and are not deliberately saved to disk or shared through a global cache. Do not upload confidential portfolio/account information. Reports include the input prices, so users should share them only when permitted.

The optional Yahoo connector is unofficial and may be unavailable or rate-limited on shared hosting. The yfinance documentation notes personal-use data restrictions; no public redistribution license is implied. Sample and user-provided CSV analysis remain available independently. TradingView is an independent reference chart and does not feed the simulation calculations.

## Disclaimer

LabQuant is an educational research project created by me (Ravan Akhundov), not financial advice, a reliable forecasting service, or an automated trading system. Historical performance does not guarantee future results. Models can omit structural changes, liquidity, fees, taxes and events absent from the sample. No recommendation to buy or sell any security is made.

## Repository scope

This repository intentionally contains only this README and screenshots/architecture artwork. It contains no application source, Python modules, simulation implementation, tests, dependency files, secrets, market-data dumps or source archives.
