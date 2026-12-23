---
layout: post
title: "Equity Size, Weighting Concentration, and Rate Sensitivity: QQQ, SPY, RSP, and IWM Empirical Regimes"
date: 2027-01-15 17:41:23 +0900
category: "Equities & Factor Research"
categories: ["Equities & Factor Research"]
tags: ["equities", "factor-research", "equal-weight", "cap-weight", "small-cap", "breadth", "concentration", "rates"]
author: "Market Context 360 Research"
verification_date: "2026-12-23"
fact_check_sources:
  - "https://finance.yahoo.com/"
  - "https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/"
  - "https://www.ftserussell.com/products/indices/russell-us"
description: "An empirical three-year study of cap-weight concentration, equal-weight breadth, and small-cap rate sensitivity across QQQ, SPY, RSP, and IWM using dividend-adjusted daily and weekly returns."
image: "/assets/img/posts/eq_concentration_cumulative_relative_ratio.png"
---

Modern U.S. equities do not behave as a single monolithic asset class. Market-cap weighting concentrates capital in cash-rich mega-cap momentum leaders, equal-weighting systematically rebalances toward the median constituent and mid-cap breadth, and small-cap indices carry heavier domestic cyclicality and refinancing exposure. Understanding how these structural factor tilts behave across dispersion and Treasury yield regimes is essential for institutional equity allocation.

Using dividend-adjusted daily and weekly Friday-close data from Yahoo Finance spanning `2023-12-29` through `2026-12-22` (`750` trading days, `2.98` years), this note benchmarks four core equity weighting exposures: <strong><code>QQQ</code></strong> (Nasdaq-100 cap-weighted growth), <strong><code>SPY</code></strong> (S&P 500 cap-weighted core), <strong><code>RSP</code></strong> (S&P 500 equal-weight), and <strong><code>IWM</code></strong> (Russell 2000 small-cap).

---

## 1. Structural Mechanics: Concentration vs. Breadth Rebalancing

The return difference between a cap-weighted benchmark and an equal-weighted index is governed by weight concentration and periodic rebalancing drift. Let $w_{i,t}^{\text{CW}} = \text{MCap}_{i,t} / \sum_j \text{MCap}_{j,t}$ represent cap-weight allocations and $w_{i,t}^{\text{EW}} = 1/N$ equal-weight allocations ($N=500$ for `RSP`). Their single-period return spread decomposes into:

$$
R_{t}^{\text{EW}} - R_{t}^{\text{CW}} = \sum_{i=1}^{N} \left(\frac{1}{N} - w_{i,t}^{\text{CW}}\right) R_{i,t}
$$

When Mega-Cap leadership dominates—expanding top-constituent weights and valuation multiples—the spread turns strongly negative. Conversely, during market-broadening regimes where cross-sectional dispersion favors the median stock over mega-cap anchors, `RSP` captures a systematic <strong>contrarian rebalancing premium</strong> by trimming prior winners and reallocating to laggards each quarter.

- <strong><code>QQQ</code> &amp; <code>SPY</code> (Cap-Weight):</strong> Skewed toward large-balance-sheet, high-quality, net-cash growth franchises that can earn higher interest income on cash reserves while funding capital expenditures internally.
- <strong><code>RSP</code> (Equal-Weight):</strong> Removes mega-cap concentration, shifting factor exposure down-cap toward industrials, financials, and mid-sized constituents with tighter credit and cycle sensitivity.
- <strong><code>IWM</code> (Russell 2000 Small-Cap):</strong> Tilted toward domestically oriented smaller firms with higher floating-rate debt shares, thinner liquidity cushions, and greater sensitivity to external refinancing costs.

---

## 2. Three-Year Total Return &amp; Calendar Rotation

Across the full <code>2023-12-29</code> to <code>2026-12-22</code> window, 10-year U.S. Treasury yields (<code>^TNX</code>) climbed from <code>3.87%</code> to <code>5.01%</code>, the 13-week T-bill benchmark (<code>^IRX</code>) averaged <code>4.26%</code>, and the Cboe Volatility Index (<code>^VIX</code>) averaged <code>17.77</code> (ending at <code>17.35</code>).

![Equity Size & Weighting Regimes: QQQ, SPY, RSP, and IWM](/assets/img/posts/eq_concentration_cumulative_relative_ratio.png)

<p class="img-caption">Figure 1: Dividend-adjusted cumulative total return indexed to 100 (left) and relative performance ratio versus SPY (right) from 2023-12-29 through 2026-12-22.</p>

