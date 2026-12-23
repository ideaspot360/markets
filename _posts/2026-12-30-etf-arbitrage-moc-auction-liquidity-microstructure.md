---
layout: post
title: "ETF Arbitrage, Closing Auction (MOC) Concentration, and Intraday Liquidity Depth"
date: 2026-12-30 17:18:24 +0900
category: "Market Structure & Technicals"
tags: ["MarketStructure", "ETFArbitrage", "ClosingAuction", "MOC", "Liquidity", "Amihud"]
author: "Market Context 360 Research"
verification_date: "2026-12-17"
fact_check_sources:
  - "https://www.nyse.com/markets/nyse/trading-info"
  - "https://www.nasdaqtrader.com/"
  - "https://www.ici.org/"
  - "https://finance.yahoo.com/quote/SPY/"
description: "An institutional market microstructure analysis of Authorized Participant (AP) ETF arbitrage, 4:00 PM ET Market-on-Close (MOC) auction liquidity concentration, Amihud illiquidity ratios, and Close-to-Close versus Parkinson intraday volatility across SPY, QQQ, IWM, HYG, and LQD."
image: "/assets/img/posts/mkt_struct_etf_liquidity_vol_202612_en.png"
---

Modern US equity liquidity is increasingly bifurcated between continuous intraday trading and the single-price **4:00 PM ET Closing Auction**. As global ETF assets expanded toward the `$16–$19 trillion` tier across 2025–2026, passive index vehicles and **Authorized Participants** (APs) became structurally bound to official exchange closing prints to minimize benchmark tracking error [Source: ICI / NYSE / Nasdaq]. Consequently, closing auctions on primary exchanges routinely capture roughly `10%` or more of total consolidated daily volume through **Market-on-Close** (MOC), Limit-on-Close (LOC), and D-Order liquidity pools.

To quantify how secondary-market liquidity depth varies across equity and fixed-income ETFs—and how overnight/close-auction variance compares with intraday continuous trading—we evaluate 251 trading days of empirical market data from December 17, 2025 through December 16, 2026 across `SPY`, `QQQ`, `IWM`, `HYG`, and `LQD` [Source: Yahoo Finance].

---

## 1. Authorized Participant Arbitrage & The Closing Auction Funnel

Unlike closed-end funds, ETFs maintain tight alignment between secondary share prices ($P_{\text{ETF}}$) and underlying Net Asset Value ($\text{NAV}$) through the **creation/redemption arbitrage loop** operated by Authorized Participants:

