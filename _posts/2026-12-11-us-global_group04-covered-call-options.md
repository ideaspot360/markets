---
layout: post
title: "[December 2026] 0DTE Ultra-Yield Covered Calls Showdown: XDTE vs WDTE vs QDTE vs QQQY — Overnight Beta vs NAV Erosion"
date: "2026-12-11 17:58:37 +09:00"
status: RESERVED
platform: markets
category: Options & Systematic Income
tags: ["Market Context 360", "Options & Systematic Income", "0DTE", "Covered Call", "XDTE", "WDTE", "QDTE", "QQQY"]
slug: us-global_group04-covered-call-options
verification_date: "2026-12-07"
sources: ["Roundhill Investments — QDTE & XDTE Official Prospectuses (roundhillinvestments.com)", "Defiance ETFs — QQQY & WDTE Official Prospectuses (defianceetfs.com)", "Yahoo Finance Daily Close & Weekly Distribution Telemetry (2025-12-05 ~ 2026-12-04)"]
fact_check_sources: ["https://www.sec.gov/edgar (SEC EDGAR Official Fund Prospectuses & N-PORT Filings)", "https://finance.yahoo.com (XDTE, WDTE, QDTE, QQQY, SPY, QQQ Daily Telemetry)"]
image: "/assets/images/posts/global_group04_0dte_covered_call_comparison_202612.png"
description: "Zero Days to Expiration (0DTE) option-income ETFs represent one of the highest-frequency income structures in U.S. equity markets. Rather than writing..."
---

> <strong>[Benchmark Alignment Notice · Dual Benchmark Pairing (2:2)]</strong> This 0DTE income comparison spans two distinct underlying indices: <strong>QDTE and QQQY track the Nasdaq-100 (QQQ)</strong>, while <strong>XDTE and WDTE track the S&amp;P 500 (SPY)</strong>. Evaluate each pair against its corresponding benchmark rather than treating all four as holding identical equities.

Zero Days to Expiration (<strong>0DTE</strong>) option-income ETFs represent one of the highest-frequency income structures in U.S. equity markets. Rather than writing monthly contracts that lock in multi-week upside caps, funds such as <strong>XDTE</strong>, <strong>WDTE</strong>, <strong>QDTE</strong>, and <strong>QQQY</strong> harvest intraday theta decay every trading day and distribute cash to shareholders **51 times per year** (weekly). Yet paying out `24%–33%` annualized distributions comes with a critical trade-off: **structural net asset value (NAV) erosion**.

Over the 251 synchronized trading days from December 5, 2025 to December 4, 2026, comparing both **Simple Hold** and **Full Ex-Dividend Reinvestment (Reinvest TR)** outcomes against **SPY** (`+7.33%` Reinvest TR) and **QQQ** (`+5.11%` Reinvest TR) exposes how S&P 500 0DTE funds (<strong>XDTE +8.11%</strong>, <strong>WDTE +7.40%</strong>) outperformed while Nasdaq-100 0DTE funds suffered `-22%` to `-27%` principal price declines.

---

## 1. 0DTE ETF Architecture & Fee Comparison

| Ticker (Issuer) | Underlying Index | Expense Ratio / AUM | 0DTE Option Mechanics & Payout Frequency |
| :--- | :--- | :--- | :--- |
| **XDTE** (Roundhill) | S&P 500 | `0.97%` / `~$281M` | Overnight index exposure + daily morning 0DTE OTM call writing (Weekly, 51x) |
| **WDTE** (Defiance) | S&P 500 | `~1.03%` / `~$65M` | Active daily/weekly S&P 500 option-income overlay (Weekly, 51x) |
| **QDTE** (Roundhill) | Nasdaq-100 | `0.96%` / `~$742M` | Overnight Nasdaq-100 exposure + daily morning 0DTE OTM call writing (Weekly, 51x) |
| **QQQY** (Defiance) | Nasdaq-100 | `0.99%` / Lower scale | Active short-term Nasdaq-100 option-income strategy (Weekly, 51x) |
| **SPY / QQQ** (Benchmarks) | S&P 500 / NDX | `0.09%` / `0.20%` | No option overlay (Quarterly cash dividends, 4x) |

---

## 2. 1-Year Empirical Performance (`2025-12-05 ~ 2026-12-04`, 251 Trading Days)

### [Set 1] Simple Hold (Price Return + Unreinvested Weekly Cash Distributions)

![0DTE Ultra-Yield ETFs (XDTE vs WDTE vs QDTE vs QQQY) — Simple Hold](/assets/images/posts/global_group04_0dte_covered_call_comparison_202612.png)