| Ticker | Structural Tilt | Start Price (USD) | End Price (USD) | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe (vs. <code>^IRX</code>) | Max Drawdown (%) | Beta vs. <code>SPY</code> |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong><code>QQQ</code></strong> | Cap-Weight Growth | 402.97 | 677.99 | +68.25% | +19.07% | 22.18% | 0.67 | -22.77% | 1.30 |
| <strong><code>SPY</code></strong> | Cap-Weight Core | 458.75 | 731.48 | +59.45% | +16.94% | 16.20% | 0.78 | -18.76% | 1.00 |
| <strong><code>RSP</code></strong> | Equal-Weight Core | 150.34 | 214.79 | +42.87% | +12.71% | 14.07% | 0.60 | -17.81% | 0.74 |
| <strong><code>IWM</code></strong> | Small-Cap Core | 194.06 | 267.59 | +37.89% | +11.38% | 20.99% | 0.34 | -27.50% | 1.06 |

<p class="table-note">Note: Metrics are computed from unrounded dividend-adjusted daily closes (n = 750 return observations, 2.98 calendar years). Sharpe ratios use the full-sample mean 13-week T-bill yield (<code>^IRX</code> = 4.26%) as the hurdle rate. Taxes, brokerage commissions, and bid-ask spreads are excluded.</p>

### Calendar-Year Leadership Rotation

The full-sample cumulative lead masks a sharp late-period breadth shift. In both 2024 and 2025, narrow cap-weight dominance drove wide outperformance of <code>QQQ</code> and <code>SPY</code> over <code>RSP</code> and <code>IWM</code>. In 2026 YTD (through <code>2026-12-22</code>), leadership flipped: <strong><code>RSP</code></strong> led all four benchmarks.

| Calendar Period | <code>QQQ</code> (%) | <code>SPY</code> (%) | <code>RSP</code> (%) | <code>IWM</code> (%) | Regime Character |
| :--- | :---: | :---: | :---: | :---: | :--- |
| <strong>2024</strong> | +25.58% | +24.89% | +12.79% | +11.38% | Extreme mega-cap concentration |
| <strong>2025</strong> | +20.77% | +17.72% | +11.21% | +12.66% | Continued cap-weight leadership |
| <strong>2026 YTD</strong> (to Dec 22) | +10.94% | +8.46% | +13.90% | +9.89% | Broadening rotation (<code>RSP</code> leads) |

> Source: Yahoo Finance dividend-adjusted daily closing prices (<code>QQQ</code>, <code>SPY</code>, <code>RSP</code>, <code>IWM</code>, <code>^TNX</code>, <code>^VIX</code>, <code>^IRX</code>), 2023-12-29 through 2026-12-22; S&amp;P Dow Jones Indices (S&amp;P 500 Equal Weight methodology); FTSE Russell (Russell 2000 methodology).

Two relative-ratio inflection points reinforce how cyclical concentration can be:
1. <strong><code>RSP / SPY</code> Ratio</strong>: Compressed from <code>100.00</code> to a trough of <strong><code>82.64</code></strong> on <code>2026-10-07</code>, then staged a late-year rebound to <strong><code>89.60</code></strong> by <code>2026-12-22</code>.
2. <strong><code>IWM / SPY</code> Ratio</strong>: Bottomed at <strong><code>81.62</code></strong> on <code>2025-04-11</code> before recovering partially to <strong><code>86.48</code></strong>. Meanwhile, <strong><code>QQQ / SPY</code></strong> peaked at <strong><code>113.19</code></strong> on <code>2026-06-22</code> and moderated to <strong><code>105.52</code></strong>.

---

## 3. Empirical Rate Sensitivity: Quartile Yield Shocks vs. Unconditional Beta

To reduce daily bond-equity close-timing noise, rate and volatility sensitivities are estimated using `156` weekly Friday-to-Friday observations (`2024-01` through `2026-12`).

![10-Year Yield Sensitivity & Risk-Return Profile Across Equity Sizes](/assets/img/posts/eq_concentration_rate_sensitivity_risk_return.png)

<p class="img-caption">Figure 2: Mean weekly equity returns during bottom-quartile falling-yield weeks vs. top-quartile rising-yield weeks (left), and full-sample annualized volatility vs. CAGR with bubble area proportional to maximum drawdown magnitude (right).</p>

| Ticker | Falling 10Y Weeks (`<= -6.8 bp`, `n=41`) | Rising 10Y Weeks (`>= +7.9 bp`, `n=39`) | Unconditional OLS (`% / +10 bp ^TNX`) | Weekly `^TNX` Corr | Unconditional OLS (`% / +1 pt ^VIX`) | Weekly `^VIX` Corr |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong><code>QQQ</code></strong> | -0.28% | +0.01% | +0.40% | +0.16 | -0.59% | -0.78 |
| <strong><code>SPY</code></strong> | -0.15% | -0.11% | +0.26% | +0.14 | -0.46% | -0.83 |
| <strong><code>RSP</code></strong> | +0.02% | -0.53% | +0.01% | +0.01 | -0.37% | -0.77 |
| <strong><code>IWM</code></strong> | -0.10% | -1.06% | -0.02% | -0.01 | -0.52% | -0.73 |

