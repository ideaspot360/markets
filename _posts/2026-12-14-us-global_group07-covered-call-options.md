---
layout: post
title: "[December 2026] Mega-Cap Single-Stock Derivatives: NVDY vs TSLY vs AMZY vs FBY — NAV Decay and Reverse Compounding Math"
date: "2026-12-14 10:09:37 +09:00"
status: PUBLISHED
platform: markets
category: Options & Systematic Income
tags: ["YieldMax", "NVDY", "TSLY", "AMZY", "FBY", "NVDA", "TSLA", "Single Stock ETF", "Options"]
slug: us-global_group07-covered-call-options
fact_check_sources: ["https://finance.yahoo.com (Yahoo Finance — NVDY, TSLY, AMZY, FBY, NVDA, TSLA, AMZN, META 1Y daily close and distribution history)", "https://www.sec.gov/edgar (SEC EDGAR — Tidal Trust II / YieldMax official prospectuses)"]
verification_date: "2026-12-11"
image: "/assets/images/posts/global_group07_single_stock_hold_202612.png"
description: "Empirical research and quantitative breakdown: [December 2026] Mega-Cap Single-Stock Derivatives: NVDY vs TSLY vs AMZY vs FBY — NAV Decay and Reverse Compoundin"
---

> <strong>[Benchmark Alignment Notice · Distinct Single-Stock Underlyings]</strong> Each ETF in this group writes synthetic covered calls on a <strong>different single stock</strong> (<code>NVDY</code> on NVDA, <code>TSLY</code> on TSLA, <code>AMZY</code> on AMZN, <code>FBY</code> on META). Any benchmark curves shown serve solely as reference points to illustrate how single-stock volatility drives option income and NAV behavior across different mega-cap names.

Annualized yields above <code>30% to 70%</code> turned YieldMax's single-stock covered call ETFs into retail magnets almost overnight. The trade-off lives inside their synthetic FLEX-option plumbing: sharp rallies hit a ceiling every week or month, while steep drops flow straight through to NAV.

Across 250 trading days (<strong>December 11, 2025 to December 9, 2026</strong>), we matched <strong>NVDY</strong> (<code>NVDA</code>), <strong>TSLY</strong> (<code>TSLA</code>), <strong>AMZY</strong> (<code>AMZN</code>), and <strong>FBY</strong> (<code>META</code>) directly against <strong>each fund's own underlying stock</strong> under both Simple Hold and Full Reinvestment.

---

## 1. Synthetic Covered Call Architecture

| Ticker (Issuer) | Gross Expense Ratio | Underlying Reference | Option Structure & Payout Frequency |
| :--- | :---: | :--- | :--- |
| **NVDY** (YieldMax) | `1.09%` | NVIDIA (`NVDA`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `51` payouts) |
| **TSLY** (YieldMax) | `1.07%` | Tesla (`TSLA`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `51` payouts) |
| **AMZY** (YieldMax) | `1.09%` | Amazon (`AMZN`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `51` payouts) |
| **FBY** (YieldMax) | `1.06%` | Meta Platforms (`META`) | Synthetic Long via FLEX Options + Short OTM Calls (Weekly, `51` payouts) |

---

## 2. 1-Year Empirical Performance Analysis (`2025-12-11 ~ 2026-12-09`, 250 Trading Days)

### [Set 1] Simple Hold Total Return (Price Change + Cumulative Cash Distributions)

![Single-Stock Mega-Cap Derivatives 1Y Empirical — Simple Hold](/assets/images/posts/global_group07_single_stock_hold_202612.png)

| Rank | Ticker (Underlying) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Distribution Yield<br>(on Start Price) | Simple Hold<br>Total Return (TR) | Simple Hold<br>Max Drawdown (MDD) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **AMZY** (`AMZN`) | `-24.78%` | `$4.37` (`51`) | `+32.57%` | **`+7.80%`** | **`-16.72%`** |
| 2 | **FBY** (`META`) | `-35.69%` | `$3.95` (`51`) | `+31.36%` | **`-4.33%`** | `-23.37%` |
| 3 | **NVDY** (`NVDA`) | `-49.66%` | `$5.35` (`51`) | `+36.92%` | **`-12.74%`** | `-31.97%` |
| 4 | **TSLY** (`TSLA`) | `-52.78%` | `$14.23` (`51`) | `+37.01%` | **`-15.78%`** | `-25.41%` |

*(Note: Underlying benchmarks plotted in Chart 1 posted Simple Hold Total Returns of `-26.17%` for `NVDA` and `-21.90%` for `TSLA` over the identical window.)*

### [Set 2] Full Reinvestment Total Return (100% Ex-Date Close Reinvestment, Pre-Tax)

![Single-Stock Mega-Cap Derivatives 1Y Empirical — Full Reinvestment TR](/assets/images/posts/global_group07_single_stock_reinvest_202612.png)

