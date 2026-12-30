---
layout: post
title: "Global Equity Regional Leadership: Dollar Beta, Diversification Illusions, and the 2026 Japan Rotation"
date: 2027-01-30 09:42:17 +0900
category: "Equities & Factor Research"
tags: ["equities", "factor", "global", "dispersion", "EFA", "EEM", "EWJ", "VGK", "INDA", "MCHI", "dollar"]
author: "Market Context 360 Research"
verification_date: "2026-12-30"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/EFA/"
  - "https://finance.yahoo.com/quote/VGK/"
  - "https://finance.yahoo.com/quote/EWJ/"
  - "https://finance.yahoo.com/quote/EEM/"
  - "https://finance.yahoo.com/quote/INDA/"
  - "https://finance.yahoo.com/quote/MCHI/"
  - "https://finance.yahoo.com/quote/UUP/"
description: "An empirical 3-year cross-border equity study of SPY, EFA, VGK, EWJ, EEM, INDA, and MCHI quantifying USD total returns, U.S. equity correlations, dollar beta, and shock-day resilience from 2023 to 2026."
image: "/assets/img/posts/eq_global_regions_cumulative_corr.png"
---

Allocators diversify outside the United States for two reasons: to dampen U.S. equity drawdowns and to reduce dollar concentration. Yet across the three years from December 28, 2023 through December 29, 2026 (`753` trading days; `UUP` rising <strong><code>+19.59%</code></strong>), global equities delivered a sharp lesson in <strong>which regions actually diversify <code>SPY</code></strong>—and which ones simply repackage U.S. risk with a steep negative dollar beta.

Over the full window, the United States (`SPY`) led every major region in USD total return at <strong><code>+60.03%</code></strong> (Sharpe <strong><code>0.81</code></strong>). Yet over the trailing 12 months (`2025-12-29` to `2026-12-29`), Japan (`EWJ`) outpaced the U.S. by <strong><code>+3.95pp</code></strong> (`+11.79%` vs. `+7.84%`), while China (`MCHI`, <strong><code>-22.37%</code></strong>) and India (`INDA`, <strong><code>-4.27%</code></strong>) rolled over sharply. Meanwhile, developed ex-U.S. equities (`EFA`) carried a <strong><code>-1.03</code></strong> daily beta to the U.S. dollar (`UUP`)—nearly **seven times** the dollar sensitivity of `SPY` (`-0.15`).

