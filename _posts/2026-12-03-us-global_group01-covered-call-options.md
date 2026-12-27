---
layout: post
title: "[December 2026] S&P 500 Covered Call Flagships Showdown: GPIX vs SPYI vs XYLD vs JEPI — Dynamic Overwrite vs ELN"
date: "2026-12-03 08:20:56 +09:00"
status: PUBLISHED
platform: markets
category: Options & Systematic Income
tags: ["Market Context 360", "S&P 500", "Covered Call", "GPIX", "SPYI", "JEPI", "XYLD", "Options Income"]
slug: us-global_group01-covered-call-options
verification_date: "2026-12-02"
sources: ["J.P. Morgan Asset Management Official Disclosures (jpmorgan.com)", "NEOS Investments Official Fund Filings (neosfunds.com)", "Goldman Sachs Asset Management Official Disclosures (gs.com)", "Global X ETFs Official Fund Filings (globalxetfs.com)", "Yahoo Finance Daily Close & Distribution Telemetry (2025-12-01 ~ 2026-12-01)"]
fact_check_sources: ["https://www.sec.gov/edgar (U.S. SEC EDGAR Official Fund Prospectuses & N-PORT Filings)", "https://www.cboe.com (Cboe Global Markets S&P 500 Option Specifications)", "https://finance.yahoo.com (Market Telemetry & Distribution History)"]
image: "/assets/images/posts/global_group01_sp500_covered_call_comparison_v2.png"
description: "Empirical research and quantitative breakdown: [December 2026] S&P 500 Covered Call Flagships Showdown: GPIX vs SPYI vs XYLD vs JEPI — Dynamic Overwrite vs ELN."
---

> <strong>[Benchmark Alignment Notice · Conditional Match]</strong> While <code>SPYI</code>, <code>GPIX</code>, and <code>XYLD</code> track the S&amp;P 500 equity basket directly, <strong>JEPI holds an actively managed, low-volatility equity portfolio paired with ELNs</strong>. When comparing against <code>SPY</code>, note that <code>JEPI</code>'s divergence stems from both its active stock selection and its option overlay.

Over $68 billion in investor capital now competes inside the four flagship S&amp;P 500 option-income ETFs: <strong>JEPI</strong>, <strong>SPYI</strong>, <strong>GPIX</strong>, and <strong>XYLD</strong>. Every one promises steady monthly income from large-cap volatility, yet they get there through completely different designs—<strong>ELN-linked active stock picking</strong>, <strong>dynamic overwrite ratios</strong>, <strong>Section 1256 SPX index options</strong>, and <strong>100% ATM buy-writes</strong>.

Between December 1, 2025 and December 1, 2026 (252 trading days), <strong>SPY</strong> returned <code>+9.76%</code> simple-hold total return (<code>+8.64%</code> price plus <code>+1.11%</code> dividends) after shaking off an early-spring dip. Putting both <strong>Simple Hold</strong> and <strong>Full Ex-Dividend Reinvestment (Reinvest TR)</strong> side by side makes the structural trade-offs impossible to miss.

---

## 1. Fund Architecture & Structural Specifications

| Metric | GPIX (Goldman Sachs) | SPYI (NEOS) | XYLD (Global X) | JEPI (JPMorgan) |
| :--- | :--- | :--- | :--- | :--- |
| **Ticker** | **GPIX** | **SPYI** | **XYLD** | **JEPI** |
| **AUM (Late 2026)** | ~<code>$6.40B</code> – <code>$6.58B</code> | ~<code>$12.3B</code> – <code>$12.6B</code> | ~<code>$3.19B</code> – <code>$3.35B</code> | ~<code>$45.5B</code> – <code>$46.2B</code> |
| **Expense Ratio** | **0.29%** (net) | **0.68%** | **0.60%** | **0.35%** |
| **Underlying Equity** | S&P 500 Full Replication | S&P 500 Full Replication | S&P 500 Full Replication | Defensive Low-Vol Active Selection |
| **Option Mechanism** | Dynamic FLEX/Index Calls<br>(25%–75% Overwrite) | Dynamic OTM SPX Calls<br>(Section 1256) | Mechanical 100% ATM<br>Monthly Buy-Write | OTM Call Exposure via<br>Up to 20% ELNs |
| **Payout Frequency** | Monthly | Monthly | Monthly | Monthly |

