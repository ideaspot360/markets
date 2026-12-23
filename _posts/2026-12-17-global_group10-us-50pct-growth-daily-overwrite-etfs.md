---
layout: post
title: "[December 2026] 50% Growth vs. Daily Overwrite Covered Calls: ISPY vs QYLG vs XYLG vs DJIA — Dec 30 Distribution Distortion & Risk-Adjusted Total Return"
date: 2026-12-17 09:34:19 +0900
category: "Options & Systematic Income"
tags: [CoveredCalls, ISPY, QYLG, XYLG, DJIA, HalfBuyWrite, DailyOverwrite, TotalReturn, MarketContext360]
author: "Market Context 360 Research"
verification_date: "2026-12-14"
fact_check_sources:
  - "https://www.proshares.com/our-etfs/strategic/ispy"
  - "https://www.globalxetfs.com/funds/qylg/"
  - "https://www.globalxetfs.com/funds/xylg/"
  - "https://www.globalxetfs.com/funds/djia/"
  - "Yahoo Finance Historical Close & Dividend Ledger (2025-12-15 ~ 2026-12-11)"
description: "Empirical 250-trading-day comparison of ISPY, QYLG, XYLG, and DJIA against SPY, examining year-end distribution mechanics, cash-hold vs. reinvested total return, and Sharpe efficiency."
image: "/assets/img/posts/global_group10_us_50pct_overwrite_hold_202612_en.png"
---

<div class="notice-box" style="background: rgba(56, 189, 248, 0.12); border-left: 4px solid #38BDF8; padding: 16px 20px; border-radius: 8px; margin-bottom: 24px;">
  <strong>[Benchmark Alignment Notice · Partial Underlying Divergence]</strong><br>
  While <code>ISPY</code> and <code>XYLG</code> track the S&amp;P 500 (<code>SPY</code>) and <code>QYLG</code> tracks the Nasdaq-100 (<code>QQQ</code>), <strong><code>DJIA</code> tracks the Dow Jones Industrial Average</strong>. <code>SPY</code> is included here as a primary reference for the large-cap blend sleeve and as broad equity market context for <code>QYLG</code> and <code>DJIA</code>.
</div>

Anyone who held 100% ATM buy-write ETFs like <code>QYLD</code> or <code>XYLD</code> through a strong rally remembers the frustration of watching the index run ahead with a hard cap on upside. Issuers tried two different fixes: <strong>50% partial-overwrite "Growth &amp; Income" funds</strong> (<code>QYLG</code>, <code>XYLG</code>) that leave half the equity sleeve uncapped, and <strong>daily index-overwrite replication</strong> (<code>ISPY</code>) that resets call exposure every day instead of locking strikes for a month.

We lined up <code>ISPY</code>, <code>QYLG</code>, <code>XYLG</code>, and the Dow 30 buy-write <code>DJIA</code> against <code>SPY</code> over the 250 trading days from <code>2025-12-15</code> to <code>2026-12-11</code>. One quirk stood out immediately: <strong>Global X's outsized year-end distribution on December 30, 2025</strong> distorted price-only charts for <code>QYLG</code>, <code>XYLG</code>, and <code>DJIA</code>, making total-return tracking mandatory.

---

## 1. Structural Specifications & Option Mechanics

| Ticker & Fund Name | Issuer | Underlying & Option Overlay | Expense Ratio | Approx. AUM | Payout Cadence |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **ISPY** (`ProShares S&P 500 High Income`) | ProShares | S&amp;P 500 Daily Covered Call Index replication | `0.55%` | ~$1.09B | Monthly |
| **QYLG** (`Global X Nasdaq 100 Covered Call & Growth`) | Global X | Nasdaq-100 + 50% ATM Call Overwrite / 50% Uncapped | `0.35%` | ~$199M | Monthly |
| **XYLG** (`Global X S&P 500 Covered Call & Growth`) | Global X | S&amp;P 500 + 50% ATM Call Overwrite / 50% Uncapped | `0.35%` | ~$87M | Monthly |
| **DJIA** (`Global X Dow 30 Covered Call`) | Global X | Dow Jones 30 + 100% Monthly ATM Call Overwrite | `0.60%` | ~$213M | Monthly |
| <strong style="color: #F59E0B;">SPY (Reference Benchmark)</strong> | State Street | S&amp;P 500 Spot Index (Unhedged Equity) | `0.0945%` | Core Index | Quarterly |

From a fee-drag standpoint, `QYLG` and `XYLG` carry a `0.35%` net expense ratio—20 bps cheaper than `ISPY` (`0.55%`) and 25 bps below `DJIA` (`0.60%`). Mechanically, `ISPY` resets option exposure daily via swap-linked index replication to smooth path dependency, whereas `QYLG` and `XYLG` retain 50% pure beta participation alongside monthly ATM index call writes.

---

## 2. 1-Year Empirical Performance (`2025-12-15` to `2026-12-11`, 250 Trading Days)

### [Set 1] Cash Hold Performance (Price Return + Unreinvested Distributions)

![Set 1 50 Percent Growth and Daily Overwrite ETFs 1Y Cash Hold Comparison](/assets/img/posts/global_group10_us_50pct_overwrite_hold_202612_en.png)

* **Measurement Window**: `2025-12-15` to `2026-12-11` (250 trading days, pre-tax USD).
* **Methodology**: Cumulative share price change plus cumulative cash distributions paid during the window. [Source: ProShares & Global X Official Fact Sheets, Yahoo Finance Historical Close & Dividend Ledger]