> Source: Dividend-adjusted daily USD total-return closes for seven regional equity ETFs and the U.S. Dollar Index proxy (`UUP`) pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-29` (`753` trading days; `752` daily returns). Trailing 1-year window spans `2025-12-29` through `2026-12-29` (`252` return days). Sharpe ratios use a `4.0%` annual risk-free reference rate.

---

## 1. Decomposing International Equity Risk in USD Terms

Every unhedged foreign equity ETF held by a USD-based investor is a composite position: **local equity returns plus spot currency translation**. Because foreign stocks correlate with U.S. equities while currencies fluctuate against the greenback, we evaluate each region along two orthogonal axes:

$$\beta_{\text{SPY},i} = \frac{\text{Cov}(r_i, r_{\text{SPY}})}{\text{Var}(r_{\text{SPY}})}, \qquad \beta_{\text{UUP},i} = \frac{\text{Cov}(r_i, r_{\text{UUP}})}{\text{Var}(r_{\text{UUP}})}$$

- **Equity Correlation** (`r_SPY`): Values above `0.70` signal tight global risk-on synchronization, limiting crash-day diversification.
- **Dollar Beta** (`β_UUP`): Measures the expected percentage return of region `i` when `UUP` rises `+1%`. Strongly negative values (`-0.90` to `-1.16`) reflect heavy unhedged FX drag during U.S. dollar surges.

---

## 2. Three-Year Regional Leadership & Diversification Map

![Global Equity Leadership, Correlation and Dollar Sensitivity](/assets/img/posts/eq_global_regions_cumulative_corr.png)

Across the `753`-day panel, cumulative USD returns and correlation profiles split cleanly into three structural clusters:

| Ticker (Region) | 3Y Total Return | 3Y CAGR | 3Y Ann. Vol | 3Y Sharpe | 3Y MDD | 1Y Total Return | Corr. w/ `SPY` | `β_SPY` | <strong>`β_UUP`</strong> | TTM Div. Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** (United States) | <strong><code>+60.03%</code></strong> | `+17.07%` | `16.20%` | <strong><code>0.81</code></strong> | `-18.76%` | `+7.84%` | `1.00` | `1.00` | <strong><code>-0.15</code></strong> | `1.08%` |
| **EFA** (Dev. ex-U.S.) | `+44.91%` | `+13.24%` | `15.67%` | `0.59` | <strong><code>-14.05%</code></strong> | `+5.74%` | `0.77` | `0.74` | `-1.03` | <strong><code>2.24%</code></strong> |
| **VGK** (Europe) | `+43.30%` | `+12.81%` | `15.85%` | `0.56` | `-14.31%` | `+3.01%` | `0.70` | `0.69` | <strong><code>-1.16</code></strong> | `2.13%` |
| **EWJ** (Japan) | `+51.23%` | `+14.87%` | `20.37%` | `0.53` | `-16.00%` | <strong><code>+11.79%</code></strong> | `0.73` | `0.91` | `-0.83` | `0.95%` |
| **EEM** (Emerging Mkts) | `+50.73%` | `+14.74%` | `21.65%` | `0.50` | `-24.39%` | `+5.52%` | `0.71` | `0.95` | `-0.93` | `2.00%` |
| **INDA** (India) | <strong><code>+5.90%</code></strong> | `+1.94%` | <strong><code>14.88%</code></strong> | <strong><code>-0.14</code></strong> | `-22.72%` | `-4.27%` | `0.42` | <strong><code>0.39</code></strong> | `-0.47` | `0.00%` |
| **MCHI** (China) | `+23.01%` | `+7.19%` | <strong><code>26.14%</code></strong> | `+0.12` | <strong><code>-30.00%</code></strong> | <strong><code>-22.37%</code></strong> | <strong><code>0.38</code></strong> | `0.61` | `-1.03` | `2.10%` |

*Table notes: Trailing 12-month cash distribution counts totaled `4` for `SPY`, `3` for `VGK`, `2` for `EFA`, `EWJ`, `EEM`, and `MCHI`, and `0` for `INDA`. Unadjusted start-to-end reference prices: `SPY` `$476.69` to `$736.27`, `EFA` `$75.27` to `$99.90`, `VGK` `$64.42` to `$84.73`, `EWJ` `$64.04` to `$89.66`, `EEM` `$40.23` to `$56.73`, `INDA` `$49.02` to `$51.54`, and `MCHI` `$40.46` to `$46.63`.*

Looking at the right panel of Chart 1 reveals a sharp divide between **high-correlation developed peers** (`EFA`, `VGK`, `EWJ`, `EEM` clustered at `r_SPY = 0.70–0.77`) and **idiosyncratic single-country markets** (`MCHI` `0.38`, `INDA` `0.42`).

---

## 3. Stress Test: U.S. Equity Selloffs vs. Dollar Surges

![Global Equity Rotation and Cross-Border Shock Resilience](/assets/img/posts/eq_global_regions_rotation_shocks.png)

Testing all seven regions across two distinct stress tails—the **10 worst `SPY` sessions** (average `-3.74%`) and the **10 strongest `UUP` dollar-surge sessions** (average `+1.15%`)—separates genuine shock absorbers from disguised FX bets:

| Ticker (Region) | Avg. Return: Worst 10 `SPY` Days (-3.74%) | Avg. Return: Top 10 `UUP` Days (+1.15%) | Corr. w/ `UUP` | 3Y MDD |
| :--- | :---: | :---: | :---: | :---: |
| **SPY** (United States) | `-3.74%` | <strong><code>-0.74%</code></strong> | `-0.06` | `-18.76%` |
| **EFA** (Dev. ex-U.S.) | `-2.83%` | `-1.98%` | `-0.44` | <strong><code>-14.05%</code></strong> |
| **VGK** (Europe) | `-2.50%` | <strong><code>-2.11%</code></strong> | <strong><code>-0.49</code></strong> | `-14.31%` |
| **EWJ** (Japan) | `-3.71%` | `-1.63%` | `-0.27` | `-16.00%` |
| **EEM** (Emerging Mkts) | `-3.50%` | `-1.71%` | `-0.29` | `-24.39%` |
| **INDA** (India) | <strong><code>-1.13%</code></strong> | `-0.77%` | `-0.21` | `-22.72%` |
| **MCHI** (China) | `-2.12%` | `-1.50%` | `-0.26` | <strong><code>-30.00%</code></strong> |

Three institutional takeaways emerge from the dual-shock table:

1. <strong>Europe (<code>VGK</code>) and Developed ex-U.S. (<code>EFA</code>) softened equity crashes—but doubled down on dollar losses</strong>: On the worst `SPY` days, `VGK` (`-2.50%`) and `EFA` (`-2.83%`) fell significantly less than `SPY` (`-3.74%`), keeping 3-year maximum drawdowns near `-14%`. Yet on the top 10 `UUP` surge days (`+1.15%`), `VGK` fell <strong><code>-2.11%</code></strong> and `EFA` fell <strong><code>-1.98%</code></strong>—nearly **triple** `SPY`'s `-0.74%` decline.
2. <strong>Japan (<code>EWJ</code>) captured the 2026 rotation despite a high equity beta</strong>: Over the trailing 12 months, `EWJ` delivered <strong><code>+11.79%</code></strong> (`+3.95pp` ahead of `SPY`) while carrying the lowest dollar beta among the developed non-U.S. peers (`-0.83` vs. `VGK` `-1.16`). On acute `SPY` crash days, however, `EWJ` fell virtually point-for-point with the U.S. (`-3.71%` vs. `-3.74%`).
3. <strong>India (<code>INDA</code>) and China (<code>MCHI</code>) offered true low correlation—at the cost of negative or weak Sharpe</strong>: `INDA` absorbed <strong><code>69.8%</code></strong> less damage than `SPY` on the worst U.S. crash days (`-1.13%` vs. `-3.74%`) and matched `SPY` on dollar-surge days (`-0.77%` vs. `-0.74%`), yet returned just `+5.90%` over three years (Sharpe `-0.14`). `MCHI` surged early and peaked above `+70%` in late 2025 before collapsing `-22.37%` over the trailing year (MDD `-30.00%`, Sharpe `+0.12`).

---

## 4. Portfolio Construction Takeaways for Global Allocators

- **Do not assume `EFA` or `EEM` hedge U.S. market stress**: With `SPY` correlations of `0.71–0.77`, broad international equity baskets still drop `-2.83%` to `-3.50%` on worst U.S. sessions while adding substantial negative dollar beta (`-0.93` to `-1.03`).
- **Separate FX exposure from regional stock selection**: Because `UUP` gained `+19.59%` over three years (`+10.94%` in the trailing year), unhedged European (`VGK`, `β_UUP = -1.16`) and developed-market (`EFA`, `-1.03`) investors absorbed persistent currency headwinds. Consider FX-hedged sleeves when the U.S. rate differential supports a firm dollar.
- <strong>Size idiosyncratic markets (<code>INDA</code>, <code>MCHI</code>) as tactical satellites</strong>: Low correlation (`0.38–0.42`) is only valuable when paired with disciplined risk limits. `MCHI`'s `26.14%` volatility and `-30.00%` drawdown highlight how quickly single-country policy cycles overwhelm diversification benefits.

---

## Related Research

- [The U.S. Equity 2×2 Style Box: Large Value's 22% Rotation, Small-Cap Rate Drag, and the Myth of Long-Duration Growth](/equities%20&%20factor%20research/2027/01/27/us-equity-style-box-growth-value-rotation-rate-beta.html)
- [Defensive Equity Factor Anatomy: Low-Volatility vs. Sector Proxies, Capture Asymmetry, and the Treasury Duration Trap](/equities%20&%20factor%20research/2027/01/24/defensive-equity-factors-capture-and-duration-beta.html)
- [International Equity Factor Dispersion: FX-Hedged vs. Unhedged Return Decomposition](/equities%20&%20factor%20research/2027/01/18/international-equity-factor-fx-hedged-vs-unhedged-dispersion.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