The structural divide explains most performance dispersion:
* **GPIX** pairs full S&P 500 equity replication with a **dynamic overwrite band (25% to 75%)** at a `0.29%` net expense ratio, allowing greater upside participation during steady rallies.
* **SPYI** utilizes **Section 1256 SPX index options** (60% long-term / 40% short-term capital gains treatment under U.S. tax rules) and actively manages OTM call ladders to target roughly 12% annualized distributions while preserving tax efficiency via Return of Capital (ROC) accounting where applicable.
* **XYLD** mechanically writes **100% at-the-money (ATM) S&P 500 calls** each month, sacrificing upside above the strike in exchange for higher upfront option premium.
* **JEPI** deliberately diverges from the S&P 500 index weights by holding a **defensive, lower-beta active equity basket** paired with **Equity-Linked Notes (ELNs)** carrying OTM call exposure, trading bull-market beta for lower drawdown sensitivity.

---

## 2. 1-Year Empirical Performance Analysis (Hold vs Reinvest TR)

All metrics below are computed across 252 synchronized trading days (`2025-12-01 ~ 2026-12-01`) using unadjusted close prices and actual ex-dividend cash distributions on a pre-tax basis.

### [Set 1] Simple Hold Total Return (Price Change + Cash Distributions)

![S&P 500 Covered Call Flagships 1Y Simple Hold Total Return](/assets/images/posts/global_group01_sp500_covered_call_comparison_v2.png)

| Rank | Ticker (Issuer) | 1Y Price<br>Return | 1Y Cumulative<br>Distributions (Count) | Yield on<br>Initial Cost | Simple Hold<br>Total Return | Max Drawdown<br>(MDD) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **GPIX (Goldman Sachs)** | `+1.76%` | `$4.23` (11x) | +8.07% | **`+9.83%`** | `-9.54%` |
| **2** | **SPYI (NEOS)** | `-2.62%` | `$6.32` (12x) | **+12.04%** | **`+9.42%`** | `-8.85%` |
| **3** | **XYLD (Global X)** | `-2.98%` | `$4.22` (12x) | +10.46% | **`+7.48%`** | `-8.32%` |
| **4** | **JEPI (JPMorgan)** | `-0.73%` | `$4.19` (11x) | +7.33% | **`+6.60%`** | **`-6.56%`** |
| **Bench** | <strong style="color: #F59E0B;">SPY (SPDR S&P 500)</strong> | <strong style="color: #F59E0B;">`+8.64%`</strong> | <strong style="color: #F59E0B;">`$7.58` (4x)</strong> | <strong style="color: #F59E0B;">+1.11%</strong> | <strong style="color: #F59E0B;">`+9.76%`</strong> | <strong style="color: #F59E0B;">`-11.35%`</strong> |

Under Simple Hold, **GPIX (`+9.83%`)** edged out even the unhedged benchmark **SPY (`+9.76%`)** by `+0.07%p` while experiencing a shallower maximum drawdown (`-9.54%` vs `-11.35%`). **SPYI (`+9.42%`)** trailed SPY by just `-0.34%p` despite paying out a `12.04%` cash yield on initial cost. Meanwhile, **JEPI (`+6.60%`)** lagged in total return during the mid-year mega-cap tech rebound due to its defensive equity tilt, yet delivered the **tightest drawdown protection (`-6.56%`)** of all five tickers.

---

### [Set 2] Full Reinvestment Total Return (100% Ex-Dividend Close Compounding)

![S&P 500 Covered Call Flagships 1Y Full Reinvestment Total Return](/assets/images/posts/global_group01_sp500_reinvest_comparison_v2.png)

