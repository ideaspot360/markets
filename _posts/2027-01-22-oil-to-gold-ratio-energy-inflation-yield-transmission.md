---
layout: post
title: "Oil-to-Gold Ratio, Energy Inflation Shocks, and Cross-Asset Yield Transmission: USO, XLE, DBC, TIP, and TLT"
date: 2027-01-22 10:15:37 +0900
category: "Macro Intelligence"
tags: ["Macro", "Oil to Gold Ratio", "Crude Oil", "USO", "XLE", "DBC", "TIPS", "Treasury Yield", "Inflation"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/CL%3DF/"
  - "https://finance.yahoo.com/quote/GC%3DF/"
  - "https://finance.yahoo.com/quote/USO/"
  - "https://finance.yahoo.com/quote/XLE/"
  - "https://finance.yahoo.com/quote/DBC/"
  - "https://finance.yahoo.com/quote/TIP/"
  - "https://finance.yahoo.com/quote/TLT/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
description: "An empirical analysis of the WTI Oil-to-Gold ratio (+65.8% YoY), crude oil roll-yield mechanics (USO +94.7% vs. CL=F +37.6%), TIPS vs. nominal duration, and daily yield-shock betas across 251 sessions."
image: "/assets/img/posts/macro_oil_gold_ratio_vs_10y_yield.png"
---

When the **Oil-to-Gold ratio** (`CL=F / GC=F × 100`) climbed <strong><code>+65.82%</code></strong> between <code>2025-12-29</code> and <code>2026-12-28</code> (from <code>1.337</code> to <code>2.217</code>), it did something the Copper-to-Gold ratio did not: it transmitted directly into the bond market at <em>every</em> frequency. Over the same <code>251</code> trading sessions, daily percentage changes in WTI crude oil futures (<code>CL=F</code>) correlated <strong><code>+0.369</code></strong> with daily moves in the US 10-year Treasury yield (<code>^TNX</code>, which jumped <strong><code>+92.0 bps</code></strong> from <code>4.116%</code> to <code>5.036%</code>).

Under that energy-led repricing, pure crude exposure (<code>USO</code>) surged <strong><code>+94.66%</code></strong>—more than <strong><code>2.5×</code></strong> the spot futures gain of <code>CL=F</code> (<code>+37.55%</code>)—while US energy equities (<code>XLE</code>) compounded <strong><code>+43.34%</code></strong> at less than half the volatility. By contrast, intermediate Treasuries (<code>IEF</code>, <code>-2.21%</code>), TIPS (<code>TIP</code>, <code>-1.33%</code>), long Treasuries (<code>TLT</code>, <code>-5.23%</code>), and gold (<code>GLD</code>, <code>-17.46%</code>) all ended negative.

> Source: Yahoo Finance daily futures (`CL=F`, `GC=F`), US 10-year yield (`^TNX`), and dividend-adjusted ETF total returns (`USO`, `XLE`, `DBC`, `TIP`, `IEF`, `TLT`, `GLD`, `SPY`) from `2025-12-29` through `2026-12-28` (`251` aligned trading sessions).

---

## 1. Energy Inflation Transmission and Discount-Rate Mechanics

We scale WTI crude oil futures (USD per barrel) against COMEX gold futures (USD per troy ounce) to track the real purchasing power of energy versus monetary collateral:

$$R_{\text{Oil/Au}, t} = \left(\frac{\text{CL}_t}{\text{GC}_t}\right) \times 100$$

Its log change splits neatly into energy-price expansion minus safe-haven gold repricing:

$$\Delta \ln R_{\text{Oil/Au}, t} = \Delta \ln \text{CL}_t - \Delta \ln \text{GC}_t$$

Unlike copper (`HG=F`, `-0.24%`), where the Copper-to-Gold ratio climbed purely from gold's decline, **both legs** drove the `+65.82%` surge in Oil-to-Gold: WTI crude rallied **`+37.55%`** (<code>$58.08</code> to <code>$79.89</code>) while gold dropped **`-17.05%`** (<code>$4,343.60</code> to <code>$3,603.10</code>).

Through the **Fisher equation** and standard <strong>Gordon Growth / Equity Risk Premium (ERP)</strong> framework, an energy-supply shock feeds simultaneously into nominal bond yields, inflation breakevens, and equity discount rates:

$$Y_{10\text{Y}} \approx r_{\text{real}} + \pi^{e}_{10\text{Y}}, \qquad P_0 = \frac{D_1}{r - g}, \qquad \text{ERP} = \left(\frac{E_1}{P_0}\right) - Y_{10\text{Y}}$$

When higher crude prices lift expected headline inflation (`π^e`), nominal yields (`Y_{10Y}`) climb—hurting fixed-coupon duration (`IEF`, `TLT`)—while real-rate-linked `TIP` cushions only the breakeven component (`TIP - IEF`). Meanwhile, daily sensitivities to crude oil (`CL=F`) and `+10 bps` yield shocks (`Δy`) are estimated as:

$$\beta_{\text{CL}, i} = \frac{\operatorname{Cov}\!\left(r_i, r_{\text{CL}}\right)}{\operatorname{Var}\!\left(r_{\text{CL}}\right)}, \qquad \beta_{10\text{bps}, i} = \frac{\operatorname{Cov}\!\left(r_i, \Delta y_{10\text{Y, bps}}\right)}{\operatorname{Var}\!\left(\Delta y_{10\text{Y, bps}}\right)} \times 10$$

---

## 2. Empirical Total Return Paths Across 251 Sessions

![Oil-to-Gold ratio versus US 10-year Treasury yield and cross-asset total return paths](/assets/img/posts/macro_oil_gold_ratio_vs_10y_yield.png)

In the top panel, the amber Oil-to-Gold ratio broke decisively higher in March 2026 and pulled the dashed blue 10-year yield steadily upward toward `5.04%`. Correlation across horizons remained positive and economically meaningful:

- **Price-level correlation** (`CL/GC × 100` vs. `^TNX` level): **`+0.737`**
- **20-day change correlation**: **`+0.424`**
- **Daily change correlation**: **`+0.363`** (`CL=F` standalone vs. daily `Δy`: **`+0.369`**)

| ETF Ticker | Macro Exposure | Start → End Price | 1Y Price Return | 1Y Total Return | Ann. Vol | Max Drawdown | Return / Vol |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **USO** | WTI Crude Oil ETF | <code>$69.61</code> → <code>$135.50</code> | `+94.66%` | **`+94.66%`** | `52.16%` | `-32.49%` | **`1.81`** |
| **XLE** | US Energy Equities | <code>$44.62</code> → <code>$62.30</code> | `+39.62%` | **`+43.34%`** | `24.08%` | `-18.65%` | **`1.80`** |
| **DBC** | Broad Commodities | <code>$22.49</code> → <code>$28.07</code> | `+24.81%` | `+24.81%` | `21.81%` | `-17.68%` | `1.14` |
| **SPY** | S&P 500 Benchmark | <code>$687.85</code> → <code>$738.58</code> | `+7.38%` | `+8.57%` | `15.88%` | `-11.62%` | `0.54` |
| **TIP** | US Inflation-Linked (TIPS) | <code>$110.15</code> → <code>$104.19</code> | `-5.41%` | `-1.33%` | **`3.77%`** | **`-3.95%`** | `-0.35` |
| **IEF** | 7–10Y Nominal Treasuries | <code>$96.58</code> → <code>$90.72</code> | `-6.07%` | `-2.21%` | `5.34%` | `-6.81%` | `-0.41` |
| **TLT** | 20+Y Nominal Treasuries | <code>$88.07</code> → <code>$79.67</code> | `-9.54%` | `-5.23%` | `10.06%` | `-12.47%` | `-0.52` |
| **GLD** | SPDR Gold Trust | <code>$398.60</code> → <code>$329.02</code> | `-17.46%` | **`-17.46%`** | `29.86%` | **`-34.89%`** | `-0.58` |

*Note: Start and end prices reflect unadjusted daily closes (`2025-12-29` to `2026-12-28`, `251` sessions); total return, volatility, and drawdown use dividend-adjusted closes. Front-month `CL=F` futures moved from <code>$58.08</code> to <code>$79.89</code> (`+37.55%`), and `GC=F` from <code>$4,343.60</code> to <code>$3,603.10</code> (`-17.05%`).*

Three structural findings jump out from the table:

1. **Why `USO` beat `CL=F` by `+57.11 pp`**: Front-month crude futures rose `+37.55%`, yet `USO` gained **`+94.66%`**. Because `USO` holds rolling crude oil futures backed by short-term US Treasury collateral, tight physical oil markets (backwardation) allow expired high-priced front contracts to roll into cheaper deferred contracts—compounding positive **roll yield** on top of T-bill interest and spot appreciation.
2. **Energy equities matched pure crude's risk-adjusted efficiency**: `XLE` posted a Return-to-Volatility ratio of **`1.80`**, virtually identical to `USO` (<strong><code>1.81</code></strong>), while cutting annualized volatility more than in half (`24.08%` vs. `52.16%`) and trimming worst drawdown from `-32.49%` to **`-18.65%`**.
3. **TIPS cushioned duration drag, but could not turn positive**: `TIP` (`-1.33%`) outperformed nominal `IEF` (`-2.21%`) by **`+0.88 pp`** with lower volatility (`3.77%` vs. `5.34%`) and nearly half the maximum drawdown (`-3.95%` vs. `-6.81%`). However, rising real yields still pushed `TIP` slightly underwater for the year.

---

## 3. Daily Crude Oil Shock Beta vs. 10-Year Yield Shock Beta

![Cross-asset daily crude oil beta versus 10-year Treasury yield beta](/assets/img/posts/macro_oil_gold_crude_vs_yield_beta.png)

| ETF Ticker | Corr vs. `CL=F` | Beta vs. `CL=F` | Corr vs. Daily `Δy` (10Y) | Beta per `+10 bps` `Δy` | Macro Hedge Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **USO** | **`+0.902`** | **`+0.81`** | **`+0.390`** | **`+2.79%`** | Direct Crude / Shock Hedge |
| **XLE** | `+0.597` | `+0.25` | `+0.381` | **`+1.26%`** | Equity Inflation Compounder |
| **DBC** | **`+0.782`** | `+0.29` | `+0.385` | **`+1.15%`** | Broad Real-Asset Hedge |
| **SPY** | `-0.337` | `-0.09` | `-0.056` | `-0.12%` | Mildly Oil-Taxed Equity Core |
| **TIP** | `-0.092` | `-0.01` | `-0.810` | `-0.42%` | Shorter-Real-Duration Cushion |
| **IEF** | `-0.348` | `-0.03` | **`-0.946`** | `-0.69%` | Nominal Belly Duration |
| **TLT** | `-0.338` | `-0.06` | `-0.885` | **`-1.22%`** | Long-End Rate Sensitivity |
| **GLD** | `-0.138` | `-0.07` | `-0.194` | `-0.79%` | Real-Rate Sensitive Safe Haven |

The two-panel chart highlights a clean **bifurcation across macro assets** during oil-driven rate sell-offs:

- **Positive rate-shock hedges**: `USO` (`+2.79%` per `+10 bps`), `XLE` (`+1.26%`), and `DBC` (`+1.15%`) all carried virtually identical daily yield correlations (`+0.381` to `+0.390`).
- **Oil-shock drag on broad equities and bonds**: `SPY` correlated **`-0.337`** with daily crude moves (`-0.09` beta)—nearly identical to nominal Treasuries (`IEF` `-0.348`, `TLT` `-0.338`). When energy shocks drive yields higher, **traditional stock-bond diversification breaks down simultaneously**.

---

## 4. Practical Takeaways for Macro Portfolio Construction

1. **Use Oil-to-Gold alongside Copper-to-Gold to diagnose *why* yields are rising**: Both ratios jumped in 2026, but daily `CL=F` changes drove yield moves directly (`+0.369` correlation) whereas daily Copper-to-Gold did not (`+0.042`). Energy shocks trigger stagflation-style equity-bond co-selloffs.
2. **Choose `XLE` or `DBC` over `USO` for multi-quarter inflation sleeves**: While `USO` delivered explosive backwardation gains (`+94.66%`), its `52.16%` volatility and `-32.49%` drawdown demand strict tactical sizing. If oil flips into contango, roll yield reverses against ETF holders—whereas `XLE` (`1.80` Return/Vol) monetizes cash flows, dividends, and balance sheets.
3. **Pair `TIP` realistically inside rising real-rate cycles**: `TIP` beat `IEF` by `+0.88 pp` with lower drawdown (`-3.95%` vs. `-6.81%`), but positive breakeven sensitivity (`-0.092` crude correlation vs. `-0.348` for `IEF`) only limits losses; it does not substitute for direct commodity or energy-equity exposure.

*Methodological caveat: One-year samples (`251` sessions) reflect a specific energy-firm, backwardated oil curve, and rising-yield regime (`^TNX +92.0 bps`). Futures roll yields, correlations, and betas shift sharply across demand recessions and contango cycles.*

---

## Related Quantitative Research

- [Copper-to-Gold Ratio Dynamics: Denominator Effects, Cyclical Betas, and US 10-Year Treasury Yield Transmission](/macro%20intelligence/2027/01/19/copper-to-gold-ratio-denominator-yield-transmission.html)
- [The Treasury Belly Shock: Empirical 10-Year Yield Beta Across TIPS, Duration, Gold, Commodities, and the Dollar](/macro%20intelligence/2027/01/16/treasury-belly-shock-real-rates-cross-asset-yield-beta.html)
- [Global FX Liquidity, Dollar Regime Dynamics (DXY), and Cross-Asset Commodity Transmission](/macro%20intelligence/2026/12/26/global-fx-liquidity-dollar-regime-commodity-transmission.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
