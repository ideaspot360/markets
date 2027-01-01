---
layout: post
title: "Financial & Cyclical Sub-Sector Dispersion: Why Broad Financials Beat Regional Banks by 31 pp and Homebuilders Acted Like Bonds"
description: "Three-year daily empirical comparison of XLF, XLI, KBE, KRE, IYT, and XHB vs. SPY under rising 10-year yields and a surging U.S. dollar."
date: 2027-02-05 10:14:29 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Cyclicals", "Financials", "Banks", "Homebuilders", "Industrials", "Transports", "XLF", "KRE", "XHB", "XLI", "IYT"]
author: "Market Context 360 Research"
verification_date: "2027-01-01"
fact_check_sources:
  - "https://finance.yahoo.com/quote/XLF/"
  - "https://finance.yahoo.com/quote/KBE/"
  - "https://finance.yahoo.com/quote/KRE/"
  - "https://finance.yahoo.com/quote/XLI/"
  - "https://finance.yahoo.com/quote/XHB/"
  - "https://finance.yahoo.com/quote/IYT/"
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
  - "https://finance.yahoo.com/quote/UUP/"
image: "/assets/img/posts/eq_cyclicals_tr_dispersion.png"
og_image: "/assets/img/posts/eq_cyclicals_tr_dispersion.png"
---

Investors routinely group financials, industrials, banks, transports, and homebuilders under a single label—"rate-friendly cyclicals"—expecting them to move together when economic growth holds firm and Treasury yields climb. Over the three years ending December 30, 2026, that shortcut broke down completely. While the U.S. 10-year Treasury yield (`^TNX`) rose 120.6 bp from 3.85% to 5.06% and the U.S. dollar proxy (`UUP`) climbed 19.75%, broad financials (`XLF`) and industrials (`XLI`) nearly matched the S&P 500 (`SPY`) with cumulative total returns above 53%. Meanwhile, regional banks (`KRE`) lagged `XLF` by 31.45 percentage points, and homebuilders (`XHB`) ended the three-year window slightly negative at -0.31%—a 54.09 pp chasm inside the same cyclical sleeve.

> Source: Adjusted daily close data via Yahoo Finance (`yfinance`) covering December 28, 2023 to December 30, 2026 (754 trading days; 753 daily return observations; trailing 1-year window December 29, 2025 to December 30, 2026 with 252 daily returns). Risk-free rate assumption for Sharpe ratio calculations: 4.0% annualized. Benchmark: `SPY`. Macro covariates: 10-year U.S. Treasury yield (`^TNX`) and Invesco DB US Dollar Index Bullish Fund (`UUP`). Historical results are descriptive and do not represent investment recommendations.

## 1. Three-Year Total Return Dispersion Across Cyclicals

The cumulative total-return gap across U.S. cyclical ETFs widened into a structural split between diversified large-cap franchises and balance-sheet- or mortgage-sensitive sub-sectors.

![Cumulative Total Return Dispersion of U.S. Financial and Cyclical Sub-Sectors vs. SPY (2023-12-28 to 2026-12-30)](/assets/img/posts/eq_cyclicals_tr_dispersion.png)

Three empirical facts stand out immediately from the performance table below:

| Ticker (Sub-Sector) | 3Y Total Return | 1Y Total Return | CAGR | Ann. Vol | Sharpe (rf=4.0%) | Max Drawdown | Corr. to `SPY` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong><code>SPY</code></strong> (S&P 500) | +58.58% | +7.25% | +16.69% | 16.20% | +0.79 | -18.76% | 1.00 |
| <strong><code>XLF</code></strong> (Financials) | +53.78% | +1.82% | +15.49% | 16.50% | +0.71 | -15.54% | 0.71 |
| <strong><code>XLI</code></strong> (Industrials) | +53.06% | +8.23% | +15.31% | 17.57% | +0.67 | -18.49% | 0.82 |
| <strong><code>KBE</code></strong> (Banks) | +30.31% | -6.58% | +9.26% | 24.04% | +0.32 | -25.98% | 0.59 |
| <strong><code>IYT</code></strong> (Transports) | +24.36% | +7.48% | +7.57% | 21.88% | +0.26 | -26.35% | 0.70 |
| <strong><code>KRE</code></strong> (Regional Banks) | +22.33% | -6.55% | +6.98% | 26.24% | +0.24 | -28.20% | 0.55 |
| <strong><code>XHB</code></strong> (Homebuilders) | -0.31% | -9.53% | -0.10% | 27.59% | -0.01 | -30.53% | 0.56 |

