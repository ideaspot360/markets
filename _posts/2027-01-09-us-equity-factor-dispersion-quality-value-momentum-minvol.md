---
layout: post
title: "US Equity Factor Dispersion: Quality, Value, Momentum, and Minimum Volatility Risk-Adjusted Payoffs"
date: 2027-01-09 16:48:27 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Factor Investing", "Quality", "Value", "Momentum", "Minimum Volatility", "Dispersion", "Multi-Factor", "MSCI USA"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-20"
fact_check_sources:
  - "https://www.msci.com/indexes/factor-indexes"
  - "https://finance.yahoo.com/quote/QUAL/"
  - "https://finance.yahoo.com/quote/MTUM/"
  - "https://finance.yahoo.com/quote/VLUE/"
  - "https://finance.yahoo.com/quote/USMV/"
  - "https://finance.yahoo.com/quote/SIZE/"
description: "An empirical analysis of U.S. equity factor dispersion across MSCI USA single-factor ETFs (QUAL, MTUM, VLUE, USMV, SIZE) versus cap-weighted SPY and equal-weight RSP over 250 daily return sessions."
image: "/assets/img/posts/eq_factor_dispersion_cumulative_tr.png"
---

Broad cap-weighted benchmarks compress dozens of competing corporate fundamentals, balance-sheet profiles, and **valuation** cycles into a single headline number. When macro **dispersion** widens, however, individual **equities** style **factor** exposures can diverge dramatically from the parent index—rewarding diversified multi-factor construction while punishing concentrated single-factor bets.

This research note evaluates five flagship iShares MSCI USA single-factor ETFs—**Quality** (`QUAL`), **Momentum** (`MTUM`), **Enhanced Value** (`VLUE`), **Minimum Volatility** (`USMV`), and **Low Size** (`SIZE`)—against both cap-weighted `SPY` and equal-weight `RSP` over 250 daily return observations (`2025-12-19` through `2026-12-18`, dividend-reinvested `Adjusted Close` total return). We also test a naive equal-weight 4-factor blend (`4F-EW`: 25% each in `QUAL`, `MTUM`, `VLUE`, and `USMV`, daily rebalanced) to quantify the empirical diversification payoff when single-factor volatility spikes.

