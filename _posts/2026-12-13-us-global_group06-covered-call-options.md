---
layout: post
title: "[December 2026] US Bond BuyWrite Face-Off: TLTW vs LQDW vs BNDI vs HYGW — Separating Duration & Credit Effects from Pure Option Alpha"
date: "2026-12-13 18:35:36 +09:00"
status: RESERVED
platform: markets
category: Options & Systematic Income
tags: ["Bond BuyWrite", "TLTW", "LQDW", "BNDI", "HYGW", "TLT", "Fixed Income", "Options Overlay"]
slug: us-global_group06-covered-call-options
fact_check_sources: ["https://finance.yahoo.com (Yahoo Finance — TLTW, LQDW, BNDI, HYGW, TLT, HYG, LQD, AGG 1Y daily close and distribution history)", "https://www.sec.gov/edgar (SEC EDGAR — BlackRock iShares and NEOS official prospectuses)"]
verification_date: "2026-12-10"
image: "/assets/images/posts/global_group06_bond_buywrite_hold_202612.png"
description: "Fixed-income investors navigating sticky long-end Treasury yields face a persistent dilemma: long-duration bonds offer asymmetric upside during..."
---

> <strong>[Benchmark Alignment Notice · Cross-Credit Fixed Income Roundup]</strong> These four bond-income ETFs span distinct fixed-income segments: <strong>20+ Year Treasuries (TLTW), Investment-Grade Corporates (LQDW), Core Aggregate + SPX Put Spread (BNDI), and High-Yield Corporates (HYGW)</strong>. <strong>TLT is shown strictly as a long-duration Treasury reference</strong>—not a 1:1 underlying for credit or aggregate bond funds.

Fixed-income investors navigating sticky long-end Treasury yields face a persistent dilemma: long-duration bonds offer asymmetric upside during recessions, yet rate volatility can erode price returns for years. **Bond BuyWrite ETFs** address this rate-volatility drag by systematically selling call options (or `SPX` put spreads) against fixed-income baskets to convert volatility into monthly cash flow.

Over the 251-trading-day window from **December 10, 2025 to December 9, 2026**, the 20+ Year Treasury benchmark (**TLT**) posted a `-8.20%` price return and a `-3.77%` Simple Hold Total Return. However, because `HYGW`, `LQDW`, `BNDI`, and `TLTW` track fundamentally different bond segments with vastly different durations (`~3 years` for high yield vs `~16–17 years` for 20Y+ Treasuries), comparing them solely against `TLT` conflates credit/duration differences with option overlay performance. Below, we evaluate both the cohort-wide comparison and each ETF's **1:1 spread against its exact underlying bond ETF (`HYG`, `LQD`, `AGG`, `TLT`)**.

---

## 1. Fund Architecture & Option Overlay Mechanics

| Ticker (Issuer) | Expense Ratio | Underlying Fixed Income (Approx. Duration) | Option Overlay Engine & Distribution |
| :--- | :---: | :--- | :--- |
| **TLTW** (BlackRock iShares) | `0.35%` | 20+ Year US Treasury (`TLT`, ~16–17Y) | 1-Month ~2% OTM Call Writing on `TLT` (Monthly) |
| **LQDW** (BlackRock iShares) | `0.34%` | Investment Grade Corporate (`LQD`, ~8Y) | 1-Month OTM Call Writing on `LQD` (Monthly) |
| **BNDI** (NEOS) | `0.58%` | Core Aggregate Bond Basket (`AGG`-like, ~6Y) | Section 1256 `SPX` Put Spread Overlay (Monthly) |
| **HYGW** (BlackRock iShares) | `0.69%` | High Yield Corporate (`HYG`, ~3–3.5Y) | 1-Month OTM Call Writing on `HYG` (Monthly) |
| **TLT** (BlackRock, Long-Bond Ref.) | `0.15%` | 20+ Year US Treasury Index | Unhedged Long Duration, No Options (Monthly) |

