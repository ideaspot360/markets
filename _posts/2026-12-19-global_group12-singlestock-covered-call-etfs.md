---
layout: post
title: "[December 2026] Single-Stock Synthetic Covered Calls: AMDY vs GOOY vs APLY vs MSFO — Weekly Payouts, Volatility Capture & Reverse Compounding"
date: 2026-12-19 09:42:55 +0900
category: "Options & Systematic Income"
tags: [CoveredCalls, AMDY, GOOY, APLY, MSFO, YieldMax, SingleStockETF, MarketContext360]
author: "Market Context 360 Research"
verification_date: "2026-12-15"
fact_check_sources:
  - "https://www.yieldmaxetfs.com (AMDY, GOOY, APLY, MSFO Official Fund Disclosures)"
  - "Yahoo Finance Historical Close & Dividend Ledger (2025-12-15 ~ 2026-12-14)"
description: "251-trading-day evaluation of YieldMax single-stock synthetic covered call ETFs (AMDY, GOOY, APLY, MSFO) against QQQ following their transition to 52x weekly distributions."
image: "/assets/img/posts/global_group12_singlestock_hold_202612_en.png"
---

<div class="notice-box" style="background: rgba(56, 189, 248, 0.12); border-left: 4px solid #38BDF8; padding: 16px 20px; border-radius: 8px; margin-bottom: 24px;">
  <strong>[Benchmark Alignment Notice · Single-Stock Synthetic ETFs vs. Reference Index]</strong><br>
  These four funds track distinct single equities (<strong>AMD, GOOGL, AAPL, MSFT</strong>). <strong><code>QQQ</code> is displayed strictly as a broad tech reference benchmark</strong>, not a 1:1 underlying asset; individual ETF outcomes heavily depend on each underlying stock's idiosyncratic price path.
</div>

YieldMax's single-stock covered call ETFs skip owning the underlying shares altogether: they hold Treasury bills as collateral, build a synthetic long position with FLEX options, and sell short-dated OTM calls on top. Once <code>AMDY</code>, <code>GOOY</code>, <code>APLY</code>, and <code>MSFO</code> moved to a <strong>52-week payout cadence</strong> in 2026, distributions arrived far more often—and path dependency began biting faster too.

Across the 251 trading days from <code>2025-12-15</code> to <code>2026-12-14</code>, the gap between winners and laggards was impossible to ignore: <code>AMDY</code> delivered <code>+70.85%</code> reinvested total return while <code>GOOY</code> finished at <code>-11.36%</code>.

---

## 1. Structural Specifications & Synthetic Mechanics

| Ticker & Fund Name | Issuer | Underlying Equity & Overlay | Expense Ratio | Approx. AUM | Payout Cadence |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **AMDY** (`YieldMax AMD Option Income`) | YieldMax | Synthetic `AMD` Long + Short OTM Calls | ~`1.00%–1.09%` | ~$330M | Weekly (52x) |
| **GOOY** (`YieldMax GOOGL Option Income`) | YieldMax | Synthetic `GOOGL` Long + Short OTM Calls | ~`1.14%` | ~$170M | Weekly (52x) |
| **APLY** (`YieldMax AAPL Option Income`) | YieldMax | Synthetic `AAPL` Long + Short OTM Calls | ~`1.04%–1.06%` | ~$112M | Weekly (52x) |
| **MSFO** (`YieldMax MSFT Option Income`) | YieldMax | Synthetic `MSFT` Long + Short OTM Calls | ~`0.99%–1.03%` | ~$67M | Weekly (52x) |
| <strong style="color: #F59E0B;">QQQ (Reference)</strong> | Invesco | Nasdaq-100 Spot Equity Index | `0.20%` | Core Index | Quarterly |

Because each fund carries a `~1.00%–1.14%` expense ratio and caps upside participation during sharp earnings gaps, net performance hinges on whether implied volatility premia outweigh asymmetric downside beta.

---

## 2. 1-Year Empirical Performance (`2025-12-15` to `2026-12-14`, 251 Trading Days)

### [Set 1] Cash Hold Performance (Price Return + Unreinvested Weekly Distributions)

![Set 1 Single Stock Synthetic Covered Calls 1Y Cash Hold Comparison](/assets/img/posts/global_group12_singlestock_hold_202612_en.png)

* **Measurement Window**: `2025-12-15` to `2026-12-14` (251 trading days, pre-tax USD).
* **Methodology**: Share price return plus cumulative weekly cash distributions paid during the window. [Source: YieldMax Official Disclosures, Yahoo Finance Historical Close & Dividend Ledger]

