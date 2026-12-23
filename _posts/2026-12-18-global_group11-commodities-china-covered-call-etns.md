---
layout: post
title: "[December 2026] Real Assets & China Covered Call Showdown: GLDI vs SLVO vs USOI vs KLIP — ETN Credit Risk & Reverse Compounding Drag"
date: 2026-12-18 09:28:35 +0900
category: "Options & Systematic Income"
tags: [CoveredCalls, GLDI, SLVO, USOI, KLIP, CommodityETN, ReverseCompounding, MarketContext360]
author: "Market Context 360 Research"
verification_date: "2026-12-15"
fact_check_sources:
  - "https://www.ubs.com/etracs (UBS ETRACS GLDI, SLVO, USOI Disclosures)"
  - "https://kraneshares.com/klip/ (KraneShares KLIP Fact Sheet)"
  - "Yahoo Finance Historical Close & Dividend Ledger (2025-12-15 ~ 2026-12-14)"
description: "251-trading-day empirical study of GLDI, SLVO, USOI, and KLIP vs. GLD, analyzing UBS ETN credit structure, oil volatility capture (+43.45% TR), and silver's -12.29%p reverse compounding drag."
image: "/assets/img/posts/global_group11_commodities_hold_202612_en.png"
---

<div class="notice-box" style="background: rgba(56, 189, 248, 0.12); border-left: 4px solid #38BDF8; padding: 16px 20px; border-radius: 8px; margin-bottom: 24px;">
  <strong>[Benchmark Alignment Notice · Cross-Asset &amp; Alternative Roundup]</strong><br>
  This roundup groups four unrelated asset classes—<strong>Gold (<code>GLDI</code>), Silver (<code>SLVO</code>), Crude Oil (<code>USOI</code>), and China Internet (<code>KLIP</code>)</strong>. <code>GLD</code> appears strictly as a commodity reference marker; the goal is to compare volatility-harvesting mechanics across non-equity and alternative sleeves rather than 1:1 benchmark tracking.
</div>

Monetizing implied volatility on non-yielding physical commodities and high-beta offshore equities represents one of the highest-yielding corners of the listed option-income market. Unlike standard equity buy-write ETFs, however, the three commodity products in this cohort—`GLDI`, `SLVO`, and `USOI`—are structured as **UBS ETRACS Exchange-Traded Notes (ETNs)** rather than 1940-Act ETFs, introducing issuer credit exposure alongside severe path-dependent NAV erosion when underlying volatility turns negative.

Across the trailing 251 trading days (`2025-12-15` to `2026-12-14`), this cohort produced one of the sharpest performance divergences in our 2026 coverage universe: a `+43.45%` reinvested total return in `USOI` contrasted with a `-22.72%` reinvested loss in `SLVO`.

---

## 1. Vehicle Architecture & Structural Risk Matrix

| Ticker & Vehicle Name | Issuer | Legal Structure & Overlay | Expense Ratio | Approx. AUM | Credit / Roll Risk |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **GLDI** (`UBS ETRACS Gold Shares Covered Call`) | UBS | **ETN** · `GLD` + OTM Call Selling | `0.65%` | ~$158M | UBS Senior Unsecured |
| **SLVO** (`UBS ETRACS Silver Shares Covered Call`) | UBS | **ETN** · `SLV` + OTM Call Selling | `0.65%` | ~$290M | UBS Senior Unsecured |
| **USOI** (`UBS ETRACS Crude Oil Shares Covered Call`) | UBS | **ETN** · `USO` + OTM Call Selling | `0.85%` | ~$286M | UBS Senior Unsecured + Contango |
| **KLIP** (`KraneShares KWEB Covered Call`) | KraneShares | **ETF** · `KWEB` + ATM/OTM Calls | `0.94%` | ~$70M | China Tech Regulatory/Beta |
| <strong style="color: #F59E0B;">GLD (Reference Benchmark)</strong> | State Street | **ETF** · Physical Gold Bullion | `0.40%` | Core Gold | None (Unhedged Spot) |

Crucially, **ETNs hold no segregated underlying asset pool**; holders are unsecured creditors of UBS AG and face early redemption/acceleration clauses if volatility or NAV drops breach note covenants. Meanwhile, `USOI` carries additional futures-roll (contango) exposure via `USO`, and `KLIP` charges a `0.94%` expense ratio to harvest China internet implied volatility.

---

## 2. 1-Year Empirical Performance (`2025-12-15` to `2026-12-14`, 251 Trading Days)

### [Set 1] Cash Hold Performance (Price Return + Unreinvested Distributions)

![Set 1 Commodities and China Covered Call ETNs ETF 1Y Cash Hold Comparison](/assets/img/posts/global_group11_commodities_hold_202612_en.png)

* **Measurement Window**: `2025-12-15` to `2026-12-14` (251 trading days, pre-tax USD).
* **Methodology**: Share price return plus cumulative cash distributions paid during the window. [Source: UBS ETRACS & KraneShares Official Disclosures, Yahoo Finance Historical Close & Dividend Ledger]