---

## 2. 1-Year Empirical Performance Analysis (`2025-12-10 ~ 2026-12-09`, 251 Trading Days)

### [Set 1] Simple Hold Total Return (Price Change + Cumulative Cash Distributions)

![US Bond BuyWrite 1-Year Empirical Performance — Simple Hold](/assets/images/posts/global_group06_bond_buywrite_hold_202612.png)

| Rank | Ticker (Underlying) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Distribution Yield<br>(on Start Price) | Simple Hold<br>Total Return (TR) | Simple Hold<br>Max Drawdown (MDD) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **HYGW** (`HYG`) | `-7.61%` | `$3.15` (`12`) | `+10.53%` | **`+2.92%`** | **`-2.02%`** |
| 2 | **LQDW** (`LQD`) | `-8.63%` | `$2.76` (`12`) | `+11.17%` | **`+2.55%`** | `-3.16%` |
| 3 | **BNDI** (`AGG`) | `-5.49%` | `$2.92` (`13`*) | `+6.12%` | **`+0.63%`** | `-3.56%` |
| 4 | **TLTW** (`TLT`) | `-9.34%` | `$2.27` (`12`) | `+9.84%` | **`+0.50%`** | `-9.11%` |
| Ref | **TLT** (20Y+ Treasury) | `-8.20%` | `$3.91` (`12`) | `+4.43%` | **`-3.77%`** | `-12.17%` |

*\*Note: `BNDI` recorded `13` ex-dividend dates inside the `2025-12-10 ~ 2026-12-09` window due to early-December and late-December distribution calendar alignment.*

### [Set 2] Full Reinvestment Total Return (100% Ex-Date Close Reinvestment)

*(Ref. Index `TLT` monthly distributions of `$3.91` are also 100% reinvested at ex-date close prices for strict 1:1 parity.)*

![US Bond BuyWrite 1-Year Empirical Performance — Full Reinvestment TR](/assets/images/posts/global_group06_bond_buywrite_reinvest_202612.png)

| Rank | Ticker (Underlying) | Simple Hold<br>Total Return (TR) | Full Reinvestment<br>Total Return (TR) | Reinvestment<br>Compounding Gap | Reinvest<br>Max Drawdown (MDD) | Annualized<br>Volatility (σ) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **HYGW** (`HYG`) | `+2.92%` | **`+3.04%`** | `+0.12%p` | **`-2.17%`** | **`3.13%`** |
| 2 | **LQDW** (`LQD`) | `+2.55%` | **`+2.72%`** | **`+0.17%p`** | `-3.39%` | `4.35%` |
| 3 | **TLTW** (`TLT`) | `+0.50%` | **`+0.62%`** | `+0.12%p` | `-9.59%` | `8.62%` |
| 4 | **BNDI** (`AGG`) | `+0.63%` | **`+0.61%`** | `-0.02%p` | `-3.72%` | `4.65%` |
| Ref | **TLT** (20Y+ Treasury) | `-3.77%` | **`-3.83%`** | `-0.06%p` | `-12.47%` | `9.99%` |

### [Set 3] Pure Option Overlay Alpha: Direct 1:1 Match Against Exact Underlying Bond ETFs

To isolate true option-overlay alpha from duration and credit differences, the table below compares each BuyWrite ETF directly against its unhedged underlying bond ETF over the identical 251-day window:

