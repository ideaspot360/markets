---
layout: post
title: "Volatility Estimators & Clustering: Close-to-Close vs. Parkinson, Garman-Klass, and the Overnight Gap Divide"
date: 2027-01-26 10:14:29 +0900
category: "Market Structure & Technicals"
tags: ["volatility", "market structure", "Garman-Klass", "Parkinson", "clustering", "autocorrelation", "SPY", "GLD", "TLT"]
author: "Market Context 360 Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/TLT/"
  - "https://finance.yahoo.com/quote/GLD/"
description: "An empirical 3-year market structure study comparing Close-to-Close, Parkinson, and Garman-Klass volatility estimators across SPY, QQQ, IWM, TLT, and GLD—revealing why range-based metrics miss 17% to 40% of total risk."
image: "/assets/img/posts/ms_vol_estimators_rolling_compare.png"
---

Close-to-close realized volatility is the default yardstick across risk models and option desks, yet it treats every trading session as a single snapshot. Range-based estimators—Parkinson (`High–Low`) and Garman-Klass (`OHLC`)—were built to extract far more statistical efficiency from intraday price paths. When tested across five major liquid ETFs (`SPY`, `QQQ`, `IWM`, `TLT`, and `GLD`) over `751` trading days (`2023-12-29` through `2026-12-28`), however, **both range estimators consistently printed lower than close-to-close volatility**—ranging from <strong><code>0.83×</code></strong> in domestic small-caps (`IWM`) down to <strong><code>0.58×–0.60×</code></strong> in gold (`GLD`).

That gap is not a statistical glitch. It directly measures the **overnight volatility gap** that intraday `Open→Close` estimators exclude by design. Comparing all three estimators alongside absolute-return autocorrelation reveals two foundational laws of market microstructure: where risk is actually born (overnight vs. cash session), and why volatility clusters tightly even when directional returns behave like random noise.

> Source: Dividend-adjusted daily `OHLC` series pulled from Yahoo Finance (`yfinance`) covering `2023-12-29` through `2026-12-28` (`751` daily return sessions after differencing from `2023-12-28`). Forward 20-day outcomes exclude the final `20` trading days (`712` valid regime observations across `SPY` terciles).

---

## 1. Three Realized Volatility Estimators Defined

Given daily open (`O_t`), high (`H_t`), low (`L_t`), and close (`C_t`) prices, the three annualized volatility estimators are constructed from daily variance components (scaled by `252` trading days):

$$\sigma^2_{\text{CC},t} = \left[\ln\left(\frac{C_t}{C_{t-1}}\right)\right]^2$$

$$\sigma^2_{\text{PK},t} = \frac{1}{4\ln 2}\left[\ln\left(\frac{H_t}{L_t}\right)\right]^2$$

$$\sigma^2_{\text{GK},t} = \frac{1}{2}\left[\ln\left(\frac{H_t}{L_t}\right)\right]^2 - (2\ln 2 - 1)\left[\ln\left(\frac{C_t}{O_t}\right)\right]^2$$

Because both `Parkinson` and `Garman-Klass` ignore the overnight log-return `ln(O_t / C_{t-1})`, the ratio `σ_GK / σ_CC` acts as a diagnostic gauge of **regular-session vs. overnight risk**:

- A ratio near `1.00×` implies price discovery happens mainly inside regular U.S. exchange hours.
- A ratio well below `0.75×` signals heavy **overnight gap variance** driven by offshore trading hubs, macro data releases, or after-hours earnings repricing.

---

## 2. Cross-Asset Estimator Comparison (2023-12-29 to 2026-12-28)

![Volatility Estimators: Close-to-Close vs. Parkinson and Garman-Klass](/assets/img/posts/ms_vol_estimators_rolling_compare.png)

In the left panel, notice how during the spring 2025 volatility spike—when `SPY` 20-day close-to-close volatility breached `50%`—both `Parkinson` and `Garman-Klass` peaked markedly lower (near `35%–40%`), confirming that gap shocks dominated the acute selloff and rebound sequence. Across the full three-year sample, the cross-asset ranking follows each asset's global trading footprint:

| Ticker (Asset Class) | Close-to-Close Vol | Parkinson Vol (`PK/CC`) | Garman-Klass Vol (`GK/CC`) | 20D GK Median / P90 | Corr. (20D GK vs. CC) | `AC(r, 1)` | <code>AC(&#124;r&#124;, 1)</code> | <code>AC(&#124;r&#124;, 5)</code> | <code>AC(&#124;r&#124;, 20)</code> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** (S&P 500) | `16.17%` | `12.45%` (`0.77×`) | `12.10%` (`0.75×`) | `9.67%` / `15.76%` | <strong><code>0.945</code></strong> | `-0.071` | <strong><code>+0.216</code></strong> | `+0.153` | `+0.039` |
| **QQQ** (Nasdaq-100) | `22.15%` | `16.46%` (`0.74×`) | `16.08%` (`0.73×`) | `13.58%` / `21.87%` | `0.936` | `-0.071` | `+0.162` | <strong><code>+0.173</code></strong> | `+0.052` |
| **IWM** (Russell 2000) | `20.99%` | `17.37%` (`0.83×`) | `17.39%` (<strong><code>0.83×</code></strong>) | `15.31%` / `21.32%` | `0.860` | `-0.054` | `+0.160` | `+0.048` | `+0.012` |
| **TLT** (20Y+ Treasury) | `12.19%` | `8.08%` (`0.66×`) | `8.09%` (`0.66×`) | `7.88%` / `9.77%` | `0.793` | `+0.027` | `+0.045` | `+0.013` | `+0.080` |
| **GLD** (Gold) | <strong><code>22.61%</code></strong> | `13.20%` (<strong><code>0.58×</code></strong>) | `13.53%` (<strong><code>0.60×</code></strong>) | `11.13%` / `17.90%` | `0.873` | `-0.054` | `+0.150` | `+0.161` | <strong><code>+0.105</code></strong> |

Two structural insights jump out of the cross-asset panel:

1. <strong>The overnight gap penalty scales with global trading hours</strong>: Gold (`GLD`) trades nearly 24 hours across London, Shanghai, and COMEX; by the time U.S. equity hours open, much of the day's shock is already priced in as a gap, pulling `GK/CC` down to <strong><code>0.60×</code></strong> (`PK/CC` <strong><code>0.58×</code></strong>). Treasuries (`TLT`, <strong><code>0.66×</code></strong>) absorb 8:30 a.m. ET CPI/NFP prints before the ETF opens. By contrast, domestically focused small-caps (`IWM`) transact predominantly during U.S. cash hours, producing the highest intraday ratio (<strong><code>0.83×</code></strong>).
2. <strong>Intraday estimators track regime direction tightly—even at a lower level</strong>: Rolling 20-day `Garman-Klass` and `Close-to-Close` volatilities share correlations of <strong><code>0.945</code></strong> in `SPY` and <strong><code>0.936</code></strong> in `QQQ`. Thus, `GK` is exceptional for timing *changes* in volatility regime, provided desks do not plug raw `GK` levels straight into risk-budgeting or option-pricing formulas without adding an overnight variance term.

---

## 3. Volatility Clustering & Forward 20-Day Regime Outcomes

![Volatility Clustering and Forward Regime Persistence in SPY](/assets/img/posts/ms_vol_clustering_autocorr_regimes.png)

The left panel above plots sample autocorrelations for `SPY` across lags `1` through `15` trading days alongside the `95%` white-noise threshold (`±1.96 / √751 = ±0.072`). The asymmetry is unmistakable:

- **Directional returns (`r_t`) do not reliably trend or revert**: `AC(r, 1)` sits at <strong><code>-0.071</code></strong> (inside the noise band), and `14` of the first `15` lags remain statistically indistinguishable from zero (only lag `10` slightly clears `+0.072` at `+0.086`).
- **Volatility magnitude (`|r_t|`) clusters strongly**: `11` of the first `15` lags exceed the `+0.072` significance band, led by lag `1` (<strong><code>+0.216</code></strong>), lag `3` (`+0.200`), lag `4` (<strong><code>+0.238</code></strong>), and lag `5` (`+0.153`)—before decaying smoothly toward `+0.039` by lag `20`. Note that `TLT` shows much weaker daily clustering (`AC(|r|, 1) = +0.045`), reflecting event-driven macro calendar jumps rather than self-reinforcing equity dealer hedging loops.

Sorting the `712` valid `SPY` sessions into terciles by 20-day `Garman-Klass` volatility confirms how both **risk** and **forward returns** behave across regimes:

| SPY 20D GK Regime (Tercile) | Observations | 20D GK Vol Range | Avg. Forward 20D Realized Vol (CC) | Avg. Forward 20D Return | Positive 20D Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Low Vol Tercile** | `237` days | `5.78% – 8.34%` | <strong><code>12.17%</code></strong> | `+0.84%` | `67.5%` |
| **Mid Vol Tercile** | `238` days | `8.34% – 11.53%` | `13.25%` | `+0.60%` | `59.7%` |
| **High Vol Tercile** | `237` days | `11.54% – 35.25%` | <strong><code>17.51%</code></strong> | <strong><code>+2.22%</code></strong> | <strong><code>78.5%</code></strong> |

Two counterintuitive lessons emerge for systematic traders:

1. **Volatility stays elevated once triggered**: Entering a High-Vol tercile session (`GK ≥ 11.54%`) was followed by an average forward 20-day close-to-close realized volatility of <strong><code>17.51%</code></strong>—<strong><code>5.34pp</code></strong> higher than the Low-Vol tercile (`12.17%`).
2. **High-vol regimes rewarded equity dip-buyers, not panic sellers**: Despite higher forward turbulence, the High-Vol tercile delivered <strong><code>+2.22%</code></strong> average forward 20-day returns (`78.5%` positive rate)—nearly triple the Low-Vol tercile (`+0.84%`) and almost four times the Mid-Vol tercile (`+0.60%`). Volatility clustering reflects **two-way price repricing** during fear-driven dislocations, not permanent directional decay.

---

## 4. Practical Checklist for Quant & Discretionary Desks

- <strong>Never substitute raw <code>Parkinson</code> or <code>Garman-Klass</code> for <code>Close-to-Close</code> in <code>VaR</code> or position sizing</strong>: On `GLD` (`0.60×`) and `TLT` (`0.66×`), doing so understates total return dispersion by <strong><code>34%–40%</code></strong>. Always check the `GK/CC` ratio first or add overnight gap variance (`ln(O_t/C_{t-1})²`).
- **Exploit `AC(|r|)` clustering for dynamic stop/target widths**: Even when you cannot predict tomorrow's return *direction* (`AC(r, 1) = -0.071`), yesterday's return *magnitude* carries meaningful information about next week's range (`AC(|r|, 1..5)` up to `+0.238`).
- **Separate *volatility risk* from *return expectation***: Elevated `20D GK` volatility warrants **smaller notional size** (because forward realized vol stays near `17.51%`), not necessarily exiting equities outright—given the `78.5%` positive 20-day bounce rate observed inside the top tercile.

---

## Related Research

- [Tail Risk Anatomy: Kurtosis, CVaR, and Correlation Asymmetry](/market%20structure%20&%20technicals/2027/01/23/tail-risk-kurtosis-cvar-correlation-asymmetry.html)
- [Variance Ratio, Autocorrelation, and Turn-of-Month Market Anomalies](/market%20structure%20&%20technicals/2027/01/20/variance-ratio-autocorrelation-turn-of-month-anomalies.html)
- [Overnight vs. Intraday Return Decomposition and Gap-Fill Mechanics](/market%20structure%20&%20technicals/2027/01/17/overnight-vs-intraday-return-decomposition-gap-fill.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
