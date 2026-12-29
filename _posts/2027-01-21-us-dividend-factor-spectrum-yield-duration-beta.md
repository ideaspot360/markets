---
layout: post
title: "US Dividend Factor Spectrum: Quality, Growth, High Yield, and REIT Duration Sensitivity Under Rising 10-Year Yields"
date: 2027-01-21 17:38:24 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Factor Research", "Dividend Growth", "SCHD", "DGRO", "VIG", "VYM", "HDV", "VNQ", "Duration"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SCHD/"
  - "https://finance.yahoo.com/quote/HDV/"
  - "https://finance.yahoo.com/quote/DGRO/"
  - "https://finance.yahoo.com/quote/VIG/"
  - "https://finance.yahoo.com/quote/VYM/"
  - "https://finance.yahoo.com/quote/VNQ/"
  - "https://finance.yahoo.com/quote/IEF/"
description: "An empirical comparison of US dividend-growth, quality high-yield, and REIT ETFs (VIG, DGRO, SCHD, VYM, HDV, VNQ) against SPY and IEF as 10-year Treasury yields climbed +92 bps over 251 sessions."
image: "/assets/img/posts/equities_dividend_factor_curves.png"
---

Four of the most widely held US income funds paid virtually the exact same trailing yield over the past year (<code>2025-12-29</code> through <code>2026-12-28</code>): <code>SCHD</code> (<code>3.83%</code>), <code>HDV</code> (<code>3.73%</code>), <code>VNQ</code> (<code>3.82%</code>), and <code>IEF</code> (<code>3.89%</code>). Yet when the benchmark 10-year Treasury yield (<code>^TNX</code>) climbed <strong><code>+92.0 bps</code></strong> from <code>4.116%</code> to <code>5.036%</code>, their total returns diverged by more than <strong><code>32.8</code> percentage points</strong>—from <code>IEF</code> at <strong><code>-2.21%</code></strong> and <code>VNQ</code> at <code>+14.23%</code> all the way to <code>HDV</code> at <code>+28.67%</code> and <code>SCHD</code> at <strong><code>+30.61%</code></strong>.

Headline yield tells you almost nothing about equity duration or drawdown defense. Comparing the full spectrum—dividend appreciation (<code>VIG</code>, <code>DGRO</code>), quality high-dividend (<code>SCHD</code>, <code>HDV</code>, <code>VYM</code>), real estate (<code>VNQ</code>), and intermediate Treasuries (<code>IEF</code>)—shows how balance-sheet quality and sector composition govern survival inside a rising-yield regime.

> Source: Yahoo Finance dividend-adjusted total-return series, corporate split/dividend histories, and benchmark 10-year Treasury yield (`^TNX`) from `2025-12-29` through `2026-12-28` (`251` aligned trading sessions).

---

## 1. Discount-Rate Mechanics: Dividend Duration vs. Cash-Flow Growth

Under the **Gordon Growth Model** and standard **Equity Risk Premium (ERP)** decomposition, an income asset's price sensitivity to rising nominal yields hinges on whether cash flows grow alongside inflation and nominal rates:

$$P_0 = \frac{D_1}{r - g}, \qquad \text{ERP} = \left(\frac{E_1}{P_0}\right) - Y_{10\text{Y}}$$

When `Y_{10Y}` rises by `+92.0 bps`:

- **Fixed-coupon duration (`IEF`)** has zero dividend growth (`g = 0`), forcing price lower mechanically to match higher discount rates `r`.
- **Leverage-heavy property trusts (`VNQ`)** carry elevated debt refinancing exposure and bond-proxy valuation multiples, driving sharp negative daily sensitivity to yield spikes.
- **Cash-flow-filtered dividend equities (`SCHD`, `HDV`, `DGRO`)** tie distributions to operating cash flows, energy/healthcare/staples pricing power, and strong balance sheets, buffering valuation compression.

We measure each ETF's daily **10-year yield beta** scaled to a `+10 bps` upward shock in `^TNX`:

$$\beta_{10\text{bps}, i} = \frac{\operatorname{Cov}\!\left(r_i, \Delta y_{10\text{Y, bps}}\right)}{\operatorname{Var}\!\left(\Delta y_{10\text{Y, bps}}\right)} \times 10$$