| Option ETF vs Underlying | Underlying Price<br>Return (vs Option ETF) | Underlying Reinvest<br>TR (MDD) | Option ETF Reinvest<br>TR (MDD) | Pure Option<br>Alpha (TR Spread) | Annualized Vol<br>(Option vs Underlying) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **HYGW** vs **`HYG`** | `-5.44%` (vs `-7.61%`) | `+0.35%` (`-3.04%`) | **`+3.04%`** (`-2.17%`) | **`+2.69%p`** | `3.13%` vs `3.93%` |
| **LQDW** vs **`LQD`** | `-6.61%` (vs `-8.63%`) | `-2.09%` (`-6.01%`) | **`+2.72%`** (`-3.39%`) | **`+4.81%p`** | `4.35%` vs `5.73%` |
| **BNDI** vs **`AGG`** | `-4.19%` (vs `-5.49%`) | `-0.20%` (`-4.62%`) | **`+0.61%`** (`-3.72%`) | **`+0.81%p`** | `4.65%` vs `4.27%` |
| **TLTW** vs **`TLT`** | `-8.20%` (vs `-9.34%`) | `-3.83%` (`-12.47%`) | **`+0.62%`** (`-9.59%`) | **`+4.45%p`** | `8.62%` vs `9.99%` |

---

## 3. Structural Takeaways & Risk Considerations

1. **Separating Duration Compression from Option Alpha (`HYGW` vs `LQDW` vs `TLTW`)**:
   While `HYGW` (`+3.04%`, MDD `-2.17%`) posted the lowest drawdown, a large portion of that stability stems from high-yield corporate bonds' shorter duration (`HYG` MDD `-3.04%`) rather than options alone. Measured strictly against their exact underlying ETFs, **`LQDW` (`+4.81%p` over `LQD`)** and **`TLTW` (`+4.45%p` over `TLT`)** captured the largest pure option-overlay alpha, whereas `HYGW` added `+2.69%p` over `HYG`. Note also that all four option ETFs experienced slightly steeper price-only declines than their unhedged underlyings (`-5.49% ~ -9.34%` vs `-4.19% ~ -8.20%`), meaning positive total returns depended entirely on option-enhanced distributions.
2. **Reverse Compounding Drag & Volatility Risk in `BNDI` (`-0.02%p`)**:
   Unlike the three iShares bond-call BuyWrite funds that reduced realized volatility relative to their underlyings, `BNDI` exhibited higher annualized volatility (`4.65%`) than `AGG` (`4.27%`) and posted a slight negative reinvestment gap (`-0.02%p`, `+0.63%` Hold vs `+0.61%` Reinvest). Because `BNDI` sells Section 1256 `SPX` put spreads atop an aggregate bond core, it introduces **cross-asset equity tail risk**: during a simultaneous equity selloff and recessionary shock, `SPX` put-spread losses can partially offset traditional bond-rally protection.
3. **Structural Cap Risk During Rapid Rate-Cut Rallies**:
   If Treasury yields plunge abruptly, 1-month OTM call caps on `TLTW`, `LQDW`, and `HYGW` will restrict upside participation relative to unhedged `TLT`, `LQD`, and `HYG`. Furthermore, given short-term US Treasury yields around `3.5%+` during this window, single-digit total returns (`+0.61% ~ +3.04%`) still trailed risk-free T-bills on a cash-equivalent basis. Investors should therefore treat bond BuyWrite ETFs as range-bound income enhancers rather than pure recession-hedge duration bets.

---


## Related Internal Research

- [[December 2026] Big Tech M7 & AI Income ETFs Showdown: AIPI vs YMAG vs YMAX vs FEPI — Direct Holdings vs Synthetic Fund-of-Funds](/options%20&%20systematic%20income/2026/12/12/us-global_group05-covered-call-options.html)
- [[December 2026] Mega-Cap Single-Stock Derivatives: NVDY vs TSLY vs AMZY vs FBY — NAV Decay and Reverse Compounding Math](/options%20&%20systematic%20income/2026/12/14/us-global_group07-covered-call-options.html)


## References & Primary Sources
- [SEC EDGAR Database](https://www.sec.gov/edgar): Official iShares and NEOS ETF prospectuses and filings.
- [Yahoo Finance](https://finance.yahoo.com): Historical daily closing prices and distribution series for `TLTW`, `LQDW`, `BNDI`, `HYGW`, `TLT`, `HYG`, `LQD`, and `AGG`.

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
