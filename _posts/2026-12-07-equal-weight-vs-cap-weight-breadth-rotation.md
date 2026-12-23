---
layout: post
title: "De-Concentration Payoff: Equal-Weight (RSP, QQQE) & Small-Cap (IWM) vs Cap-Weighted Concentration (2025–2026)"
date: "2026-12-07 19:05:20 +09:00"
status: RESERVED
platform: markets
category: Equities & Factor Research
tags: ["Market Context 360", "Equities", "Factor Research", "RSP", "IWM", "QQQE", "SPY", "Market Breadth"]
slug: equal-weight-vs-cap-weight-breadth-rotation
verification_date: "2026-12-03"
sources: ["Invesco ETFs — RSP Official Fund Disclosures & Equal-Weight Methodology (invesco.com)", "State Street SPDR — SPY Official Fund Disclosures (ssga.com)", "iShares by BlackRock & Direxion — IWM and QQQE Official Fund Disclosures", "Yahoo Finance Adjusted Total Return Telemetry (2025-12-01 ~ 2026-12-02)"]
fact_check_sources: ["https://www.invesco.com (RSP S&P 500 Equal Weight ETF Prospectus)", "https://www.ssga.com (SPY S&P 500 Cap-Weighted ETF Disclosures)", "https://finance.yahoo.com (SPY, RSP, QQQ, QQQE, IWM Adjusted Close Telemetry)"]
image: "/assets/images/posts/equities_breadth_total_return_202612.png"
description: "Entering December 2026, the S&P 500 (SPY) remains historically top-heavy: roughly 37% to 39.8% (~38% average) of its total market capitalization sits in..."
---

Entering December 2026, the S&P 500 (`SPY`) remains historically top-heavy: roughly **37% to 39.8%** (`~38%` average) of its total market capitalization sits in just its **top 10 holdings**, with Information Technology and Communication Services driving nearly half of index variance. When index leadership narrows to a handful of mega-caps, cap-weighted benchmarks carry acute idiosyncratic concentration risk. Over the 253 trading days from December 1, 2025 to December 2, 2026, **market breadth rotation** reversed that concentration trade: equal-weight (`RSP`, `QQQE`) and small-cap (`IWM`) indices decisively outperformed both `SPY` and `QQQ` on an absolute and risk-adjusted basis.

---

## 1. Structural Mechanics: Cap-Weighted vs. Quarterly Equal-Weight Rebalancing

The structural divergence between `SPY` (`~$770B–$810B` AUM, `0.09%` ER) and `RSP` (`~$104B` AUM, `0.20%` ER) stems from how constituent weights $$w_i$$ evolve between rebalancing dates:

$$w_{i, t}^{\text{cap}} = \frac{P_{i,t} \cdot S_i}{\sum_{j=1}^{N} P_{j,t} \cdot S_j}, \qquad w_{i, t_{\text{reb}}}^{\text{equal}} = \frac{1}{N} \approx 0.20\% \text{ (for } N=500 \text{)}$$

While `SPY` allocates capital proportionally to past winners—pushing top-10 weight near `38%`—`RSP` resets every constituent to `~0.20%` each quarter (March, June, September, December), capping its top-10 weight near **`2%`**. Similarly, `QQQE` (`~$1.3B–$1.4B` AUM, `0.35%` ER) applies quarterly equal-weighting across the Nasdaq-100 (`~1%` per constituent), stripping out mega-cap tech dominance relative to `QQQ`.

---

## 2. 1-Year Empirical Performance & Risk-Adjusted Efficiency (`2025–2026`)

Evaluating ex-dividend adjusted total returns across the `2025-12-01` to `2026-12-02` window highlights how breadth dispersion rewarded de-concentration:

| Ticker | Index & Weighting | Expense Ratio | 1Y Total Return | Max Drawdown (MDD) | Annualized Volatility | Return / Vol (Rf=0) | Spread vs Cap-Wt |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSP** | S&P 500 Equal Weight | `0.20%` | **`+17.30%`** | **`-7.85%`** | **`12.49%`** | **`1.38`** | `+7.52%p` vs `SPY` |
| **IWM** | Russell 2000 Small-Cap | `0.19%` | **`+13.91%`** | `-15.67%` | `18.95%` | `0.73` | `+4.12%p` vs `SPY` |
| **QQQE** | Nasdaq-100 Equal Weight | `0.35%` | **`+13.44%`** | `-15.34%` | `18.79%` | `0.72` | `+4.98%p` vs `QQQ` |
| **SPY** | S&P 500 Cap-Weighted | `0.09%` | **`+9.78%`** | `-11.46%` | `14.99%` | `0.65` | Benchmark |
| **QQQ** | Nasdaq-100 Cap-Weighted | `0.20%` | **`+8.46%`** | `-19.90%` | `23.51%` | `0.36` | Benchmark |

