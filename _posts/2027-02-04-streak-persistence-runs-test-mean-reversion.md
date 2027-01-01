---
layout: post
title: "Streak Persistence & Runs Test Microstructure: Why Equities Bounce After 3 Down Days While Gold Mean-Reverts Daily"
date: 2027-02-04 17:28:14 +0900
category: "Market Structure & Technicals"
tags: ["Market Structure", "Mean Reversion", "Runs Test", "Streaks", "Autocorrelation", "SPY", "QQQ", "IWM", "GLD", "TLT"]
author: "Market Context 360 Research"
verification_date: "2027-01-01"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/DIA/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "3-year Wald-Wolfowitz runs test and streak analysis across SPY, QQQ, IWM, DIA, GLD, and TLT: next-day bounces, 5D forward returns, and sign reversal odds."
image: "/assets/img/posts/ms_streaks_nextday_runs_heatmap.png"
---

Short-term mean reversion does not operate on the same clock across asset classes. Across `753` daily return observations from `2023-12-28` to `2026-12-30`, **gold (`GLD`) was the only major benchmark to reject randomness on the Wald-Wolfowitz runs test** (<strong><code>Z = +2.66</code></strong>, `409` observed runs vs. `372.9` expected, lag-1 sign autocorrelation <strong><code>-0.099</code></strong>)—reversing after a single down day (`P(Up | Down) = 61.1%` vs. `P(Up | Up) = 51.2%`).

By contrast, broad U.S. equities showed almost zero unconditional sign reversal (`Z = -0.60` for `SPY`, `-0.07` for `QQQ`), yet **snapped back powerfully once losses stretched to three or more consecutive days**: after `≥3` consecutive down sessions, `QQQ` gained <strong><code>+44.8 bp</code></strong> the next day (`64.3%` win rate), `SPY` gained <strong><code>+41.4 bp</code></strong> (`66.1%`), and `IWM` gained <strong><code>+40.2 bp</code></strong> (`65.1%`)—roughly **`5.8×` to `8.6×`** each ETF's unconditional daily average.

> Source: Dividend-adjusted daily closing prices from `yfinance` spanning `2023-12-28` to `2026-12-30` (`754` trading days, `753` daily return observations, `748` overlapping 5-day forward return observations). The Wald-Wolfowitz runs test evaluates strictly positive vs. strictly negative days (dropping exact zero-return sessions): positive `Z` indicates more sign reversals (alternating / mean reversion) than expected under independence, while negative `Z` indicates fewer runs (clustering / momentum).

---

## 1. Unconditional Sign Structure: Runs Test & Transition Probabilities

![Cross-Asset Winning & Losing Streak Dynamics: Next-Day Returns and Runs Test](/assets/img/posts/ms_streaks_nextday_runs_heatmap.png)

Looking first at full-sample sign dynamics separates **daily ping-pong behavior** from **multi-day capitulation bounces**.

