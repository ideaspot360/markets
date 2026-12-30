---
layout: post
title: "Market Microstructure: Amihud Illiquidity, Volume-Range Elasticity, and the Selloff Liquidity Paradox"
date: 2027-01-29 17:14:28 +0900
category: "Market Structure & Technicals"
tags: ["market structure", "liquidity", "Amihud", "volume", "volatility", "order flow", "SPY", "TLT", "HYG", "GLD"]
author: "Market Context 360 Research"
verification_date: "2026-12-30"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/TLT/"
  - "https://finance.yahoo.com/quote/HYG/"
  - "https://finance.yahoo.com/quote/GLD/"
description: "An empirical 3-year market microstructure study measuring Amihud illiquidity (bp per $1B traded), volume-volatility elasticity, and selloff liquidity asymmetry across SPY, QQQ, IWM, TLT, HYG, and GLD."
image: "/assets/img/posts/ms_amihud_illiquidity_cross_asset.png"
---

When risk desks discuss "liquidity," they usually stop at average daily dollar volume. Yet dollar volume alone tells you nothing about **how far prices move per billion dollars of order flow**. Measuring the classic Amihud illiquidity ratio (basis points of daily absolute return per `$1B` traded) across six liquid ETFs over `753` trading days (`2023-12-28` through `2026-12-29`) uncovers a staggering depth gap: `GLD` absorbs <strong><code>30.69bp</code></strong> per `$1B` traded—<strong><code>22.6×</code></strong> thinner than `SPY` (<strong><code>1.36bp</code></strong>)—even though `GLD` trades roughly the same median daily dollar volume (`$2.57B`) as `HYG` (`$2.54B`, <strong><code>6.19bp</code></strong>).

Even more surprising, **selloff days did not universally drain liquidity**. On down days, dollar volume surged in `SPY` (`+16.1%`), `QQQ` (`+17.4%`), and `HYG` (`+12.8%`), pushing mean per-dollar price impact *lower* (`-11.2%` to `-19.0%`). Only long-duration Treasuries (`TLT`) behaved like a classic liquidity sink during selloffs—showing flat volume (`+0.4%`) and *higher* price impact (`+2.7%`).

