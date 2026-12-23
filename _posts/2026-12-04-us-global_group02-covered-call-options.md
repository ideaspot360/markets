---
layout: post
title: "[December 2026] Nasdaq-100 Covered Call Titans Showdown: QYLD vs GPIQ vs QQQI vs JEPQ — 100% ATM vs Dynamic Overwrite vs ELN"
date: "2026-12-04 19:23:01 +09:00"
status: RESERVED
platform: markets
category: Options & Systematic Income
tags: ["Market Context 360", "Nasdaq 100", "Covered Call", "JEPQ", "QQQI", "GPIQ", "QYLD", "Options Income"]
slug: us-global_group02-covered-call-options
verification_date: "2026-12-03"
sources: ["J.P. Morgan Asset Management Official Disclosures (jpmorgan.com)", "NEOS Investments Official Fund Filings (neosfunds.com)", "Goldman Sachs Asset Management Official Disclosures (gs.com)", "Global X ETFs Official Fund Filings (globalxetfs.com)", "Yahoo Finance Daily Close & Distribution Telemetry (2025-12-02 ~ 2026-12-02)"]
fact_check_sources: ["https://www.sec.gov/edgar (U.S. SEC EDGAR Official Fund Prospectuses & N-PORT Filings)", "https://www.cboe.com (Cboe Global Markets NDX Option Specifications)", "https://finance.yahoo.com (Market Telemetry & Distribution History)"]
image: "/assets/images/posts/global_group02_nasdaq100_covered_call_comparison_v2.png"
description: "As of December 2026, U.S.-listed Nasdaq-100 option-income ETFs represent roughly 70 billion in combined assets under management across their four flagship..."
---

> <strong>[Benchmark Alignment Notice · Conditional Match]</strong> <code>QQQI</code>, <code>GPIQ</code>, and <code>QYLD</code> track the Nasdaq-100 directly, whereas <strong>JEPQ utilizes an actively selected Nasdaq-100 equity sleeve combined with ELNs</strong>. Readers should view <code>QQQ</code> as the common benchmark while accounting for <code>JEPQ</code>'s active weighting differences.

As of December 2026, U.S.-listed Nasdaq-100 option-income ETFs represent roughly $70 billion in combined assets under management across their four flagship vehicles: **JEPQ**, **QQQI**, **GPIQ**, and **QYLD**. While all four harvest elevated tech-sector implied volatility to distribute monthly income, their mechanics diverge across **ELN-linked active equity baskets**, **Section 1256 NDX index options**, **dynamic 25%–75% overwrite bands**, and **mechanical 100% at-the-money (ATM) buy-writes**.

Over the 252-trading-day window from December 2, 2025 to December 2, 2026, the Nasdaq-100 benchmark (**QQQ**) experienced a sharp mid-year rally (+22% peak) followed by an autumn pullback, finishing with a `+7.61%` simple-hold total return (`+7.12%` price gain plus `+0.50%` cash dividends). Measuring both **Simple Hold** and **Full Ex-Dividend Reinvestment (Reinvest TR)** outcomes reveals how each option-overlay engine navigated a volatile, mean-reverting tech tape.

---

## 1. Fund Architecture & Structural Specifications

| Metric | QYLD (Global X) | GPIQ (Goldman Sachs) | QQQI (NEOS) | JEPQ (JPMorgan) |
| :--- | :--- | :--- | :--- | :--- |
| **Ticker** | **QYLD** | **GPIQ** | **QQQI** | **JEPQ** |
| **AUM (Late 2026)** | ~$7.52B | ~$6.41B – $6.49B | ~$14.2B – $14.9B | ~$41.4B |
| **Expense Ratio** | **0.60%** | **0.29%** (net) | **0.68%** | **0.35%** |
| **Underlying Equity** | Nasdaq-100 Full Replication | Nasdaq-100 Full Replication | Nasdaq-100 Full Replication | Active Nasdaq-100 Selection |
| **Option Mechanism** | Mechanical 100% ATM<br>Monthly NDX Buy-Write | Dynamic FLEX/Index Calls<br>(25%–75% Overwrite) | Dynamic OTM NDX Calls<br>(Section 1256) | OTM Call Exposure via<br>Up to 20% ELNs |
| **Payout Frequency** | Monthly | Monthly | Monthly | Monthly |

---

## 2. 1-Year Empirical Performance Analysis (Hold vs Reinvest TR)

All metrics below are computed across 252 synchronized trading days (`2025-12-02 ~ 2026-12-02`) using unadjusted close prices and actual ex-dividend cash distributions on a pre-tax basis.

### [Set 1] Simple Hold Total Return (Price Change + Cash Distributions)

![Nasdaq-100 Covered Call Titans 1Y Simple Hold Total Return](/assets/images/posts/global_group02_nasdaq100_covered_call_comparison_v2.png)

