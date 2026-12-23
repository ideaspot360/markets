---
layout: post
title: "[December 2026] Small-Cap High-Income Duel: RYLD vs IWMI vs RDTE vs IWMY — Russell 2000 Volatility Harvest"
date: "2026-12-16 09:13:03 +09:00"
status: RESERVED
platform: markets
category: Options & Systematic Income
tags: ["RYLD", "IWMI", "RDTE", "IWMY", "IWM", "Russell 2000", "Small Cap", "0DTE", "Options"]
slug: us-global_group09-covered-call-options
fact_check_sources: ["https://finance.yahoo.com (Yahoo Finance — RYLD, IWMI, RDTE, IWMY, IWM 1Y daily close and distribution history)", "https://www.sec.gov/edgar (SEC EDGAR — Global X, NEOS, Roundhill, and Defiance official prospectuses)"]
verification_date: "2026-12-11"
image: "/assets/images/posts/global_group09_russell_income_hold_202612.png"
description: "Small-cap equities in the Russell 2000 carry structurally higher implied volatility than large-cap S&P 500 names, generating richer option premiums across..."
---

> <strong>[Benchmark Alignment Notice · Full Underlying Match]</strong> All four ETFs analyzed here (<code>RYLD</code>, <code>IWMI</code>, <code>RDTE</code>, <code>IWMY</code>) share the exact same underlying exposure: the <strong>Russell 2000 Index</strong>. Performance differences relative to the benchmark (<code>IWM</code>) directly reflect variations in option tenor (monthly vs. 0DTE/weekly) and overwrite structure rather than portfolio composition.

Small-cap equities in the Russell 2000 carry structurally higher implied volatility than large-cap S&P 500 names, generating richer option premiums across covered-call and credit-spread strategies. Yet high volatility cuts both ways: sharp whipsaws and 0DTE path dependency can quickly erode principal if upside participation is miscalibrated.

Over the 251-trading-day window from **December 11, 2025 to December 10, 2026**, the unhedged Russell 2000 benchmark (**IWM**) posted a modest `+3.51%` Simple Hold Total Return (`+3.50%` Reinvest) with a `-15.54%` drawdown. Across this range-bound small-cap tape, we compare four distinct volatility-harvesting engines: **RYLD**, **IWMI**, **RDTE**, and **IWMY**.

---

## 1. Fund Architecture & Option Overlay Mechanics

| Ticker (Issuer) | Expense Ratio | Underlying Exposure | Option Strategy & Payout Frequency |
| :--- | :--- | :--- | :--- |
| **RYLD** (Global X) | `0.60%` | Russell 2000 (`RUT`) | 100% ATM Monthly BuyWrite Index Roll (Monthly, `12` payouts) |
| **IWMI** (NEOS) | `0.68%` | Russell 2000 Basket | Section 1256 `RUT` Call Spread Overlay (Monthly, `12` payouts) |
| **RDTE** (Roundhill) | `0.97%` | `RUT` Synthetic Long | Daily 0DTE OTM Call Writing (Weekly, `52` payouts) |
| **IWMY** (Defiance) | `0.99%` | US Treasuries + `RUT` Long | Daily 0DTE Credit Call Spread Writing (Weekly, `52` payouts) |
| **IWM** (iShares, Benchmark) | `0.19%` | Russell 2000 Index | Unhedged Small-Cap Equities, No Options (Quarterly, `4` payouts) |

---

## 2. 1-Year Empirical Performance Analysis (`2025-12-11 ~ 2026-12-10`, 251 Trading Days)

### [Set 1] Simple Hold Total Return (Price Change + Cumulative Cash Distributions)

![Russell 2000 Volatility Income 1Y Empirical — Simple Hold](/assets/images/posts/global_group09_russell_income_hold_202612.png)

| Rank | Ticker (Issuer) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Distribution Yield<br>(on Start Price) | Simple Hold<br>Total Return (TR) | Simple Hold<br>Max Drawdown (MDD) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **RYLD** (Global X) | `-3.25%` | `$1.86` (`12`) | `+12.11%` | **`+8.85%`** | **`-8.37%`** |
| 2 | **IWMI** (NEOS) | `-8.32%` | `$7.24` (`12`) | `+14.31%` | **`+5.99%`** | `-11.03%` |
| 3 | **RDTE** (Roundhill) | `-25.73%` | `$10.15` (`52`) | `+31.57%` | **`+5.83%`** | `-10.25%` |
| 4 | **IWMY** (Defiance) | `-27.55%` | `$5.63` (`52`) | `+27.03%` | **`-0.52%`** | `-12.52%` |
| Bench | **IWM** (Benchmark) | `+2.46%` | `$2.73` (`4`) | `+1.06%` | **`+3.51%`** | `-15.54%` |

