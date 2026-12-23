---
layout: post
title: "Global Credit Spreads, Floating-Rate Carry, and Duration Risk: BKLN, HYG, JNK, LQD, and EMB Across Rising Rates"
date: 2027-01-13 17:26:43 +0900
category: "Macro Intelligence"
tags: ["Macro", "Credit Spreads", "High Yield", "Investment Grade", "Senior Loans", "Emerging Markets", "Treasury Yields", "Duration", "Liquidity"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-22"
fact_check_sources:
  - "https://fred.stlouisfed.org/series/BAMLH0A0HYM2"
  - "https://www.spglobal.com/spdji/en/indices/fixed-income/"
  - "https://finance.yahoo.com/quote/BKLN/"
  - "https://finance.yahoo.com/quote/HYG/"
  - "https://finance.yahoo.com/quote/LQD/"
  - "https://finance.yahoo.com/quote/EMB/"
description: "An empirical analysis of U.S. high-yield (HYG, JNK), investment-grade (LQD), floating-rate senior loans (BKLN), and emerging-market USD sovereign debt (EMB) versus Treasuries (SHY, IEF) during a +84.1 bps rise in the 10-year Treasury yield."
image: "/assets/img/posts/macro_credit_spectrum_tr_duration.png"
---

Fixed-income investors rarely face a single monolithic **macro** risk factor. Every corporate and sovereign bond return reflects the interaction of at least two distinct engines: **sovereign-rate duration** (sensitivity to U.S. **Treasury** **yield** shifts and **term premium** repricing) and **credit spread** risk (compensation for default probability, downgrade migration, and market **liquidity** shocks).

When benchmark **rates** climb, duration can dominate even when corporate balance sheets remain healthy. As of December 2026, the ICE BofA US High Yield Index Option-Adjusted Spread (`BAMLH0A0HYM2`) hovered near **3.71%–3.76%** (`371–376 bps`), reflecting contained default stress rather than systemic credit panic. Yet over the trailing 250 daily return sessions (`2025-12-22` through `2026-12-21`), the 10-year Treasury yield (`^TNX`) surged <strong>+84.1 bps</strong> (`4.17%` to `5.01%`, unrounded source yields)—producing a stark return divergence across the global credit spectrum.

This research note evaluates seven liquid fixed-income ETFs—`BKLN` (senior floating-rate loans), `HYG` and `JNK` (U.S. high yield), `LQD` (U.S. investment grade), `EMB` (emerging-market USD sovereigns), and Treasury benchmarks `SHY` (1–3Y) and `IEF` (7–10Y)—alongside `SPY` and `^VIX` to separate true credit performance from interest-rate drag.

> Source: [FRED / ICE BofA US High Yield OAS (`BAMLH0A0HYM2`)](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) and Yahoo Finance `Adjusted Close` daily total-return series (`2025-12-22` to `2026-12-21`).

---

## 1. Decomposing Fixed-Income Returns and Cross-Asset Valuation Transmission

For a fixed-coupon corporate or sovereign bond, the approximate total return over a short horizon decomposes into **carry** (coupon income), **benchmark Treasury duration**, and **credit spread duration**:

$$\frac{\Delta P}{P} \approx \text{Carry} - D_{\text{mod}} \cdot \Delta r_f - D_{\text{spread}} \cdot \Delta s_{\text{credit}}$$

Higher Treasury benchmark yields ($r_f$) and wider credit spreads ($s_{\text{credit}}$) simultaneously transmit into equity forward multiples through the required-return denominator of the Gordon Growth Model:

$$P_0 = \frac{D_1}{r - g}, \qquad \frac{P}{E} = \frac{1 - b}{r - g}$$

where $r = r_f + \text{ERP}$ (and corporate borrowing costs rise with $r_f + s_{\text{credit}}$). Crucially, **floating-rate bank loans** (`BKLN`) reset their coupons alongside short-term **Fed** policy benchmarks, pushing effective interest-rate duration ($D_{\text{mod}}$) close to zero while preserving exposure to corporate **credit spread** risk.

---

## 2. Empirical Scoreboard: 1-Year Total Return, Duration, and Equity Beta

Over 250 daily return sessions (`2025-12-22` to `2026-12-21`, `^VIX` mean `18.67`, peak `35.89` on `2026-11-20`), floating-rate and short-duration instruments dominated fixed-rate credit across every risk-adjusted metric.

| ETF | Fixed-Income Segment | 1Y Total Return | Excess vs. IEF | Annualized Vol | Max Drawdown | Beta vs. SPY | Corr vs. SPY | Beta per `+100 bps` Δ10Y | Corr vs. Δ10Y | Ret / Vol Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BKLN** | Senior Floating-Rate Loans | `+4.17%` | `+5.93 pp` | `3.12%` | `-3.07%` | `0.12` | `0.59` | `+0.02%` | `0.00` | `1.34` |
| **SHY** | 1–3Y US Treasury | `+1.57%` | `+3.33 pp` | `1.50%` | `-0.91%` | `0.00` | `0.05` | `-1.65%` | `-0.80` | `1.05` |
| **JNK** | US High Yield Corporate | `+0.73%` | `+2.49 pp` | `3.99%` | `-3.27%` | `0.18` | `0.71` | `-2.59%` | `-0.47` | `0.18` |
| **HYG** | US High Yield Corporate | `+0.57%` | `+2.33 pp` | `3.97%` | `-3.04%` | `0.18` | `0.70` | `-2.71%` | `-0.50` | `0.14` |
| **EMB** | EM USD Sovereign Debt | `-1.70%` | `+0.06 pp` | `6.25%` | `-5.23%` | `0.24` | `0.62` | `-5.68%` | `-0.66` | `-0.27` |
| **IEF** | 7–10Y US Treasury | `-1.76%` | `0.00 pp` | `5.35%` | `-6.81%` | `0.03` | `0.08` | `-6.93%` | `-0.95` | `-0.33` |
| **LQD** | US Investment-Grade Corp | `-1.91%` | `-0.15 pp` | `5.71%` | `-6.01%` | `0.11` | `0.32` | `-6.61%` | `-0.85` | `-0.33` |
| **SPY** | US Equity Benchmark (Ref) | `+8.00%` | `+9.76 pp` | `15.85%` | `-11.62%` | `1.00` | `1.00` | `-1.23%` | `-0.06` | `0.50` |

*(Note: Individual `Excess vs. IEF` and `Ret / Vol Ratio` values are computed from unrounded source data; subtracting rounded columns can differ by `0.01 pp`.)*

![Global Credit Spectrum 1-Year Total Return Drawdown and Duration Sensitivity](/assets/img/posts/macro_credit_spectrum_tr_duration.png)

Three empirical conclusions stand out from the cross-credit tape:

1. **Zero-Duration Carry Won the Rising-Rate Cycle:** `BKLN` led all seven fixed-income ETFs with <strong>+4.17%</strong> total return (`+5.93 pp` ahead of `IEF`) and a <strong>1.34</strong> Return/Vol ratio—more than double `SPY` (`0.50`) and well ahead of `SHY` (`1.05`). Its empirical OLS beta to daily `10Y` yield changes was effectively zero (<strong>+0.02% per +100 bps, corr 0.00</strong>), confirming that coupon resets neutralized the `+84.1 bps` Treasury backup.
2. **Investment Grade Suffered a Duration Penalty:** Despite higher credit quality than high yield, `LQD` posted the *worst* total return (`-1.91%`, `-6.01%` MDD) in the sample—even slightly trailing `IEF` (`-1.76%`). Why? Because `LQD` carries heavy intermediate-to-long duration (`-6.61%` OLS beta per `+100 bps` Δ10Y, corr `-0.85`), leaving it exposed to rising **inflation** and **term premium** expectations without the floating-rate reset of `BKLN` or the shorter maturity cushion of `HYG`/`JNK`.
3. **High Yield Balanced Credit Carry Against Moderate Duration:** Both `JNK` (`+0.73%`) and `HYG` (`+0.57%`) stayed positive for the year, outperforming `LQD` by <strong>+2.48 pp to +2.64 pp</strong> and `IEF` by <strong>+2.33 pp to +2.49 pp</strong>. Their lower realized rate betas (`-2.59%` and `-2.71%`) cushioned the Treasury selloff, though both exhibited meaningfully higher daily equity correlation (`0.70–0.71` vs. `0.32` for `LQD`).

---

## 3. Credit Relative-Performance Ratios and Equity Beta Transmission

Because public ETF prices embed both Treasury rates and credit spreads, institutional desks track **normalized credit-to-Treasury ratios** (starting value `= 100`) to isolate pure spread/carry outperformance:

![Credit Relative Performance Ratios and Equity Beta Transmission](/assets/img/posts/macro_credit_ratios_equity_beta.png)

1. **Pure Credit Outperformance (`HYG/IEF` & `HYG/LQD`):** Over the 250-day horizon, `HYG / IEF` finished at <strong>102.37</strong> (`+2.37%` cumulative relative gain) and `HYG / LQD` finished at <strong>102.53</strong> (`+2.53%`), confirming that shorter-duration credit spreads remained resilient despite elevated **dollar** yields. However, daily percentage changes in `HYG / IEF` registered a <strong>-0.48</strong> correlation with daily `^VIX` percentage changes—proving that credit-vs-Treasury ratios widen sharply downward whenever equity volatility spikes.
2. **Highest Fixed-Income Equity Beta in `EMB`:** Emerging-market USD sovereign debt (`EMB`, `-1.70%` TR, `6.25%` vol) ended nearly flat relative to `IEF` (`EMB / IEF` = `100.06`). Among all seven fixed-income ETFs, `EMB` carried the <strong>highest realized equity beta (+0.24)</strong> while simultaneously retaining heavy `10Y` Treasury sensitivity (`-5.68%` per `+100 bps`), creating a dual-shock vulnerability when rising U.S. **rates** coincide with risk-off equity drawdowns.

---

## 4. Portfolio Implications and Analytical Caveats

- **Separate Rate Risk from Default Risk:** Treating `LQD` as universally "safer" than `BKLN` or `HYG` ignores duration risk. In a rising-rate, stable-OAS (`371–376 bps`) environment, duration was the primary source of drawdown (`LQD` `-6.01%` vs. `BKLN` `-3.07%` and `HYG` `-3.04%`).
- **Floating-Rate Credit Still Carries Default Risk:** Although `BKLN` exhibits near-zero Treasury duration, it retains a `+0.12` equity beta (`0.59` daily correlation to `SPY`). In a sharp recessionary credit crunch—where defaults surge while the **Fed** cuts rates—floating-rate coupons reset *lower* while loan prices gap down, flipping leadership sharply back toward `IEF` and `LQD`.
- **Sample Window Note:** A single 250-day rising-rate window (`+84.1 bps` Δ10Y) emphasizes duration drag over default-cycle losses; empirical OLS betas to `^TNX` measure daily co-movement with the 10-year benchmark rather than each fund's pure portfolio modified duration.


## Related Internal Research

- [US Treasury Yield Curve Slope, Term Premia, and Cross-Asset Duration Sensitivity: SHY, IEF, TLT, TIP, Gold, and the Dollar](/macro%20intelligence/2027/01/10/us-treasury-yield-curve-slope-duration-gold-dollar.html)
- [Sovereign Debt Divergence: Hard-Currency Duration, Local-Currency FX Risk, and US Fiscal Term Premia](/macro%20intelligence/2027/01/07/em-sovereign-debt-hard-vs-local-currency-duration-dollar.html)


## References

- Federal Reserve Bank of St. Louis (FRED), *ICE BofA US High Yield Index Option-Adjusted Spread (`BAMLH0A0HYM2`)* (`https://fred.stlouisfed.org/series/BAMLH0A0HYM2`)
- S&P Dow Jones Indices, *Fixed Income Indices Overview* (`https://www.spglobal.com/spdji/en/indices/fixed-income/`)
- Yahoo Finance, Historical `Adjusted Close` Total Return Data for `BKLN`, `HYG`, `JNK`, `LQD`, `EMB`, `SHY`, `IEF`, `SPY`, `^TNX`, and `^VIX` (`2025-12-22` to `2026-12-21`)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