| Ticker | Daily Mean / Win% | Max Up / Down Streak | Runs Obs. / Exp. | Runs `Z`-Stat | Sign `AC(1)` | `P(Up \| Down)` | `P(Up \| Up)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** (S&P 500) | `+6.6 bp` / `55.4%` | `10` / `7` | `365` / `373.1` | `-0.60` | `+0.020` | `54.3%` | `56.4%` |
| **QQQ** (Nasdaq-100) | `+7.7 bp` / `56.0%` | <strong><code>13</code></strong> / `6` | `371` / `372.0` | `-0.07` | `+0.001` | `56.1%` | `56.2%` |
| **IWM** (Russell 2000) | `+4.7 bp` / `52.7%` | `7` / `5` | `393` / `376.4` | `+1.22` | `-0.046` | `55.2%` | `50.6%` |
| **DIA** (Dow 30) | `+4.8 bp` / `54.4%` | `9` / <strong><code>10</code></strong> | `385` / `373.9` | `+0.81` | `-0.030` | `56.3%` | `53.2%` |
| **GLD** (Gold) | `+7.9 bp` / `55.5%` | `9` / `9` | `409` / `372.9` | <strong><code>+2.66</code></strong> | <strong><code>-0.099</code></strong> | <strong><code>61.1%</code></strong> | `51.2%` |
| **TLT** (20Y+ Tsy) | `-1.0 bp` / `50.2%` | `9` / `8` | `379` / `375.5` | `+0.26` | `-0.011` | `50.5%` | `50.0%` |

*Note: Exact zero-return days are excluded from the runs count (`n_pos + n_neg = 753` for `SPY`, `QQQ`, `IWM`, `GLD`; `752` for `DIA`; `749` for `TLT`). Under the null hypothesis of random daily signs, `|Z| >= 1.96` indicates significance at the `5%` level.*

Three baseline patterns stand out:

1. <strong>Only <code>GLD</code> cleared statistical significance on daily alternation</strong>: Gold recorded `36.1` more runs than expected under randomness (`Z = +2.66`, `p < 0.01`), creating a `9.9pp` spread between rebounding after a down day (`61.1%`) versus continuing after an up day (`51.2%`).
2. <strong>Large-cap growth equities behaved like a near-random walk day-to-day</strong>: `QQQ` (`Z = -0.07`, `AC(1) = +0.001`) and `SPY` (`Z = -0.60`, `AC(1) = +0.020`) displayed nearly identical next-day up probabilities regardless of whether the prior day rose or fell (`56.2%` vs. `56.1%` for `QQQ`; `56.4%` vs. `54.3%` for `SPY`).
3. <strong>Long Treasuries (<code>TLT</code>) were pure noise in daily sign</strong>: With `Z = +0.26`, `P(Up | Down) = 50.5%`, and `P(Up | Up) = 50.0%`, `TLT` offered zero standalone daily sign edge.

---

## 2. Conditional Returns After Consecutive Losing & Winning Streaks

When we condition on **streak length** rather than just yesterday's sign, the hidden structure across equities and gold flips dramatically.

![Mean Reversion vs. Continuation: 5-Day Forward Returns & Conditional Up Probabilities](/assets/img/posts/ms_streaks_fwd5_transition.png)

| Ticker | After `≥3` Down (Next / `5D` / `n`) | After `2` Down (Next / `5D`) | After `1` Down (Next / `5D`) | After `1` Up (Next / `5D`) | After `≥3` Up (Next / `5D` / `n`) | Uncond. `5D` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | <strong><code>+41.4 bp</code></strong> / <strong><code>+86.7 bp</code></strong> (`n=62`) | `+7.4 bp` / `+53.6 bp` | `-2.8 bp` / `+29.3 bp` | `+5.2 bp` / `+18.5 bp` | `+8.6 bp` / `+43.2 bp` (`n=133`) | `+34.5 bp` |
| **QQQ** | <strong><code>+44.8 bp</code></strong> / `+68.4 bp` (`n=56`) | `+15.8 bp` / <strong><code>+83.6 bp</code></strong> | `+2.3 bp` / `+44.0 bp` | `-2.6 bp` / `+29.5 bp` | `+12.8 bp` / `+29.6 bp` (`n=139`) | `+40.2 bp` |
| **IWM** | <strong><code>+40.2 bp</code></strong> / <strong><code>+68.3 bp</code></strong> (`n=63`) | `+9.0 bp` / `+56.9 bp` | `+1.3 bp` / `+22.7 bp` | `+8.0 bp` / `+14.7 bp` | `+3.2 bp` / `+25.1 bp` (`n=97`) | `+26.5 bp` |
| **DIA** | `+17.9 bp` / <strong><code>+50.6 bp</code></strong> (`n=67`) | `-0.1 bp` / `+36.2 bp` | `+5.1 bp` / `+24.1 bp` | `+3.3 bp` / `+17.7 bp` | `-0.1 bp` / `+12.1 bp` (`n=112`) | `+24.4 bp` |
| **GLD** | <strong><code>-20.5 bp</code></strong> / `-13.7 bp` (`n=49`) | <strong><code>+32.3 bp</code></strong> / `+56.7 bp` | `+17.9 bp` / `+53.1 bp` | `-0.8 bp` / `+44.6 bp` | `+2.5 bp` / `+4.6 bp` (`n=110`) | `+41.1 bp` |
| **TLT** | `+3.3 bp` / `-3.2 bp` (`n=83`) | `+4.7 bp` / `+31.7 bp` | `-4.6 bp` / `+0.5 bp` | `-0.3 bp` / `-1.2 bp` | `-1.7 bp` / `-29.1 bp` (`n=91`) | `-3.7 bp` |

*Note: `5D` forward returns are overlapping 5-trading-day mean returns from the close of the streak day; `n` denotes next-day observation count (`fwd5` count is identical for `≥3` Down and `≥3` Up buckets in this sample). For layout clarity, the `After 2 Up` bucket is shown in the heatmap above (`IWM`: `-17.7 bp` next day).*

Three structural conclusions emerge:

1. <strong>Equities rewarded buying 3-day flushes—not 1-day dips</strong>: In `SPY`, buying after a single down day produced a `-2.8 bp` next-day return (`50.8%` win rate), while waiting for `≥3` consecutive down days delivered <strong><code>+41.4 bp</code> next day (<code>66.1%</code> win rate)</strong> and <strong><code>+86.7 bp</code> over 5 trading days (<code>72.6%</code> win rate)</strong>—more than double the unconditional 5-day mean (`+34.5 bp`). `QQQ` (`+44.8 bp` next day; note its 5D mean peaked at `+83.6 bp` after `2` down days vs. `+68.4 bp` after `≥3` down days) and `IWM` (`+40.2 bp` next day, `+68.3 bp` 5D) followed the same multi-day bounce pattern.
2. <strong>Gold inverted this script—bouncing on 1–2 down days, breaking down on 3+</strong>: `GLD`'s strong daily mean-reversion signal (`Z = +2.66`) came entirely from shallow pullbacks: `+17.9 bp` (`61.0%` win rate) after 1 down day and **`+32.3 bp` (`66.2%` win rate)** after 2 down days. Once gold logged `≥3` consecutive losses (`n = 49`), mean next-day returns flipped to **`-20.5 bp`** despite a `53.1%` win rate—indicating skewed downside tail sessions when multi-day macro liquidations hit bullion.
3. <strong>Extended equity winning streaks did *not* trigger crashes</strong>: Contrary to "overbought" folklore, `≥3` consecutive up days were followed by **positive** 5-day returns in all four equity ETFs (`SPY +43.2 bp`, `QQQ +29.6 bp`, `IWM +25.1 bp`, `DIA +12.1 bp`). Only `TLT` (`-29.1 bp` over 5D) faded notably after `≥3` consecutive up days.

---

## 3. Practical Microstructure Takeaways

- **Calibrate mean-reversion entry thresholds to the asset's own reversal clock**: In U.S. equities (`SPY`, `QQQ`, `IWM`), single down days behave like noise; meaningful bounce asymmetry emerged only after `≥3` consecutive losses (remembering that `2024–2026` lacked a prolonged recessionary bear market).
- **Avoid applying equity "3-down-day bounce" rules blindly to gold or bonds**: In `GLD`, shallow 1–2 day dips drove the statistically significant reversal edge (`Z = +2.66`), while `≥3` consecutive losses carried negative average returns and downside tail skew.
- **Do not short strong equity momentum simply because a streak hits 3+ green days**: `SPY` (`+43.2 bp` fwd 5D) and `QQQ` (`+29.6 bp` fwd 5D) continued drifting higher after multi-day rallies, whereas `TLT` (`-29.1 bp`) was the lone benchmark that faded `≥3` up-day streaks consistently.

---

## Related Research

- [Day-of-Week Seasonality & OpEx Week Microstructure: Why the Monday Effect Flipped and OpEx Fridays Dragged](/market%20structure%20&%20technicals/2027/02/01/weekday-seasonality-opex-week-microstructure.html)
- [Market Microstructure: Amihud Illiquidity, Volume-Range Elasticity, and the Selloff Liquidity Paradox](/market%20structure%20&%20technicals/2027/01/29/amihud-illiquidity-volume-elasticity-cross-asset.html)
- [Volatility Estimators & Clustering: Close-to-Close vs. Parkinson, Garman-Klass, and the Overnight Gap Divide](/market%20structure%20&%20technicals/2027/01/26/volatility-clustering-range-estimators-parkinson-garman-klass.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