> Source: [MSCI Factor Indexes Methodology](https://www.msci.com/indexes/factor-indexes) and Yahoo Finance `Adjusted Close` daily total-return series (`2025-12-19` to `2026-12-18`, 251 price observations / 250 return days).

---

## 1. Empirical Factor Scoreboard and Dispersion Spread

Across the five MSCI USA single-factor funds, the 1-year spread between the top-performing factor (`VLUE`: `+36.53%`) and the weakest factor (`MTUM`: `+7.94%`) reached **28.59 percentage points**. That dispersion dwarfs the gap between equal-weight `RSP` (`+13.27%`) and cap-weighted `SPY` (`+8.06%`, a `+5.21 pp` **breadth** premium).

| ETF / Portfolio | Style Focus | 1Y Total Return | Excess vs. SPY | Annualized Vol | Max Drawdown | Beta vs. SPY | Return / Vol Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLUE** | Enhanced Value (P/B, E/P, FCF/P) | `+36.53%` | `+28.47 pp` | `23.41%` | `-16.60%` | `1.17` | `1.56` |
| **4F-EW** (Blend) | 25% Each `QUAL`/`MTUM`/`VLUE`/`USMV` | `+16.07%` | `+8.01 pp` | `17.53%` | `-12.94%` | `1.02` | `0.92` |
| **RSP** | S&P 500 Equal-Weight | `+13.27%` | `+5.21 pp` | `12.99%` | `-7.85%` | `0.66` | `1.02` |
| **SIZE** | Low Size (Equal-Wt Tilt) | `+10.40%` | `+2.34 pp` | `14.41%` | `-9.05%` | `0.77` | `0.72` |
| **USMV** | Minimum Volatility (Barra Opt.) | `+9.28%` | `+1.22 pp` | `10.33%` | `-6.46%` | `0.43` | `0.90` |
| **QUAL** | High Quality (ROE, Low Leverage) | `+9.11%` | `+1.05 pp` | `14.49%` | `-10.41%` | `0.87` | `0.63` |
| **SPY** | S&P 500 Cap-Weight Benchmark | `+8.06%` | `0.00 pp` | `15.85%` | `-11.62%` | `1.00` | `0.51` |
| **MTUM** | 6M / 12M Risk-Adjusted Momentum | `+7.94%` | `-0.12 pp` | `31.84%` | `-30.03%` | `1.61` | `0.25` |

Note: `Return / Vol Ratio` is computed directly as `1Y Total Return / Annualized Volatility` without subtracting a risk-free rate so comparisons remain transparent and invariant to cash-rate assumptions.

![US Equity Factor Dispersion Cumulative Total Return and Drawdown Resilience](/assets/img/posts/eq_factor_dispersion_cumulative_tr.png)

Three institutional patterns emerge from the 1-year total-return tape:

1. **Value Leadership vs. Momentum Whiplash:** `VLUE` delivered **`+36.53%`** with a `1.56` Return/Vol ratio—more than three times `SPY` (`0.51`). Meanwhile, `MTUM` illustrated classic **momentum** crowding risk: despite surging sharply into mid-year, a high `1.61` beta and `31.84%` annualized volatility produced a severe **`-30.03%` maximum drawdown**, leaving full-year return (`+7.94%`) slightly *below* `SPY` (`-0.12 pp`).
2. **Equal-Weight Breadth and Low-Beta Defense:** Four of the five single-factor ETFs outperformed cap-weighted `SPY` over the window, and equal-weight `RSP` beat `SPY` by **`+5.21 pp`** with lower volatility (`12.99%` vs. `15.85%`) and a shallower drawdown (`-7.85%` vs. `-11.62%`). Defensive `USMV` cut realized volatility by **`34.8%`** relative to `SPY` (`10.33%` vs. `15.85%`) while still generating `+1.22 pp` of excess return.
3. **Quality as a Core Anchor:** `QUAL`—which screens for high ROE, stable earnings growth, and low leverage (historically reinforcing strong **ROIC** relative to **WACC** and resilient **FCF** conversion)—tracked `SPY` closely (`0.95` correlation, `0.87` beta) while edging ahead on both return (`+1.05 pp`) and drawdown control (`-10.41%` vs. `-11.62%`).

---

## 2. Pairwise Correlation Matrix and the Multi-Factor Blending Payoff

Why did the simple equal-weight 4-factor blend (`4F-EW`) deliver **`+16.07%`** total return (`+8.01 pp` above `SPY`) at only `17.53%` volatility and `-12.94%` max drawdown—more than halving `MTUM`'s drawdown? The answer lies in the cross-factor correlation matrix below.

| ETF | QUAL | MTUM | VLUE | USMV | SIZE | RSP | SPY |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **QUAL** | `1.00` | `0.70` | `0.74` | `0.73` | `0.89` | `0.87` | `0.95` |
| **MTUM** | `0.70` | `1.00` | `0.86` | `0.28` | `0.59` | `0.51` | `0.80` |
| **VLUE** | `0.74` | `0.86` | `1.00` | `0.43` | `0.72` | `0.68` | `0.79` |
| **USMV** | `0.73` | `0.28` | `0.43` | `1.00` | `0.78` | `0.83` | `0.66` |
| **SIZE** | `0.89` | `0.59` | `0.72` | `0.78` | `1.00` | `0.95` | `0.85` |
| **RSP** | `0.87` | `0.51` | `0.68` | `0.83` | `0.95` | `1.00` | `0.80` |
| **SPY** | `0.95` | `0.80` | `0.79` | `0.66` | `0.85` | `0.80` | `1.00` |

![Factor Risk-Return Frontier and Pairwise Daily Return Correlations](/assets/img/posts/eq_factor_correlation_risk_return.png)

Two structural correlation relationships explain the portfolio-level efficiency jump:

1. **The Defensive Offset (`MTUM` vs. `USMV` = `0.28`):** The lowest pairwise correlation in the entire matrix occurred between `MTUM` and `USMV` (`0.28`), followed by `VLUE` and `USMV` (`0.43`). Holding low-beta defensive equity exposure alongside cyclical value and trend-following **momentum** produces genuine covariance reduction rather than redundant market beta.
2. **Pro-Cyclical Convergence (`MTUM` vs. `VLUE` = `0.86`):** Although textbooks often treat Value and Momentum as negatively correlated diversifiers, their realized 1-year daily correlation spiked to **`0.86`** during this window—reflecting semi-annual momentum reconstitution rotating into recent cyclical/value winners. Relying solely on a Value + Momentum pair without a defensive anchor (`USMV` or `QUAL`) would have left the portfolio heavily exposed to a synchronized drawdown.

---

## 3. Methodological Nuances and Capital Allocation Implications

- **Single-Year Window Caution:** Factor premia are strongly regime-dependent over multi-year cycles. A single 250-day sample captures a pronounced Value/Equal-Weight expansion paired with elevated `MTUM` turnover risk, not a permanent ranking of factor expected returns.
- **Rebalancing Assumptions & Friction:** The `4F-EW` benchmark assumes frictionless daily rebalancing back to `25%` weights across four ETFs. In live taxable accounts or institutional mandates, quarterly or threshold-based rebalancing lowers turnover and tax drag, though it slightly increases realized tracking error.
- **Structural Implementation Takeaway:** Separating **core quality** (`QUAL`) and **defensive variance reduction** (`USMV`) from **higher-beta cyclical factors** (`VLUE`, `MTUM`) helps prevent unintentional factor crowding—particularly when `MTUM` correlations shift toward recent sector winners following index rebalances.


## Related Internal Research

- [The Low-Volatility Anomaly, Covariance Optimization, and Defensive Sector Rate Sensitivity](/equities%20&%20factor%20research/2027/01/06/low-volatility-anomaly-defensive-sectors-beta-dispersion.html)
- [US Sector Leadership Rotation, Breadth Dispersion, and Rate Sensitivity Across All 11 GICS Sectors](/equities%20&%20factor%20research/2027/01/12/us-sector-leadership-dispersion-breadth-rate-sensitivity.html)


## References

- MSCI, *MSCI Factor Indexes Methodology* (`https://www.msci.com/indexes/factor-indexes`)
- Yahoo Finance, Historical `Adjusted Close` Total Return Data for `QUAL`, `MTUM`, `VLUE`, `USMV`, `SIZE`, `RSP`, and `SPY` (`2025-12-19` to `2026-12-18`)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