| Rank | Ticker (Issuer) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Yield on<br>Initial Cost | Simple Hold<br>Total Return | Max Drawdown<br>(MDD) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **QYLD (Global X)** | `-4.46%` | `$2.13` (12x) | +12.17% | **`+7.71%`** | **`-12.65%`** |
| **2** | **GPIQ (Goldman Sachs)** | `-2.66%` | `$5.30` (11x) | +9.98% | **`+7.33%`** | `-16.35%` |
| **3** | **QQQI (NEOS)** | `-8.90%` | `$7.58` (12x) | **+13.89%** | **`+4.99%`** | `-15.65%` |
| **4** | **JEPQ (JPMorgan)** | `-6.74%` | `$6.40` (11x) | +10.94% | **`+4.20%`** | `-14.73%` |
| **Bench** | <strong style="color: #F59E0B;">QQQ (Invesco QQQ)</strong> | <strong style="color: #F59E0B;">`+7.12%`</strong> | <strong style="color: #F59E0B;">`$3.09` (4x)</strong> | <strong style="color: #F59E0B;">+0.50%</strong> | <strong style="color: #F59E0B;">`+7.61%`</strong> | <strong style="color: #F59E0B;">`-19.82%`</strong> |

In a regime where QQQ surrendered roughly two-thirds of its mid-year gains during Q4, **QYLD (`+7.71%`)** finished slightly ahead of **QQQ (`+7.61%`)** by `+0.10%p` while cutting maximum drawdown from `-19.82%` to **`-12.65%`**. Because QQQ's autumn pullback erased sharp breakout gains, mechanical 100% ATM call premiums provided a substantial buffer. **GPIQ (`+7.33%`)** preserved the highest share-price stability (`-2.66%`) among the four funds and trailed QQQ by just `-0.28%p`.

---

### [Set 2] Full Reinvestment Total Return (100% Ex-Dividend Close Compounding)

![Nasdaq-100 Covered Call Titans 1Y Full Reinvestment Total Return](/assets/images/posts/global_group02_nasdaq100_reinvest_comparison_v2.png)

| Rank | Ticker (Issuer) | Simple Hold<br>Total Return | Full Reinvest<br>Total Return | Reinvestment<br>Spread | Reinvest<br>MDD |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **QYLD (Global X)** | `+7.71%` | **`+7.69%`** | `-0.02%p` | **`-13.98%`** |
| **2** | **GPIQ (Goldman Sachs)** | `+7.33%` | **`+7.20%`** | `-0.13%p` | `-17.77%` |
| **3** | **QQQI (NEOS)** | `+4.99%` | **`+4.89%`** | `-0.10%p` | `-17.64%` |
| **4** | **JEPQ (JPMorgan)** | `+4.20%` | **`+3.96%`** | `-0.24%p` | `-16.23%` |
| **Bench** | <strong style="color: #F59E0B;">QQQ (Invesco QQQ)</strong> | <strong style="color: #F59E0B;">`+7.61%`</strong> | <strong style="color: #F59E0B;">`+7.61%`</strong> | <strong style="color: #F59E0B;">`0.00%p`</strong> | <strong style="color: #F59E0B;">`-19.90%`</strong> |

Under 100% ex-dividend reinvestment, all four covered call ETFs posted a minor negative spread (`-0.02%p` to `-0.24%p`) relative to Simple Hold because distributions reinvested during the June–October highs faced the November pullback, whereas **QQQ** was unchanged (`+7.61%`).

---

## 3. Regime Mechanics & Risk Considerations

1. **Why 100% ATM (`QYLD`) Thrived in a Round-Trip Tech Year**: Unlike runaway bull markets where 100% ATM buy-writes severely underperform, a volatile round-trip trajectory rewards front-loaded ATM option premiums (`+12.17%`) and lowers drawdown (`-12.65%` vs QQQ `-19.82%`).
2. **Dynamic Overwrite (`GPIQ`) vs High-Distribution OTM (`QQQI`)**: **GPIQ** balanced `9.98%` cash distributions with minimal price erosion (`-2.66%`) at `0.29%` net fees, while **QQQI** delivered the highest cash yield (`+13.89%`) alongside Section 1256 tax efficiency (60/40 long/short-term split) at the cost of `-8.90%` price erosion.
3. **Structural Option Constraints**: All covered call strategies retain downside equity exposure beyond collected premiums and face upside capping (`Capped Upside`) if Nasdaq-100 breaks out in a sustained vertical rally.

---


## Related Internal Research

- [[December 2026] S&P 500 Covered Call Flagships Showdown: GPIX vs SPYI vs XYLD vs JEPI — Dynamic Overwrite vs ELN](/options%20&%20systematic%20income/2026/12/03/us-global_group01-covered-call-options.html)
- [[December 2026] Dividend Growth Covered Calls Showdown: KNG vs BALI vs DIVO vs QDVO — Aristocrats vs Tactical Single-Stock Overwrite](/options%20&%20systematic%20income/2026/12/10/us-global_group03-covered-call-options.html)


## References & Official Data Sources

> Sources: SEC EDGAR Fund Filings, Cboe Options Specifications, JPMorgan, NEOS, Goldman Sachs, Global X, and Yahoo Finance (As of 2026-12-03)

* [SEC EDGAR Database](https://www.sec.gov/edgar): Official N-PORT holdings and prospectus fee schedules
* [Cboe Global Markets](https://www.cboe.com): NDX & BuyWrite option contract specifications
* [Yahoo Finance Market Telemetry](https://finance.yahoo.com): 252-day synchronized daily closes and distribution records

---

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

