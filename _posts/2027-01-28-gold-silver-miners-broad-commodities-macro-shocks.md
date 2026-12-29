---
layout: post
title: "Gold, Silver, Miners & Broad Commodities: The Dollar-Shock Divide, Miner Leverage, and Real-Asset Reversal"
date: 2027-01-28 09:47:19 +0900
category: "Macro Intelligence"
tags: ["macro", "gold", "silver", "commodities", "dollar", "yield", "GLD", "SLV", "GDX", "DBC", "PDBC"]
author: "Market Context 360 Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/SLV/"
  - "https://finance.yahoo.com/quote/GDX/"
  - "https://finance.yahoo.com/quote/DBC/"
  - "https://finance.yahoo.com/quote/PDBC/"
  - "https://finance.yahoo.com/quote/UUP/"
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
description: "An empirical 3-year macro study comparing gold (GLD), silver (SLV), gold miners (GDX), and broad commodities (DBC, PDBC) against the U.S. dollar (UUP), S&P 500 (SPY), and 10-year Treasury yield (^TNX)."
image: "/assets/img/posts/macro_real_assets_gold_silver_ratios.png"
---

Investors routinely bundle gold (`GLD`), silver (`SLV`), gold miners (`GDX`), and broad commodity baskets (`DBC`, `PDBC`) under a single label: "<strong>inflation hedges.</strong>" Yet across the three years from December 28, 2023 through December 29, 2026 (`753` trading days; `^TNX` rising from `3.85%` to `5.06%`), those sleeves fractured into two completely different macro regimes.

Over the trailing 12 months (`2025-12-29` to `2026-12-29`), broad commodities surged—`PDBC` gained <strong><code>+26.66%</code></strong> and `DBC` gained <strong><code>+22.47%</code></strong>—even as silver collapsed <strong><code>-47.86%</code></strong>, gold fell <strong><code>-22.20%</code></strong>, and gold miners slid <strong><code>-16.70%</code></strong>. Worse, on the ten sharpest daily U.S. dollar (`UUP`) spikes (average `+1.15%`), `SLV` plunged <strong><code>-5.93%</code></strong> and `GDX` dropped <strong><code>-5.13%</code></strong>, whereas broad commodities dipped only <strong><code>-0.56%</code></strong> to <strong><code>-0.57%</code></strong>.

