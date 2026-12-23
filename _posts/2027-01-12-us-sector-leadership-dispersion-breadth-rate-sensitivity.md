---
layout: post
title: "US Sector Leadership Rotation, Breadth Dispersion, and Rate Sensitivity Across All 11 GICS Sectors"
date: 2027-01-12 09:42:19 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Sector Rotation", "Dispersion", "Market Breadth", "Equal-Weight", "SPDR", "Valuation", "Rate Sensitivity"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-22"
fact_check_sources:
  - "https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/"
  - "https://www.ssga.com/us/en/intermediary/etfs/capabilities/sector-investing"
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/RSP/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
description: "An empirical evaluation of all 11 U.S. GICS Select Sector SPDR ETFs versus cap-weighted SPY and equal-weight RSP over 250 daily return sessions, quantifying cross-sector dispersion, risk-adjusted returns, and realized sensitivity to rising 10-year Treasury yields."
image: "/assets/img/posts/eq_sector_rotation_tr_mdd.png"
---

Headline index returns often mask dramatic cross-sectional rotation beneath the surface of U.S. **equities**. When **cap-weight** benchmarks (`SPY`) concentrate heavily in mega-cap growth franchises, a modest single-digit index gain can coexist with massive **dispersion** across cyclical, defensive, and commodity-linked sectors—fundamentally altering portfolio outcomes depending on whether capital tracks market-cap weights or **equal-weight** **breadth** (`RSP`).

This research note evaluates all 11 Select Sector SPDR ETFs (`XLK`, `XLC`, `XLY`, `XLF`, `XLI`, `XLE`, `XLB`, `XLV`, `XLP`, `XLU`, `XLRE`) alongside `SPY` and `RSP` over 250 daily return observations (`2025-12-22` through `2026-12-21`, dividend-reinvested `Adjusted Close` total return). During this window, the 10-year U.S. Treasury yield (`^TNX`) climbed <strong>+84.1 bps</strong> (`4.17%` to `5.01%`, unrounded source yields), creating a live stress test for sector **valuation** multiples, equity beta, and **factor** tilts.