| Rank | Ticker (Underlying) | Simple Hold<br>Total Return (TR) | Full Reinvestment<br>Total Return (TR) | Reinvestment<br>Compounding Gap | Reinvest<br>Max Drawdown (MDD) | Annualized<br>Volatility (σ) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **AMZY** (`AMZN`) | `+7.80%` | **`+10.12%`** | **`+2.32%p`** | **`-17.38%`** | **`27.99%`** |
| 2 | **FBY** (`META`) | `-4.33%` | **`-4.52%`** | `-0.19%p` | `-25.03%` | `36.35%` |
| 3 | **TSLY** (`TSLA`) | `-15.78%` | **`-21.42%`** | `-5.64%p` | `-31.09%` | `41.57%` |
| 4 | **NVDY** (`NVDA`) | `-12.74%` | **`-23.75%`** | `-11.01%p` | `-44.77%` | `46.56%` |

### [Set 3] Direct 1:1 Match Against Exact Underlying Stocks (Hold & Reinvest)

| Option ETF vs Underlying | Underlying Hold TR<br>(vs Option Hold TR) | Underlying Reinvest<br>TR (MDD) | Option ETF Reinvest<br>TR (MDD) | Hold / Reinvest<br>Spread vs Stock | Annualized Vol<br>(ETF vs Stock) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AMZY** vs **`AMZN`** | `+11.84%` (vs `+7.80%`) | `+11.84%` (`-19.64%`) | **`+10.12%`** (`-17.38%`) | `-4.04%p` / `-1.72%p` | `27.99%` vs `34.90%` |
| **FBY** vs **`META`** | `+0.09%` (vs `-4.33%`) | `+0.09%` (`-28.73%`) | **`-4.52%`** (`-25.03%`) | `-4.42%p` / `-4.61%p` | `36.35%` vs `42.99%` |
| **TSLY** vs **`TSLA`** | `-21.90%` (vs `-15.78%`) | `-21.90%` (`-39.10%`) | **`-21.42%`** (`-31.09%`) | `+6.12%p` / `+0.48%p` | `41.57%` vs `48.75%` |
| **NVDY** vs **`NVDA`** | `-26.17%` (vs `-12.74%`) | `-26.30%` (`-47.53%`) | **`-23.75%`** (`-44.77%`) | `+13.43%p` / `+2.55%p` | `46.56%` vs `53.43%` |

---

## 3. Structural Takeaways & Mathematical Realities

1. **Severe NAV Erosion Across All Four Funds (`-24.78% to -52.78%`)**:
   Every single-stock ETF suffered steep share-price erosion (`-24.78%` for `AMZY` down to `-52.78%` for `TSLY`), even when `AMZN` (`+11.84%`) and `META` (`+0.09%` TR) held up well. When weekly payouts exceed the underlying stock's net capital appreciation, distributions mechanically function as a return of principal.
2. **The `-11.01%p` Reverse Compounding Trap in `NVDY`**:
   `NVDY` provides a textbook case of negative sequence-of-returns risk. After rallying alongside `NVDA` through October 2026 (`+28%` Reinvest TR), annualized `36.92%`-yield weekly distributions reinvested at elevated share prices magnified share count right before `NVDA`'s sharp November selloff. As a result, Full Reinvestment (`-23.75%`) underperformed Simple Hold (`-12.74%`) by **`-11.01%p`**, expanding MDD from `-31.97%` to `-44.77%`.
3. **Simple Hold Cushioning vs Reinvestment Drag in Selloffs (`NVDY` & `TSLY`)**:
   In up-trending or flat regimes (`AMZN +11.84%`, `META +0.09%`), `AMZY` (`-1.72%p` Reinvest) and `FBY` (`-4.61%p` Reinvest) trailed their underlyings due to call capping. Conversely, in steep selloffs (`NVDA -26.17%` Hold, `TSLA -21.90%` Hold), holding cash distributions in **Simple Hold** delivered meaningful downside cushioning (`NVDY +13.43%p` vs `NVDA`, `TSLY +6.12%p` vs `TSLA`). However, mechanically reinvesting those weekly payouts back into the falling shares triggered severe reverse compounding (`-11.01%p` for `NVDY`, `-5.64%p` for `TSLY`), erasing most of that buffer (`+2.55%p` and `+0.48%p` Reinvest spread).

---


## Related Internal Research

- [December 2026 US Bond BuyWrite Face-Off: TLTW vs LQDW vs BNDI vs HYGW — Separating Duration & Credit Effects from Pure Option Alpha](/options%20&%20systematic%20income/2026/12/13/us-global_group06-covered-call-options.html)
- [December 2026 Crypto-Equity & Bitcoin Hyper-Income: BTCI vs MSTY vs CONY vs YBIT — Bear-Market Reverse Compounding Stress Test](/options%20&%20systematic%20income/2026/12/15/us-global_group08-covered-call-options.html)


## References & Primary Sources
- [SEC EDGAR Database](https://www.sec.gov/edgar): Official YieldMax ETF prospectuses and filings.
- [Yahoo Finance](https://finance.yahoo.com): Historical daily closing prices and distribution series for `NVDY`, `TSLY`, `AMZY`, `FBY`, `NVDA`, `TSLA`, `AMZN`, and `META`.

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