### [Set 2] Full Reinvestment Total Return (100% Ex-Date Close Reinvestment, Pre-Tax)

*(Benchmark `IWM` quarterly distributions of `$2.73` are also 100% reinvested at ex-date close prices for strict 1:1 parity.)*

![Russell 2000 Volatility Income 1Y Empirical — Full Reinvestment TR](/assets/images/posts/global_group09_russell_income_reinvest_202612.png)

| Rank | Ticker (Issuer) | Simple Hold<br>Total Return (TR) | Full Reinvestment<br>Total Return (TR) | Reinvestment<br>Compounding Gap | Reinvest<br>Max Drawdown (MDD) | Spread vs<br>Benchmark (`IWM`) | Annualized<br>Volatility (σ) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **RYLD** (Global X) | `+8.85%` | **`+9.05%`** | **`+0.20%p`** | **`-9.19%`** | **`+5.55%p`** | **`10.80%`** |
| 2 | **RDTE** (Roundhill) | `+5.83%` | **`+6.00%`** | `+0.16%p` | `-13.59%` | **`+2.50%p`** | `17.61%` |
| 3 | **IWMI** (NEOS) | `+5.99%` | **`+5.83%`** | `-0.16%p` | `-12.37%` | **`+2.33%p`** | `15.74%` |
| 4 | **IWMY** (Defiance) | `-0.52%` | **`-2.08%`** | `-1.56%p` | `-15.76%` | `-5.58%p` | `18.03%` |
| Bench | **IWM** (Benchmark) | `+3.51%` | **`+3.50%`** | `-0.02%p` | `-15.67%` | Benchmark | `19.18%` |

---

## 3. Structural Takeaways & Risk Considerations

1. **Range-Bound Small-Cap Tape Rewarded 100% ATM Monthly Writing (`RYLD` `+9.05%`)**:
   Although `100%` ATM call writing is often penalized in runaway bull markets, `IWM`'s modest `+3.50%` full-year advance with a `-15.67%` mid-year swing created ideal conditions for **RYLD**. Collecting `+12.11%` in monthly ATM premiums while limiting price decay to just `-3.25%` allowed `RYLD` to outperform `IWM` by **`+5.55%p`** with nearly half the volatility (`10.80%` vs `19.18%`) and the lowest MDD (`-9.19%`).
2. **0DTE Income vs Share-Price Erosion (`RDTE` vs `IWMI`)**:
   Both **RDTE** (`+6.00%` Reinvest) and **IWMI** (`+5.83%` Reinvest) beat `IWM` by `+2.33%p to +2.50%p`. However, `IWMI` preserved far more principal (`-8.32%` price return vs `RDTE`'s `-25.73%`), whereas `RDTE` relied on a `+31.57%` annualized weekly payout to offset steep NAV decay.
3. **Reverse Compounding Drag in `IWMY` (`-1.56%p`)**:
   Despite a `+27.03%` cash yield, **IWMY** suffered a `-27.55%` price decline and `-1.56%p` reverse compounding drag under full reinvestment (`-0.52%` Hold vs `-2.08%` Reinvest), trailing `IWM` by `-5.58%p` as elevated mid-year share counts amplified late-year pullbacks.

---


## Related Internal Research

- [[December 2026] Crypto-Equity & Bitcoin Hyper-Income: BTCI vs MSTY vs CONY vs YBIT — Bear-Market Reverse Compounding Stress Test](/options%20&%20systematic%20income/2026/12/15/us-global_group08-covered-call-options.html)
- [[December 2026] 50% Growth vs. Daily Overwrite Covered Calls: ISPY vs QYLG vs XYLG vs DJIA — Dec 30 Distribution Distortion & Risk-Adjusted Total Return](/options%20&%20systematic%20income/2026/12/17/global_group10-us-50pct-growth-daily-overwrite-etfs.html)


## References & Primary Sources
- [SEC EDGAR Database](https://www.sec.gov/edgar): Official Global X, NEOS, Roundhill, and Defiance ETF prospectuses.
- [Yahoo Finance](https://finance.yahoo.com): Historical daily closing prices and distribution series for `RYLD`, `IWMI`, `RDTE`, `IWMY`, and `IWM`.

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