![Market Breadth Rotation: Equal-Weight & Small-Cap vs Cap-Weighted (Indexed = 100)](/assets/images/posts/equities_breadth_total_return_202612.png)

Three empirical patterns stand out in the 253-day telemetry:
1. **`RSP` Delivered Double the Efficiency of `SPY`**: `RSP` (`+17.30%`) outperformed `SPY` (`+9.78%`) by **`+7.52%p`** while exhibiting **lower** annualized volatility (`12.49%` vs `14.99%`) and a `3.61%p` shallower maximum drawdown (`-7.85%` vs `-11.46%`), resulting in a `1.38` return-to-volatility ratio (`2.12x` that of `SPY`'s `0.65`).
2. **Equal-Weighting Cushioned Nasdaq Volatility**: `QQQE` (`+13.44%`) beat `QQQ` (`+8.46%`) by **`+4.98%p`**, cutting annualized volatility from `23.51%` down to `18.79%` and reducing MDD by `4.56%p` (`-15.34%` vs `-19.90%`).
3. **Small-Cap Beta (`IWM`) Outperformed Despite Rate Sensitivity**: `IWM` (`~$75B–$80B` AUM, `0.19%` ER) generated `+13.91%` (`+4.12%p` ahead of `SPY`), though with higher cyclical beta (`18.95%` volatility and `-15.67%` MDD) than `RSP`.

![De-Concentration Payoff: Risk-Adjusted Efficiency & Relative Breadth Ratios](/assets/images/posts/equities_breadth_risk_return_202612.png)

As illustrated in the relative strength panel, the `RSP / SPY` ratio gained **`+6.85%`** and `QQQE / QQQ` gained **`+4.59%`** over the full 1-year period—accelerating sharply during the autumn 2026 mega-cap pullback.

---

## 3. Portfolio Construction & Rebalancing Implications

1. **Systematic Contrarian Rebalancing**: Quarterly equal-weight resets (`RSP`, `QQQE`) mechanically trim appreciated mega-caps and reallocate toward lagging mid-cap, industrial, financial, and value constituents without relying on discretionary timing.
2. **Separating Breadth from Small-Cap Leverage Risk**: While both `RSP` (`+17.30%`) and `IWM` (`+13.91%`) benefited from breadth expansion, `RSP` achieved superior drawdown protection (`-7.85%` MDD) because S&P 500 constituents carry stronger balance sheets and profitability screens than the broader Russell 2000 universe.
3. **Turnover & Fee Trade-Offs**: `RSP` (`0.20%` ER) and `QQQE` (`0.35%` ER) charge higher fees and incur higher quarterly turnover than `SPY` (`0.09%`), meaning their net edge depends on continued dispersion away from top-10 concentration.

---


## Related Internal Research

- [Equity Factor Dispersion & Quality-Momentum Rotation: Empirical Performance of VLUE, QUAL, USMV, and MTUM vs SPY (2025–2026)](/equities%20&%20factor%20research/2026/12/02/equity-factor-dispersion-quality-momentum-rotation.html)
- [Free Cash Flow Yield vs. Semiconductor Beta: Why Cash-Flow Quality Compounded Superior Risk-Adjusted Alpha](/equities%20&%20factor%20research/2026/12/22/free-cash-flow-yield-vs-semiconductor-beta-factor-dispersion.html)


## References & Primary Sources
- [Invesco — `RSP` S&P 500 Equal Weight ETF Prospectus & Methodology](https://www.invesco.com)
- [State Street Global Advisors — `SPY` SPDR S&P 500 ETF Trust Disclosures](https://www.ssga.com)
- [Yahoo Finance — Adjusted Total Return Telemetry (`SPY`, `RSP`, `QQQ`, `QQQE`, `IWM`)](https://finance.yahoo.com)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