> Source: [S&P Dow Jones Indices (S&P 500 Equal Weight Index)](https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/), [State Street Global Advisors (Sector SPDRs)](https://www.ssga.com/us/en/intermediary/etfs/capabilities/sector-investing), and Yahoo Finance `Adjusted Close` daily data (`2025-12-22` to `2026-12-21`).

---

## 1. Full 11-Sector Total Return and Risk-Adjusted Scoreboard

Across the 11 GICS sectors, the 1-year spread between the top-performing sector (`XLE`: `+40.61%`) and the weakest sector (`XLY`: `-3.10%`) widened to <strong>43.71 percentage points</strong>, with a cross-sectional standard deviation of <strong>12.05 pp</strong>. Six of the 11 sectors outperformed cap-weighted `SPY` (`+8.00%`), while equal-weight `RSP` (`+12.73%`) outpaced `SPY` by <strong>+4.73 pp</strong> with lower volatility (`12.97%` vs. `15.85%`) and a shallower drawdown (`-7.85%` vs. `-11.62%`).

| ETF | Sector / Benchmark | 1Y Total Return | Excess vs. SPY | Annualized Vol | Max Drawdown | Beta vs. SPY | Ret / Vol Ratio | Beta per `+100 bps` Δ10Y | Corr vs. Δ10Y |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **XLE** | Energy | `+40.61%` | `+32.61 pp` | `24.06%` | `-18.65%` | `-0.15` | `1.69` | `+12.55%` | `+0.38` |
| **XLK** | Information Technology | `+16.74%` | `+8.74 pp` | `32.31%` | `-26.23%` | `1.80` | `0.52` | `+2.51%` | `+0.06` |
| **XLV** | Health Care | `+16.54%` | `+8.55 pp` | `17.33%` | `-10.47%` | `0.28` | `0.95` | `-5.85%` | `-0.25` |
| **XLP** | Consumer Staples | `+15.36%` | `+7.36 pp` | `16.12%` | `-9.69%` | `0.00` | `0.95` | `-6.32%` | `-0.29` |
| **XLRE** | Real Estate | `+13.05%` | `+5.06 pp` | `14.92%` | `-11.08%` | `0.30` | `0.87` | `-7.08%` | `-0.35` |
| **RSP** | S&P 500 Equal-Weight | `+12.73%` | `+4.73 pp` | `12.97%` | `-7.85%` | `0.66` | `0.98` | `-4.75%` | `-0.27` |
| **XLB** | Materials | `+9.23%` | `+1.23 pp` | `19.32%` | `-12.38%` | `0.69` | `0.48` | `-7.42%` | `-0.28` |
| **SPY** | S&P 500 Cap-Weight | `+8.00%` | `0.00 pp` | `15.85%` | `-11.62%` | `1.00` | `0.50` | `-1.23%` | `-0.06` |
| **XLI** | Industrials | `+7.38%` | `-0.62 pp` | `19.65%` | `-15.93%` | `0.94` | `0.38` | `-3.09%` | `-0.11` |
| **XLU** | Utilities | `+3.82%` | `-4.17 pp` | `15.95%` | `-16.05%` | `0.17` | `0.24` | `-5.68%` | `-0.26` |
| **XLF** | Financials | `+0.94%` | `-7.06 pp` | `15.96%` | `-14.79%` | `0.59` | `0.06` | `-2.46%` | `-0.11` |
| **XLC** | Communication Services | `+0.00%` | `-8.00 pp` | `18.68%` | `-16.05%` | `0.69` | `0.00` | `-3.67%` | `-0.14` |
| **XLY** | Consumer Discretionary | `-3.10%` | `-11.10 pp` | `20.67%` | `-14.98%` | `1.00` | `-0.15` | `-6.77%` | `-0.24` |

*(Note: Individual `Excess vs. SPY` and `Ret / Vol Ratio` figures are computed from unrounded source returns; subtracting rounded table columns may differ by `0.01 pp`.)*

![US Equity Sector Leadership and Dispersion 1-Year Total Return vs Max Drawdown](/assets/img/posts/eq_sector_rotation_tr_mdd.png)

Three empirical conclusions stand out from the 11-sector ranking:

1. **Energy Decoupled from Broad Equity Beta:** `XLE` posted <strong>+40.61%</strong> total return (`+32.61 pp` ahead of `SPY`) with a **negative realized market beta** (`-0.15`) and the highest risk-adjusted Return/Vol ratio (`1.69`). Rising commodity/energy cash flows—historically anchored in strong **FCF** conversion and disciplined **CapEx**—turned `XLE` into a macro diversifier rather than a leveraged equity proxy.
2. **Bifurcated Defensive Performance:** Low-beta defensives `XLV` (`+16.54%`, `0.28` beta, `-10.47%` MDD) and `XLP` (`+15.36%`, `0.00` beta, `-9.69%` MDD) delivered matching `0.95` Return/Vol ratios, nearly double `SPY` (`0.50`). By contrast, rate-proxy `XLU` (`+3.82%`, `-16.05%` MDD) lagged substantially despite its low beta (`0.17`), illustrating how capital-intensive regulated utilities remain vulnerable to discount-rate pressure.
3. **Technology Volatility Tax vs. Equal-Weight Efficiency:** `XLK` finished second in raw return (`+16.74%`), yet required <strong>32.31%</strong> annualized volatility (`2.04×` `SPY`), a <strong>1.80</strong> market beta, and a steep <strong>-26.23%</strong> drawdown—yielding a `0.52` Return/Vol ratio virtually indistinguishable from `SPY` (`0.50`). Meanwhile, `RSP` (`0.98`) nearly doubled `SPY`'s Return/Vol efficiency by trimming mega-cap **momentum** concentration and capturing broader sector **breadth**.

---

## 2. Discount-Rate Transmission and Sector Sensitivity to Δ10Y Yields

Over the sample window, the 10-year Treasury yield (`^TNX`) rose from `4.17%` to `5.01%` (`+84.1 bps`). In equity **valuation** theory, higher risk-free rates compress forward multiples through the Gordon Growth / discount-rate denominator:

$$P_0 = \frac{D_1}{r - g}, \qquad \frac{P}{E} = \frac{1 - b}{r - g}$$

where $r = r_f + \text{ERP}$ captures the required return on equity (or, at the firm level, **WACC** relative to **ROIC**), $g$ is long-run cash-flow growth, and $b$ is the retention ratio. Empirical OLS regressions of each sector's daily percentage return on daily `10Y` yield changes ($\Delta y_{10}$ in percentage points) reveal sharply asymmetric reactions across GICS sectors.

![Sector Cumulative Trajectories and Empirical 10-Year Yield Sensitivity](/assets/img/posts/eq_sector_dispersion_rate_beta.png)

1. **Positive Rate-Beta Outliers (`XLE` and `XLK`):** Only <strong>2 of the 11 sectors</strong> exhibited positive realized OLS betas to daily `10Y` yield rises: <strong>XLE (+12.55% per +100 bps, corr +0.38)</strong> and <strong>XLK (+2.51% per +100 bps, corr +0.06)</strong>. Energy benefited directly when inflation-linked yield surges coincided with commodity strength, while mega-cap tech displayed near-zero daily linear rate correlation because strong **quality** earnings and self-funded balance sheets buffered short-run discount-rate shocks.
2. **Deepest Daily Rate Drag (`XLB`, `XLRE`, `XLY`, `XLP`):** Nine of the 11 sectors recorded negative daily rate betas, led by Materials (`XLB`: `-7.42%`), Real Estate (`XLRE`: `-7.08%`, corr `-0.35`), Consumer Discretionary (`XLY`: `-6.77%`), and Staples (`XLP`: `-6.32%`). Notably, **short-run daily rate beta did not dictate full-year winners:** `XLRE` (`+13.05%`) and `XLP` (`+15.36%`) still generated double-digit annual total returns despite negative daily yield correlations, showing that idiosyncratic earnings stability and defensive reallocation outweighed daily rate sensitivity over the full 250-day horizon.

---

## 3. Capital Allocation Takeaways and Analytical Caveats

- **Separating Beta from Breadth:** With `6` of `11` sectors beating `SPY` and a `43.71 pp` top-to-bottom spread, **equal-weight** allocations (`RSP`) reduced maximum drawdown by <strong>32.4%</strong> relative to `SPY` (`-7.85%` vs. `-11.62%`) while adding `+4.73 pp` of excess return.
- **High-Frequency Rate Sensitivity vs. Full-Year Drift:** Daily OLS betas to `^TNX` capture *co-movement at daily horizons* (such as bond-proxy repricing in `XLRE` and `XLP`), not deterministic full-year return paths. Macro shocks that reprice oil, fiscal deficits, or sector-specific earnings revisions can dominate linear rate beta over 12 months.
- **Regime Dependency:** A single 250-day window featuring `+84.1 bps` higher yields and surging energy returns is not a stationary forecast. In a disinflationary easing cycle where `^TNX` falls sharply and real growth re-accelerates, leadership historically rotates back toward long-duration cyclicals such as `XLY` and `XLC`.


## Related Internal Research

- [US Equity Factor Dispersion: Quality, Value, Momentum, and Minimum Volatility Risk-Adjusted Payoffs](/equities%20&%20factor%20research/2027/01/09/us-equity-factor-dispersion-quality-value-momentum-minvol.html)
- [Equity Size, Weighting Concentration, and Rate Sensitivity: QQQ, SPY, RSP, and IWM Empirical Regimes](/equities%20&%20factor%20research/2027/01/15/equity-size-weighting-concentration-rate-sensitivity.html)


## References

- S&P Dow Jones Indices, *S&P 500 Equal Weight Index Methodology* (`https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/`)
- State Street Global Advisors, *Select Sector SPDR ETFs Overview* (`https://www.ssga.com/us/en/intermediary/etfs/capabilities/sector-investing`)
- Yahoo Finance, Historical `Adjusted Close` Total Return Data for 11 Select Sector SPDR ETFs, `SPY`, `RSP`, and `^TNX` (`2025-12-22` to `2026-12-21`)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