> Source: Dividend-adjusted daily `OHLCV` series pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-29` (`753` return days after differencing from `2023-12-27`). Forward 5-day and 20-day outcomes for `SPY` exclude the final `20` trading days and first `19` rolling-window warmup days (`714` valid regime observations across three equal terciles of `238` days).

---

## 1. Defining Amihud Illiquidity & Volume-Range Elasticity

Following Amihud (2002), we express daily price impact in intuitive execution units—basis points of absolute close-to-close return per `$1B` of daily dollar volume:

$$\text{Amihud}_t = \frac{|r_t| \times 10{,}000}{\text{Close}_t \times \text{Volume}_t / 10^9}$$

Higher values denote **thinner effective market depth** (smaller flows trigger larger price swings). Alongside Amihud, we estimate **volume-range elasticity** (`ε`) via a log-log OLS regression of intraday high-low range (in bp) on daily dollar volume:

$$\ln(\text{Range}_{t,\text{bp}}) = \alpha + \varepsilon \cdot \ln(\text{DollarVolume}_{t,\$B}) + u_t$$

An elasticity near `0.70` implies that a `10%` increase in dollar volume coincides with roughly a `7%` expansion in the intraday trading range.

---

## 2. Cross-Asset Depth, Tail Spikes & Elasticity (2023-12-28 to 2026-12-29)

![Market Microstructure: Amihud Illiquidity and Price Impact](/assets/img/posts/ms_amihud_illiquidity_cross_asset.png)

Looking across the full 3-year panel, dollar volume and price impact separate into sharply different liquidity tiers:

| Ticker (Asset Class) | Median Dollar Vol | Mean Dollar Vol | Median Amihud (bp/`$1B`) | Mean Amihud | P90 Amihud | <strong>P99 Tail Amihud</strong> | P99 / Med Ratio | Vol-Range Elasticity `ε` (`r`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** (S&P 500) | <strong>`$36.01B`</strong> | `$38.78B` | <strong><code>1.36</code></strong> | `1.73` | `3.59` | `6.33` | <strong><code>4.65×</code></strong> | <strong><code>0.73</code></strong> (`0.53`) |
| **QQQ** (Nasdaq-100) | `$23.23B` | `$25.03B` | `3.18` | `3.96` | `8.33` | `14.04` | `4.41×` | `0.58` (`0.50`) |
| **IWM** (Russell 2000) | `$6.74B` | `$7.39B` | `11.17` | `13.49` | `26.81` | `42.30` | `3.79×` | `0.67` (`0.58`) |
| **TLT** (20Y+ Treasury) | `$2.83B` | `$3.06B` | `17.58` | `19.11` | `36.51` | `49.37` | <strong><code>2.81×</code></strong> | `0.62` (`0.54`) |
| **HYG** (High Yield Bond) | `$2.54B` | `$2.87B` | `6.19` | `7.26` | `14.24` | `25.14` | `4.06×` | `0.70` (`0.56`) |
| **GLD** (Gold) | `$2.57B` | `$3.32B` | <strong><code>30.69</code></strong> | `35.60` | `72.77` | <strong><code>110.56</code></strong> | `3.60×` | <strong><code>0.51</code></strong> (`0.66`) |

Two structural insights jump out of the cross-asset panel:

1. <strong>Equal dollar volume does not equal equal price impact</strong>: `HYG` (`$2.54B`), `GLD` (`$2.57B`), and `TLT` (`$2.83B`) trade nearly identical daily dollar volumes—yet `GLD` (`30.69`) prints <strong><code>5.0×</code></strong> higher median price impact than `HYG` (`6.19`), and `TLT` (`17.58`) prints <strong><code>2.8×</code></strong> higher impact than `HYG`. Underlying asset volatility and arbitrageur balance-sheet elasticity explain why `HYG` moves less per billion than gold or 20-year duration.
2. <strong>Liquidity spikes cluster synchronously across assets</strong>: Notice the right panel of Chart 1. During the spring 2025 stress episode, normalized 20-day Amihud jumped to roughly `1.8×–2.7×` normal depth simultaneously across `SPY` (`~2.7×`), `IWM` (`>2.0×`), `HYG` (`~2.0×`), and `TLT` (`~1.8×`)—confirming that dealer-intermediation stress hits cross-asset depth together rather than one market at a time.

---

## 3. Selloff Asymmetry & Forward 20-Day Regime Outcomes

![Selloff Liquidity Asymmetry and Forward Regime Outcomes](/assets/img/posts/ms_amihud_asymmetry_regimes.png)

Splitting the `753`-day sample into down days (`r_t < 0`) versus up days (`r_t > 0`) exposes how liquidity responds differently to equity selloffs versus bond selloffs:

| Ticker | Dollar Vol: Down vs. Up Days | Amihud Impact: Down vs. Up Days | Regime Interpretation |
| :--- | :---: | :---: | :--- |
| **SPY** | `+16.1%` | <strong><code>-16.4%</code></strong> | Deep two-way dip-buying absorbs selloffs |
| **QQQ** | <strong><code>+17.4%</code></strong> | `-11.2%` | Highest volume surge on down days |
| **IWM** | `+2.7%` | `-4.1%` | Mild liquidity expansion on down days |
| **TLT** | <strong><code>+0.4%</code></strong> | <strong><code>+2.7%</code></strong> | Only sleeve with *thinner* depth on selloffs |
| **HYG** | `+12.8%` | <strong><code>-19.0%</code></strong> | Strong ETF secondary-market cushion |
| **GLD** | `+1.4%` | `-2.1%` | Nearly symmetric up/down depth |

Next, sorting `SPY` (`714` valid sessions) into three equal terciles by its rolling 20-day Amihud ratio tests whether thin liquidity forecasts lower **returns** or simply higher **volatility**:

| SPY 20D Amihud Regime | Observations | Amihud Range (bp/`$1B`) | Avg. Forward 5D Return | Avg. Forward 20D Return | <strong>Avg. Forward 20D RV</strong> | Positive 20D Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Deepest Liquidity** | `238` days | `0.71 – 1.41` | `+0.30%` | `+1.28%` | <strong><code>12.22%</code></strong> | `70.2%` |
| **Normal Liquidity** | `238` days | `1.41 – 1.82` | `+0.45%` | `+1.18%` | `12.48%` | `66.0%` |
| **Thinnest Liquidity** | `238` days | `1.83 – 3.74` | `+0.24%` | `+1.21%` | <strong><code>18.32%</code></strong> | `69.7%` |

Three institutional takeaways follow immediately:

1. <strong>Thin liquidity forecasts volatility, not negative expected returns</strong>: When `SPY` 20-day Amihud entered the thinnest tercile (`1.83–3.74`), forward 20-day average return (`+1.21%`, `69.7%` positive) was virtually identical to the deepest tercile (`+1.28%`, `70.2%` positive). Yet forward 20-day realized volatility jumped from `12.22%` to <strong><code>18.32%</code></strong>—a <strong><code>+49.9%</code></strong> surge in turbulence.
2. <strong>Equity and credit ETFs attract surge liquidity on red days</strong>: In `SPY`, `QQQ`, and `HYG`, institutional market makers and dip-buyers expand dollar turnover by `12.8%–17.4%` during down sessions, dampening per-dollar slippage.
3. <strong>Tail illiquidity scales roughly <code>3×–5×</code> above median norms</strong>: At the `99th` percentile (`P99`), `SPY` price impact jumped <strong><code>4.65×</code></strong> (`1.36 → 6.33`), `QQQ` jumped <strong><code>4.41×</code></strong> (`3.18 → 14.04`), and `GLD` spiked to <strong>110.56bp</strong> per `$1B`—reminding execution desks never to calibrate slippage budgets on calm-market medians.

---

## 4. Execution & Risk-Budgeting Checklist

- **Size slippage models using `P90–P99` Amihud, not median liquidity**: Stress-regime execution costs sit `2.81×` (`TLT`) to `4.65×` (`SPY`) their typical median levels.
- **Monitor `SPY` 20-day Amihud as a volatility-regime alarm**: Readings above `1.83 bp/$1B` historically flagged forward 20-day realized volatility near `18.3%`—warranting wider stops and smaller leverage rather than automatic directional shorting.
- **Respect `TLT` bond-selloff fragility**: Unlike `SPY` and `HYG`, long-duration Treasuries did not receive a volume surge on down days (`+0.4%`), making `TLT` uniquely prone to air-pocket moves (`+2.7%` higher Amihud impact on selloffs).

---

## Related Research

- [Volatility Estimators & Clustering: Close-to-Close vs. Parkinson, Garman-Klass, and the Overnight Gap Divide](/market%20structure%20&%20technicals/2027/01/26/volatility-clustering-range-estimators-parkinson-garman-klass.html)
- [Tail Risk Anatomy: Kurtosis, CVaR, and Correlation Asymmetry](/market%20structure%20&%20technicals/2027/01/23/tail-risk-kurtosis-cvar-correlation-asymmetry.html)
- [Variance Ratio, Autocorrelation, and Turn-of-Month Market Anomalies](/market%20structure%20&%20technicals/2027/01/20/variance-ratio-autocorrelation-turn-of-month-anomalies.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
