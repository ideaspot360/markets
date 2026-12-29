---
layout: post
title: "Variance Ratios, Return Autocorrelation, and Turn-of-Month Flows Across SPY, QQQ, IWM, DIA, GLD, and TLT"
date: 2027-01-20 10:18:43 +0900
category: "Market Structure & Technicals"
tags: ["Market Structure", "Variance Ratio", "Autocorrelation", "Mean Reversion", "Turn of Month", "Calendar Anomaly", "SPY", "QQQ", "TLT"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/DIA/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "An empirical test of the random-walk hypothesis using Lo-MacKinlay variance ratios VR(q), autocorrelation, turn-of-month liquidity flows, and weekday seasonality across six liquid US ETFs."
image: "/assets/img/posts/ms_variance_ratio_and_turn_of_month.png"
---

Financial textbooks still teach the **random-walk hypothesis** as a convenient baseline: daily returns are uncorrelated, multi-day variance scales linearly with time, and calendar dates carry no structural drift. Testing that baseline across 250 aligned return sessions (<code>2025-12-30</code> through <code>2026-12-28</code>) reveals two striking departures from pure noise across all six liquid US benchmark ETFs (<code>SPY</code>, <code>QQQ</code>, <code>IWM</code>, <code>DIA</code>, <code>GLD</code>, and <code>TLT</code>).

First, **every single instrument posted a negative lag-1 autocorrelation** (<code>-0.038</code> to <code>-0.104</code>) and a Lo-MacKinlay variance ratio strictly below <code>1.0</code> across every tested horizon (<code>q = 2, 5, 10, 20</code> trading days)—reaching <code>0.681</code> at <code>10</code> days for <code>QQQ</code> and <code>0.697</code> for <code>SPY</code>. Second, the **turn-of-month window** (just <code>50</code> trading days, or <code>20%</code> of the calendar) generated <strong>more than 100% of the full-year return</strong> across all four US equity ETFs, while the remaining <code>200</code> sessions finished negative for every single fund.

> Source: Yahoo Finance dividend-adjusted daily closing series for `SPY`, `QQQ`, `IWM`, `DIA`, `GLD`, and `TLT` (`2025-12-29` price anchor to `2026-12-28`, yielding `250` aligned daily return sessions).

---

## 1. Lo-MacKinlay Variance Ratio Framework

Under a pure random walk, log-return variance grows strictly in proportion to the holding horizon <em>q</em>: a 10-day return has exactly ten times the variance of a 1-day return. The **Lo-MacKinlay Variance Ratio** `VR(q)` tests whether real markets obey that scaling law:

$$\operatorname{VR}(q) = \frac{\operatorname{Var}\!\left(r_t^{(q)}\right)}{q \cdot \operatorname{Var}\!\left(r_t^{(1)}\right)}, \qquad r_t^{(q)} = \sum_{k=0}^{q-1} \ln\!\left(\frac{P_{t-k}}{P_{t-k-1}}\right)$$

The ratio links directly to the structure of return **autocorrelation** (lag-<em>k</em> serial correlation):

$$\operatorname{VR}(q) \approx 1 + 2 \sum_{k=1}^{q-1} \left(1 - \frac{k}{q}\right) \rho_k$$

- **`VR(q) = 1.0`**: Pure random walk (zero predictable serial dependence).
- **`VR(q) > 1.0`**: Positive autocorrelation (**trending / momentum persistence**), where variance grows *faster* than linear time scaling.
- **`VR(q) < 1.0`**: Negative autocorrelation (**mean reversion**), where rallies and sell-offs partially retrace, compressing multi-day realized volatility below the textbook square-root-of-time rule.

For calendar flow analysis, we apply the standard **Turn-of-Month (TOM)** definition: the **last trading day of each month plus the first three trading days of the following month** (`50` sessions total across the sample), contrasted against the **Rest-of-Month (ROM)** (`200` sessions).

---

## 2. Empirical Variance Ratios and Turn-of-Month Flow Concentration

![Lo-MacKinlay variance ratio curves and turn-of-month versus rest-of-month cumulative returns](/assets/img/posts/ms_variance_ratio_and_turn_of_month.png)

Both panels above highlight a remarkably uniform market-wide pattern during 2026: multi-day mean reversion dominated serial dependence across equities, gold, and Treasuries, while month-end/month-start institutional flows drove an extraordinary share of equity index returns.

| ETF Ticker | 1Y TR (%) | Ann. Vol (%) | Lag-1 AC (`ρ1`) | Lag-2 AC (`ρ2`) | `VR(2)` | `VR(5)` | `VR(10)` | `VR(20)` | Dominant Serial Regime |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **SPY** | `+8.57%` | `15.88%` | `-0.038` | `-0.105` | `0.965` | `0.885` | **`0.697`** | `0.758` | 10D Mean Reversion |
| **QQQ** | `+9.87%` | `24.50%` | `-0.068` | `-0.105` | `0.937` | `0.851` | **`0.681`** | `0.828` | 10D Mean Reversion |
| **IWM** | `+8.10%` | `19.26%` | **`-0.104`** | `-0.075` | `0.898` | `0.793` | `0.742` | `0.733` | Broad Mean Reversion |
| **DIA** | `+5.54%` | `14.73%` | `-0.060` | `-0.096` | `0.944` | `0.808` | `0.713` | `0.711` | Broad Mean Reversion |
| **GLD** | `-17.46%` | `29.86%` | `-0.060` | `-0.017` | `0.947` | `0.901` | `0.802` | **`0.681`** | 20D Mean Reversion |
| **TLT** | `-5.23%` | `10.06%` | `-0.058` | `+0.058` | `0.945` | `0.980` | `0.874` | `0.791` | Mild 20D Reversion |

*Note: All metrics use overlapping <em>q</em>-day log returns across `250` daily return observations (`2025-12-30` to `2026-12-28`). Because `N = 250`, sampling variance widens at longer horizons (`q = 20`); these ratios describe realized regime behavior rather than permanent structural constants.*

### Turn-of-Month (50 Days) vs. Rest-of-Month (200 Days)

| ETF Ticker | TOM Avg. (bps/day) | ROM Avg. (bps/day) | TOM − ROM Spread | TOM Cum. Return (`50d`) | ROM Cum. Return (`200d`) | Full-Year TR (`250d`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | **`+25.4 bps`** | `-1.6 bps` | `+27.1 bps` | **`+13.38%`** | `-4.24%` | `+8.57%` |
| **QQQ** | **`+27.0 bps`** | `-0.5 bps` | `+27.5 bps` | **`+13.95%`** | `-3.58%` | `+9.87%` |
| **IWM** | **`+24.1 bps`** | `-1.2 bps` | `+25.3 bps` | **`+12.44%`** | `-3.87%` | `+8.10%` |
| **DIA** | **`+29.1 bps`** | `-4.0 bps` | **`+33.1 bps`** | **`+15.40%`** | `-8.54%` | `+5.54%` |
| **GLD** | `+12.1 bps` | `-10.4 bps` | `+22.5 bps` | `+4.60%` | `-21.09%` | `-17.46%` |
| **TLT** | **`-11.9 bps`** | `+0.5 bps` | **`-12.4 bps`** | **`-5.84%`** | `+0.64%` | `-5.23%` |

*Note: Exact compounding holds across partitioned windows (for example, `SPY`: `1.1338 × 0.9576 - 1 = +8.57%`).*

Two microstructure mechanisms explain this stark split:

1. **Automated liquidity inflows cluster at month boundaries**: Payroll-driven `401(k)` contributions, pension rebalancing, systematic dividend reinvestment, and index-fund cash sweeps concentrate around the final close of one month and the opening three sessions of the next. Across all four equity ETFs, those `50` sessions alone averaged **`+24.1` to `+29.1 bps` per day**, whereas the remaining `200` sessions drifted slightly negative (`-0.5` to `-4.0 bps` per day).
2. **`TLT` exhibited the exact opposite calendar sign**: Long-duration Treasuries lost **`-5.84%`** cumulatively during TOM windows (`-11.9 bps/day`) while edging **`+0.64%`** positive during the rest of the month—consistent with risk-on equity allocation flows and treasury-auction/rebalance pressure peaking around month turns.

---

## 3. Day-of-Week Return Seasonality Matrix

![Cross-asset day-of-week average daily return heatmap in basis points](/assets/img/posts/ms_day_of_week_return_heatmap.png)

Breaking the `250` daily observations by weekday (`Mon: 48`, `Tue: 52`, `Wed: 52`, `Thu: 50`, `Fri: 48`) reveals a clear intra-week tilt during 2026:

- **Monday and Wednesday carried equity gains**: `QQQ` averaged **`+43.4 bps`** on Mondays and `+21.1 bps` on Wednesdays; `SPY` averaged `+30.7 bps` and `+10.9 bps`, respectively. All four equity ETFs finished positive on both Mondays and Wednesdays.
- **Thursday and Friday absorbed equity selling**: `QQQ` averaged `-18.4 bps` on Thursdays and `-18.0 bps` on Fridays, while `SPY` posted `-11.4 bps` and `-9.4 bps`. Pre-weekend de-risking—amplified by heavy `0DTE` weekly options expiration positioning—often creates late-week drag inside volatile macro regimes.
- **Gold's sharpest drawdown fell on Thursdays**: `GLD` lost an average of **`-27.0 bps`** per Thursday, accounting for a disproportionate share of its `-17.46%` annual decline.

*Statistical caution: With only `48` to `52` observations per weekday cell, single-year weekday averages carry substantial sampling noise (standard errors of `15` to `30 bps` on volatile assets). Never treat a 1-year weekday matrix as a standalone mechanical trading signal.*

---

## 4. Practical Implications for Systematic Trading and Execution

1. **Expect whipsaws in short-horizon breakout systems when `VR(10) < 0.75`**: With `SPY` (`VR(10) = 0.697`) and `QQQ` (`VR(10) = 0.681`) sitting roughly `30%` below the random-walk line, chasing 5-to-10-day rallies frequently encounters mean-reverting pullbacks. Adding pullback entries, wider volatility-adjusted stops, or multi-week horizon filters matches the empirical autocorrelation profile better than tight short-term chasing.
2. **Schedule non-urgent equity rebalances outside crowded TOM windows**: When pension and index flows push equity ETFs sharply higher between `L-1` and `F+3` (`+24` to `+29 bps/day`), large discretionary buyers may pay unnecessary impact costs; staggered execution during mid-month (`ROM`) liquidity can reduce chasing bias.
3. **Avoid blind square-root-of-time risk scaling across regimes**: Because `VR(20)` stayed between `0.681` and `0.828` across all six assets, 1-month realized volatility was materially *lower* than daily volatility multiplied by `√20`. Conversely, remember that during crisis regimes, positive autocorrelation (panic cascades) can flip `VR(q)` sharply *above* `1.0`—making continuous monitoring essential.

---

## Related Quantitative Research

- [Overnight vs. Intraday Return Decomposition and Opening Gap Fill Mechanics Across SPY, QQQ, IWM, DIA, GLD, and TLT](/market%20structure%20&%20technicals/2027/01/17/overnight-vs-intraday-return-decomposition-gap-fill.html)
- [ETF Arbitrage, Closing Auction (MOC) Concentration, and Intraday Liquidity Depth](/market%20structure%20&%20technicals/2026/12/30/etf-arbitrage-moc-auction-liquidity-microstructure.html)
- [Volatility-Managed Portfolios, CTA Leverage Cycles, and Realized Volatility Clustering](/market%20structure%20&%20technicals/2027/01/02/volatility-managed-portfolios-cta-leverage-clustering.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