A critical nuance emerges when comparing <strong>quartile yield shocks</strong> against <strong>unconditional OLS slopes</strong>:
- <strong>Acute Rate Spikes Hurt Breadth and Small-Caps Most:</strong> In the top quartile of weekly 10-year yield surges (<code>>= +7.9 bp/week</code>, <code>n=39</code>), <code>IWM</code> averaged <strong><code>-1.06%</code></strong> per week and <code>RSP</code> averaged <strong><code>-0.53%</code></strong> per week, while <code>SPY</code> (<code>-0.11%</code>) and <code>QQQ</code> (<code>+0.01%</code>) stayed comparatively insulated.
- <strong>Why Unconditional Slopes Look Milder or Positive:</strong> Across all <code>156</code> weeks combined, growth-positive repricing (rising yields alongside resilient economic data) lifted both rates and mega-cap equities, pulling unconditional <code>^TNX</code> correlations slightly positive for <code>QQQ</code> (<code>+0.16</code>) and <code>SPY</code> (<code>+0.14</code>) and near zero for <code>RSP</code> (<code>+0.01</code>) and <code>IWM</code> (<code>-0.01</code>).
- <strong>Volatility Regimes Dominate Linearly:</strong> Weekly equity returns exhibited far stronger linear linkage to <code>^VIX</code> changes (<code>-0.73</code> to <code>-0.83</code>) than to <code>^TNX</code> changes, underscoring that risk-off volatility shocks remain the dominant short-horizon factor.

---

## 4. Cross-Asset Correlation Structure &amp; Portfolio Implications

Daily return correlations reveal why <code>RSP</code> functions empirically as a structural bridge between large-cap core and small-cap equities rather than a near-clone of <code>SPY</code>:

| Daily Return Corr | <code>QQQ</code> | <code>SPY</code> | <code>RSP</code> | <code>IWM</code> |
| :--- | :---: | :---: | :---: | :---: |
| <strong><code>QQQ</code></strong> | 1.000 | 0.949 | 0.705 | 0.740 |
| <strong><code>SPY</code></strong> | 0.949 | 1.000 | 0.858 | 0.821 |
| <strong><code>RSP</code></strong> | 0.705 | 0.858 | 1.000 | 0.878 |
| <strong><code>IWM</code></strong> | 0.740 | 0.821 | 0.878 | 1.000 |

- <strong><code>RSP</code> correlates more closely with <code>IWM</code> (<code>0.878</code>) than with <code>SPY</code> (<code>0.858</code>)</strong>, and shows only <code>0.705</code> correlation with <code>QQQ</code>. Equal-weighting meaningfully reduces mega-cap factor redundancy.
- <strong>Efficiency Check:</strong> Over this three-year period, <code>SPY</code> delivered the highest Sharpe ratio (<code>0.78</code>), while <code>RSP</code> posted the lowest annualized volatility (<code>14.07%</code>) and shallowest maximum drawdown (<code>-17.81%</code>). <code>IWM</code> carried nearly the same volatility as <code>QQQ</code> (<code>20.99%</code> vs. <code>22.18%</code>) with a deeper drawdown (<code>-27.50%</code> vs. <code>-22.77%</code>) and materially lower Sharpe (<code>0.34</code>), reflecting refinancing drag and earnings fragility.

### Methodological Caveats

1. <strong>Sample Window Sensitivity:</strong> A <code>2.98</code>-year sample covering <code>2024–2026</code> reflects a specific higher-rate, AI-led expansion and subsequent late-2026 rotation; longer secular cycles (such as 2000–2007 or 2010–2019) produced materially different size and equal-weight premia.
2. <strong>Yield Proxy Limits:</strong> <code>^TNX</code> captures nominal 10-year Treasury yields and does not separate real-rate shocks from breakeven inflation expectations, which affect equity valuation multiples differently.
3. <strong>Exclusion of Frictions:</strong> Dividend-adjusted returns omit fund expense ratios not already embedded in NAV, transaction costs, and tax drag from <code>RSP</code> quarterly rebalancing or taxable distributions.

---


## Related Internal Research

- [US Sector Leadership Rotation, Breadth Dispersion, and Rate Sensitivity Across All 11 GICS Sectors](/equities%20&%20factor%20research/2027/01/12/us-sector-leadership-dispersion-breadth-rate-sensitivity.html)
- [US Equity Factor Dispersion: Quality, Value, Momentum, and Minimum Volatility Risk-Adjusted Payoffs](/equities%20&%20factor%20research/2027/01/09/us-equity-factor-dispersion-quality-value-momentum-minvol.html)


## References

- [Yahoo Finance — Historical Market Data (`QQQ`, `SPY`, `RSP`, `IWM`, `^TNX`, `^VIX`, `^IRX`)](https://finance.yahoo.com/)
- [S&amp;P Dow Jones Indices — S&amp;P 500 Equal Weight Index Methodology](https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/)
- [FTSE Russell — Russell U.S. Indexes (Russell 2000) Methodology](https://www.ftserussell.com/products/indices/russell-us)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
