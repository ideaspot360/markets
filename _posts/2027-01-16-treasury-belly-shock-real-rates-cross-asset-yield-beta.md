---
layout: post
title: "The Treasury Belly Shock: Empirical 10-Year Yield Beta Across TIPS, Duration, Gold, Commodities, and the Dollar"
date: 2027-01-16 09:34:28 +0900
category: "Macro Intelligence"
tags: ["MacroIntelligence", "TreasuryYields", "DurationRisk", "TIPS", "Commodities", "DollarRegime"]
author: "Market Context 360 Research"
verification_date: "2026-12-24"
fact_check_sources:
  - "https://finance.yahoo.com/quote/%5ETNX/"
  - "https://finance.yahoo.com/quote/%5EFVX/"
  - "https://finance.yahoo.com/quote/STIP/"
  - "https://finance.yahoo.com/quote/DBC/"
  - "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/"
description: "Across 252 trading days ending December 23, 2026, the 5-year Treasury yield climbed 113.5 bps to 4.87%, driving a bear-flattening curve shock. We measure empirical 10-year yield beta across STIP, SHY, SCHP, TIP, IEF, TLT, GLD, DBC, UUP, and SPY."
image: "/assets/img/posts/macro_belly_shock_yield_curve_202612_en.png"
---

Higher bond yields rarely hit every part of a portfolio equally. Between <strong>December 23, 2025 and December 23, 2026</strong>, the U.S. Treasury curve did not simply shift up in parallel—it suffered a concentrated <strong>belly shock</strong>. The 5-year yield (<code>^FVX</code>) jumped <strong><code>+113.5 bps</code></strong> (from <code>3.73%</code> to <code>4.87%</code>), outpacing both the 3-month bill (<code>+78.8 bps</code>) and the 30-year bond (<code>+59.5 bps</code>), and flattening the <code>30Y-5Y</code> spread from <code>+110 bps</code> down to <code>+56 bps</code>.

That curvature twist explains why broad inflation-linked bonds (<code>TIP</code>, <code>-0.99%</code>) and gold (<code>GLD</code>, <code>-19.90%</code>) struggled even as commodity baskets (<code>DBC</code>, <code>+25.62%</code>) and the dollar index ETF (<code>UUP</code>, <code>+10.43%</code>) rallied sharply. Below, we measure each asset's empirical <strong>10-year yield beta</strong>—its historical daily return sensitivity per <code>+100 bp</code> move in <code>^TNX</code>—across 252 aligned sessions.

---

## 1. Anatomy of the 1-Year Bear-Flattening Curve Shift

Fixed-income desks classify yield curve moves by level, slope, and curvature. When intermediate maturities (`5Y`) sell off harder than either the front end (`3M`) or long end (`30Y`), markets are repricing **persistent policy rates and intermediate term premia** rather than near-term recession cuts.

![U.S. Treasury Yield Curve Shift and 1-Year Basis-Point Shock](/assets/img/posts/macro_belly_shock_yield_curve_202612_en.png)

| Maturity / Index | 2025-12-23 Yield | 2026-12-23 Yield | Unrounded Change (bps) | 1Y Range (Min – Max) |
| :--- | :---: | :---: | :---: | :---: |
| **3-Month** (`^IRX`) | `3.55%` (`3.547%`) | `4.34%` (`4.335%`) | **`+78.8 bp`** | `3.51% – 4.34%` |
| **5-Year** (`^FVX`) | `3.73%` (`3.734%`) | `4.87%` (`4.869%`) | **`+113.5 bp`** | `3.51% – 5.09%` |
| **10-Year** (`^TNX`) | `4.17%` (`4.169%`) | `5.03%` (`5.028%`) | **`+85.9 bp`** | `3.96% – 5.31%` |
| **30-Year** (`^TYX`) | `4.83%` (`4.831%`) | `5.43%` (`5.426%`) | **`+59.5 bp`** | `4.63% – 5.66%` |

*Note: Changes reflect unrounded Yahoo Finance floating-point index closes (`n=252` sessions); rounded chart bars show `+79`, `+113`, `+86`, and `+60 bp` due to nearest-integer display.*

Two structural slope signals stand out:

- **`10Y-3M` Spread**: Nudged slightly steeper from **`+62 bp`** (`4.169% - 3.547%`) to **`+69 bp`** (`5.028% - 4.335%`), remaining positively sloped despite restrictive front-end rates.
- **`30Y-5Y` Spread**: Compressed sharply by **`-54 bp`**, dropping from **`+110 bp`** (`4.831% - 3.734%`) to **`+56 bp`** (`5.426% - 4.869%`)—a classic bear-flattening signature anchored in the belly of the curve.

---

## 2. Empirical Duration & Yield-Beta Framework

For any bond or rate-sensitive asset, first-order price sensitivity scales negatively with modified duration ($$D_{\text{mod}}$$):

$$\frac{\Delta P}{P} \approx -D_{\text{mod}} \cdot \Delta y + \frac{1}{2} \mathcal{C} \cdot (\Delta y)^2$$

Outside fixed income, however, equities, commodities, gold, and currencies lack contractual cash-flow durations. To compare all ten ETFs on a single empirical scale, we estimate an ordinary least squares (OLS) daily **10-year yield beta**:

$$r_{i,t} = \alpha_i + \beta_{i,10\text{Y}} \cdot \Delta y_{10\text{Y},t} + \varepsilon_{i,t}$$

Here, $$r_{i,t}$$ is asset $$i$$'s dividend-adjusted daily return (in `%`) and $$\Delta y_{10\text{Y},t}$$ is the daily change in `^TNX` (in percentage points). Thus $$\beta_{i,10\text{Y}}$$ measures the estimated percentage return associated with a **`+100 bp`** shock in the 10-year Treasury yield.

![Cross-Asset 1-Year Total Return vs Empirical 10-Year Yield Beta](/assets/img/posts/macro_cross_asset_yield_beta_202612_en.png)

