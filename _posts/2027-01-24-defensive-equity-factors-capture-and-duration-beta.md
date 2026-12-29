---
layout: post
title: "Defensive Equity Factor Anatomy: Low-Volatility vs. Sector Proxies, Capture Asymmetry, and the Treasury Duration Trap"
date: 2027-01-24 09:51:38 +0900
category: "Equities & Factor Research"
tags: ["equities", "factor", "low volatility", "USMV", "SPLV", "XLU", "XLP", "XLV", "duration beta"]
author: "Market Context 360 Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/USMV/"
  - "https://finance.yahoo.com/quote/SPLV/"
  - "https://finance.yahoo.com/quote/XLU/"
  - "https://finance.yahoo.com/quote/XLP/"
  - "https://finance.yahoo.com/quote/XLV/"
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "An empirical 3-year decomposition of five U.S. defensive equity ETFs (USMV, SPLV, XLU, XLP, XLV) versus SPY, QQQ, and TLT reveals why bond-proxy sectors cushion equity shocks yet lose ground on rate-spike days."
image: "/assets/img/posts/defensive_factors_capture_and_duration.png"
---

Allocators reach for defensive equities to compress drawdowns without liquidating equity exposure. Yet not all low-beta sleeves protect against the same shock. Over the three years from December 28, 2023 through December 28, 2026 (`752` trading days; `751` daily returns), Utilities (`XLU`) posted a negative <strong><code>`-34.6%`** monthly downside capture during S&P 500 (`SPY`) selloffs—yet suffered **`-1.31%`</code></strong> average losses on the ten worst Treasury (`TLT`) days, nearly triple the `-0.46%` decline in `SPY`.

Factor construction separates true equity-risk dampeners from disguised long-duration bond proxies. Comparing two systematic low-volatility portfolios (`USMV` and `SPLV`) against three traditional defensive sectors (`XLU`, `XLP`, and `XLV`) alongside `SPY`, `QQQ`, and `TLT` exposes the exact trade-offs between upside participation, drawdown compression, and interest-rate sensitivity.

