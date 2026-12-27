---
layout: post
title: "Cross-Sectional Market Breadth, Equal-Weight Spreads, and Sector Leadership Rotation"
date: 2026-12-27 16:48:32 +0900
category: "Market Structure & Technicals"
tags: ["MarketStructure", "MarketBreadth", "EqualWeight", "SectorRotation", "ConcentrationRisk"]
author: "Market Context 360 Research"
verification_date: "2026-12-15"
fact_check_sources:
  - "https://www.spglobal.com/spdji/en/indices/equity/sp-500-equal-weight-index/"
  - "https://www.sectorspdrs.com/"
  - "https://finance.yahoo.com/quote/RSP/"
  - "https://finance.yahoo.com/quote/SPY/"
description: "An institutional market structure analysis of S&P 500 top-10 concentration, Herfindahl-Hirschman Index (HHI) weighting mechanics, RSP/SPY and QQQE/QQQ breadth ratios, and 1-year US sector leadership rotation."
image: "/assets/img/posts/mkt_struct_breadth_ratios_202612_en.png"
---

With roughly <strong><code>36% to 38%</code></strong> of the S&amp;P 500 parked in its top 10 stocks [Source: S&amp;P Dow Jones Indices / Market Structure Telemetry], the headline index moves more like a mega-cap basket than a 500-company market. Equal-weight peers (<code>RSP</code>, <code>QQQE</code>) reset every stock quarterly—keeping <code>RSP</code> near <code>~0.2%</code> per name and under <code>3%</code> across the top 10.

Tracking the equal-weight-to-cap-weight ratio turns <strong>market breadth</strong> into a hard number. Here are 251 sessions (December 15, 2025 through December 14, 2026) across <code>RSP</code>, <code>SPY</code>, <code>QQQE</code>, <code>QQQ</code>, and five core sectors (<code>XLE</code>, <code>XLF</code>, <code>XLU</code>, <code>XLK</code>, <code>XLV</code>) [Source: Yahoo Finance].

---

## 1. Index Concentration Math & Equal-Weight Rebalancing Mechanics

The effective diversification of an equity index is quantified by its **Herfindahl-Hirschman Index** (HHI) and effective number of constituents ($N_{\text{eff}}$):

$$\text{HHI} = \sum_{i=1}^{N} w_i^2, \qquad N_{\text{eff}} = \frac{1}{\text{HHI}}, \qquad \text{Breadth Ratio}_t = 100 \times \frac{P_{\text{EW},t} / P_{\text{EW},0}}{P_{\text{CW},t} / P_{\text{CW},0}}$$

Here, $w_i$ denotes the weight of constituent $i$. Under pure equal weighting ($w_i = 1/N$), $\text{HHI} = 1/N$ and $N_{\text{eff}} = N$ (`500` effective stocks). As top-10 weights climb toward `36%–38%`, $N_{\text{eff}}$ collapses sharply, turning a broad index into a concentrated factor bet on mega-cap technology.

When $\text{Breadth Ratio}_t$ (`RSP / SPY` or `QQQE / QQQ`) trends above `100`, the median constituent is outperforming the largest mega-caps—signaling **breadth expansion** and systematic quarterly mean-reversion capture (selling appreciated winners and buying lagging components).

![Market Breadth Expansion: Equal-Weight vs Cap-Weight Relative Ratios](/assets/img/posts/mkt_struct_breadth_ratios_202612_en.png)

Empirical performance over the 251-trading-day window from December 15, 2025 to December 14, 2026 confirms a decisive **de-concentration payoff** [Source: Yahoo Finance]:

| Benchmark ETF | Weighting Methodology | Start -> End Price | 1Y Total Return | Annualized Volatility | 1Y Max Drawdown |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RSP** | S&P 500 Equal-Weight | <code>$190.60</code> -> <code>$210.23</code> | +10.30% | 12.77% | -7.85% |
| **SPY** | S&P 500 Cap-Weight | <code>$673.46</code> -> <code>$697.43</code> | +3.56% | 15.43% | -11.46% |
| **QQQE** | Nasdaq-100 Equal-Weight | <code>$102.38</code> -> <code>$109.61</code> | +7.06% | 19.23% | -15.34% |
| **QQQ** | Nasdaq-100 Cap-Weight | <code>$607.68</code> -> <code>$631.80</code> | +3.97% | 24.04% | -19.90% |

Two structural findings stand out from the equal-weight vs. cap-weight spread:

1. **Higher Return With Lower Volatility** (`RSP` vs. `SPY`): `RSP` delivered `+10.30%` total return compared with `+3.56%` for `SPY`—outperforming by **`+6.74` percentage points** (`RSP / SPY` ratio ending at `106.51`, up `+6.51%`, range `95.74–106.70`) while simultaneously lowering annualized volatility (`12.77%` vs. `15.43%`) and cutting maximum drawdown (`-7.85%` vs. `-11.46%`).
2. **Nasdaq De-Concentration Advantage** (`QQQE` vs. `QQQ`): Even inside growth equities, `QQQE` returned `+7.06%` with `19.23%` volatility (`-15.34%` MDD), outperforming cap-weighted `QQQ` (`+3.97%`, `24.04%` volatility, `-19.90%` MDD) as the `QQQE / QQQ` ratio closed at `102.98` (`+2.98%`).

---

## 2. Sector Leadership Rotation: Real Assets & Healthcare vs. Mega-Cap Tech

Breadth expansion rarely occurs in a vacuum; it is mechanically driven by **sector leadership rotation**. While `SPY` concentrates roughly `40%` of its weight in Information Technology and Communication Services, `RSP` distributes exposure more evenly across Industrials, Financials, Healthcare, Energy, and Utilities [Source: Sector SPDRs / Market Telemetry].

![Sector Leadership Rotation and Dispersion Across US Equities](/assets/img/posts/mkt_struct_sector_rotation_202612_en.png)

| Sector ETF | Sector Coverage | Start -> End Price | 1Y Total Return | Annualized Volatility | 1Y Max Drawdown |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **XLE** | Energy Select Sector SPDR | <code>$43.94</code> -> <code>$58.28</code> | +32.64% | 24.04% | -16.77% |
| **XLV** | Health Care Select Sector SPDR | <code>$153.53</code> -> <code>$178.40</code> | +16.20% | 17.32% | -10.47% |
| **XLK** | Technology Select Sector SPDR | <code>$141.57</code> -> <code>$153.19</code> | +8.21% | 31.81% | -26.23% |
| **XLU** | Utilities Select Sector SPDR | <code>$42.02</code> -> <code>$42.15</code> | +0.31% | 15.93% | -16.05% |
| **XLF** | Financial Select Sector SPDR | <code>$54.14</code> -> <code>$53.66</code> | -0.88% | 15.75% | -14.79% |

Examining the 1-year sector dispersion highlights why equal-weight portfolios captured superior risk-adjusted returns:

- **Energy & Healthcare Leadership** (`XLE` +32.64%, `XLV` +16.20%): `XLE` led the sector complex with `+32.64%` total return (`24.04%` volatility), while defensive `XLV` compounded `+16.20%` with the lowest drawdown (`-10.47%`) among all five sectors.
- **Tech Volatility Penalty** (`XLK` 31.81% Volatility): Although `XLK` posted `+8.21%` total return, its annualized volatility reached `31.81%` alongside a `-26.23%` drawdown—making cap-weighted concentration far more fragile during late-2026 rate and CapEx repricing.

---

## 3. Technical Breadth Rules for Portfolio Risk Management

1. **Track the `100.0` Pivot on `RSP / SPY`**: Sustained breakouts in the `RSP / SPY` ratio above `100.0` (closing at `106.51`) confirm that non-tech cyclicals and defensives are absorbing capital rotation rather than experiencing a broad liquidity liquidation.
2. **Respect Rebalance Alpha & Volatility Dampening**: When mega-cap volatility (`XLK` at `31.81%`) rises to roughly `2.5x` equal-weight volatility (`RSP` at `12.77%`), quarterly equal-weight rebalancing systematically harvests dispersion without requiring discretionary market timing.
3. **Cross-Check Sector Breadth Before Chasing Index Breakouts**: Confirming whether `XLE`, `XLV`, and `XLF` are holding above prior swing lows prevents false-breakout traps when a single mega-cap sector temporarily lifts cap-weighted `SPY`.

---


## Related Internal Research

- [Implied vs. Realized Volatility, 0DTE Gamma Pinning, and Dealer Hedging Microstructure](/market%20structure%20&%20technicals/2026/12/24/implied-vs-realized-volatility-0dte-dealer-hedging.html)
- [ETF Arbitrage, Closing Auction (MOC) Concentration, and Intraday Liquidity Depth](/market%20structure%20&%20technicals/2026/12/30/etf-arbitrage-moc-auction-liquidity-microstructure.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