| Rank | Ticker (Issuer) | Simple Hold<br>Total Return | Full Reinvest<br>Total Return | Reinvestment<br>Spread | Reinvest<br>MDD |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **GPIX (Goldman Sachs)** | `+9.83%` | **`+10.01%`** | `+0.18%p` | `-10.24%` |
| **2** | **SPYI (NEOS)** | `+9.42%` | **`+9.80%`** | **`+0.38%p`** | `-9.85%` |
| **3** | **XYLD (Global X)** | `+7.48%` | **`+7.67%`** | `+0.19%p` | `-9.08%` |
| **4** | **JEPI (JPMorgan)** | `+6.60%` | **`+6.82%`** | `+0.22%p` | **`-6.93%`** |
| **Bench** | <strong style="color: #F59E0B;">SPY (SPDR S&P 500)</strong> | <strong style="color: #F59E0B;">`+9.76%`</strong> | <strong style="color: #F59E0B;">`+9.81%`</strong> | <strong style="color: #F59E0B;">`+0.06%p`</strong> | <strong style="color: #F59E0B;">`-11.46%`</strong> |

Because the S&P 500 experienced a positive net upward trend over the 252-day window, reinvesting monthly distributions at ex-dividend closes generated a **positive compounding spread** across every fund (`+0.18%p` to `+0.38%p`). Notably, **SPYI (`+9.80%`)** essentially matched **SPY (`+9.81%`)** on a full-reinvestment basis thanks to its `+0.38%p` compounding lift from high monthly payouts (`12.04%`), while **GPIX (`+10.01%`)** outperformed SPY by `+0.20%p`.

---

## 3. Regime Mechanics & Structural Trade-Offs

1. **Dynamic Overwrite vs Mechanical 100% ATM**: During the April–October 2026 recovery rally, **GPIX** and **SPYI** retained substantial upside beta by adjusting overwrite coverage or setting OTM call strikes, whereas **XYLD** suffered strike capping on 100% of its portfolio (`-2.98%` price erosion despite SPY rising `+8.64%`).
2. **Low-Beta Active Stock Selection vs Index Beta**: **JEPI** outperformed every peer on downside protection over the full-year drawdown cycle (`-6.56%` MDD vs SPY `-11.35%`) because its defensive equity sleeve cushioned market selloffs, though that same defensive tilt capped its participation when growth equities led rebounds.
3. **Positive vs Reverse Compounding**: Unlike down-trending markets where reinvesting high distributions amplifies drawdowns, an upward-sloping equity regime rewards distribution reinvestment (`+0.38%p` for SPYI), provided investors account for dividend withholding or ordinary-income vs Section 1256 tax drag in taxable accounts.
4. **Inherent Option Overlay Risks**: Covered call ETFs remain exposed to equity downside—option premiums only partially buffer losses—and sacrifice extreme right-tail upside (`Capped Upside`) above written call strikes.

---


## Related Internal Research

- [November 2026 Dividend Growth Meets Covered Calls: DIVO vs KNG vs BALI vs QDVO — Capital Preservation vs Maximum Yield](/options%20&%20systematic%20income/2026/11/23/us-global_group03-covered-call-options.html)
- [December 2026 Nasdaq-100 Covered Call Titans Showdown: QYLD vs GPIQ vs QQQI vs JEPQ — 100% ATM vs Dynamic Overwrite vs ELN](/options%20&%20systematic%20income/2026/12/04/us-global_group02-covered-call-options.html)


## References & Official Data Sources

> Sources: SEC EDGAR Fund Filings, Cboe Options Specifications, JPMorgan, NEOS, Goldman Sachs, Global X, and Yahoo Finance (As of 2026-12-02)

* [SEC EDGAR Database](https://www.sec.gov/edgar): Official N-PORT holdings and prospectus fee schedules
* [Cboe Global Markets](https://www.cboe.com): SPX & BuyWrite option contract specifications
* [Yahoo Finance Market Telemetry](https://finance.yahoo.com): 252-day synchronized daily closes and distribution records

---

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