First, **intra-financial dispersion eclipsed broad sector rotation**. `XLF` delivered +53.78% over three years, trailing `SPY` by just 4.80 pp while recording a shallower maximum drawdown (-15.54% vs. -18.76%) and a Sharpe ratio of +0.71. In stark contrast, the equal-weighted bank ETF `KBE` returned +30.31% (lagging `XLF` by 23.47 pp), and regional banks `KRE` returned +22.33% (lagging `XLF` by 31.45 pp). Investors who bought `KRE` as a higher-octane proxy for financials took on 9.74 pp of extra annualized volatility (26.24% vs. 16.50%, or 1.59x `XLF` volatility) only to harvest less than half the compounded growth rate (6.98% vs. 15.49%, with `XLF` CAGR at 2.22x `KRE`).

Second, **trailing 12-month leadership rotated from financials to physical cyclicals**. Across the 2026 calendar window (`2025-12-29` to `2026-12-30`), `XLI` (+8.23%) and `IYT` (+7.48%) both outpaced `SPY` (+7.25%). `XLF` slowed to +1.82%, while `KBE` (-6.58%), `KRE` (-6.55%), and `XHB` (-9.53%) finished solidly negative as higher-for-longer yields compressed housing affordability and regional deposit margins.

Third, **cyclical correlations to the broad market are far looser than commonly assumed**. While `XLI` tracked `SPY` closely (correlation 0.82), `KRE` (0.55), `XHB` (0.56), and `KBE` (0.59) behaved largely on idiosyncratic industry and rate dynamics rather than index beta.

## 2. Factor Sensitivities, Capture Ratios, and Macro Shock Days

To separate market beta from true rate and dollar sensitivity, each ETF's daily excess return is decomposed across ordinary least squares (OLS) slopes against `SPY`, daily changes in `^TNX` (scaled per +10 bp move), and daily `UUP` returns, alongside empirical averages on the 10 most extreme macro shock sessions of the three-year sample.

The macro shock days average **-3.74%** for `SPY` (worst 10 `SPY` days), **+15.2 bp** for `^TNX` (top 10 yield-spike days), and **+1.15%** for `UUP` (top 10 dollar-surge days).

| Ticker | β to `SPY` | Up Capture | Down Capture | Capture Spread (Up−Dn) | β to `^TNX` (per +10 bp) | β to `UUP` | Worst-10 `SPY` Avg | Top-10 `^TNX` Avg | Top-10 `UUP` Avg |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong><code>SPY</code></strong> | 1.00 | 100.0% | 100.0% | 0.0 pp | +0.07% | -0.15 | -3.74% | +0.96% | -0.74% |
| <strong><code>XLF</code></strong> | 0.73 | 70.3% | 65.2% | +5.1 pp | +0.03% | -0.04 | -3.28% | +1.08% | -0.78% |
| <strong><code>XLI</code></strong> | 0.89 | 90.7% | 89.9% | +0.8 pp | -0.01% | -0.20 | -3.35% | +0.83% | -0.67% |
| <strong><code>KBE</code></strong> | 0.88 | 85.3% | 88.6% | -3.3 pp | -0.07% | -0.03 | -4.11% | +0.86% | -0.04% |
| <strong><code>IYT</code></strong> | 0.94 | 87.4% | 93.8% | -6.4 pp | -0.07% | -0.15 | -3.72% | +1.17% | -0.31% |
| <strong><code>KRE</code></strong> | 0.90 | 86.0% | 91.4% | -5.4 pp | -0.03% | +0.01 | -4.27% | +0.93% | +0.15% |
| <strong><code>XHB</code></strong> | 0.95 | 96.7% | 112.9% | -16.2 pp | -1.09% | -0.85 | -2.75% | -1.27% | -1.31% |

![Risk-Return Profile and Macro Shock Sensitivity of U.S. Financial and Cyclical Sub-Sectors](/assets/img/posts/eq_cyclicals_risk_shocks.png)

### The Lone Duration Cyclical: Homebuilders (`XHB`)

Every ticker in the sample except `XHB` posted a near-zero daily rate beta (ranging from -0.07% to +0.07% per +10 bp move in `^TNX`) and rallied between +0.83% and +1.17% on the 10 sharpest yield-spike sessions. Those yield spikes often coincided with stronger-than-expected growth prints or easing recession fears, which benefited banks, diversified financials, industrials, and transports alike.

`XHB` operated in a completely different regime:

- **Bond-like daily rate beta**: Its sensitivity to `^TNX` was **-1.09% per +10 bp**, roughly an order of magnitude more negative than any peer cyclical. On the top 10 yield-spike days, `XHB` fell an average of **-1.27%**—the only negative reading in the table.
- **Hidden dollar drag**: `XHB` also carried a steep negative dollar slope (`β_UUP = -0.85`), sliding **-1.31%** on the 10 strongest `UUP` days, even though U.S. homebuilders generate domestic revenues. That relationship reflects macro tightening impulses: simultaneous jumps in Treasury yields and the U.S. dollar directly reprice mortgage financing expectations.
- **Asymmetric capture and drawdown**: `XHB` captured 96.7% of `SPY` daily gains but **112.9%** of `SPY` daily losses, creating a **-16.2 pp** capture spread and a -30.53% maximum drawdown (1.96x `XLF` maximum drawdown of -15.54%). Paradoxically, during the 10 worst `SPY` equity shock days (-3.74% avg), `XHB` fell only **-2.75%**—buffering broad equity panic by 0.99 pp because equity risk-off episodes often pull Treasury yields lower, partially offsetting stock-market selling for rate-sensitive housing shares.

### Diversified Financials vs. Pure-Play Banks (`XLF` vs. `KBE` / `KRE`)

Why did `XLF` achieve a **+5.1 pp** positive capture spread (70.3% upside vs. 65.2% downside) while `KBE` (-3.3 pp) and `KRE` (-5.4 pp) suffered negative convexity and deeper worst-day drawdowns (-4.11% and -4.27% vs. -3.28%)?

The structural answer lies in **revenue diversification and funding mix**. Market-cap-weighted `XLF` blends large universal banks with payment networks, asset managers, exchanges, and insurers whose fee-based cash flows and investment-income floats scale cleanly in higher-rate regimes without relying heavily on wholesale deposit funding. Equal-weighted `KBE` and regional `KRE` tilt toward net-interest-margin (NIM) lenders whose unrealized securities losses and deposit-beta pressures turn acute when yields stay elevated near 5%.

One subtle offset did appear for regional banks during dollar surges: on the top 10 `UUP` spike sessions (+1.15% avg), `KRE` was the **only** ETF in the sample with a positive average return (<strong>+0.15%</strong>), reflecting domestic revenue insulation relative to globally exposed industrials (`XLI`, -0.67%) and multinational mega-caps in `SPY` (-0.74%). Even so, that modest FX buffer could not offset `KRE`'s structural volatility drag over the full three-year cycle.

## 3. Portfolio Architecture Implications

Treating cyclical equity ETFs as interchangeable growth proxies creates unintended factor bets:

1. **Separate "growth cyclicals" from "duration cyclicals."** `XLF`, `XLI`, and `IYT` behave as pro-growth equities that generally absorb +10 bp yield jolts without drawdown distortion. `XHB` behaves like a high-volatility mortgage-rate proxy that rallies on benign yield compression but suffers severe negative capture when real or nominal discount rates climb.
2. **Account for cap-weighted vs. equal-weighted financial risk.** Within financials, shifting from `XLF` to `KBE` or `KRE` does not simply add levered upside to the same economic cycle—it introduces substantial deposit-beta, credit, and unrealized-duration risk with lower historical risk-adjusted efficiency (Sharpe +0.24 for `KRE` vs. +0.71 for `XLF`).
3. **Evaluate trailing momentum alongside macro regime shifts.** Although `IYT` trailed `XLI` by 28.70 pp over three years, its +7.48% trailing 1-year return demonstrates that physical logistics and industrials can reassert leadership over financials even while `^TNX` hovers around 5%.

### Methodological Limitations

Three constraints qualify these findings. First, daily OLS slopes capture linear contemporaneous co-movement and cannot isolate nonlinear threshold effects (such as sudden mortgage-rate lock-in spikes or regional banking stress events). Second, the 754-day sample spans a specific post-2023 rising-yield, strong-dollar regime; in a rapid Federal Reserve easing cycle, `XHB` and `KRE` could plausibly reverse leadership against `XLF` and `SPY`. Third, all Sharpe ratios assume a flat 4.0% annual risk-free benchmark for comparability across the window rather than time-varying T-bill yields.

## Related Research

- [Technology Sub-Sector Factor Dispersion: Semiconductors vs. Software vs. Cybersecurity Under Rising Yields](https://markets.ideaspot360.com/equities%20&%20factor%20research/2027/02/02/tech-subsector-factor-dispersion-semis-software-cybersecurity.html)
- [Global Equity Regional Leadership: Dollar Beta, Diversification Illusions, and the 2026 Japan Rotation](https://markets.ideaspot360.com/equities%20&%20factor%20research/2027/01/30/global-equity-regional-leadership-dollar-beta.html)
- [The U.S. Equity 2×2 Style Box: Large Value's 22% Rotation, Small-Cap Rate Drag, and the Myth of Long-Duration Growth](https://markets.ideaspot360.com/equities%20&%20factor%20research/2027/01/27/us-equity-style-box-growth-value-rotation-rate-beta.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