| Ticker | Start ➔ End | Price Return | 1Y Cash Dist. (Count) | Dist. Yield | Simple Hold TR | Hold MDD |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **XDTE** | `$43.61` ➔ `$36.18` | `-17.04%` | `$10.51` (`51x`) | `+24.10%` | **`+7.06%`** | **`-8.04%`** |
| **WDTE** | `$32.40` ➔ `$25.90` | `-20.06%` | `$8.79` (`51x`) | `+27.14%` | **`+7.08%`** | `-8.77%` |
| **QDTE** | `$35.13` ➔ `$25.53` | `-27.33%` | `$11.59` (`51x`) | **`+32.99%`** | **`+5.66%`** | `-12.76%` |
| **QQQY** | `$24.22` ➔ `$18.87` | `-22.09%` | `$6.65` (`51x`) | `+27.47%` | **`+5.38%`** | `-15.07%` |
| **SPY** (Benchmark) | `$685.69` ➔ `$728.08` | **`+6.18%`** | `$7.58` (`4x`) | `+1.11%` | **`+7.29%`** | `-11.35%` |
| **QQQ** (Benchmark) | `$625.48` ➔ `$654.41` | `+4.63%` | `$3.09` (`4x`) | `+0.49%` | **`+5.12%`** | `-19.82%` |

### [Set 2] Full Ex-Dividend Reinvestment (Reinvest TR)

*(Benchmarks `SPY` and `QQQ` are evaluated on an identical ex-dividend reinvestment basis.)*

![0DTE Ultra-Yield ETFs (XDTE vs WDTE vs QDTE vs QQQY) — Full Reinvest TR](/assets/images/posts/global_group04_0dte_covered_call_reinvest_202612.png)

| Ticker | Simple Hold TR | Full Reinvest TR | Reinvestment Spread | Reinvest MDD | Spread vs Benchmark |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **XDTE** | `+7.06%` | **`+8.11%`** | **`+1.04%p`** | **`-10.17%`** | `+0.78%p` vs `SPY` |
| **WDTE** | `+7.08%` | **`+7.40%`** | `+0.32%p` | `-11.35%` | `+0.07%p` vs `SPY` |
| **QDTE** | `+5.66%` | **`+6.15%`** | `+0.48%p` | `-17.57%` | `+1.04%p` vs `QQQ` |
| **QQQY** | `+5.38%` | **`+4.68%`** | `-0.70%p` | `-19.26%` | `-0.43%p` vs `QQQ` |
| **SPY** (Benchmark) | `+7.29%` | **`+7.33%`** | `+0.04%p` | `-11.46%` | S&P 500 Baseline |
| **QQQ** (Benchmark) | `+5.12%` | **`+5.11%`** | `-0.01%p` | `-19.90%` | Nasdaq-100 Baseline |

---

## 3. Structural Findings: The Optical Yield Trap vs. Total Return

1. <strong>Principal Erosion Is Built Into 24%–33% Weekly Payouts</strong>: Every single 0DTE vehicle suffered severe share-price declines (`-17.04%` in `XDTE`, `-20.06%` in `WDTE`, `-22.09%` in `QQQY`, and `-27.33%` in `QDTE`) even though both `SPY` (`+6.18%`) and `QQQ` (`+4.63%`) finished positive in price. When weekly cash distributions exceed net option-plus-overnight gains, distributions functionally return investor capital as NAV declines.
2. <strong>S&P 500 0DTE Stability (XDTE `+8.11%`, WDTE `+7.40%`)</strong>: Because S&P 500 realized volatility remained more contained than Nasdaq-100 volatility, `XDTE` captured `+1.04%p` in positive weekly reinvestment compounding and beat `SPY` (`+7.33%`) by `+0.78%p` with a shallower Hold MDD (`-8.04%` vs `-11.35%`).
3. <strong>Nasdaq-100 0DTE Path Dependency (QDTE vs QQQY)</strong>: `QDTE` (`+6.15%` Reinvest TR) beat `QQQ` (`+5.11%`) by `+1.04%p` thanks to overnight Nasdaq exposure, whereas `QQQY` (`+4.68%`) suffered `-0.70%p` negative reinvestment drag and lagged `QQQ` by `-0.43%p`. Investors must also weigh `0.96%–1.03%` expense ratios against unhedged index exposure.

---


## Related Internal Research

- [[December 2026] Dividend Growth Covered Calls Showdown: KNG vs BALI vs DIVO vs QDVO — Aristocrats vs Tactical Single-Stock Overwrite](/options%20&%20systematic%20income/2026/12/10/us-global_group03-covered-call-options.html)
- [[December 2026] Big Tech M7 & AI Income ETFs Showdown: AIPI vs YMAG vs YMAX vs FEPI — Direct Holdings vs Synthetic Fund-of-Funds](/options%20&%20systematic%20income/2026/12/12/us-global_group05-covered-call-options.html)


## References & Primary Sources
- [SEC EDGAR — Official Fund Prospectuses (`QDTE`, `XDTE`, `QQQY`, `WDTE`, `SPY`, `QQQ`)](https://www.sec.gov/edgar)
- [Yahoo Finance — Historical Close & Weekly Distribution Telemetry](https://finance.yahoo.com)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