---

## 2. Empirical Total Return Trajectories Across 251 Sessions

![US dividend factor and income equity spectrum 1-year total return curves](/assets/img/posts/equities_dividend_factor_curves.png)

Every single equity dividend ETF in the panel outperformed both the cap-weighted S&P 500 (`SPY`, `+8.57%`) and intermediate Treasuries (`IEF`, `-2.21%`) over the 251-session window. Quality-screened high-dividend funds (`SCHD` and `HDV`) broke decisively away from the pack early in Q1 and never relinquished leadership.

| ETF Ticker | Factor Mandate | Start → End Price | 1Y YoC (Count) | Price Return | 1Y Total Return | Ann. Vol | Max Drawdown | Return / Vol | Calmar |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SCHD** | Quality High Dividend | <code>$27.62</code> → <code>$34.93</code> | `3.83%` (`4`) | `+26.47%` | **`+30.61%`** | `12.56%` | `-8.03%` | **`2.44`** | `3.81` |
| **HDV** | Defensive High Dividend | <code>$24.45</code> → <code>$30.47</code> | `3.73%` (`8`*) | `+24.63%` | **`+28.67%`** | `12.33%` | **`-6.41%`** | `2.33` | **`4.47`** |
| **DGRO** | Core Dividend Growth | <code>$70.05</code> → <code>$79.52</code> | `2.25%` (`4`) | `+13.52%` | `+15.91%` | **`11.08%`** | `-7.93%` | `1.44` | `2.01` |
| **VNQ** | US Equity REITs | <code>$89.04</code> → <code>$98.08</code> | `3.82%` (`4`) | `+10.15%` | `+14.23%` | `14.57%` | `-11.38%` | `0.98` | `1.25` |
| **VYM** | Broad High Dividend | <code>$144.70</code> → <code>$161.50</code> | `1.89%` (`3`*) | `+11.61%` | `+13.59%` | `11.66%` | `-8.14%` | `1.17` | `1.67` |
| **VIG** | Dividend Appreciation | <code>$221.87</code> → <code>$245.36</code> | `1.73%` (`4`) | `+10.59%` | `+12.43%` | `11.89%` | `-7.91%` | `1.05` | `1.57` |
| **SPY** | S&P 500 Core Benchmark | <code>$687.85</code> → <code>$738.58</code> | `1.15%` (`4`) | `+7.38%` | `+8.57%` | `15.88%` | `-11.62%` | `0.54` | `0.74` |
| **IEF** | 7–10Y US Treasuries | <code>$96.58</code> → <code>$90.72</code> | `3.89%` (`12`) | `-6.07%` | `-2.21%` | `5.34%` | `-6.81%` | `-0.41` | `-0.32` |

*Corporate-action & data-feed notes: `HDV` executed a `5-for-1` stock split on `2026-04-29` and shifted from quarterly to monthly distributions starting July 2026 (`2` quarterly + `6` monthly = `8` payouts in `2026`); prices and dividends above are split-adjusted consistently. `VYM` shows `3` recorded ex-dividend dates in Yahoo Finance through `2026-12-28` (December payout not yet reflected in the feed), making its reported trailing YoC (`1.89%`) conservatively understated relative to a full four-quarter run rate.*

---

## 3. Yield vs. Total Return and Daily 10-Year Yield Duration Beta

![Dividend yield versus total return scatter and daily 10-year Treasury yield beta](/assets/img/posts/equities_dividend_yield_vs_duration_beta.png)

Comparing equity beta, upside/downside capture against `SPY`, and daily sensitivity to `^TNX` reveals why these income funds behaved like entirely different asset classes:

| ETF Ticker | `SPY` Beta | `SPY` Corr | Upside Capture | Downside Capture | Daily `Δy` Corr (10Y) | Beta per `+10 bps` `Δy` | Income Profile |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **SPY** | `1.00` | `1.000` | `100.0%` | `100.0%` | `-0.056` | `-0.12%` | Growth / Mega-Cap Core |
| **VIG** | `0.63` | `0.835` | `62.4%` | `54.7%` | `-0.170` | `-0.28%` | Quality Growth-Tilted |
| **DGRO** | `0.47` | `0.679` | `47.7%` | `34.9%` | `-0.210` | `-0.32%` | Broad Dividend Compounder |
| **SCHD** | `0.30` | `0.373` | `33.8%` | **`5.1%`** | `-0.178` | `-0.31%` | Low-Beta Cash-Flow Value |
| **VYM** | `0.58` | `0.788` | `58.4%` | `49.1%` | `-0.120` | `-0.19%` | Diversified High Yield |
| **HDV** | **`0.05`** | **`0.064`** | `4.9%` | **`-25.2%`** | `-0.137` | `-0.23%` | Defensive / Counter-Cyclical |
| **VNQ** | `0.31` | `0.343` | `31.8%` | `18.4%` | **`-0.366`** | **`-0.73%`** | Bond-Proxy Rate Sensitive |
| **IEF** | `0.03` | `0.084` | `7.8%` | `11.1%` | **`-0.946`** | **`-0.69%`** | Pure Nominal Duration |

Three quantitative insights stand out directly from the table:

1. **`VNQ` carried more daily rate sensitivity than `IEF`**: On days when the 10-year Treasury yield jumped `+10 bps`, `VNQ` dropped an average of **`-0.73%`** (`r = -0.366`)—slightly worse than `IEF`'s **`-0.69%`** (`r = -0.946`). While property cash flows helped `VNQ` recover to `+14.23%` for the year, its day-to-day behavior remained tethered to long-end rates.
2. **True defensive equity decorrelation came from `HDV` and `SCHD`**: `SCHD` posted a `SPY` downside capture of just **`5.1%`** (`beta = 0.30`), while `HDV` registered a `SPY` beta of **`0.05`** (`correlation = 0.064`) and a **`-25.2%`** downside capture—meaning `HDV` actually rose on average during `SPY` down sessions, locking in a **`4.47` Calmar ratio** (`+28.67%` TR vs. `-6.41%` MDD).
3. **Low-volatility dividend growth beat the core index with far less risk**: Both `DGRO` (`+15.91%`, `11.08%` vol, `Return/Vol = 1.44`) and `VIG` (`+12.43%`, `11.89%` vol, `Return/Vol = 1.05`) delivered `~1.9×` to `2.7×` the risk-adjusted efficiency of `SPY` (`0.54`).

---

## 4. Practical Portfolio Construction Takeaways

1. **Never group REITs (`VNQ`) with quality dividend stocks (`SCHD`, `HDV`) in a rate-risk budget**: Identical `3.8%` yields mask a `2.4×` to `3.2×` gap in daily 10-year yield beta (`-0.73%` vs. `-0.31%` and `-0.23%` per `+10 bps`).
2. **Pair dividend-growth (`DGRO`, `VIG`) with defensive high-yield (`SCHD`, `HDV`) rather than replacing bonds blindly**: Low `SPY` correlations (`0.064` to `0.373`) provided exceptional portfolio diversification during this rising-yield equity rotation, though remember that during deflationary recession shocks, fixed-income duration (`IEF`) historically reclaims its flight-to-safety role.
3. **Check corporate actions before trusting trailing yield screens**: `HDV`'s shift to monthly payouts and `VYM`'s delayed December ex-date entry show why raw screener yields can mislead without checking underlying distribution calendars and split histories.

*Methodological caveat: One-year samples (`251` sessions) reflect a specific rising-yield, value-and-defensive rotation regime (`^TNX +92.0 bps`). Historical yields, betas, and downside capture ratios change across market cycles and do not guarantee future returns.*

---

## Related Quantitative Research

- [Momentum Factor Crowding, Dividend Growth Quality, and Multi-Factor Rebalancing Payoffs](/equities%20&%20factor%20research/2026/12/28/momentum-factor-crowding-dividend-growth-rebalancing.html)
- [International Equity Factor Returns: Currency Translation Drag, Hedged vs. Unhedged Dispersion, and USD Beta](/equities%20&%20factor%20research/2027/01/18/international-equity-factor-fx-hedged-vs-unhedged-dispersion.html)
- [The Treasury Belly Shock: Empirical 10-Year Yield Beta Across TIPS, Duration, Gold, Commodities, and the Dollar](/macro%20intelligence/2027/01/16/treasury-belly-shock-real-rates-cross-asset-yield-beta.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