| ETF | Asset Sleeve | 1Y Total Return | Ann. Vol | Max Drawdown | Sharpe ($$R_f=0$$) | Corr. to `TLT` | Corr. to `UUP` | Corr. to $$\Delta$$10Y | 10Y Yield Beta (per `+100 bp`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DBC`** | Broad Commodities | **`+25.62%`** | `21.76%` | `-16.72%` | **`+1.16`** | `-0.42` | `+0.09` | `+0.39` | **`+11.53%`** |
| **`UUP`** | U.S. Dollar Index | **`+10.43%`** | `6.34%` | `-3.50%` | **`+1.60`** | `-0.20` | `+1.00` | `+0.29` | **`+2.49%`** |
| **`SPY`** | U.S. Large-Cap Equities | `+7.94%` | `15.84%` | `-11.62%` | `+0.56` | `+0.10` | `-0.24` | `-0.06` | `-1.20%` |
| **`STIP`** | 0–5Y Short TIPS | **`+2.02%`** | `1.73%` | `-1.39%` | **`+1.17`** | `+0.36` | `-0.17` | `-0.48` | **`-1.14%`** |
| **`SHY`** | 1–3Y Treasuries | `+1.66%` | `1.50%` | `-0.91%` | `+1.11` | `+0.66` | `-0.34` | `-0.80` | `-1.65%` |
| **`SCHP`** | Broad TIPS | `-0.44%` | `3.70%` | `-3.86%` | `-0.10` | `+0.79` | `-0.26` | `-0.80` | `-4.06%` |
| **`TIP`** | Broad TIPS | `-0.99%` | `3.76%` | `-3.95%` | `-0.25` | `+0.79` | `-0.27` | `-0.81` | `-4.19%` |
| **`IEF`** | 7–10Y Treasuries | `-1.69%` | `5.33%` | `-6.81%` | `-0.29` | `+0.92` | `-0.29` | `-0.95` | `-6.93%` |
| **`TLT`** | 20Y+ Treasuries | **`-4.35%`** | `10.06%` | `-12.47%` | `-0.39` | `+1.00` | `-0.20` | `-0.89` | **`-12.22%`** |
| **`GLD`** | Physical Gold | **`-19.90%`** | `30.12%` | `-34.89%` | `-0.59` | `+0.12` | `-0.40` | `-0.19` | **`-7.69%`** |

*Source: Yahoo Finance daily `auto_adjust=True` total-return closes and `^TNX` changes (`2025-12-23` to `2026-12-23`, `n=252`). Note that OLS yield beta captures contemporaneous daily sensitivity over this specific 1-year regime and is not a fixed structural constant.*

---

## 3. Reading the Divergence: Real-Rate Headwinds vs. Scarcity Carry

The cross-asset table exposes three mechanisms that simple "stocks vs. bonds" models routinely miss:

1. **Why `STIP` Beat Broad `TIP` by `+3.01` Percentage Points**: Broad TIPS funds (`TIP` `-0.99%`, `SCHP` `-0.44%`) carry intermediate real-rate duration, giving them a daily correlation of **`-0.80` to `-0.81`** with 10-year yield moves and yield betas around **`-4.1%` per `+100 bp`**. By keeping maturity inside 0–5 years, `STIP` cut its yield beta by nearly three-quarters (from `-4.19%` to `-1.14%`, roughly `3.7x` lower), captured inflation accrual with just `1.73%` annualized volatility, and delivered a `+1.17` Sharpe ratio.
2. **Gold (`GLD`) Behaved Like a Long-Duration Zero-Coupon Asset**: Despite its reputation as an inflation hedge, `GLD` posted a **`-19.90%`** total return (`-34.89%` drawdown) and a **`-7.69%` empirical yield beta**—worse than `IEF` (`-6.93%`). Because gold pays zero coupon, rising U.S. real yields raise the opportunity cost of holding it, while its `-0.40` correlation to `UUP` amplified losses during a `+10.43%` dollar rally.
3. **Only `DBC` and `UUP` Provided Positive Yield Sensitivity**: In a supply-driven repricing where higher yields reflect firmer nominal growth and sticky input costs, `DBC` (`+25.62%`, yield beta **`+11.53%`**, `TLT` correlation `-0.42`) and `UUP` (`+10.43%`, yield beta **`+2.49%`**, Sharpe **`+1.60`**) actively offset duration losses rather than compounding them. Meanwhile, `SPY` (`+7.94%`) showed almost zero daily correlation to `^TNX` changes (`-0.06`), as earnings resilience counterbalanced discount-rate drag.

---

## 4. What Allocators Watch Next

Rather than anchoring on a single headline inflation print, tracking three curve-level checkpoints keeps duration budgets aligned with the macro regime:

- **Watch the `5Y` Belly First**: Because `^FVX` absorbed the sharpest shock (`+113.5 bp`) and sits near `4.87%`, stabilization or rolling-down in the 3–7 year sector is typically the earliest sign that intermediate bond headwinds are easing.
- **Separate Inflation Accrual from Duration**: As the `+3.01 pp` gap between `STIP` and `TIP` confirms, inflation-linked securities only hedge purchasing power cleanly when real-rate duration is kept short relative to the yield-volatility regime.
- **Pair Sovereign Duration With Genuine Negative-Correlation Sleeves**: When `GLD` suffers a `-0.40` dollar drag and `TLT` carries a `-12.22%` yield beta, broad commodity baskets (`DBC`, `corr(TLT) = -0.42`) and cash-like dollar exposure (`UUP` / `STIP`) act as far cleaner stabilizers against bear-flattening shocks.

---

## References & Authoritative Sources

- [U.S. Department of the Treasury — Daily Treasury Par Yield Curve Rates](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/)
- [Yahoo Finance — 10-Year Treasury Yield (`^TNX`)](https://finance.yahoo.com/quote/%5ETNX/) and [5-Year Treasury Yield (`^FVX`)](https://finance.yahoo.com/quote/%5EFVX/)
- [Yahoo Finance — iShares 0–5 Year TIPS Bond ETF (`STIP`)](https://finance.yahoo.com/quote/STIP/) and [Invesco DB Commodity Index Tracking Fund (`DBC`)](https://finance.yahoo.com/quote/DBC/)

---

## Related Internal Research

- [US Treasury Yield Curve Slope, Term Premia, and Cross-Asset Duration Sensitivity: SHY, IEF, TLT, TIP, Gold, and the Dollar](/macro%20intelligence/2027/01/10/us-treasury-yield-curve-slope-duration-gold-dollar.html)
- [Global Credit Spreads, Floating-Rate Carry, and Duration Risk: BKLN, HYG, JNK, LQD, and EMB Across Rising Rates](/macro%20intelligence/2027/01/13/global-credit-spreads-duration-floating-rate-loans.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
