---
layout: post
title: "[December 2026] Crypto-Equity & Bitcoin Hyper-Income: BTCI vs MSTY vs CONY vs YBIT — Bear-Market Reverse Compounding Stress Test"
date: "2026-12-15 18:27:39 +09:00"
status: PUBLISHED
platform: markets
category: Options & Systematic Income
tags: ["BTCI", "MSTY", "CONY", "YBIT", "Bitcoin", "MSTR", "COIN", "Crypto ETF", "Options"]
slug: us-global_group08-covered-call-options
fact_check_sources: ["https://finance.yahoo.com (Yahoo Finance — BTCI, MSTY, CONY, YBIT, IBIT, MSTR, COIN 1Y daily close and distribution history)", "https://www.sec.gov/edgar (SEC EDGAR — NEOS and Tidal Trust II / YieldMax official prospectuses)"]
verification_date: "2026-12-11"
image: "/assets/images/posts/global_group08_crypto_income_hold_202612.png"
description: "Empirical research and quantitative breakdown: [December 2026] Crypto-Equity & Bitcoin Hyper-Income: BTCI vs MSTY vs CONY vs YBIT — Bear-Market Reverse Compound"
---

> <strong>[Benchmark Alignment Notice · Heterogeneous Crypto Underlyings]</strong> This crypto-income roundup spans different underlying exposures: <strong>BTCI and YBIT reference spot Bitcoin (IBIT), MSTY tracks MSTR, and CONY tracks COIN</strong>. Reference curves (<code>IBIT</code>/<code>MSTR</code>) are provided as gauges for crypto beta rather than a uniform 1:1 underlying.

Headline distribution yields of <code>19% to 42%</code> look hard to pass up, and crypto-linked option ETFs manufacture them straight out of <code>40% to 85%+</code> implied volatility. A prolonged drawdown, though, reveals the uncomfortable math underneath: <strong>automatically reinvesting outsized payouts into a falling share price accelerates capital erosion</strong>.

Using the 251-trading-day drawdown from <strong>December 11, 2025 to December 10, 2026</strong>, we put <strong>BTCI</strong>, <strong>MSTY</strong>, <strong>CONY</strong>, and <strong>YBIT</strong> directly against their respective underlying references (<strong>IBIT</strong>, <strong>MSTR</strong>, <strong>COIN</strong>) under both Simple Hold and Full Reinvestment.

---

## 1. Fund Architecture & Volatility Engines

| Ticker (Issuer) | Gross Expense Ratio | Underlying Reference | Option Structure & Payout Frequency |
| :--- | :--- | :--- | :--- |
| **BTCI** (NEOS) | `0.99%` | Spot Bitcoin ETP (`IBIT` / Futures) | Covered Call / Section 1256 Call Spread Overlay (Monthly, `12` payouts) |
| **MSTY** (YieldMax) | `1.03%` | Strategy (`MSTR`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `52` payouts) |
| **CONY** (YieldMax) | `1.04%` | Coinbase (`COIN`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `52` payouts) |
| **YBIT** (YieldMax) | `1.02%` | Spot Bitcoin ETP (`IBIT`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `52` payouts) |

---

## 2. 1-Year Empirical Performance Analysis (`2025-12-11 ~ 2026-12-10`, 251 Trading Days)

### [Set 1] Simple Hold Total Return (Price Change + Cumulative Cash Distributions)

![Crypto-Equity & Bitcoin Hyper-Income 1Y — Simple Hold](/assets/images/posts/global_group08_crypto_income_hold_202612.png)

| Rank | Ticker (Underlying) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Distribution Yield<br>(on Start Price) | Simple Hold<br>Total Return (TR) | Simple Hold<br>Max Drawdown (MDD) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **YBIT** (`IBIT`) | `-67.80%` | `$11.31` (`52`) | `+31.72%` | **`-36.08%`** | **`-38.75%`** |
| 2 | **MSTY** (`MSTR`) | `-82.23%` | `$14.93` (`52`) | `+42.09%` | **`-40.14%`** | `-41.20%` |
| 3 | **BTCI** (`IBIT`) | `-60.03%` | `$9.06` (`12`) | `+19.31%` | **`-40.72%`** | `-43.48%` |
| 4 | **CONY** (`COIN`) | `-77.98%` | `$16.34` (`52`) | `+35.18%` | **`-42.80%`** | `-44.63%` |

*(Note: Underlying benchmarks plotted in Chart 1 posted Simple Hold Total Returns of `-48.65%` for `IBIT` and `-64.90%` for `MSTR`.)*

### [Set 2] Full Reinvestment Total Return (100% Ex-Date Close Reinvestment, Pre-Tax)

![Crypto-Equity & Bitcoin Hyper-Income 1Y — Full Reinvestment TR](/assets/images/posts/global_group08_crypto_income_reinvest_202612.png)

