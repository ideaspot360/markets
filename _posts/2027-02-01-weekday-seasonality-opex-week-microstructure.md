---
layout: post
title: "Day-of-Week Seasonality & OpEx Week Microstructure: Why the Monday Effect Flipped and OpEx Fridays Dragged"
date: 2027-02-01 09:46:23 +0900
category: "Market Structure & Technicals"
tags: ["Market Structure", "Seasonality", "OpEx", "Options Expiration", "Microstructure", "SPY", "QQQ", "IWM", "TLT"]
author: "Market Context 360 Research"
verification_date: "2026-12-31"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/DIA/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "3-year test of weekday seasonality and OpEx week pinning in SPY, QQQ, IWM, DIA, GLD, and TLT: returns, t-stats, volatility, and OpEx Friday drift."
image: "/assets/img/posts/ms_weekday_seasonality_heatmap.png"
---

For decades, market folklore warned about weak Mondays and quiet, pinned options-expiration (`OpEx`) Fridays. Across the `753` daily return observations from `2023-12-28` to `2026-12-30`, **the Monday prior inverted outright, while OpEx behavior split between mild full-week compression and louder expiration Fridays**. Mondays were the **single strongest weekday** for all four equity ETFs and gold—statistically significant at the `5%` level (`|t| >= 1.96`) in `QQQ` (<strong><code>+30.0 bp</code></strong>, `t = +2.71`), `SPY` (<strong><code>+20.8 bp</code></strong>, `t = +2.65`), and `IWM` (<strong><code>+20.2 bp</code></strong>, `t = +2.08`). Meanwhile, monthly **OpEx weeks** trailed non-OpEx weeks in **all six assets**, and **OpEx Fridays** (`n = 34`) posted sharp negative mean returns in `QQQ` (<strong><code>-28.9 bp</code></strong>) and `IWM` (<strong><code>-28.4 bp</code></strong>)—with *larger*, not smaller, absolute moves in `SPY`, `QQQ`, `DIA`, and `GLD`.

> Source: Dividend-adjusted daily closing prices from `yfinance` spanning `2023-12-28` to `2026-12-30` (`754` trading days, `753` daily return observations: Mon `144`, Tue `157`, Wed `154`, Thu `148`, Fri `150`). Monthly OpEx week is defined as the ISO calendar week containing the third Friday of each month (`173` OpEx-week days, `580` non-OpEx days, `34` trading OpEx Fridays; two holiday third Fridays—Good Friday `2025-04-18` and Juneteenth `2026-06-19`—shifted OCC expiration to Thursday). One-sample `t`-statistics test the null hypothesis of zero mean return (`|t| >= 1.96` indicates nominal `5%` significance before multiple-testing adjustment).

---

## 1. Day-of-Week Seasonality: Return, Win Rate, and Volatility

![Day-of-Week Seasonality Across Equities, Gold, and Treasuries](/assets/img/posts/ms_weekday_seasonality_heatmap.png)

In the heatmap above, the green cluster on **Monday** and **Wednesday** stands out immediately against flatter Tuesdays and weaker Thursdays/Fridays.

