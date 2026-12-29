---
layout: post
title: "TIPS vs. Nominal Treasuries: Real-Rate Duration Drag, the Breakeven Cushion, and Yield-Shock Hedges"
date: 2027-01-25 17:19:42 +0900
category: "Macro Intelligence"
tags: ["macro", "Treasury", "TIPS", "breakeven", "yield", "inflation", "duration", "gold", "dollar"]
author: "Market Context 360 Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/STIP/"
  - "https://finance.yahoo.com/quote/TIP/"
  - "https://finance.yahoo.com/quote/SCHP/"
  - "https://finance.yahoo.com/quote/SHY/"
  - "https://finance.yahoo.com/quote/IEF/"
  - "https://finance.yahoo.com/quote/TLT/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/UUP/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
  - "https://finance.yahoo.com/quote/%5EIRX/"
description: "An empirical 3-year macro study of TIPS (STIP, TIP, SCHP) versus nominal Treasuries (SHY, IEF, TLT), gold (GLD), and the U.S. dollar (UUP) as the 10-year Treasury yield climbed from 3.85% to 5.04%."
image: "/assets/img/posts/macro_tips_breakeven_proxy_cumulative.png"
---

When the 10-year U.S. Treasury yield (`^TNX`) surged from `3.85%` on December 28, 2023 to `5.04%` on December 28, 2026 (touching a trough of `3.62%` and a peak of `5.31%`), broad Treasury Inflation-Protected Securities (`TIP`) still absorbed a <strong><code>-3.95%</code></strong> maximum drawdown and lost <strong><code>-1.25%</code></strong> over the trailing 12 months. Meanwhile, short-duration `0-5Y TIPS` (`STIP`) compounded <strong><code>+13.19%</code></strong> across the full three years with annualized volatility of just <strong><code>1.82%</code></strong>—outperforming nominal `1-3Y` Treasuries (`SHY`, `+10.79%`) by <strong><code>+2.40pp</code></strong> while capping drawdowns at <strong><code>-1.39%</code></strong>.

That divergence exposes a critical misconception in macro portfolio construction: TIPS do not eliminate interest-rate risk. They replace **inflation-expectation risk** with a **real-yield duration exposure** that still sells off whenever real discount rates reprice higher.