1. **Primary-Secondary Arbitrage**: When secondary demand pushes $P_{\text{ETF}} > \text{NAV}$ beyond transaction and creation fees, APs short the ETF, assemble the underlying constituent basket, and deliver it to the issuer for new ETF shares.
2. **Why Flows Funnel Into the 4:00 PM Close**: Because official creation/redemption NAVs are struck at `4:00 PM ET` closing prices, APs route large basket hedges into the primary closing auction (guided by NYSE imbalance feeds and Nasdaq's Net Order Imbalance Indicator, NOII, ahead of the `3:50 PM ET` cutoff) to clear multi-stock exposures at a single equilibrium price with minimal tracking error.

To measure secondary liquidity friction and intraday versus total return dispersion, we compute both the **Amihud Illiquidity Ratio** and **Parkinson High-Low Volatility**:

$$\text{ILLIQ}_i = \frac{1}{D} \sum_{d=1}^{D} \frac{|r_{i,d}|}{\text{DollarVol}_{i,d}}, \qquad \hat{\sigma}_{\text{Parkinson}} = \sqrt{\frac{252}{4 \ln 2} \cdot \frac{1}{N} \sum_{t=1}^{N} \left(\ln \frac{H_t}{L_t}\right)^2}$$

Here, $\text{DollarVol}_{i,d}$ is measured in billions of USD per day, so lower $\text{ILLIQ}_i$ indicates deeper order-book absorption per `$1 billion` traded.

![ETF Secondary Liquidity Depth and Intraday vs Close-to-Close Volatility](/assets/img/posts/mkt_struct_etf_liquidity_vol_202612_en.png)

---

## 2. Empirical Liquidity Depth & Variance Decomposition (1-Year Telemetry)

The table below summarizes 1-year total return, close-to-close annualized volatility, intraday Parkinson volatility, average daily `(High - Low) / Close` range, average daily dollar volume, and Amihud illiquidity across the five benchmark ETFs from December 17, 2025 to December 16, 2026 [Source: Yahoo Finance]:

| Benchmark ETF | Asset Class | 1Y Total Return | Close-to-Close Vol | Parkinson Intraday Vol | Avg. Daily Range | Avg. Dollar Vol (USD B/d) | Amihud Ratio |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | S&P 500 Large-Cap | +4.80% | 15.48% | 11.54% | 1.04% | $43.40B | 0.0157 |
| **QQQ** | Nasdaq-100 Growth | +6.92% | 24.06% | 16.71% | 1.54% | $32.06B | 0.0333 |
| **IWM** | Russell 2000 Small-Cap | +5.71% | 19.14% | 15.91% | 1.51% | $8.13B | 0.1158 |
| **LQD** | Investment-Grade Corp | -1.60% | 5.71% | 4.17% | 0.40% | $3.44B | 0.0816 |
| **HYG** | High-Yield Corporate | +0.22% | 3.96% | 3.07% | 0.28% | $3.38B | 0.0539 |

Three market-structure findings stand out from the 251-day dataset:

1. **Tiered Secondary Liquidity Depth** (`SPY` vs. `IWM`): `SPY` (`$43.40B/d`, Amihud `0.0157`) and `QQQ` (`$32.06B/d`, Amihud `0.0333`) absorb massive institutional order flow with minimal price impact. By contrast, `IWM` trades `$8.13B/d` with an Amihud ratio of **`0.1158`**—more than **`7.3x`** higher price impact per dollar than `SPY`, reflecting thinner small-cap basket liquidity.
2. **Close-to-Close vs. Intraday Parkinson Volatility Gap**: Across every single ETF in the sample, **Close-to-Close volatility** exceeded **Parkinson intraday volatility** (`15.48%` vs. `11.54%` on `SPY`; `24.06%` vs. `16.71%` on `QQQ`; `5.71%` vs. `4.17%` on `LQD`). This gap confirms that a substantial fraction of daily return variance originates outside continuous intraday trading—specifically in overnight gaps and end-of-day closing prints.
3. **Credit ETF Secondary Buffer** (`HYG` & `LQD`): Despite underlying OTC corporate bond markets being relatively illiquid, secondary ETF wrappers (`HYG` `$3.38B/d`, Amihud `0.0539`; `LQD` `$3.44B/d`, Amihud `0.0816`) provide continuous price discovery with tight `0.28%` and `0.40%` average daily ranges.

---

## 3. Rolling Liquidity Turnover & Intraday Range Regimes

Tracking 20-day rolling dollar volume alongside 20-day average intraday range reveals how liquidity and volatility co-move during market stress:

![Rolling 20-Day Liquidity Turnover and Intraday Range Regimes](/assets/img/posts/mkt_struct_turnover_range_202612_en.png)

During late-Q1 2026 (`~April 2026`), `SPY` 20-day average dollar turnover surged past `$65B/d` as institutional rebalancing accelerated, before normalizing toward `$30B–$48B/d` through mid-year. Notably, during November–December 2026, `QQQ`'s 20-day average intraday range climbed above `2.5%` (versus its full-year mean of `1.54%`) even while dollar turnover remained below Q1 peaks—illustrating how thinner top-of-book depth amplifies intraday price excursions.

---

## 4. Microstructure Execution Takeaways

1. **Align Benchmark Rebalances With Auction Liquidity**: Large passive or index-tracking orders that seek minimal tracking error benefit from the centralized `4:00 PM ET` MOC auction, while alpha-seeking orders sensitive to market impact should monitor NOII imbalance feeds before committing size into the close.
2. **Account for Overnight & Close-Print Variance**: Because Close-to-Close volatility (`24.06%` on `QQQ`) runs roughly `44%` higher than intraday Parkinson volatility (`16.71%`), intraday range models systematically understate true overnight-inclusive risk.
3. **Adjust Position Sizing for Amihud Impact**: Allocating identical dollar blocks into `IWM` (`Amihud 0.1158`) versus `SPY` (`Amihud 0.0157`) exposes execution to substantially steeper slippage during volatility spikes.

---


## Related Internal Research

- [Cross-Sectional Market Breadth, Equal-Weight Spreads, and Sector Leadership Rotation](/market%20structure%20&%20technicals/2026/12/27/cross-sectional-market-breadth-equal-weight-sector-rotation.html)
- [Volatility-Managed Portfolios, CTA Leverage Cycles, and Realized Volatility Clustering](/market%20structure%20&%20technicals/2027/01/02/volatility-managed-portfolios-cta-leverage-clustering.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
