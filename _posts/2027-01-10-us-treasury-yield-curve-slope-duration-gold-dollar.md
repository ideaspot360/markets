---
layout: post
title: "US Treasury Yield Curve Slope, Term Premia, and Cross-Asset Duration Sensitivity: SHY, IEF, TLT, TIP, Gold, and the Dollar"
date: 2027-01-10 09:54:18 +0900
category: "Macro Intelligence"
tags: ["Macro", "Treasury Yields", "Yield Curve", "Duration", "Term Premium", "TIPS", "Gold", "US Dollar", "Fed"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-20"
fact_check_sources:
  - "https://www.newyorkfed.org/research/capital_markets/ycfaq"
  - "https://finance.yahoo.com/quote/%5EIRX/"
  - "https://finance.yahoo.com/quote/%5EFVX/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
  - "https://finance.yahoo.com/quote/%5ETYX/"
description: "An empirical analysis of the U.S. Treasury yield curve (10Y-3M and 30Y-5Y slopes), bear-flattening dynamics, and realized duration sensitivity across SHY, IEF, TLT, TIP, GLD, and UUP over 250 daily return sessions."
image: "/assets/img/posts/macro_yield_curve_slope_10y3m.png"
---

Few **macro** variables reprice global asset classes as decisively as the level and slope of the U.S. **Treasury** **yield** curve. Short-end bills (`3M`) anchor directly to the **Fed** policy rate and **FOMC** expectations, the intermediate belly (`5Y` to `10Y`) prices growth and **inflation** persistence, and the ultra-long end (`30Y`) absorbs fiscal supply and structural **term premium** compensation.

This research note examines 251 aligned daily sessions (`2025-12-19` through `2026-12-18`, 250 return days) across four benchmark U.S. Treasury yield proxies (`^IRX`, `^FVX`, `^TNX`, `^TYX`) and six major duration/real-asset ETFs: `SHY` (1–3Y), `IEF` (7–10Y), `TLT` (20+Y), `TIP` (TIPS inflation-protected Treasuries), `GLD` (**gold**), and `UUP` (U.S. **dollar** index proxy). Using ordinary least squares (OLS) regressions on daily `10Y` yield changes, we measure *realized empirical duration* alongside total return, volatility, and drawdown resilience.

> Source: [Federal Reserve Bank of New York (Yield Curve FAQ)](https://www.newyorkfed.org/research/capital_markets/ycfaq) and Yahoo Finance daily yields/prices (`^IRX`, `^FVX`, `^TNX`, `^TYX`, `SHY`, `IEF`, `TLT`, `TIP`, `GLD`, `UUP`, `2025-12-19` to `2026-12-18`).

---

## 1. Yield Curve Anatomy: Rising Levels Without Inversion

Unlike prior inverted-curve episodes, both the `10Y - 3M` spread (tracked by the New York Fed recession model) and the `30Y - 5Y` spread remained **strictly positive** throughout all 251 observed sessions (`0` inverted days). Yet beneath that positive slope, yields shifted violently upward in a **belly-led bear flattening** across intermediate and long maturities.

| Tenor / Spread | Start (`2025-12-19`) | End (`2026-12-18`) | Net Change (bps) | Period Mean | Period Low (Date) | Period High (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **3M** (`^IRX`) | `3.52%` | `4.29%` | `+76.8 bps` | `3.76%` | `3.51%` (`2026-01-08`) | `4.29%` (`2026-12-18`) |
| **5Y** (`^FVX`) | `3.69%` | `4.82%` | `+112.5 bps` | `4.28%` | `3.51%` (`2026-02-27`) | `5.09%` (`2026-09-30`) |
| **10Y** (`^TNX`) | `4.15%` | `4.98%` | `+82.8 bps` | `4.58%` | `3.96%` (`2026-02-27`) | `5.31%` (`2026-10-05`) |
| **30Y** (`^TYX`) | `4.83%` | `5.37%` | `+54.4 bps` | `5.09%` | `4.63%` (`2026-02-27`) | `5.66%` (`2026-10-05`) |
| **10Y - 3M Slope** | `+62.9 bps` | `+68.9 bps` | `+6.0 bps` | `+81.9 bps` | `+38.4 bps` | `+129.3 bps` |
| **30Y - 5Y Slope** | `+113.5 bps` | `+55.4 bps` | `-58.1 bps` | `+81.1 bps` | `+40.4 bps` | `+114.6 bps` |

*(Note: Individual tenor net changes and slope spreads are computed from unrounded source closing yields; rounding to two decimals can introduce `up to ~1 bp` visual differences.)*

![US Treasury Yield Curve Levels and Key Slope Spreads](/assets/img/posts/macro_yield_curve_slope_10y3m.png)

Two **rates** regime signals stand out:

1. **Belly Repricing Led the Curve:** The `5Y` Treasury yield surged <strong>+112.5 bps</strong> (`3.69%` → `4.82%`), outpacing both `3M` (`+76.8 bps`) and `30Y` (`+54.4 bps`). As a result, the `30Y - 5Y` slope compressed by <strong>-58.1 bps</strong>, reflecting markets repricing higher-for-longer policy expectations rather than a classic recession-driven bull steepener.
2. **Short-End Anchoring vs. Long-End Peak:** While the `10Y` (`5.31%`) and `30Y` (`5.66%`) peaked on `2026-10-05` before easing into year-end, the `3M` T-bill yield closed at its <strong>1-year high (4.29%)</strong> on `2026-12-18`, underscoring tight short-term **liquidity** conditions.

---

## 2. Empirical Duration Sensitivity and Cross-Asset Payoffs

Textbook duration approximates bond price sensitivity to a parallel `+100 bps` yield shock ($\Delta P / P \approx -D_{\text{mod}} \cdot \Delta y$). To test how actual market instruments responded to daily `10Y` yield changes ($\Delta y_{10}$ in percentage points), we estimate the OLS beta of daily percentage returns against $\Delta y_{10}$ alongside full-year total return (`Adjusted Close`), volatility, and correlation with both $\Delta y_{10}$ and the U.S. **dollar** (`UUP`).

| ETF | Asset / Segment | 1Y Total Return | Annualized Vol | Max Drawdown | Beta per `+100 bps` Δ10Y | Corr vs. Δ10Y | Corr vs. UUP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UUP** | US Dollar Index ETF | `+12.33%` | `5.79%` | `-3.50%` | `+2.62%` | `+0.33` | `1.00` |
| **SHY** | 1–3Y US Treasury | `+1.60%` | `1.50%` | `-0.91%` | `-1.65%` | `-0.80` | `-0.39` |
| **TIP** | TIPS (Inflation-Linked) | `-1.10%` | `3.77%` | `-3.95%` | `-4.19%` | `-0.81` | `-0.32` |
| **IEF** | 7–10Y US Treasury | `-1.61%` | `5.34%` | `-6.81%` | `-6.93%` | `-0.95` | `-0.34` |
| **TLT** | 20+Y US Treasury | `-3.86%` | `10.08%` | `-12.47%` | `-12.22%` | `-0.89` | `-0.24` |
| **GLD** | Spot Gold Bullion ETF | `-16.30%` | `30.29%` | `-34.89%` | `-7.62%` | `-0.18` | `-0.46` |

![Cross-Asset Duration Sensitivity Treasury ETFs TIPS Gold and US Dollar](/assets/img/posts/macro_duration_gold_dollar_sensitivity.png)

Three institutional takeaways define this rising-rate **macro** cycle:

1. **Monotonic Duration Drag:** Nominal Treasury ETF returns fell strictly in order of duration: `SHY` (`+1.60%`, `-0.91%` MDD) > `IEF` (`-1.61%`, `-6.81%` MDD) > `TLT` (`-3.86%`, `-12.47%` MDD). Notice why `TLT`'s realized OLS beta to `10Y` yield changes (`-12.22%` per `+100 bps`) is smaller in magnitude than its textbook ~16-year duration: the `30Y` yield rose less (`+54.4 bps`) than the `10Y` (`+82.8 bps`), dampening long-end price swings relative to the benchmark `10Y` proxy.
2. **TIPS Cushion vs. Nominal Intermediate Treasuries:** `TIP` (`-1.10%` TR, `-4.19%` beta to Δ10Y) absorbed the rate backup with a drawdown roughly 42% smaller than `IEF` (`-3.95%` vs. `-6.81%`), confirming that **breakeven** inflation adjustments and shorter effective real-rate sensitivity buffered total return—even though rising real yields still pushed `TIP` slightly negative.
3. **Why Gold Underperformed Alongside a Dollar Surge:** Because bullion generates zero coupon income, rising nominal yields paired with a <strong>+12.33% U.S. dollar rally</strong> (`UUP`, `-3.50%` MDD) raised the opportunity cost of holding **gold** sharply. `GLD` fell <strong>-16.30%</strong> with extreme realized volatility (`30.29%`) and a `-34.89%` drawdown. Notably, `GLD`'s daily correlation to the dollar (`-0.46`) was more than twice as strong in magnitude as its direct correlation to daily `10Y` yield moves (`-0.18`), highlighting FX transmission as a primary short-run driver.

---

## 3. Portfolio Implications and Analytical Caveats

- **Distinguish Policy-Rate Hedges from Fiscal/Term-Premium Shocks:** In an environment where the `10Y - 3M` curve stays positively sloped and `5Y–10Y` yields climb, cash-equivalent short duration (`SHY`) and U.S. **dollar** exposure (`UUP`) historically act as far cleaner hedges than long-duration Treasuries (`TLT`) or non-yielding commodities (`GLD`).
- **Empirical vs. Modified Duration:** Regression-based sensitivity to `^TNX` captures *co-movement with the 10-year benchmark* rather than each fund's pure key-rate modified duration (for example, `TLT` maps primarily to `20Y–30Y` yields, while `SHY` maps to `1Y–3Y` yields). Key-rate non-parallel shifts explain why `TLT`'s realized `10Y` beta (`-12.22%`) sits below its quoted duration.
- **Cross-Asset Equity Valuation Transmission (Gordon Growth & ERP):** Higher risk-free Treasury yields propagate directly into equity multiples via the discount-rate denominator of the Gordon Growth Model:

$$P_0 = \frac{D_1}{r - g}, \qquad \frac{P}{E} = \frac{1 - b}{r - g}$$

where $r = r_f + \text{ERP}$ is the required return on equity (risk-free Treasury yield $r_f$ plus Equity Risk Premium $\text{ERP}$), $g$ is long-run dividend growth, and $b$ is the earnings retention ratio. Holding growth $g$ and payout constant, a `+82.8 bps` rise in the 10-year Treasury yield $r_f$ either expands the denominator $(r - g)$—compressing valuation multiples—or forces the Equity Risk Premium to compress, reducing the excess cushion equities offer over risk-free sovereign paper.

- **Single-Year Macro Regime Context:** A 250-day rising-rate, strong-dollar regime penalizes long duration and gold; conversely, in a recessionary easing cycle featuring falling real yields and a weakening dollar, the exact same duration hierarchy reverses sharply.


## Related Internal Research

- [Sovereign Debt Divergence: Hard-Currency Duration, Local-Currency FX Risk, and US Fiscal Term Premia](/macro%20intelligence/2027/01/07/em-sovereign-debt-hard-vs-local-currency-duration-dollar.html)
- [Global Credit Spreads, Floating-Rate Carry, and Duration Risk: BKLN, HYG, JNK, LQD, and EMB Across Rising Rates](/macro%20intelligence/2027/01/13/global-credit-spreads-duration-floating-rate-loans.html)


## References

- Federal Reserve Bank of New York, *Yield Curve as a Leading Indicator FAQ* (`https://www.newyorkfed.org/research/capital_markets/ycfaq`)
- Yahoo Finance, Historical Daily Yields & `Adjusted Close` Total Return Data for `^IRX`, `^FVX`, `^TNX`, `^TYX`, `SHY`, `IEF`, `TLT`, `TIP`, `GLD`, and `UUP` (`2025-12-19` to `2026-12-18`)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