| Rank | Ticker (Underlying) | Simple Hold<br>Total Return (TR) | Full Reinvestment<br>Total Return (TR) | Reinvestment<br>Compounding Gap | Reinvest<br>Max Drawdown (MDD) | Annualized<br>Volatility (σ) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **YBIT** (`IBIT`) | `-36.08%` | **`-46.99%`** | `-10.91%p` | **`-49.33%`** | **`39.97%`** |
| 2 | **BTCI** (`IBIT`) | `-40.72%` | **`-47.85%`** | **`-7.14%p`** | `-50.39%` | `41.88%` |
| 3 | **CONY** (`COIN`) | `-42.80%` | **`-56.17%`** | `-13.37%p` | `-59.77%` | `63.30%` |
| 4 | **MSTY** (`MSTR`) | `-40.14%` | **`-61.09%`** | `-20.95%p` | `-64.44%` | `74.05%` |

### [Set 3] Direct 1:1 Match Against Exact Crypto Underlyings

| Option ETF vs Underlying | Underlying Price / Hold TR<br>(vs Option ETF Price) | Underlying Reinvest<br>TR (MDD) | Option ETF Reinvest<br>TR (MDD) | Hold / Reinvest<br>Spread vs Underlying | Annualized Vol<br>(ETF vs Underlying) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **YBIT** vs **`IBIT`** | `-48.65%` (vs `-67.80%`) | `-48.65%` (`-51.74%`) | **`-46.99%`** (`-49.33%`) | `+12.57%p` / `+1.66%p` | `39.97%` vs `46.77%` |
| **BTCI** vs **`IBIT`** | `-48.65%` (vs `-60.03%`) | `-48.65%` (`-51.74%`) | **`-47.85%`** (`-50.39%`) | `+7.93%p` / `+0.80%p` | `41.88%` vs `46.77%` |
| **CONY** vs **`COIN`** | `-62.61%` (vs `-77.98%`) | `-62.61%` (`-66.05%`) | **`-56.17%`** (`-59.77%`) | `+19.81%p` / `+6.44%p` | `63.30%` vs `74.35%` |
| **MSTY** vs **`MSTR`** | `-64.90%` (vs `-82.23%`) | `-64.90%` (`-67.17%`) | **`-61.09%`** (`-64.44%`) | `+24.76%p` / `+3.81%p` | `74.05%` vs `85.88%` |

---

## 3. Structural Takeaways & Bear-Market Stress Dynamics

1. **Cash De-Risking vs Pure Option Cushion (`+24.76%p` Hold vs `+3.81%p` Reinvest)**:
   Under **Simple Hold**, extracting `19% to 42%` in cash distributions during a `-48% to -65%` crypto bear market created large headline outperformance: `MSTY` (`-40.14%`) beat `MSTR` (`-64.90%`) by **`+24.76%p`**, `CONY` beat `COIN` by **`+19.81%p`**, and `YBIT` beat `IBIT` by **`+12.57%p`**. Crucially, however, most of this Simple Hold gap stems from **cash de-risking**—systematically pulling principal out into 0%-return cash as prices fell—rather than pure option alpha. When maintaining 100% exposure via **Full Reinvestment**, pure option-strategy cushioning shrank to just **`+0.80%p to +6.44%p`** (`MSTY` `+3.81%p`, `YBIT` `+1.66%p`, `BTCI` `+0.80%p`), while mechanical reinvestment triggered `-7.14%p to -20.95%p` of reverse compounding drag (`MSTY` MDD widened from `-41.20%` to `-64.44%`).
2. **Monthly Covered Call / Section 1256 Spreads (`BTCI`) vs Weekly Synthetic Calls (`YBIT`)**:
   On identical `IBIT` exposure, `BTCI` preserved more share price (`-60.03%` vs `YBIT -67.80%`) and experienced the smallest reverse compounding drag (`-7.14%p` vs `-10.91%p`) thanks to its lower `19.31%` distribution rate and monthly Covered Call / Section 1256 call-spread structure, whereas `YBIT`'s higher `31.72%` weekly cash payout generated a larger cash de-risking buffer under Simple Hold (`-36.08%` vs `-40.72%`).
3. **Asymmetric Recovery Risk After `-60% to -82%` NAV Erosion**:
   Because share prices fell `-60.03% to -82.23%` while upside remains capped by short calls, a sharp Bitcoin rebound will leave all four option ETFs trailing spot `IBIT` or `MSTR` unless investors actively manage cash distributions outside the underlying ticker.

---


## Related Internal Research

- [December 2026 Mega-Cap Single-Stock Derivatives: NVDY vs TSLY vs AMZY vs FBY — NAV Decay and Reverse Compounding Math](/options%20&%20systematic%20income/2026/12/14/us-global_group07-covered-call-options.html)
- [December 2026 Small-Cap High-Income Duel: RYLD vs IWMI vs RDTE vs IWMY — Russell 2000 Volatility Harvest](/options%20&%20systematic%20income/2026/12/16/us-global_group09-covered-call-options.html)


## References & Primary Sources
- [SEC EDGAR Database](https://www.sec.gov/edgar): Official NEOS and YieldMax ETF prospectuses and filings.
- [Yahoo Finance](https://finance.yahoo.com): Historical daily closing prices and distribution series for `BTCI`, `MSTY`, `CONY`, `YBIT`, `IBIT`, `MSTR`, and `COIN`.

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