| Ticker | Start → End Price (USD) | Price Return | Total Distributions (Count / Yield on Start) | Cash Hold Total Return | Max Drawdown (MDD) | Sharpe Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **QYLG** | `$29.89` → `$26.66` | `-10.82%` | `$4.9820` (13x / `16.67%`) | `+5.85%` | `-14.81%` | `0.42` |
| **XYLG** | `$29.51` → `$27.41` | `-7.12%` | `$3.6690` (13x / `12.43%`) | `+5.32%` | `-9.53%` | `0.50` |
| **DJIA** | `$22.56` → `$21.52` | `-4.61%` | `$2.1420` (13x / `9.49%`) | `+4.88%` | `-7.20%` | `0.57` |
| **ISPY** | `$45.50` → `$43.74` | `-3.87%` | `$2.8290` (12x / `6.22%`) | `+2.35%` | `-10.19%` | `0.24` |
| <strong style="color: #F59E0B;">SPY (Reference)</strong> | `$680.73` → `$705.29` | `+3.61%` | `$7.5830` (4x / `1.11%`) | `+4.72%` | `-11.35%` | `0.38` |

At first glance, `QYLG` (`-10.82%` price return) and `XYLG` (`-7.12%` price return) appear to suffer severe NAV erosion compared with `SPY` (`+3.61%`). However, inspecting the ex-dividend ledger reveals why price-only charts mislead: **on December 30, 2025, `QYLG` distributed `$2.778` per share and `XYLG` distributed `$2.141` per share** (`DJIA` paid `$0.471`), reflecting concentrated year-end capital-gain/special payouts rather than routine monthly option income (`$0.14–$0.268` for `QYLG`, `$0.10–$0.17` for `XYLG`). Once those cash distributions are credited back, `QYLG` (`+5.85%`), `XYLG` (`+5.32%`), and `DJIA` (`+4.88%`) all modestly outperformed `SPY` (`+4.72%`) on a pre-tax cash-hold basis, whereas `ISPY` lagged at `+2.35%` despite steady monthly payouts (`$0.21–$0.30`).

---

### [Set 2] Full Dividend Reinvestment Performance (Reinvest TR)

![Set 2 50 Percent Growth and Daily Overwrite ETFs 1Y Full Reinvestment Total Return](/assets/img/posts/global_group10_us_50pct_overwrite_reinvest_202612_en.png)

* **Methodology**: Each distribution is reinvested into additional shares at the closing price on the ex-dividend date (pre-tax).

| Ticker | Cash Hold Return | Reinvest TR Return | Reinvestment Gap | Reinvest MDD | Annualized Vol | Reinvest Sharpe |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **QYLG** | `+5.85%` | `+6.11%` | `+0.26%p` | `-17.08%` | `19.50%` | `0.41` |
| **XYLG** | `+5.32%` | `+5.64%` | `+0.32%p` | `-10.64%` | `13.16%` | `0.49` |
| **DJIA** | `+4.88%` | `+5.11%` | `+0.22%p` | `-7.82%` | `9.88%` | `0.56` |
| **ISPY** | `+2.35%` | `+2.12%` | `-0.23%p` | `-10.71%` | `14.62%` | `0.22` |
| <strong style="color: #F59E0B;">SPY (Reference)</strong> | `+4.72%` | `+4.72%` | `+0.00%p` | `-11.46%` | `15.42%` | `0.38` |

Reinvesting distributions into the spring 2026 drawdown and subsequent Q3–Q4 volatility added `+0.22%p` to `+0.32%p` across the three Global X ETFs, lifting `QYLG` to `+6.11%` and `XYLG` to `+5.64%`. Conversely, `ISPY` experienced a `-0.23%p` compounding drag, finishing at `+2.12%` TR.

From a risk-adjusted portfolio construction perspective, **volatility compression separates the half-buy-write and Dow 30 sleeves**:
- **`DJIA`** delivered the lowest annualized volatility (`9.88%`) and shallowest drawdown (`-7.82%`), achieving the group-leading Reinvest Sharpe Ratio of `0.56`.
- **`XYLG`** outperformed `ISPY` on the identical S&P 500 underlying by `+3.52%p` in Reinvest TR (`+5.64%` vs. `+2.12%`) with lower volatility (`13.16%` vs. `14.62%`), demonstrating that simple 50% uncapped equity participation captured more upside than daily index call overwriting during this volatile 2026 regime.

---

## 3. Institutional Takeaways & Tax-Lot Considerations

1. **Year-End Distribution Spikes in Taxable Accounts**: While `QYLG` and `XYLG` led in pre-tax total return, an `8%–10%` single-day year-end distribution (such as Dec 30, 2025) creates an immediate taxable event in non-qualified accounts unless offset by Return of Capital (ROC) classification on Form 1099-DIV. Investors in high marginal brackets should verify final 1099-DIV Box 3 ROC ratios before sizing taxable allocations.
2. **Path Dependency of Daily Overwrites**: `ISPY` delivered the most predictable monthly cash cadence (`12` uniform monthly payouts totaling `$2.829`, `6.22%`), avoiding abrupt year-end ex-dividend drops, yet lagged `XYLG` and `SPY` in cumulative total return during sharp V-shaped reversals where daily short-call resets realized whipsaw drag.

---


## Related Internal Research

- [December 2026 Small-Cap High-Income Duel: RYLD vs IWMI vs RDTE vs IWMY — Russell 2000 Volatility Harvest](/options%20&%20systematic%20income/2026/12/16/us-global_group09-covered-call-options.html)
- [December 2026 Real Assets & China Covered Call Showdown: GLDI vs SLVO vs USOI vs KLIP — ETN Credit Risk & Reverse Compounding Drag](/options%20&%20systematic%20income/2026/12/18/global_group11-commodities-china-covered-call-etns.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