| Ticker (Full-Sample Mean / Vol) | Mon (`n=144`) | Tue (`n=157`) | Wed (`n=154`) | Thu (`n=148`) | Fri (`n=150`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **SPY** (`+6.6 bp` / `16.20%`) | <strong><code>+20.8 bp</code></strong> (`62.5%`, `t=+2.65`) | `+1.4 bp` (`50.3%`, `t=+0.23`) | `+16.4 bp` (`57.1%`, `t=+1.73`) | `-6.2 bp` (`51.4%`, `t=-0.68`) | `+1.2 bp` (`56.0%`, `t=+0.14`) |
| **QQQ** (`+7.7 bp` / `22.17%`) | <strong><code>+30.0 bp</code></strong> (`62.5%`, `t=+2.71`) | `+0.2 bp` (`52.2%`, `t=+0.03`) | `+22.2 bp` (`60.4%`, `t=+1.83`) | `-10.2 bp` (`47.3%`, `t=-0.81`) | `-3.4 bp` (`58.0%`, `t=-0.29`) |
| **IWM** (`+4.7 bp` / `21.00%`) | <strong><code>+20.2 bp</code></strong> (`58.3%`, `t=+2.08`) | `-0.2 bp` (`48.4%`, `t=-0.03`) | `+9.3 bp` (`50.0%`, `t=+0.81`) | `+0.8 bp` (`55.4%`, `t=+0.06`) | `-6.0 bp` (`52.0%`, `t=-0.54`) |
| **DIA** (`+4.8 bp` / `14.40%`) | `+12.1 bp` (`59.0%`, `t=+1.81`) | `+1.1 bp` (`47.8%`, `t=+0.18`) | `+11.5 bp` (`54.5%`, `t=+1.36`) | `-4.7 bp` (`55.4%`, `t=-0.59`) | `+3.8 bp` (`56.0%`, `t=+0.50`) |
| **GLD** (`+7.9 bp` / `22.47%`) | `+12.1 bp` (`52.1%`, `t=+1.00`) | `+5.5 bp` (`57.3%`, `t=+0.49`) | `+10.8 bp` (`55.2%`, `t=+0.98`) | `+6.4 bp` (`55.4%`, `t=+0.58`) | `+5.1 bp` (`57.3%`, `t=+0.40`) |
| **TLT** (`-1.0 bp` / `12.17%`) | `-4.3 bp` (`48.6%`, `t=-0.67`) | `+2.8 bp` (`54.8%`, `t=+0.48`) | `-2.4 bp` (`49.4%`, `t=-0.38`) | `+2.3 bp` (`50.7%`, `t=+0.36`) | `-3.9 bp` (`47.3%`, `t=-0.61`) |

Three empirical features define the 2024–2026 weekday curve:

1. <strong>Monday strength was broad, consistent, and concentrated in risk assets</strong>: Every equity benchmark (`SPY`, `QQQ`, `IWM`, `DIA`) and `GLD` posted their highest weekday mean return on Monday, while long Treasuries (`TLT`) moved in the opposite direction (`-4.3 bp`). In `SPY` and `QQQ`, Monday win rates hit `62.5%`—more than `10 percentage points` above Tuesday (`50.3%` and `52.2%`).
2. <strong>Midweek volatility surged even when returns cooled</strong>: In the right panel of Chart 1, **Tuesday** consistently posted the lowest realized annualized volatility across equities (`SPY 12.09%`, `QQQ 17.91%`, `IWM 18.32%`), whereas **Wednesday** and **Thursday** carried the heaviest dispersion (`QQQ`: `23.85%` Wed, `24.15%` Thu; `SPY`: `18.66%` Wed, `17.55%` Thu)—consistent with FOMC announcements, Treasury auctions, and weekly macro releases clustering midweek.
3. <strong>Statistical humility matters</strong>: Across `30` ticker-weekday cells (`6 × 5`), only **three** Monday cells (`SPY`, `QQQ`, `IWM`) crossed the nominal `|t| >= 1.96` threshold against zero. Moreover, because the full sample carried strong upward drift (`SPY +6.6 bp/day`, `QQQ +7.7 bp/day`), excess significance measured relative to the unconditional daily mean is meaningfully smaller. None of the Thursday/Friday negative cells (`t = -0.29` to `-0.81`) are statistically distinguishable from zero. Under a conservative Bonferroni correction across `30` simultaneous tests, even `t = +2.71` is suggestive rather than proof of a permanent arbitrage.

---

## 2. Monthly OpEx Week Microstructure: Pinning vs. Drift

If dealer gamma pinning suppresses realized volatility into monthly expiration, OpEx weeks and OpEx Fridays should exhibit lower mean absolute daily moves (`|r|`) and lower annualized volatility than non-OpEx weeks.

![Monthly Options Expiration (OpEx) Week Microstructure: Pinning vs. Drift](/assets/img/posts/ms_opex_week_pinning_drift.png)

| Ticker | Non-OpEx Week (`n=580`) Mean / <code>&#124;r&#124;</code> / Vol | OpEx Week (`n=173`) Mean / <code>&#124;r&#124;</code> / Vol | OpEx Friday (`n=34`) Mean / <code>&#124;r&#124;</code> / Vol | OpEx Fri Win% |
| :--- | :---: | :---: | :---: | :---: |
| **SPY** | `+8.1 bp` / `68.1 bp` / `16.57%` | `+1.8 bp` / `68.8 bp` / `14.87%` | `-9.5 bp` / `78.8 bp` / `16.73%` | `50.0%` |
| **QQQ** | `+10.9 bp` / `98.3 bp` / `22.44%` | `-3.3 bp` / `95.9 bp` / `21.21%` | <strong><code>-28.9 bp</code></strong> / <strong><code>112.7 bp</code></strong> / `24.44%` | `47.1%` |
| **IWM** | `+5.1 bp` / `98.1 bp` / `21.00%` | `+3.1 bp` / `102.6 bp` / `21.06%` | <strong><code>-28.4 bp</code></strong> / `95.9 bp` / `20.09%` | `47.1%` |
| **DIA** | `+5.5 bp` / `63.6 bp` / `14.75%` | `+2.3 bp` / `63.8 bp` / `13.20%` | `+7.2 bp` / `65.7 bp` / `13.26%` | <strong><code>61.8%</code></strong> |
| **GLD** | `+12.1 bp` / `103.7 bp` / `22.92%` | `-6.0 bp` / `97.5 bp` / `20.78%` | `-9.3 bp` / `107.2 bp` / `22.48%` | `50.0%` |
| **TLT** | `0.0 bp` / `61.1 bp` / `12.43%` | `-4.6 bp` / `55.3 bp` / `11.28%` | `-9.7 bp` / <strong><code>48.7 bp</code></strong> / <strong><code>10.37%</code></strong> | `44.1%` |

Three structural patterns stand out—and nuance the popular "pinning" narrative:

1. <strong>Non-OpEx weeks outperformed OpEx weeks in all six assets</strong>: Average daily return gaps favored non-OpEx weeks by `+6.3 bp/day` in `SPY`, `+14.2 bp/day` in `QQQ`, `+2.0 bp/day` in `IWM`, `+3.2 bp/day` in `DIA`, `+18.1 bp/day` in `GLD`, and `+4.6 bp/day` in `TLT`.
2. <strong>Mild full-week volatility compression coexisted with *louder* OpEx Fridays</strong>: Over the full 5-day OpEx week, annualized volatility dipped modestly for five of six assets (`SPY -1.70pp`, `QQQ -1.23pp`, `DIA -1.55pp`, `GLD -2.14pp`, `TLT -1.15pp`). Yet on **OpEx Friday itself**, mean absolute moves *expanded* above non-OpEx baselines in `SPY` (`78.8` vs. `68.1 bp`), `QQQ` (`112.7` vs. `98.3 bp`), `DIA` (`65.7` vs. `63.6 bp`), and `GLD` (`107.2` vs. `103.7 bp`), while only `TLT` (`48.7` vs. `61.1 bp`) and `IWM` (`95.9` vs. `98.1 bp`) contracted.
3. <strong>Growth and small-cap OpEx Fridays tilted downward—with small-sample caution</strong>: `QQQ` (`-28.9 bp`) and `IWM` (`-28.4 bp`) averaged nearly three-tenths of a percent lower on the third Friday of the month—a pattern consistent with dealer long-delta unwinding on expiring call positions, though direct gamma telemetry is not observed here. Because `n = 34` OpEx Fridays is a modest sample (note that `QQQ` win rate was still `47.1%`, close to a coin flip), these averages reflect skewed downside tail sessions rather than a deterministic calendar trade.

---

## 3. Practical Execution & Risk-Budgeting Takeaways

- **Do not schedule passive rebalancing blindly around "weak Mondays"**: In the 2024–2026 sample, Monday strength (`+12.1 bp` to `+30.0 bp`) reversed the historical textbook pattern. Calendar rules should be audited on rolling 3-year windows rather than treated as fixed market laws.
- **Expect Tuesday calm and Wed–Thu event dispersion**: Short-horizon volatility budgeting and option-selling execution should account for Tuesday's lower baseline volatility (`SPY 12.09%`, `QQQ 17.91%`) versus Wednesday–Thursday event risk (`SPY 17.55%–18.66%`, `QQQ 23.85%–24.15%`).
- **Distinguish OpEx-week *compression* from OpEx-Friday *unpinning***: While the five-day OpEx week carried slightly lower annualized volatility in five of six ETFs, the actual expiration Friday exhibited *wider* daily absolute swings in `SPY`, `QQQ`, and `GLD` alongside negative drift in `QQQ` and `IWM`. Treat third-Friday expiration as a delta-unwind liquidity window rather than a guaranteed flat session.

---

## Related Research

- [Market Microstructure: Amihud Illiquidity, Volume-Range Elasticity, and the Selloff Liquidity Paradox](/market%20structure%20&%20technicals/2027/01/29/amihud-illiquidity-volume-elasticity-cross-asset.html)
- [Volatility Estimators & Clustering: Close-to-Close vs. Parkinson, Garman-Klass, and the Overnight Gap Divide](/market%20structure%20&%20technicals/2027/01/26/volatility-clustering-range-estimators-parkinson-garman-klass.html)
- [Tail-Risk Dependence, Excess Kurtosis, Expected Shortfall, and Downside Correlation Asymmetry](/market%20structure%20&%20technicals/2027/01/23/tail-risk-kurtosis-cvar-correlation-asymmetry.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
