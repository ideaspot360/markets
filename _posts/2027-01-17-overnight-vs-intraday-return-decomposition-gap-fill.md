---
layout: post
title: "Overnight vs. Intraday Return Decomposition and Opening Gap Fill Mechanics Across SPY, QQQ, IWM, DIA, GLD, and TLT"
date: 2027-01-17 17:38:14 +0900
category: "Market Structure & Technicals"
tags: ["Market Structure", "Overnight Returns", "Intraday Returns", "Opening Gap", "Gap Fill", "Volatility Decomposition", "SPY", "QQQ", "GLD"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-28"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/IWM/"
  - "https://finance.yahoo.com/quote/DIA/"
  - "https://finance.yahoo.com/quote/GLD/"
  - "https://finance.yahoo.com/quote/TLT/"
description: "An empirical close-to-close return decomposition into overnight and intraday sessions across six liquid US ETFs, paired with session volatility shares and opening gap fill probabilities."
image: "/assets/img/posts/market_structure_overnight_vs_intraday_curves.png"
---

Most retail traders attribute equity gains to the 6.5 hours when the NYSE and Nasdaq cash books are open. Over the past 250 trading sessions (<code>2025-12-29</code> through <code>2026-12-24</code>), the empirical ledger tells the exact opposite story: across all four major US equity index ETFs—<code>SPY</code>, <code>QQQ</code>, <code>IWM</code>, and <code>DIA</code>—<strong>more than 100% of cumulative close-to-close returns occurred overnight</strong>, while the cumulative regular-session (open-to-close) return was negative for every single fund.

During the same window, testing the popular trading maxim that "all opening gaps get filled" exposes a sharp structural split. Tiny noise gaps fill roughly half the time, but once an opening gap reaches <code>0.5%</code> or larger in magnitude, same-day fill rates collapse to <code>36.4%</code> or lower across equities and gold—and hit <code>0.0%</code> for upside gaps in long-duration Treasuries (<code>TLT</code>).

> Source: Yahoo Finance unadjusted daily OHLC series for `SPY`, `QQQ`, `IWM`, `DIA`, `GLD`, and `TLT` (`2025-12-29` to `2026-12-24`, `250` trading sessions). Because unadjusted prices are used, ex-dividend price drops are embedded inside overnight returns, which makes the realized positive overnight equity drift conservative relative to total-return adjustments.

---

## 1. Exact Log-Return and Variance Decomposition Framework

Any daily close-to-close (C2C) price return can be split cleanly into two non-overlapping trading regimes: the **overnight session** (prior official close $C_{t-1}$ to current regular-session open $O_t$) and the **intraday cash session** (current open $O_t$ to current close $C_t$).

In arithmetic terms, the two components compound multiplicatively:

$$1 + R_{t}^{\text{C2C}} = \left(1 + R_{t}^{\text{ON}}\right)\left(1 + R_{t}^{\text{ID}}\right)$$

Switching to continuously compounded log returns yields an exact additive identity with zero residual term:

$$r_{t}^{\text{C2C}} = \ln\!\left(\frac{C_t}{C_{t-1}}\right) = \underbrace{\ln\!\left(\frac{O_t}{C_{t-1}}\right)}_{r_{t}^{\text{ON}}} + \underbrace{\ln\!\left(\frac{C_t}{O_t}\right)}_{r_{t}^{\text{ID}}}$$

Consequently, total daily return variance decomposes into overnight variance, intraday variance, and twice their covariance:

$$\operatorname{Var}\!\left(r^{\text{C2C}}\right) = \operatorname{Var}\!\left(r^{\text{ON}}\right) + \operatorname{Var}\!\left(r^{\text{ID}}\right) + 2\operatorname{Cov}\!\left(r^{\text{ON}}, r^{\text{ID}}\right)$$

When the correlation $\rho(r^{\text{ON}}, r^{\text{ID}})$ is close to zero, the **overnight variance share** simply measures what fraction of total risk originates while the US cash equity market is closed:

$$w_{\text{ON}} = \frac{\operatorname{Var}\!\left(r^{\text{ON}}\right)}{\operatorname{Var}\!\left(r^{\text{ON}}\right) + \operatorname{Var}\!\left(r^{\text{ID}}\right)}$$

For cross-checking intraday dispersion, we also compute the **Parkinson range-based volatility estimator**, which extracts volatility strictly from the daily high-low envelope ($H_t, L_t$):

$$\sigma_{\text{Parkinson}} = \sqrt{\frac{252}{4 \ln 2} \cdot \frac{1}{N} \sum_{t=1}^{N} \left[\ln\!\left(\frac{H_t}{L_t}\right)\right]^2}$$

---

## 2. Empirical Overnight Drift vs. Intraday Drag (250 Sessions)

![Cumulative overnight versus intraday return decomposition across SPY, QQQ, IWM, and GLD](/assets/img/posts/market_structure_overnight_vs_intraday_curves.png)

The cumulative divergence visible in the four equity-and-gold panels is strikingly consistent. Between late December 2025 and late December 2026, `DIA`, `IWM`, `SPY`, and `QQQ` all drifted steadily higher between the closing bell and the following morning's opening auction, only to surrender a meaningful portion of those gains during regular trading hours.

| ETF Ticker | Asset Exposure | Start → End Close | Total C2C Return | Overnight Return | Intraday Return | Mean Abs. Gap | Corr(ON, ID) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | S&P 500 Large-Cap | <code>$690.31</code> → <code>$740.23</code> | `+7.23%` | **`+13.59%`** | `-5.60%` | `0.452%` | `-0.003` |
| **QQQ** | Nasdaq-100 Growth | <code>$623.89</code> → <code>$680.84</code> | `+9.13%` | **`+12.44%`** | `-2.95%` | `0.742%` | `+0.035` |
| **IWM** | Russell 2000 Small-Cap | <code>$251.42</code> → <code>$268.07</code> | `+6.62%` | **`+15.63%`** | `-7.79%` | `0.568%` | `-0.046` |
| **DIA** | Dow Jones 30 | <code>$487.03</code> → <code>$504.53</code> | `+3.59%` | **`+16.62%`** | `-11.17%` | `0.453%` | `-0.042` |
| **GLD** | SPDR Gold Trust | <code>$416.74</code> → <code>$332.44</code> | `-20.23%` | `+1.40%` | **`-21.33%`** | `1.118%` | `+0.102` |
| **TLT** | 20+ Year US Treasury | <code>$87.74</code> → <code>$79.67</code> | `-9.20%` | `-5.29%` | `-4.13%` | `0.371%` | `+0.023` |

*Note: Exact multiplicative identities hold up to rounding (for example, `SPY`: `1.1359 × 0.9440 - 1 = +7.23%`; `GLD`: `1.0140 × 0.7867 - 1 = -20.23%`). Because unadjusted prices are used, quarterly/monthly ETF ex-dividend drops slightly depress the reported overnight return and do not affect intraday returns.*

Three structural takeaways stand out:

1. **Equity risk premia concentrated heavily at the opening cross**: Even after absorbing ex-dividend drops, the overnight sleeve generated `+12.44%` (`QQQ`) to `+16.62%` (`DIA`), whereas buying at 9:30 AM ET and selling at 4:00 PM ET produced cumulative losses ranging from `-2.95%` (`QQQ`) to `-11.17%` (`DIA`). That pattern reflects overnight absorption of earnings releases, European/Asian macro repricing, retail order-flow imbalances queued at the open, and institutional de-risking into the closing hour.
2. **Gold's drawdown occurred in US cash hours**: `GLD` fell `-20.23%` close-to-close over the sample, yet its overnight return finished slightly positive (`+1.40%`). Virtually the entire repricing lower (`-21.33%`) executed during regular US trading hours as real-rate and dollar shocks hit New York liquidity.
3. **Near-zero session autocorrelation**: Across all four equity ETFs, $\rho(r^{\text{ON}}, r^{\text{ID}})$ sat tightly within `[-0.046, +0.035]`. Knowing whether a fund gapped up or down at 9:30 AM ET provided almost no linear predictive power for the direction of the 9:30 AM to 4:00 PM cash session.

---

## 3. Session Volatility Shares and Opening Gap Fill Probabilities

![Cross-asset annualized volatility decomposition and same-day opening gap fill rates](/assets/img/posts/market_structure_gap_fill_and_vol_split.png)

While the US equity cash session lasts 6.5 hours versus 17.5 hours of closed-market time, volatility does not scale linearly with clock time. Equity risk remains anchored to regular trading hours—whereas globally traded commodities and sovereign duration invert that balance.

| ETF Ticker | Overnight Vol | Intraday Vol | Total C2C Vol | Parkinson Vol | ON Variance Share | All-Gap Fill Rate | Up-Gap Fill (Count) | Down-Gap Fill (Count) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | `10.31%` | `12.10%` | `15.88%` | `11.65%` | `42.1%` | `51.2%` | `52.9%` (`140`) | `49.1%` (`110`) |
| **QQQ** | `16.59%` | `17.46%` | `24.51%` | `16.85%` | `47.4%` | `49.6%` | `51.1%` (`137`) | `47.8%` (`113`) |
| **IWM** | `12.19%` | `15.54%` | `19.30%` | `15.93%` | `38.1%` | `56.8%` | `57.9%` (`140`) | `55.5%` (`110`) |
| **DIA** | `9.70%` | `11.52%` | `14.75%` | `11.21%` | `41.5%` | `55.6%` | `54.3%` (`140`) | `57.3%` (`110`) |
| **GLD** | **`24.10%`** | `16.20%` | `30.38%` | `17.81%` | **`68.9%`** | `37.3%` | `40.8%` (`130`) | `33.6%` (`119`) |
| **TLT** | **`7.63%`** | `6.66%` | `10.24%` | `6.67%` | **`56.7%`** | `42.9%` | `39.6%` (`111`) | `45.6%` (`136`) |

*Note: For `GLD` (`1` flat open) and `TLT` (`3` flat opens), zero-gap sessions are excluded from the gap-fill denominator. Parkinson volatility closely mirrors open-to-close intraday volatility across all six instruments.*

### Why "All Gaps Fill" Breaks Down Above 0.5%

A gap is classified as **filled same-day** when the regular session's intraday high-low range reaches or crosses the prior day's closing price ($L_t \le C_{t-1}$ for a gap up, or $H_t \ge C_{t-1}$ for a gap down). Filtering strictly for **significant opening gaps** (`|Gap| >= 0.50%`) reveals how sharply fill probabilities decay when real macro or earnings information drives the open:

| ETF Ticker | Significant Gap Up (`≥ +0.5%`) | Fill Rate (Up) | Avg. Intraday Return (Up) | Significant Gap Down (`≤ -0.5%`) | Fill Rate (Down) | Avg. Intraday Return (Down) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | `45` sessions | **`22.2%`** | `-0.7 bps` | `35` sessions | **`25.7%`** | `-0.4 bps` |
| **QQQ** | `69` sessions | **`24.6%`** | `+11.2 bps` | `68` sessions | **`29.4%`** | `-15.6 bps` |
| **IWM** | `59` sessions | **`25.4%`** | `+4.6 bps` | `48` sessions | **`35.4%`** | `+10.1 bps` |
| **DIA** | `46` sessions | **`19.6%`** | `-5.5 bps` | `33` sessions | **`36.4%`** | `+6.6 bps` |
| **GLD** | `90` sessions | **`21.1%`** | `+4.5 bps` | `80` sessions | **`16.2%`** | `-20.8 bps` |
| **TLT** | `31` sessions | **`0.0%`** | `-0.3 bps` | `34` sessions | **`17.6%`** | `+2.6 bps` |

Three microstructure insights emerge directly from the filtered gap table:

1. **Small-gap noise dominates unconditional statistics**: An unconditional `51.2%` gap-fill rate in `SPY` is driven overwhelmingly by sub-`0.5%` gaps that fall inside routine bid-ask discovery. Once a gap clears `0.5%`, nearly **three out of four equity gaps do not fill on the same day**.
2. **Momentum continuation in high-beta growth and gold**: In `QQQ`, large gap-ups (`≥ +0.5%`) averaged `+11.2 bps` of *additional* intraday gain, while large gap-downs (`≤ -0.5%`) averaged `-15.6 bps` of *further* intraday selling. `GLD` showed an even starker continuation bias on the downside (`-20.8 bps` average intraday follow-through with only a `16.2%` fill rate).
3. **Rates reprice overnight and stick**: `TLT` carries `56.7%` of its total variance overnight—reflecting 8:30 AM ET macro releases and European/Asian sovereign auctions—and filled **zero of 31** upside gaps of `≥ +0.5%` on the same session. Fading large morning rate gaps blindly exposes traders to severe adverse selection.

---

## 4. Practical Implications for Portfolio Execution and Risk Control

1. **Audit execution timing separately from asset selection**: Because overnight drift accounted for more than 100% of 1-year equity ETF returns, intraday-only strategies face a structural headwind unless they specifically isolate liquidity events, volatility regime shifts, or closing-auction imbalances.
2. **Match gap-fade rules to asset microstructure**: Mean-reversion fades performed most reliably on minor, non-informational gaps in diversified value/small-cap proxies (`DIA` down-gap `>= 0.5%` fill `36.4%`, `IWM` `35.4%`). Applying identical fade rules to `QQQ` down-gaps (`-15.6 bps` continuation) or `GLD` down-gaps (`-20.8 bps` continuation) fights genuine institutional flow.
3. **Account for overnight gap variance in position sizing**: Relying on intraday or Parkinson volatility (`11.65%` for `SPY`, `17.81%` for `GLD`, `6.67%` for `TLT`) dramatically understates true close-to-close risk (`15.88%`, `30.38%`, `10.24%`). Stop-loss models and VaR budgets—especially on globally traded commodities and long-duration bonds—must be calibrated to **full C2C volatility**, never intraday ranges alone.

*Methodological caveat: One-year samples (`250` sessions) capture a specific macro regime and carry smaller counts inside filtered tails (`31` to `90` sessions). Historical session splits and gap-fill rates describe realized structure rather than guaranteed future payoffs.*

---

## Related Quantitative Research

- [ETF Arbitrage, Closing Auction Liquidity, and Intraday Volatility Microstructure](/market%20structure%20&%20technicals/2026/12/30/etf-arbitrage-moc-auction-liquidity-microstructure.html)
- [Cross-Index Volatility Risk Premium and VVIX Regimes: VIX, VXN, and VXD Dispersion Mechanics](/market%20structure%20&%20technicals/2027/01/11/cross-index-vrp-vvix-regimes-vix-vxn-vxd.html)
- [Cboe Volatility Term Structure Mechanics: VIX9D, VIX, VIX3M, and VIX6M Slope Regimes and Mean-Reversion Payoffs](/market%20structure%20&%20technicals/2027/01/14/vix-term-structure-vix9d-vix3m-vix6m-mean-reversion.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
