---
layout: post
title: "Copper-to-Gold Ratio Dynamics: Denominator Effects, Cyclical Betas, and US 10-Year Treasury Yield Transmission"
date: 2027-01-19 17:42:18 +0900
category: "Macro Intelligence"
tags: ["Macro", "Copper to Gold Ratio", "Treasury Yield", "Commodities", "GLD", "CPER", "DBC", "Inflation", "Cyclicals"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/HG%3DF/"
  - "https://finance.yahoo.com/quote/GC%3DF/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
  - "https://finance.yahoo.com/quote/CPER/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/DBC/"
  - "https://finance.yahoo.com/quote/XLI/"
  - "https://finance.yahoo.com/quote/XLB/"
description: "An empirical decomposition of the Copper-to-Gold ratio (HG/GC × 1,000) against the US 10-year Treasury yield across 251 sessions, revealing why a +20.1% ratio surge stemmed from gold's -16.9% repricing rather than copper demand."
image: "/assets/img/posts/macro_copper_gold_ratio_vs_10y_yield.png"
---

Macro desks routinely treat a rising **Copper-to-Gold ratio** as textbook proof of accelerating global industrial growth. Between <code>2025-12-29</code> and <code>2026-12-28</code>, the futures-based ratio (`HG=F / GC=F × 1,000`) surged <strong><code>+20.10%</code></strong> (from <code>1.264</code> to <code>1.518</code>) right alongside a <strong><code>+92.0 bps</code></strong> jump in the US 10-year Treasury yield (`^TNX`, from <code>4.116%</code> to <code>5.036%</code>)—producing a striking level correlation of <strong><code>+0.829</code></strong>.

Decomposing the numerator and denominator destroys that simplistic narrative. Copper futures (`HG=F`) ended the year virtually flat at <strong><code>-0.24%</code></strong> (and the copper ETF `CPER` slipped <strong><code>-4.74%</code></strong>). Nearly the entire `+20.10%` surge in the ratio came from **denominator compression**: gold futures (`GC=F`) tumbled <strong><code>-16.93%</code></strong> (`GLD` <code>-17.46%</code>) as higher yields repriced zero-coupon safe-haven duration.

> Source: Yahoo Finance daily futures (`HG=F`, `GC=F`), benchmark yield (`^TNX`), and dividend-adjusted ETF total returns (`CPER`, `GLD`, `XLI`, `XLB`, `DBC`, `SPY`, `IEF`) from `2025-12-29` through `2026-12-28` (`251` aligned trading sessions).

---

## 1. Decomposing the Ratio: Numerator vs. Denominator

Following standard institutional convention, we scale the COMEX high-grade copper futures price (USD per pound) against COMEX gold futures (USD per troy ounce) by a factor of `1,000`:

$$R_{\text{Cu/Au}, t} = \left(\frac{\text{HG}_{t}}{\text{GC}_{t}}\right) \times 1{,}000$$

Taking log changes separates growth-driven numerator expansion from safe-haven denominator liquidation:

$$\Delta \ln R_{\text{Cu/Au}, t} = \underbrace{\Delta \ln \text{HG}_{t}}_{\text{Industrial Demand / Supply}} - \underbrace{\Delta \ln \text{GC}_{t}}_{\text{Real-Rate & Safe-Haven Demand}}$$

Over a 251-session window in which `HG=F` moved `-0.24%` (`5.490` to `5.477`) and `GC=F` dropped `-16.93%` (`4,343.60` to `3,608.20`), arithmetic identity confirms:

$$\frac{1 - 0.0024}{1 - 0.1693} - 1 \approx +20.1\%$$

The same structural split appeared in liquid ETF proxies: `CPER / GLD × 100` climbed **`+15.41%`** (`8.575` to `9.896`), even though `CPER` itself delivered a negative total return (`-4.74%`).

### Distinguishing Level Correlation from Change Correlation

A classic econometric trap in macro research is confusing **spurious level co-movement** with genuine **high-frequency transmission**. We measure the link between the Copper-to-Gold ratio and `^TNX` across three horizons:

- **Price-level correlation** (`HG/GC × 1,000` vs. `^TNX` level): **`+0.829`** (visually dramatic dual-axis alignment)
- **20-day change correlation** (monthly `%` change in ratio vs. 20-day yield move in bps): **`+0.357`** (moderate medium-term co-movement)
- **Daily change correlation** (daily `%` change in ratio vs. daily `Δy` in bps): **`+0.042`** (virtually zero day-to-day link)

To quantify cross-asset rate sensitivity directly, we estimate each asset's daily **10-year yield beta** scaled to a `+10 bps` upward shock in `^TNX`:

$$\beta_{10\text{bps}, i} = \frac{\operatorname{Cov}\!\left(r_i, \Delta y_{10\text{Y, bps}}\right)}{\operatorname{Var}\!\left(\Delta y_{10\text{Y, bps}}\right)} \times 10$$

Conceptually, a rising 10-year yield compresses asset prices through the standard **Gordon Growth discount-rate channel** and **Equity Risk Premium (ERP)** compression:

$$P_0 = \frac{D_1}{r - g}, \qquad \text{ERP} = \left(\frac{E_1}{P_0}\right) - Y_{10\text{Y}}$$

When benchmark nominal yields (`Y_{10Y}`) climb `+92.0 bps` alongside resilient growth expectations (`g`), cash-flow-linked equities (`XLI`, `XLB`, `SPY`) can partially offset higher discount rates (`r`), whereas zero-coupon monetary assets like gold (`GC=F`, `GLD`) possess no contractual coupon or rising earnings stream to absorb the duration shock.

---

## 2. Empirical Cross-Asset Performance Under Rising Yields

![Copper-to-Gold ratio versus US 10-year Treasury yield and cross-asset total return trajectories](/assets/img/posts/macro_copper_gold_ratio_vs_10y_yield.png)

In the lower panel, the sharp divergence between broad commodities (`DBC`, red curve) and precious metals (`GLD`, purple curve) captures the true macro story of 2026: **energy-and-industrial-weighted real assets rallied aggressively (`+24.81%`), while long-duration monetary hedges (`GLD`, `IEF`) suffered under a `+92.0 bps` rise in benchmark yields**.

| ETF Ticker | Macro Role | Start → End Price | 1Y Price Return | 1Y Total Return | Ann. Volatility | Max Drawdown | Return / Vol |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **DBC** | Broad Commodities | <code>$22.49</code> → <code>$28.07</code> | `+24.81%` | **`+24.81%`** | `21.85%` | `-17.68%` | **`1.14`** |
| **XLB** | US Materials Equities | <code>$45.74</code> → <code>$49.87</code> | `+9.03%` | `+11.34%` | `19.36%` | `-12.38%` | `0.59` |
| **XLI** | US Industrials Equities | <code>$156.87</code> → <code>$169.66</code> | `+8.15%` | `+9.38%` | `19.73%` | `-15.93%` | `0.48` |
| **SPY** | S&P 500 Benchmark | <code>$687.85</code> → <code>$738.58</code> | `+7.38%` | `+8.57%` | `15.91%` | `-11.62%` | `0.54` |
| **IEF** | 7–10Y US Treasuries | <code>$96.58</code> → <code>$90.72</code> | `-6.07%` | `-2.21%` | **`5.35%`** | **`-6.81%`** | `-0.41` |
| **CPER** | Copper Futures ETF | <code>$34.18</code> → <code>$32.56</code> | `-4.74%` | `-4.74%` | `28.73%` | `-24.04%` | `-0.16` |
| **GLD** | Gold Trust ETF | <code>$398.60</code> → <code>$329.02</code> | `-17.46%` | **`-17.46%`** | `29.92%` | **`-34.89%`** | `-0.58` |

*Note: Start and end prices reflect unadjusted closes (`2025-12-29` to `2026-12-28`, `251` sessions). Total Return, volatility, and drawdown use dividend-adjusted closes. `HG=F` (`$5.490` → `$5.477`, `-0.24%`) and `GC=F` (`$4,343.60` → `$3,608.20`, `-16.93%`) futures are shown in the ratio calculation above.*

Three empirical contrasts stand out:

1. **Broad commodities dominated both return and efficiency**: `DBC` delivered `+24.81%` with a Return-to-Volatility ratio of **`1.14`**—more than double `SPY` (`0.54`) and nearly double `XLB` (`0.59`). Because `DBC` carries heavy energy exposure alongside metals and agriculture, it priced nominal inflation persistence far better than standalone copper (`CPER`, `-4.74%`).
2. **Copper ETF lagged spot futures by 4.50 pp**: While front-month `HG=F` futures finished down just `-0.24%`, `CPER` dropped **`-4.74%`**, illustrating the real-world drag of futures roll yields, collateral management, and fund expenses over a volatile `28.73%`-vol year.
3. **Gold behaved like a high-volatility duration asset**: With `29.92%` annualized volatility and a **`-34.89%`** maximum drawdown, `GLD` absorbed sharper losses than intermediate Treasuries (`IEF`, `-2.21%` TR, `-6.81%` MDD) during the bond sell-off.

---

## 3. Daily Regression Betas: Copper/Gold Ratio vs. 10-Year Yield

![Cross-asset return profile and daily 10-year Treasury yield beta per +10 bps move](/assets/img/posts/macro_copper_gold_return_yield_beta.png)

Looking at the daily regression sensitivity table separates true **yield-hedging assets** from assets that merely co-move over longer macro trends:

| ETF Ticker | Corr vs. `HG/GC` | Beta vs. `HG/GC` | Corr vs. Daily `Δy` (10Y) | Beta per `+10 bps` `Δy` | Dominant Regime Driver |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **CPER** | **`+0.363`** | `+0.40` | `-0.142` | `-0.56%` | Copper Supply & Global Demand |
| **GLD** | **`-0.421`** | `-0.49` | `-0.194` | **`-0.79%`** | Real Yields & Monetary Duration |
| **XLI** | `+0.089` | `+0.07` | `-0.113` | `-0.31%` | US Domestic Capex & Earnings |
| **XLB** | `+0.006` | `0.00` | `-0.281` | `-0.75%` | Cost-of-Capital Sensitive Cyclicals |
| **DBC** | `-0.083` | `-0.07` | **`+0.385`** | **`+1.15%`** | Energy / Headline Inflation Beta |
| **SPY** | `+0.153` | `+0.09` | `-0.055` | `-0.12%` | Broad Equity Risk Premium |
| **IEF** | `-0.035` | `-0.01` | **`-0.946`** | `-0.69%` | Pure Nominal Rate Duration |

Two sharp empirical surprises emerge from the right-hand columns:

- **`DBC` was the sole positive yield-shock hedge**: On days when the 10-year Treasury yield jumped `+10 bps`, `DBC` gained an average of **`+1.15%`** (`correlation = +0.385`). Every other asset in the panel—including `CPER` (`-0.56%`), `XLI` (`-0.31%`), `XLB` (`-0.75%`), `SPY` (`-0.12%`), `GLD` (`-0.79%`), and `IEF` (`-0.69%`)—posted negative average daily sensitivity.
- **Materials equities (`XLB`) behaved more like duration than commodities**: Despite holding miners and chemical producers, `XLB` exhibited a **`-0.75%` drop per `+10 bps`** (`r = -0.281`), virtually mirroring `IEF`'s `-0.69%` duration drag on daily rate shocks—even though both `XLB` (`+11.34%`) and `XLI` (`+9.38%`) finished positive over the full year.

---

## 4. Practical Takeaways for Macro Positioning

1. **Always decompose ratio signals before trading the narrative**: A soaring Copper-to-Gold ratio (`+20.10%`) does not automatically signal a booming manufacturing cycle. Verify whether copper is actually breaking higher (`HG=F -0.24%`) or whether gold is simply repricing under rising yields (`GC=F -16.93%`).
2. **Test change correlations, not just dual-axis level charts**: An impressive `+0.829` level correlation collapses to `+0.357` over 20-day changes and `+0.042` at the daily horizon. Building short-horizon tactical trades off long-run dual-axis overlays invites severe whipsaw risk.
3. **Separate inflation-hedge sleeves from duration-sensitive metals**: When rising yields are driven by energy-linked inflation persistence, broad commodity baskets (`DBC`, `+1.15%` per `+10 bps`) hedge rate shocks far more reliably than standalone copper (`-0.56%`) or gold (`-0.79%`).

*Methodological caveat: One-year samples (`251` aligned sessions) reflect a specific rising-yield, energy-firm macro regime (`^TNX +92.0 bps`). Historical betas, correlations, and roll yields vary across cycles and do not guarantee future results.*

---

## Related Quantitative Research

- [The Treasury Belly Shock: Empirical 10-Year Yield Beta Across TIPS, Duration, Gold, Commodities, and the Dollar](/macro%20intelligence/2027/01/16/treasury-belly-shock-real-rates-cross-asset-yield-beta.html)
- [Global FX Liquidity, Dollar Regime Dynamics (DXY), and Cross-Asset Commodity Transmission](/macro%20intelligence/2026/12/26/global-fx-liquidity-dollar-regime-commodity-transmission.html)
- [US Treasury Yield Curve Slope, Term Premia, and Cross-Asset Duration Sensitivity: SHY, IEF, TLT, TIP, Gold, and the Dollar](/macro%20intelligence/2027/01/10/us-treasury-yield-curve-slope-duration-gold-dollar.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