> Source: Dividend-adjusted daily total-return closes for seven ETFs and the CBOE 10-year Treasury yield (`^TNX`) pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-29` (`753` trading days; `752` daily returns). Trailing 1-year window spans `2025-12-29` through `2026-12-29` (`252` return days). Sharpe ratios use a `4.0%` annual risk-free reference rate.

---

## 1. Precious Metals vs. Broad Commodities: Two Distinct Transmission Channels

Why do monetary metals and diversified commodity futures diverge so violently when yields or the dollar move?

- <strong>Monetary metals and miners (<code>GLD</code>, <code>SLV</code>, <code>GDX</code>)</strong> provide zero or minimal income yield (`GLD` and `SLV` carry zero coupon; `GDX` adds dividend-paying equity operating leverage) and trade heavily as inverse dollar-liquidity assets. Their daily return sensitivity to `UUP` is deeply negative (`β_UUP = -1.35` to `-2.66`), and their sensitivity to rising 10-year yields (`^TNX`) is negative (`β_10bp = -0.328%` to `-0.836%`).
- <strong>Broad commodity baskets (<code>DBC</code>, <code>PDBC</code>)</strong> hold rolling energy, industrial metals, and agriculture futures collateralized by short-term Treasury bills. When inflation expectations lift both energy prices and nominal bond yields, diversified commodities tend to exhibit **positive** rate beta (`β_10bp > 0`) and muted dollar sensitivity.

To quantify miner operating leverage and silver's relative cycle swing, we track two adjusted ETF price ratios across the full sample:

$$\text{Relative Ratio}_t = \frac{P_{A,t}}{P_{B,t}} \qquad \left(\text{GLD}/\text{SLV},\ \text{GDX}/\text{GLD}\right)$$

---

## 2. Three-Year Real-Asset Performance, Volatility & Factor Betas

![Gold, Silver, Miners and Broad Commodities: Cycle and Leverage](/assets/img/posts/macro_real_assets_gold_silver_ratios.png)

Despite posting nearly identical three-year cumulative total returns, `GLD` (`+69.34%`) and `SLV` (`+68.62%`) subjected holders to wildly different paths—with `SLV` peaking above `+380%` in early 2026 before surrendering most of those gains in a <strong><code>-65.11%</code></strong> drawdown:

| Ticker (Asset Class) | 3Y Total Return | 3Y CAGR | 3Y Ann. Vol | 3Y Sharpe | 3Y MDD | 1Y Total Return | β (SPY) | <strong>β (UUP)</strong> | <strong>β per +10bp ^TNX</strong> | Corr. (Δ10Y) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **GLD** (Gold) | `+69.34%` | `+19.31%` | `22.48%` | `0.68` | `-34.89%` | `-22.20%` | `+0.32` | `-1.35` | `-0.437%` | `-0.16` |
| **SLV** (Silver) | `+68.62%` | `+19.14%` | <strong><code>44.47%</code></strong> | `0.34` | <strong><code>-65.11%</code></strong> | <strong><code>-47.86%</code></strong> | `+0.89` | `-2.11` | `-0.328%` | `-0.06` |
| **GDX** (Gold Miners) | <strong><code>+148.63%</code></strong> | `+35.69%` | `41.56%` | `0.76` | `-40.95%` | `-16.70%` | <strong><code>+0.91</code></strong> | <strong><code>-2.66</code></strong> | <strong><code>-0.836%</code></strong> | `-0.17` |
| **DBC** (Broad Comm.) | `+36.60%` | `+11.02%` | `17.32%` | `0.41` | `-18.48%` | `+22.47%` | <strong><code>+0.09</code></strong> | `+0.07` | `+0.557%` | `+0.26` |
| **PDBC** (Opt-Yld Comm.) | `+38.16%` | `+11.44%` | `17.18%` | `0.43` | <strong><code>-16.82%</code></strong> | <strong><code>+26.66%</code></strong> | `+0.10` | `+0.02` | <strong><code>+0.568%</code></strong> | <strong><code>+0.27</code></strong> |
| **UUP** (U.S. Dollar) | `+19.59%` | `+6.18%` | <strong><code>6.64%</code></strong> | `0.33` | <strong><code>-10.05%</code></strong> | `+10.94%` | `-0.03` | `+1.00` | `+0.303%` | <strong><code>+0.38</code></strong> |
| **SPY** (S&P 500) | `+60.03%` | `+17.07%` | `16.20%` | <strong><code>0.81</code></strong> | `-18.76%` | `+7.84%` | `+1.00` | `-0.15` | `+0.072%` | `+0.04` |

*Table notes: Unadjusted start-to-end reference prices: `GLD` <code>$191.47</code> to <code>$324.24</code>, `SLV` <code>$21.99</code> to <code>$37.08</code>, `GDX` <code>$31.17</code> to <code>$75.25</code>, `DBC` <code>$22.16</code> to <code>$27.80</code>, `PDBC` <code>$13.39</code> to <code>$10.54</code> (total return `+38.16%` includes large cash distributions from futures collateral interest and realized gains), `UUP` <code>$27.04</code> to <code>$29.92</code>, and `SPY` <code>$476.69</code> to <code>$736.27</code>.*

Key structural ratio readings from the right panel of Chart 1:

- <strong><code>GLD / SLV</code> round-tripped violently</strong>: Started at `8.78`, peaked at `10.59` in spring 2025, plunged to `4.68` during silver's parabolic blow-off in early 2026, and snapped all the way back to `8.74`—leaving silver investors with double the volatility of gold (`44.47%` vs. `22.48%`) for zero incremental 3-year total return.
- <strong><code>GDX / GLD</code> captured textbook operating leverage</strong>: Expanded from `0.158` to `0.232` (range `0.133` to `0.245`), a <strong><code>+47.35%</code></strong> relative outperformance over bullion, while lifting `SPY` equity beta to `0.91` (`GLD` was only `0.32`).

---

## 3. Macro Shock Test: Dollar Surges vs. Yield Spikes

![Real-Asset Reversal and Dollar / Yield-Shock Sensitivity](/assets/img/posts/macro_real_assets_shocks_reversal.png)

Examining average daily returns on the **10 largest `UUP` dollar-surge days** (average `+1.15%`) and the **10 largest `^TNX` yield-spike days** (average `+15.2bp`) clarifies which real assets actually diversify a multi-asset portfolio:

| Ticker | Avg. Return: Top 10 `UUP` Surge Days (+1.15%) | Avg. Return: Top 10 `^TNX` Spike Days (+15.2bp) | Corr. with `UUP` | Corr. with `SPY` |
| :--- | :---: | :---: | :---: | :---: |
| **GLD** | `-2.65%` | `-1.22%` | `-0.40` | `+0.23` |
| **SLV** | <strong><code>-5.93%</code></strong> | <strong><code>-2.50%</code></strong> | `-0.31` | `+0.32` |
| **GDX** | `-5.13%` | `-2.42%` | <strong><code>-0.42</code></strong> | <strong><code>+0.36</code></strong> |
| **DBC** | `-0.57%` | `+0.11%` | `+0.03` | `+0.09` |
| **PDBC** | <strong><code>-0.56%</code></strong> | <strong><code>+0.18%</code></strong> | `+0.01` | `+0.09` |
| **UUP** | `+1.15%` | `+0.69%` | `+1.00` | `-0.06` |
| **SPY** | `-0.74%` | `+0.96%` | `-0.06` | `+1.00` |

Three institutional takeaways follow directly from the stress matrix:

1. <strong>Silver (<code>SLV</code>) delivered the worst risk-adjusted profile in the entire table</strong>: Volatility (`44.47%`) was nearly double gold (`22.48%`), maximum drawdown hit `-65.11%`, and `SLV` fell `-5.93%` on acute dollar-surge days—dropping its Sharpe ratio (`0.34`) to **half** that of `GLD` (`0.68`).
2. <strong>Miners (<code>GDX</code>) amplify both bullion upside and macro drawdowns</strong>: `GDX`'s `+148.63%` 3-year gain came with a `-40.95%` drawdown, the steepest negative dollar beta (`-2.66`), and the steepest negative rate beta (`-0.836%` per `+10bp` `^TNX`). It behaves as leveraged, dollar-sensitive equity rather than a low-correlation macro ballast.
3. <strong>Broad commodities (<code>DBC</code>/<code>PDBC</code>) stood alone as genuine rate-and-equity diversifiers</strong>: Near-zero equity correlation (`+0.09`), near-zero dollar correlation (`+0.01` to `+0.03`), positive returns on `+15.2bp` yield spikes (`+0.11%` / `+0.18%`), and trailing 1-year gains above `+22%` prove why diversified futures baskets fulfill a totally different macro role than precious metals.

---

## 4. Portfolio Construction Takeaways

- **Do not treat `GLD`, `SLV`, and `DBC`/`PDBC` as interchangeable inflation hedges**: Monetary metals (`GLD`, `SLV`, `GDX`) thrive on falling real yields and weak dollars; broad commodities (`DBC`, `PDBC`) shine when supply-driven inflation lifts nominal yields alongside dollar resilience (`+10.94%` for `UUP` over the trailing year).
- **Size `SLV` and `GDX` as high-beta tactical trades, not core reserves**: With annualized volatility above `41%` and drawdowns between `-41%` and `-65%`, position sizing should be roughly half of a standard `GLD` allocation to match risk budgets.
- **Pair `GLD` with `PDBC` or `DBC` for all-weather real-asset coverage**: `PDBC` edged `DBC` over both 3-year (`+38.16%` vs. `+36.60%`) and 1-year (`+26.66%` vs. `+22.47%`) horizons with lower drawdown (`-16.82%` vs. `-18.48%`), offsetting precious-metal drawdowns during rising-rate dollar rallies.

---

## Related Research

- [TIPS vs. Nominal Treasuries: Real-Rate Duration Drag, the Breakeven Cushion, and Yield-Shock Hedges](/macro%20intelligence/2027/01/25/tips-vs-nominal-treasuries-duration-breakeven-cushion.html)
- [Oil-to-Gold Ratio and Energy-Driven Inflation: Yield Curve & Real-Asset Transmission](/macro%20intelligence/2027/01/22/oil-to-gold-ratio-energy-inflation-yield-transmission.html)
- [Copper-to-Gold Ratio and the Denominator Trap: Dissecting Yield Transmission](/macro%20intelligence/2027/01/19/copper-to-gold-ratio-denominator-yield-transmission.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