> Source: Daily dividend-adjusted total-return closes for eight ETFs and CBOE nominal benchmark yields (`^TNX` 10-year Treasury yield, `^IRX` 13-week T-bill yield) pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-28` (`752` trading days; `751` daily returns). Trailing 1-year window spans `2025-12-26` through `2026-12-28` (`252` return days).

---

## 1. Decomposing Nominal Yields and the TIPS Relative-Value Spread

By the Fisher identity, a nominal Treasury yield equals the real yield plus expected inflation (breakeven inflation, `BEI`):

$$y_{\text{nominal},t} = r_{\text{real},t} + \text{BEI}_t$$

A nominal bond (`IEF`, `SHY`, `TLT`) suffers price losses when either `r_real` rises or `BEI` widens. By contrast, a duration-matched TIPS fund (`TIP` vs. `IEF`; `STIP` vs. `SHY`) indexes principal to headline CPI, insulating the holder from rising `BEI`—yet leaving `r_real` duration intact.

Consequently, the cumulative relative return ratio between a TIPS ETF and its nominal counterpart isolates the realized inflation accrual plus changes in breakeven inflation:

$$\text{Relative Ratio}_t = \prod_{s=1}^{t} \frac{1 + r_{\text{TIPS},s}}{1 + r_{\text{Nominal},s}} - 1$$

To quantify empirical rate sensitivity across the full spectrum—including non-Treasury macro hedges (`GLD` and `UUP`)—we estimate a daily ordinary least squares (OLS) regression of each asset's daily return (in `%`) on the daily change in the 10-year nominal yield (`Δ10Y` in basis points), scaled to a <strong><code>+10bp</code></strong> shock:

$$r_{i,t}(\%) = \alpha_i + \beta_{i} \cdot \Delta y_{10\text{Y},t}(\text{bp}) + \varepsilon_{i,t}, \qquad \beta_{+10\text{bp}} = 10 \cdot \beta_i$$

---

## 2. Three-Year Total Return vs. the Breakeven-Inflation Cushion

![TIPS vs. Nominal Treasuries: Duration Drag and Breakeven-Inflation Cushion](/assets/img/posts/macro_tips_breakeven_proxy_cumulative.png)

Over the three-year window, short-end yields (`^IRX`) eased from `5.22%` to `4.31%` while the 10-year yield (`^TNX`) climbed <strong><code>+119bp</code></strong> from `3.85%` to `5.04%`—a dramatic twist-steepening regime (front-end easing paired with long-end bear-steepening) that punished long-end duration across both nominal and real-rate curves:

| Ticker (Asset Class) | 3Y Total Return | 3Y CAGR | 3Y Ann. Vol | 3Y MDD | 1Y Total Return | <strong>β per +10bp ^TNX</strong> | Corr. w/ Δ10Y | R² (Δ10Y) | TTM Div. Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **STIP** (0-5Y TIPS) | <strong><code>+13.19%</code></strong> | `+4.25%` | `1.82%` | `-1.39%` | <strong><code>+1.95%</code></strong> | <strong><code>-0.133%</code></strong> | `-0.60` | `0.363` | `5.13%` |
| **SHY** (1-3Y Treasury) | `+10.79%` | `+3.50%` | <strong><code>1.57%</code></strong> | <strong><code>-0.97%</code></strong> | `+1.65%` | `-0.153%` | `-0.80` | `0.643` | `3.64%` |
| **TIP** (Broad TIPS) | `+7.19%` | `+2.36%` | `4.24%` | `-3.95%` | `-1.25%` | `-0.424%` | `-0.82` | `0.677` | `4.41%` |
| **SCHP** (Schwab TIPS) | `+8.11%` | `+2.65%` | `4.21%` | `-3.86%` | `-0.71%` | `-0.422%` | `-0.83` | `0.684` | <strong><code>5.26%</code></strong> |
| **IEF** (7-10Y Treasury) | `+5.17%` | `+1.71%` | `5.92%` | `-6.89%` | `-1.97%` | `-0.689%` | <strong><code>-0.96</code></strong> | <strong><code>0.919</code></strong> | `4.14%` |
| **TLT** (20Y+ Treasury) | <strong><code>-9.04%</code></strong> | `-3.13%` | `12.18%` | `-16.59%` | `-5.19%` | <strong><code>-1.321%</code></strong> | `-0.89` | `0.798` | `4.89%` |
| **GLD** (Gold) | <strong><code>+71.84%</code></strong> | `+19.92%` | `22.47%` | `-34.89%` | <strong><code>-20.13%</code></strong> | `-0.435%` | `-0.16` | `0.025` | `0.00%` |
| **UUP** (U.S. Dollar) | `+19.03%` | `+6.02%` | `6.64%` | `-10.05%` | <strong><code>+10.50%</code></strong> | <strong><code>+0.303%</code></strong> | <strong><code>+0.38</code></strong> | `0.141` | `0.00%` |

*Table notes: Trailing 12-month cash dividend payouts totaled `12` distributions for `SHY`, `IEF`, and `TLT`, versus `8` (`STIP`), `6` (`TIP`), and `10` (`SCHP`)—reflecting months where CPI accrual adjustments reduce or omit cash distributions—and `0` for `GLD` and `UUP`. Unadjusted start-to-end reference prices: `STIP` <code>$98.56</code> to <code>$99.21</code>, `SHY` <code>$82.00</code> to <code>$81.12</code>, `TIP` <code>$107.62</code> to <code>$104.19</code>, `SCHP` <code>$26.12</code> to <code>$25.03</code>, `IEF` <code>$96.63</code> to <code>$90.72</code>, `TLT` <code>$99.78</code> to <code>$79.67</code>, `GLD` <code>$191.47</code> to <code>$329.02</code>, and `UUP` <code>$27.04</code> to <code>$29.78</code>.*

Pairwise breakeven spreads confirm why inflation protection still mattered over the full horizon:

- <strong>Intermediate belly (<code>TIP</code> vs. <code>IEF</code>)</strong>: `TIP` beat `IEF` by <strong><code>+2.02pp</code></strong> in cumulative 3-year total return (cumulative relative ratio <strong><code>+1.92%</code></strong>). Notably, daily `TIP − IEF` excess returns posted a <strong><code>+0.75</code></strong> correlation with daily `^TNX` changes—proving that when nominal yields jumped on inflation concerns, `TIP` systematically cushioned the blow relative to `IEF`.
- <strong>Front end (<code>STIP</code> vs. <code>SHY</code>)</strong>: `STIP` outperformed `SHY` by <strong><code>+2.40pp</code></strong> (relative ratio <strong><code>+2.17%</code></strong>) with a much weaker daily correlation to `^TNX` (`+0.13`), because front-end inflation accruals depend primarily on realized CPI carry rather than long-end yield repricing.

---

## 3. Stress Test: Top 10 Yield-Spike Days vs. Top 10 Yield-Drop Days

![Cross-Asset Yield-Shock Sensitivity: Real Rates, Nominal Duration and Hedges](/assets/img/posts/macro_tips_yield_shock_beta.png)

Examining the two tails of daily rate volatility—the **10 largest daily `^TNX` spikes** (average <strong><code>+15.2bp</code></strong>) and the **10 largest daily `^TNX` drops** (average <strong><code>-14.5bp</code></strong>)—sharpens the real-world trade-off between duration dampening and genuine yield-shock hedging:

| Ticker | Avg. Return: Top 10 Yield Spikes (+15.2bp) | Avg. Return: Top 10 Yield Drops (-14.5bp) | β per +10bp ^TNX | Role in a Yield-Shock Regime |
| :--- | :---: | :---: | :---: | :--- |
| **STIP** | <strong><code>-0.19%</code></strong> | `+0.27%` | `-0.133%` | Minimal duration bleed + CPI carry |
| **SHY** | <strong><code>-0.19%</code></strong> | `+0.30%` | `-0.153%` | Front-end nominal ballast |
| **TIP** | `-0.60%` | `+0.56%` | `-0.424%` | Partial cushion vs. `IEF` |
| **SCHP** | `-0.59%` | `+0.55%` | `-0.422%` | Equivalent to `TIP` (higher TTM yield) |
| **IEF** | `-0.99%` | `+0.99%` | `-0.689%` | Pure 7-10Y nominal rate proxy (`R² = 0.919`) |
| **TLT** | <strong><code>-1.79%</code></strong> | <strong><code>+1.55%</code></strong> | `-1.321%` | Maximum nominal duration convexity |
| **GLD** | `-1.22%` | `-0.74%` | `-0.435%` | High-vol macro asset (`R² = 0.025`, non-rate drivers) |
| **UUP** | <strong><code>+0.69%</code></strong> | `-0.51%` | <strong><code>+0.303%</code></strong> | Only positive daily yield-shock hedge |

Three institutional takeaways emerge from the stress table:

1. <strong>Only the U.S. dollar (<code>UUP</code>) profited on acute yield-spike days</strong>: Across the ten worst `^TNX` selloffs, `UUP` averaged <strong><code>+0.69%</code></strong> per session (`β = +0.303%` per `+10bp`), and gained <strong><code>+10.50%</code></strong> during the trailing 12 months when every Treasury sleeve from `TIP` to `TLT` finished negative.
2. <strong>Broad TIPS (<code>TIP</code>/<code>SCHP</code>) cut <code>IEF</code>'s yield-shock loss by ~40%—not 100%</strong>: On `+15.2bp` spike days, `TIP` (`-0.60%`) and `SCHP` (`-0.59%`) absorbed roughly `60%` of `IEF`'s `-0.99%` loss, matching their `β` ratio (`-0.424%` vs. `-0.689%`). For allocators seeking near-zero drawdown when long rates jump, only the short-end sleeves (`STIP` and `SHY`, both `-0.19%`) preserved capital stability.
3. <strong>Gold (<code>GLD</code>) is a low-<code>R²</code> regime hedge, not a daily duration hedge</strong>: Despite returning <strong><code>+71.84%</code></strong> over the full three-year cycle, `GLD` had an `R²` of just <strong><code>0.025</code></strong> against daily `^TNX` moves—falling on **both** the top 10 yield-spike days (`-1.22%`) and the top 10 yield-drop days (`-0.74%`). Its trailing 1-year reversal (`-20.13%`, 3Y MDD `-34.89%`) reinforces that gold responds to broader liquidity, positioning, and reserve-demand cycles rather than mechanical daily duration math.

---

## 4. Portfolio Implications for Allocators

- <strong>When hedging sticky inflation without taking long-end rate risk</strong>: Favor `0-5Y TIPS` (`STIP`) over broad `TIPS` (`TIP`/`SCHP`). `STIP` delivered <strong><code>+13.19%</code></strong> total return over three years with less than half the volatility of `TIP` (`1.82%` vs. `4.24%`, roughly `57%` lower) and less than one-third its daily yield-spike loss (`-0.19%` vs. `-0.60%`).
- <strong>When choosing between <code>TIP</code> and <code>IEF</code> at the belly of the curve</strong>: Treat `TIP − IEF` as a direct breakeven-inflation trade (`corr = +0.75` with `Δ10Y`). Hold `TIP` or `SCHP` when upside CPI surprises threaten to steepen the curve; rotate back to nominal `IEF` only when real yields peak and disinflation lowers `BEI`.
- <strong>When constructing an acute rate-spike buffer</strong>: Remember that no duration-bearing bond ETF—inflation-linked or nominal—posts positive returns on `+15bp` yield-shock sessions. Pairing short-end `STIP` with a modest U.S. dollar (`UUP`) sleeve addresses the exact days when fixed income sells off in unison.

---

## Related Research

- [Oil-to-Gold Ratio and Energy-Driven Inflation: Yield Curve & Real-Asset Transmission](/macro%20intelligence/2027/01/22/oil-to-gold-ratio-energy-inflation-yield-transmission.html)
- [Copper-to-Gold Ratio and the Denominator Trap: Dissecting Yield Transmission](/macro%20intelligence/2027/01/19/copper-to-gold-ratio-denominator-yield-transmission.html)
- [Treasury Belly Shocks, Real Rates, and Cross-Asset Yield Beta](/macro%20intelligence/2027/01/16/treasury-belly-shock-real-rates-cross-asset-yield-beta.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