| Ticker | Start → End Price (USD) | Price Return | Total Distributions (Count / Yield on Start) | Cash Hold Return | Max Drawdown (MDD) | Sharpe Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **USOI** (Crude Oil) | `$47.17` → `$38.83` | `-17.68%` | `$27.6220` (12x / `58.56%`) | `+40.88%` | `-18.78%` | `1.78` |
| **GLDI** (Gold) | `$176.29` → `$124.17` | `-29.56%` | `$38.0150` (12x / `21.56%`) | `-8.00%` | `-20.20%` | `-0.38` |
| **SLVO** (Silver) | `$100.72` → `$45.10` | `-55.22%` | `$45.1240` (12x / `44.80%`) | `-10.42%` | `-25.55%` | `-0.23` |
| **KLIP** (China Tech) | `$30.56` → `$20.01` | `-34.51%` | `$6.0720` (12x / `19.87%`) | `-14.64%` | `-23.34%` | `-0.97` |
| <strong style="color: #F59E0B;">GLD (Reference)</strong> | `$395.80` → `$336.24` | `-15.05%` | `$0.0000` (0x / `0.00%`) | `-15.05%` | `-34.89%` | `-0.39` |

Despite a `-17.68%` spot price decline, **`USOI`** paid `$27.6220` per note (`58.56%` on starting value) across 12 monthly distributions, generating a **`+40.88%`** cash-hold return with a `1.78` Sharpe Ratio. During the same period, **`GLDI`** cushioned a `-15.05%` pullback in `GLD` down to `-8.00%` (`MDD -20.20%` vs. `GLD -34.89%`). By contrast, **`SLVO`** suffered a **`-55.22%`** NAV collapse (`$100.72` to `$45.10`), so even `$45.1240` in distributions (`44.80%`) left cash-hold investors at `-10.42%`.

---

### [Set 2] Full Dividend Reinvestment Performance (Reinvest TR)

![Set 2 Commodities and China Covered Call ETNs ETF 1Y Reinvest TR Comparison](/assets/img/posts/global_group11_commodities_reinvest_202612_en.png)

* **Methodology**: Monthly distributions reinvested into additional notes/shares at the ex-dividend closing price (pre-tax).

| Ticker | Cash Hold Return | Reinvest TR Return | Reinvestment Gap | Reinvest MDD | Annualized Vol | Reinvest Sharpe |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **USOI** (Crude Oil) | `+40.88%` | `+43.45%` | `+2.57%p` | `-23.36%` | `25.61%` | `1.55` |
| **GLDI** (Gold) | `-8.00%` | `-10.31%` | `-2.31%p` | `-23.54%` | `20.72%` | `-0.43` |
| **KLIP** (China Tech) | `-14.64%` | `-16.56%` | `-1.92%p` | `-26.16%` | `17.34%` | `-0.97` |
| **SLVO** (Silver) | `-10.42%` | `-22.72%` | `-12.29%p` | `-38.72%` | `40.02%` | `-0.45` |
| <strong style="color: #F59E0B;">GLD (Reference)</strong> | `-15.05%` | `-15.05%` | `+0.00%p` | `-34.89%` | `30.18%` | `-0.39` |

Reinvesting ultra-high distributions into a falling NAV proved catastrophic for silver:
- **`SLVO` Reverse Compounding Drag (`-12.29%p`)**: Compounding `44.80%` cash payouts back into a note falling `-55.22%` amplified total-return losses from `-10.42%` to **`-22.72%`**, pushing annualized volatility to `40.02%` and MDD to `-38.72%`.
- **`USOI` Positive Compounding (`+2.57%p`)**: Because crude oil recovered strongly through mid-2026 before stabilizing, reinvesting monthly premia lifted `USOI` to **`+43.45%`** TR.

---

## 3. Institutional Takeaways & Tax Efficiency Warning

1. **Ordinary Income Tax Drag on ETN Coupon Payments**: In U.S. taxable accounts, ETN covered-call distributions (`GLDI`, `SLVO`, `USOI`) are generally taxed as **ordinary income** rather than qualified dividends or Return of Capital. When `SLVO` delivers `-10.42%` pre-tax cash-hold loss alongside `44.80%` taxable yield, after-tax wealth destruction compounds rapidly.
2. **Never Auto-Reinvest Commodity Covered-Call ETNs in Downtrends**: Harvesting `GLDI`/`USOI`/`SLVO` cash flows outside the note—rather than auto-DRIPing into a decaying NAV—mitigates reverse compounding drag (`-12.29%p` in `SLVO`, `-2.31%p` in `GLDI`).

---


## Related Internal Research

- [[December 2026] 50% Growth vs. Daily Overwrite Covered Calls: ISPY vs QYLG vs XYLG vs DJIA — Dec 30 Distribution Distortion & Risk-Adjusted Total Return](/options%20&%20systematic%20income/2026/12/17/global_group10-us-50pct-growth-daily-overwrite-etfs.html)
- [[December 2026] Single-Stock Synthetic Covered Calls: AMDY vs GOOY vs APLY vs MSFO — Weekly Payouts, Volatility Capture & Reverse Compounding](/options%20&%20systematic%20income/2026/12/19/global_group12-singlestock-covered-call-etfs.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