| Ticker | Start → End Price (USD) | Price Return | Total Distributions (Count / Yield on Start) | Cash Hold Return | Max Drawdown (MDD) | Sharpe Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AMDY** (AMD) | `$37.65` → `$32.26` | `-14.30%` | `$30.6000` (52x / `81.27%`) | `+66.89%` | `-22.72%` | `1.28` |
| **APLY** (AAPL) | `$13.50` → `$11.41` | `-15.44%` | `$3.6440` (52x / `26.99%`) | `+11.55%` | `-10.13%` | `0.68` |
| **GOOY** (GOOGL) | `$14.65` → `$9.02` | `-38.40%` | `$4.8320` (52x / `32.98%`) | `-5.40%` | `-24.00%` | `-0.12` |
| **MSFO** (MSFT) | `$15.32` → `$10.15` | `-33.75%` | `$4.3060` (52x / `28.11%`) | `-5.64%` | `-22.40%` | `-0.09` |
| <strong style="color: #F59E0B;">QQQ (Reference)</strong> | `$610.54` → `$645.43` | `+5.71%` | `$3.0910` (4x / `0.51%`) | `+6.22%` | `-19.82%` | `0.37` |

Semiconductor implied volatility propelled **`AMDY`** to a **`+66.89%`** cash-hold return (`1.28` Sharpe), paying `$30.6000` (`81.27%` on starting value) while limiting share price decay to `-14.30%`. **`APLY`** demonstrated defensive efficiency, posting `+11.55%` with just `-10.13%` MDD compared with `QQQ`'s `+6.22%` (`-19.82%` MDD). Meanwhile, **`GOOY`** (`-38.40%` price) and **`MSFO`** (`-33.75%` price) suffered persistent NAV drawdowns that `28%–33%` option yields could not fully offset.

---

### [Set 2] Full Weekly Dividend Reinvestment (Reinvest TR)

![Set 2 Single Stock Synthetic Covered Calls 1Y Reinvest TR Comparison](/assets/img/posts/global_group12_singlestock_reinvest_202612_en.png)

* **Methodology**: Weekly distributions reinvested into additional shares at each ex-dividend closing price (pre-tax).

| Ticker | Cash Hold Return | Reinvest TR Return | Reinvestment Gap | Reinvest MDD | Annualized Vol | Reinvest Sharpe |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AMDY** (AMD) | `+66.89%` | `+70.85%` | `+3.96%p` | `-35.12%` | `68.71%` | `1.13` |
| **APLY** (AAPL) | `+11.55%` | `+13.93%` | `+2.38%p` | `-11.71%` | `21.57%` | `0.72` |
| **MSFO** (MSFT) | `-5.64%` | `-5.91%` | `-0.27%p` | `-23.65%` | `30.94%` | `-0.05` |
| **GOOY** (GOOGL) | `-5.40%` | `-11.36%` | `-5.96%p` | `-30.90%` | `29.72%` | `-0.26` |
| <strong style="color: #F59E0B;">QQQ (Reference)</strong> | `+6.22%` | `+6.21%` | `-0.01%p` | `-19.90%` | `24.01%` | `0.37` |

Weekly reinvestment amplified divergence across the four names:
- **`AMDY`** gained `+3.96%p` to `+70.85%` TR, though annualized volatility surged to `68.71%` and MDD widened to `-35.12%`.
- **`APLY`** delivered `+13.93%` TR on just `21.57%` annualized volatility (`0.72` Sharpe), outperforming `QQQ` on both return and drawdown metrics.
- **`GOOY`** suffered `-5.96%p` reverse compounding drag (`-11.36%` TR vs. `-5.40%` cash hold) as weekly distributions were repeatedly reinvested into a declining share price.

---

## 3. Institutional Takeaways & Form 1099-DIV ROC Discipline

1. **ROC Tax Deferral vs. Cost-Basis Compression**: YieldMax single-stock ETFs frequently classify `65%–90%+` of weekly payouts as Return of Capital (ROC) in Section 19a-1 notices, which defers immediate tax liability by reducing share cost basis until zero—after which excess distributions are taxed as capital gains.
2. **Idiosyncratic Ruin Risk Control**: Even within megacap tech, `GOOY` (`-11.36%` TR) and `MSFO` (`-5.91%` TR) proved that weekly synthetic buy-writes cannot immunize against sustained single-stock drawdowns. Capping single-ticker position sizing and avoiding automatic DRIP during downtrends remains essential.

---


## Related Internal Research

- [December 2026 Real Assets & China Covered Call Showdown: GLDI vs SLVO vs USOI vs KLIP — ETN Credit Risk & Reverse Compounding Drag](/options%20&%20systematic%20income/2026/12/18/global_group11-commodities-china-covered-call-etns.html)
- [December 2026 Monthly Roundup All 12 US Covered Call Groups (48 ETFs/ETNs) Ranked: Yield, Drawdown & Total Return](/options%20&%20systematic%20income/2026/12/20/global_monthly_summary-202612-us-covered-call-roundup.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