> Source: Daily and monthly dividend-adjusted total-return series pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-28` (`752` trading days; `36` monthly observations: `24` up months, `12` down months for `SPY`). Trailing 1-year slice spans `2025-12-24` through `2026-12-28` (`252` return days). Sharpe ratios use a `4.0%` annual risk-free reference rate.

---

## 1. Two-Factor Decomposition Framework

Evaluating a defensive equity sleeve solely on single-factor equity beta hides its hidden interest-rate tilt. To separate stock-market sensitivity from long-end Treasury sensitivity, we estimate a two-factor ordinary least squares (OLS) regression on daily total returns:

$$r_{i,t} = \alpha_i + \beta_{\text{SPY},i} \cdot r_{\text{SPY},t} + \beta_{\text{TLT},i} \cdot r_{\text{TLT},t} + \varepsilon_{i,t}$$

- <strong><code>Equity Beta</code></strong> (`β_SPY`): Measures co-movement with broad U.S. equities holding long-duration Treasury returns constant.
- <strong><code>Treasury Duration Beta</code></strong> (`β_TLT`): Captures bond-proxy behavior. A positive `β_TLT` means the equity ETF tends to fall when long-end yields spike (`TLT` declines), whereas a negative `β_TLT` signals a rate-shock buffer.

Monthly upside and downside capture ratios compare the average monthly return of each fund against `SPY` conditional on whether `SPY` closed positive (`24` months) or negative (`12` months):

$$\text{Downside Capture}_i = \frac{\mathbb{E}[r_{i,m} \mid r_{\text{SPY},m} < 0]}{\mathbb{E}[r_{\text{SPY},m} \mid r_{\text{SPY},m} < 0]} \times 100\%$$

A <strong><code>negative</code></strong> downside capture means the defensive fund actually generated a positive average return during `SPY` down months.

---

## 2. Empirical 3-Year Performance, Capture, and Factor Loadings

![Defensive Equity Factor Anatomy: Capture Asymmetry and Treasury Duration Beta](/assets/img/posts/defensive_factors_capture_and_duration.png)

Across the `36`-month sample, every defensive sleeve delivered an attractive positive capture spread (Upside Capture minus Downside Capture), though through sharply different mechanisms:

| Ticker (Label) | 3Y Total Return | 3Y CAGR | 3Y Ann. Vol | 3Y Sharpe | 3Y MDD | 1Y Total Return | Up Capture | Down Capture | <strong><code>2F β_SPY** | **2F β_TLT</code></strong> | TTM Div. Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong><code>SPY</code></strong> (S&P 500) | `+60.53%` | `+17.21%` | `16.21%` | `0.82` | `-18.76%` | `+8.17%` | `100.0%` | `100.0%` | `1.00` | `0.00` | `1.07%` |
| <strong><code>USMV** (Min Vol, MSCI) | `+38.90%` | `+11.66%` | **`10.73%`** | **`0.71`** | `-9.36%` | `+10.20%` | `58.3%` | `39.1%` | `0.46` | **`+0.13`</code></strong> | `1.38%` |
| <strong><code>SPLV** (Low Vol, S&P 500) | `+29.87%` | `+9.17%` | `11.49%` | `0.45` | **`-9.22%`</code></strong> | `+8.58%` | `35.5%` | `-4.3%` | `0.28` | `+0.23` | `2.23%` |
| <strong><code>XLU** (Utilities) | **`+50.31%`** | `+14.65%` | `15.81%` | `0.67` | `-16.05%` | `+4.90%` | `47.0%` | **`-34.6%`** | `0.28` | **`+0.34`** | **`2.85%`</code></strong> |
| <strong><code>XLP** (Cons. Staples) | `+35.08%` | `+10.62%` | `13.50%` | `0.49` | `-9.69%` | `+17.68%` | `38.1%` | `-13.3%` | **`0.15`</code></strong> | `+0.27` | `2.76%` |
| <strong><code>XLV** (Health Care) | `+39.87%` | `+11.92%` | `15.47%` | `0.51` | `-17.11%` | **`+18.32%`** | **`61.1%`</code></strong> | `37.5%` | `0.40` | `+0.23` | `1.44%` |
| <strong><code>TLT</code></strong> (20Y+ Treasury) | `-9.04%` | `-3.13%` | `12.18%` | `-0.59` | `-16.59%` | `-5.19%` | `8.6%` | `51.0%` | `0.00` | `1.00` | `4.89%` |
| <strong><code>QQQ</code></strong> (Nasdaq-100) | `+67.69%` | `+18.94%` | `22.19%` | `0.67` | `-22.77%` | `+9.33%` | `112.9%` | `111.2%` | `1.31` | `-0.09` | `0.51%` |

*Table notes: `OLS R²` values for the two-factor daily model are `USMV` (`0.531`), `SPLV` (`0.227`), `XLU` (`0.166`), `XLP` (`0.096`), `XLV` (`0.220`), and `QQQ` (`0.903`). Single-factor `SPY` betas closely align with two-factor estimates (`USMV` `0.47`, `SPLV` `0.29`, `XLU` `0.30`, `XLP` `0.16`, `XLV` `0.41`, `QQQ` `1.30`, `TLT` `0.06`). Unadjusted start-to-end reference prices: `SPY` <code>$476.69</code> to <code>$738.58</code>, `USMV` <code>$77.88</code> to <code>$103.25</code>, `SPLV` <code>$62.55</code> to <code>$76.30</code>, `XLU` <code>$31.70</code> to <code>$43.63</code>, `XLP` <code>$71.88</code> to <code>$89.29</code>, `XLV` <code>$136.24</code> to <code>$181.35</code>, `TLT` <code>$99.78</code> to <code>$79.67</code>, and `QQQ` <code>$411.30</code> to <code>$678.67</code>. Trailing 12-month cash dividend counts: `12` payouts for `SPLV` and `TLT`; `4` payouts for the remaining six ETFs.*

---

## 3. Structural Contrast: Dual-Shock Resilience vs. the Bond-Proxy Trap

![Defensive Equity Risk-Return Profile and Dual-Shock Resilience](/assets/img/posts/defensive_factors_tr_mdd_profile.png)

Testing these sleeves across two distinct tail environments—the <strong><code>10 worst `SPY` sessions** (average `SPY` drop **`-3.74%`**) and the **10 worst `TLT` sessions** (average `TLT` drop **`-2.28%`</code></strong>)—reveals why sector-based defensives and optimizer-based low-volatility portfolios behave so differently:

| Ticker | Avg. Return: Worst 10 `SPY` Days | Shock Reduction vs. `SPY` | Avg. Return: Worst 10 `TLT` Days | Corr. with `TLT` | Capture Spread (Up − Down) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| <strong><code>SPY</code></strong> | `-3.74%` | `0.0%` | `-0.46%` | `0.08` | `0.0pp` |
| <strong><code>USMV** | `-2.07%` | `44.7%` | **`-0.42%`** | **`0.21`</code></strong> | `+19.2pp` |
| <strong><code>SPLV</code></strong> | `-1.53%` | `59.1%` | `-0.61%` | `0.27` | `+39.8pp` |
| <strong><code>XLU** | `-1.46%` | `61.0%` | **`-1.31%`** | **`0.29`** | **`+81.5pp`</code></strong> |
| <strong><code>XLP** | **`-0.90%`** | **`75.9%`</code></strong> | `-0.65%` | `0.26` | `+51.4pp` |
| <strong><code>XLV</code></strong> | `-2.05%` | `45.2%` | `-0.66%` | `0.22` | `+23.6pp` |
| <strong><code>TLT</code></strong> | `+0.29%` | `—` | `-2.28%` | `1.00` | `-42.3pp` |
| <strong><code>QQQ** | `-4.51%` | `-20.6%` | **`-0.31%`</code></strong> | `0.03` | `+1.7pp` |

Three empirical conclusions stand out for portfolio construction:

1. <strong>Sector-optimized min-vol (<code>USMV</code>) avoided the worst duration drag while delivering the highest defensive Sharpe ratio (<code>0.71</code>)</strong>: Because `USMV` constrains sector weights relative to the broad market rather than simply picking the lowest-variance stocks regardless of sector, its Treasury duration beta stayed at <strong><code>`+0.13`</code></strong>—less than half of `XLU` (`+0.34`). On the worst `TLT` days, `USMV` actually held up slightly better than `SPY` (`-0.42%` vs. `-0.46%`), while cutting 3-year volatility by a third (`10.73%` vs. `16.21%`) and halving `MDD` (`-9.36%` vs. `-18.76%`).
2. <strong>Pure low-volatility (<code>SPLV</code>) and Consumer Staples (<code>XLP</code>) crushed equity drawdowns—at the cost of upside drag</strong>: `XLP` recorded the lowest equity beta (`0.15`) and buffered <strong><code>`75.9%`</code></strong> of the average loss on the ten worst `SPY` days (`-0.90%` vs. `-3.74%`). `SPLV` delivered the tightest 3-year drawdown (`-9.22%`) and negative downside capture (`-4.3%`). However, both captured less than `40%` of `SPY`'s upside during rally months (`SPLV` `35.5%`, `XLP` `38.1%`), pulling 3-year CAGR down to `+9.17%` and `+10.62%` versus `SPY`'s `+17.21%`.
3. <strong>Utilities (<code>XLU</code>) exhibits classic bond-proxy convexity</strong>: Regulated dividend cash flows (`2.85%` TTM yield) and capital-intensive balance sheets left `XLU` with the highest duration beta (`+0.34`). During equity growth scares, `XLU` acted as a powerful hedge (`-34.6%` downside capture, `+81.5pp` spread). During inflation or term-premium repricing (`TLT` shock days), however, `XLU` lost `-1.31%` on average—nearly <strong><code>`3×`** the damage of `SPY` and more than **`4×`</code></strong> `QQQ` (`-0.31%`).

---

## 4. Regime-Dependent Playbook for Factor Allocators

Because defensive factor return streams diverge sharply across inflation-driven versus growth-driven drawdowns, static labels like "defensive equity" can mislead risk budgeting:

- <strong><code>When growth scares dominate</code></strong> (falling yields, widening equity volatility): High-yield bond proxies (`XLU`) and pure low-vol baskets (`SPLV`, `XLP`) shine, historically delivering negative downside capture while benefiting from falling discount rates.
- <strong><code>When term-premium or inflation shocks dominate</code></strong> (rising yields alongside equity weakness): Sector-constrained minimum-volatility (`USMV`, `β_TLT = +0.13`) provides far cleaner risk reduction than Utilities (`XLU`, `β_TLT = +0.34`), because its earnings stream is less tethered to long-duration financing costs.
- <strong><code>When pairing with core growth (`QQQ`)</code></strong>: Note that `QQQ` carried a slightly negative duration beta (`-0.09`) over this window and suffered the least on the worst `TLT` days (`-0.31%`). Blending `QQQ` with `USMV` or `XLV` avoids stacking hidden rate sensitivity across the equity sleeve, whereas pairing `QQQ` solely with `XLU` amplifies macro regime whipsaw whenever yields reprice rapidly.
- <strong><code>Watch the `1Y` vs. `3Y` rotation</code></strong>: Over the trailing 12 months (`2025-12-24` to `2026-12-28`), Health Care (`XLV`, `+18.32%`) and Consumer Staples (`XLP`, `+17.68%`) more than doubled `SPY` (`+8.17%`), while Utilities (`XLU`, `+4.90%`) lagged as `TLT` fell `-5.19%`—a live reminder that positive duration beta turns defensive winners into laggards during bond selloffs.

---

## Related Research

- [U.S. Dividend Factor Spectrum: Yield, Duration Beta, and Quality Cushion](/equities%20&%20factor%20research/2027/01/21/us-dividend-factor-spectrum-yield-duration-beta.html)
- [International Equity Factor Dispersion: FX-Hedged vs. Unhedged Return Decomposition](/equities%20&%20factor%20research/2027/01/18/international-equity-factor-fx-hedged-vs-unhedged-dispersion.html)
- [Tail Risk Anatomy: Kurtosis, CVaR, and Correlation Asymmetry](/market%20structure%20&%20technicals/2027/01/23/tail-risk-kurtosis-cvar-correlation-asymmetry.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
