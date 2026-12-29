---
layout: post
title: "Tail-Risk Dependence, Excess Kurtosis, Expected Shortfall, and Downside Correlation Asymmetry Across SPY, QQQ, IWM, DIA, GLD, and TLT"
date: 2027-01-23 16:43:29 +0900
category: "Market Structure & Technicals"
tags: ["Market Structure", "Tail Risk", "Expected Shortfall", "CVaR", "Excess Kurtosis", "Skewness", "Correlation Asymmetry", "SPY", "TLT", "GLD"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/DIA/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "An empirical tail-risk audit across six US ETFs over 250 sessions, comparing historical 95% CVaR against Gaussian assumptions, Jarque-Bera normality tests, and downside correlation asymmetry versus SPY."
image: "/assets/img/posts/ms_tail_risk_cvar_vs_gaussian_kurtosis.png"
---

Risk models built on textbook Gaussian bell curves fail precisely when capital preservation matters most. Across <code>250</code> aligned daily return sessions (<code>2025-12-30</code> through <code>2026-12-28</code>), <strong>five of six liquid US benchmark ETFs rejected normality decisively</strong> under the Jarque-Bera test (<code>JB = 12.0</code> to <code>152.7</code>, well above the <code>5.991</code> critical threshold at 5%). Realized 95% Expected Shortfall (<code>CVaR</code>) exceeded the Gaussian normal estimate across <strong>every single instrument</strong>—and the ratio of average tail loss to VaR reached <strong><code>1.64×</code> on <code>QQQ</code></strong> and <strong><code>1.48×</code> on <code>SPY</code></strong>, far above the Gaussian benchmark of <code>1.25×</code>.

Only one asset in the panel behaved close to a bell curve: long-duration Treasuries (<code>TLT</code>, excess kurtosis <code>0.37</code>, <code>JB = 1.5</code>). Even more notably, conditioning on <code>SPY</code> sell-offs uncovered an important regime flip: while <code>TLT</code> carried a slightly positive full-year correlation to <code>SPY</code> (<code>+0.097</code>), its correlation inverted to <strong><code>-0.125</code> on <code>SPY</code> down days</strong> and <strong><code>-0.187</code> in the worst <code>SPY</code> quartile</strong>.

> Source: Yahoo Finance dividend-adjusted daily closing series for `SPY`, `QQQ`, `IWM`, `DIA`, `GLD`, and `TLT` (`2025-12-29` price anchor to `2026-12-28`, yielding `250` aligned daily return sessions).

---

## 1. Beyond Standard Deviation: Moments, CVaR, and Conditioning Bias

Standard deviation treats upside surprises and downside crashes symmetrically and assigns vanishingly small probability to 3-sigma shocks. Institutional risk desks therefore evaluate higher moments alongside coherent tail-loss metrics:

- **Skewness (<em>S</em>) and Fisher Excess Kurtosis (<em>K</em><sub>ex</sub>)**: A normal distribution has <em>S</em> = 0 and <em>K</em><sub>ex</sub> = 0. Negative skewness signals heavier left-tail crashes; positive excess kurtosis (**leptokurtosis / fat tails**) signals more frequent extreme outliers than a bell curve predicts.
- **Jarque-Bera Test**: Jointly evaluates normality from sample size <em>N</em>, skewness, and kurtosis (critical value `5.991` at the 5% significance level, 2 degrees of freedom):

$$\text{JB} = \frac{N}{6}\left(S^2 + \frac{K_{\text{ex}}^2}{4}\right)$$

- **Value at Risk (`VaR`) vs. Expected Shortfall (`CVaR`)**: At the 95% confidence level (worst 5% of days), `VaR_{95}` marks only the *boundary* loss threshold, while `CVaR_{95}` captures the **average loss strictly conditional on breaching that threshold**:

$$\text{CVaR}_{0.95} = -\mathbb{E}\!\left[\,r \;\middle|\; r \le -\text{VaR}_{0.95}\,\right]$$

For a zero-mean Gaussian distribution, `CVaR_{95} / VaR_{95}` equals roughly `1.25×` (`2.063 / 1.645`). Ratios materially above `1.25×` prove that **rare crashes are far worse than the 5th-percentile cutoff suggests**.

---

## 2. Fat-Tail Risk Reality: Historical CVaR vs. Normal Assumption

![Historical 95% CVaR versus Gaussian normal assumption and excess kurtosis across six ETFs](/assets/img/posts/ms_tail_risk_cvar_vs_gaussian_kurtosis.png)

In the left panel, red bars (realized historical `95% CVaR`) tower above amber bars (Gaussian normal `95% CVaR`) for every asset—most dramatically for `GLD` (`4.33%` vs. `3.94%`), `QQQ` (`3.41%` vs. `3.13%`), and `SPY` (`2.26%` vs. `2.03%`).

| ETF Ticker | 1Y TR (%) | Ann. Vol (%) | Skewness | Excess Kurtosis | JB Stat | Hist. 95% VaR | Gauss. 95% CVaR | Hist. 95% CVaR | CVaR / VaR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | `+8.57%` | `15.88%` | `-0.068` | **`3.93`** | **`152.7`** | `1.53%` | `2.03%` | **`2.26%`** | **`1.48×`** |
| **QQQ** | `+9.87%` | `24.50%` | `-0.114` | **`3.09`** | `94.5` | `2.09%` | `3.13%` | **`3.41%`** | **`1.64×`** |
| **IWM** | `+8.10%` | `19.26%` | `-0.091` | `1.10` | `12.0` | `1.84%` | `2.46%` | `2.54%` | `1.38×` |
| **DIA** | `+5.54%` | `14.73%` | `+0.004` | `1.86` | `33.7` | `1.57%` | `1.89%` | `2.02%` | `1.29×` |
| **GLD** | `-17.46%` | `29.86%` | **`-0.610`** | **`3.23`** | `118.3` | `3.23%` | `3.94%` | **`4.33%`** | `1.34×` |
| **TLT** | `-5.23%` | `10.06%` | `-0.086` | `0.37` | `1.5` | `1.17%` | `1.33%` | `1.43%` | `1.22×` |

*Note: VaR and CVaR are reported as positive 1-day loss magnitudes across `250` return observations (`2025-12-30` to `2026-12-28`). Sample skewness and Fisher excess kurtosis use pandas bias-corrected estimators, while JB statistics use population moments consistent with the standard asymptotic formula. A 5% Gaussian critical threshold is `JB = 5.991`.*

Three distributional takeaways jump out directly:

1. **The `VaR` illusion hides extreme equity tails**: Notice that historical 95% `VaR` for `SPY` (`1.53%`) and `QQQ` (`2.09%`) actually looked *smaller* than Gaussian `VaR` (`1.61%` and `2.49%` respectively). Yet once a session broke past that 5th-percentile boundary, realized losses exploded well beyond normal expectations (`CVaR / VaR = 1.48×` for `SPY`, `1.64×` for `QQQ`).
2. **Gold carried severe negative skewness**: `GLD` posted the sharpest left-tail asymmetry in the entire panel (`skewness = -0.610`, `excess kurtosis = 3.23`), culminating in a **`-10.27%` single-day crash** on `2026-01-30`.
3. **Only Treasuries obeyed near-normal scaling**: `TLT` exhibited an excess kurtosis of `0.37` and a Jarque-Bera statistic of `1.5` (fail to reject normality), with a `CVaR / VaR` ratio of `1.22×` right alongside the theoretical Gaussian benchmark (`1.25×`).

---

## 3. Conditional Correlation Asymmetry and Single-Day Extremes

![Conditional correlation asymmetry versus SPY on down versus up days and single-day extremes](/assets/img/posts/ms_correlation_asymmetry_and_extremes.png)

Splitting the `250` trading sessions into `SPY` **down days** (`124` sessions, worst quartile `≤ -0.46%` = `63` days) versus `SPY` **up days** (`126` sessions, best quartile `≥ +0.59%` = `63` days) separates true tail diversifiers from assets that sell off in lockstep.

| ETF Ticker | Corr (All `250d`) | Corr (`SPY < 0`) | Corr (`SPY > 0`) | Worst Quartile (`≤ -0.46%`) | Best Quartile (`≥ +0.59%`) | Worst 1-Day (Date) | Best 1-Day (Date) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | `1.000` | `1.000` | `1.000` | `1.000` | `1.000` | `-4.41%` (`2026-11-05`) | `+4.71%` (`2026-11-23`) |
| **QQQ** | `0.940` | `0.869` | `0.893` | `0.862` | `0.893` | **`-6.49%`** (`2026-11-05`) | **`+7.00%`** (`2026-11-23`) |
| **IWM** | `0.840` | **`0.731`** | `0.673` | **`0.729`** | `0.669` | `-4.59%` (`2026-11-05`) | `+3.59%` (`2026-02-06`) |
| **DIA** | `0.859` | `0.746` | `0.768` | `0.734` | `0.783` | `-3.53%` (`2026-11-05`) | `+3.10%` (`2026-11-04`) |
| **GLD** | `0.397` | `0.192` | `0.278` | `0.162` | `0.397` | **`-10.27%`** (`2026-01-30`) | `+6.36%` (`2026-02-03`) |
| **TLT** | `+0.097` | **`-0.125`** | `+0.024` | **`-0.187`** | `-0.017` | `-1.90%` (`2026-03-20`) | `+1.87%` (`2026-10-22`) |

*Econometric caveat (conditioning truncation bias): Restricting the sample to one side of `SPY = 0` artificially compresses the variance of `SPY`, which mechanically lowers conditional correlations compared with the unconditional `250`-day figure (`QQQ` `0.869`/`0.893` vs. `0.940`). The economically meaningful comparison is **asymmetry between down and up regimes**, not conditional versus unconditional levels.*

Three sharp empirical findings stand out:

1. **All four US equity indices crashed on the exact same session**: Every equity ETF recorded its worst single day of the year on **`2026-11-05`** (`QQQ -6.49%`, `IWM -4.59%`, `SPY -4.41%`, `DIA -3.53%`). Within equity indices, **cross-index diversification completely evaporates during systemic shock days**.
2. **`IWM` showed the only positive downside-correlation asymmetry**: Small-cap correlation with `SPY` was **`+0.059` higher** on down days (`0.731`) than up days (`0.673`), and `+0.060` higher in the worst quartile (`0.729`) than the best quartile (`0.669`)—reflecting classic small-cap liquidity liquidation pressure during sell-offs.
3. **`TLT` retained latent equity-crash hedging even inside a losing bond year**: Despite finishing `-5.23%` for the year with a positive unconditional correlation (`+0.097`), `TLT` flipped negative on `SPY` down days (**`-0.125`**) and deepened to **`-0.187`** inside the worst `SPY` quartile. On acute equity drawdown sessions, investors still rotated reflexively into Treasuries.

---

## 4. Practical Implications for Portfolio Risk Budgeting

1. **Replace `VaR` with `CVaR` (Expected Shortfall) for position sizing**: On fat-tailed assets like `QQQ` (`CVaR / VaR = 1.64×`) and `SPY` (`1.48×`), sizing positions off normal-distribution `VaR` leaves portfolios structurally under-buffered against real systemic shocks.
2. **Never treat gold (`GLD`) as a low-volatility bond substitute**: With `29.86%` annualized volatility, `-0.610` skewness, and a `-10.27%` single-day drop, `GLD` behaves like a macro convexity asset—not a stabilizer inside short-term drawdown budgets.
3. **Separate unconditional annual bond-equity correlation from crash-day convexity**: Even during a rising-yield regime where `TLT` lost `-5.23%` and showed `+0.097` full-year correlation to `SPY`, its worst-quartile correlation (`-0.187`) proved that high-grade duration can still dampen acute equity shock days—though energy-driven inflation regimes weaken that hedge over multi-month horizons.

*Methodological caveat: One-year samples (`250` return sessions; `63` sessions per extreme quartile) carry meaningful sampling error in higher moments (`kurtosis`, `skewness`) and extreme quantiles (`5%` = `13` tail observations). Historical risk statistics describe realized structure rather than guaranteed future bounds.*

---

## Related Quantitative Research

- [Variance Ratios, Return Autocorrelation, and Turn-of-Month Flows Across SPY, QQQ, IWM, DIA, GLD, and TLT](/market%20structure%20&%20technicals/2027/01/20/variance-ratio-autocorrelation-turn-of-month-anomalies.html)
- [Overnight vs. Intraday Return Decomposition and Opening Gap Fill Mechanics Across SPY, QQQ, IWM, DIA, GLD, and TLT](/market%20structure%20&%20technicals/2027/01/17/overnight-vs-intraday-return-decomposition-gap-fill.html)
- [Cboe Volatility Term Structure Mechanics: VIX9D, VIX, VIX3M, and VIX6M Slope Regimes and Mean-Reversion Payoffs](/market%20structure%20&%20technicals/2027/01/14/vix-term-structure-vix9d-vix3m-vix6m-mean-reversion.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
