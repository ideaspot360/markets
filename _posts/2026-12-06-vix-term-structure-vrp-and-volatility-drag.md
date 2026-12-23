---
layout: post
title: "Cboe VIX Term Structure, Contango Roll Bleed, and Volatility Risk Premium: SVIX vs VIXY vs SPY"
date: "2026-12-06 08:48:20 +09:00"
status: RESERVED
platform: markets
category: Market Structure & Technicals
tags: ["Market Context 360", "Market Structure", "VIX", "VIX3M", "Term Structure", "VRP", "SVIX", "VIXY"]
slug: vix-term-structure-vrp-and-volatility-drag
verification_date: "2026-12-03"
sources: ["Cboe Global Markets — VIX & VIX3M Index Specifications (cboe.com)", "Volatility Shares — SVIX Prospectus & Net Expense Ratio Disclosures (volatilityshares.com)", "ProShares — VIXY Prospectus & S&P 500 VIX Short-Term Futures Index (proshares.com)", "Yahoo Finance Daily Close & Adjusted Return Telemetry (2025-12-01 ~ 2026-12-02)"]
fact_check_sources: ["https://www.cboe.com (Cboe VIX, VIX3M, and VVIX Volatility Index Specifications)", "https://www.sec.gov/edgar (SEC EDGAR S-1 / Prospectus Filings for SVIX and VIXY)", "https://finance.yahoo.com (^VIX, ^VIX3M, ^VVIX, SPY, SVIX, VIXY Telemetry)"]
image: "/assets/images/posts/tech_vix_term_structure_ratio_202612.png"
description: "While equity-index charts measure price direction, the Cboe VIX futures complex measures the market's real-time pricing of variance across time horizons."
---

While equity-index charts measure price direction, the **Cboe VIX futures complex** measures the market's real-time pricing of variance across time horizons. Comparing the 30-day **Cboe Volatility Index (`^VIX`)** against the 93-day **Cboe 3-Month Volatility Index (`^VIX3M`)** exposes whether institutional hedgers are paying a normal term premium for future uncertainty (**contango**) or scrambling for immediate crash protection (**backwardation**). Over the 253 common trading days from December 1, 2025 to December 2, 2026, this structural distinction governed both the **Volatility Risk Premium (VRP)** and the stark divergence between `SPY` (`+9.78%`), `SVIX` (`+2.62%`), and `VIXY` (`-41.44%`).

---

## 1. Contango vs. Backwardation Mechanics (`VIX / VIX3M`)

In an upward-sloping volatility curve (**contango**), near-term implied volatility (`^VIX`) trades below medium-term implied volatility (`^VIX3M`), keeping the `VIX / VIX3M` ratio below `1.00`. When acute market stress hits, front-month protection is bid aggressively above 3-month expectations, inverting the curve into **backwardation** (`VIX / VIX3M >= 1.00`):

$$\text{Term Ratio}_t = \frac{\text{VIX}_t}{\text{VIX3M}_t}, \qquad \text{VRP}_t = \text{VIX}_t - \sigma_{\text{realized}, 21\text{d}, t}$$

![Cboe VIX Term Structure: ^VIX vs ^VIX3M & Contango/Backwardation Ratio](/assets/images/posts/tech_vix_term_structure_ratio_202612.png)

Across the `2025-12-01` to `2026-12-02` window, Cboe volatility telemetry recorded:
* **Contango Dominance (`92.1%` of sessions)**: `VIX / VIX3M` stayed below `1.00` on `233` of `253` common trading days (mean ratio `0.886`, ending at `0.908` with `^VIX` at `18.38` and `^VIX3M` at `20.25`).
* **Acute Backwardation Regimes (`7.9%` of sessions)**: The curve inverted on `20` trading days, culminating in the `2026-11-20` volatility spike where `^VIX` surged to `35.89`, `^VVIX` hit `140.44`, and `VIX / VIX3M` peaked at `1.160`.
* **Volatility Risk Premium (VRP)**: Implied volatility (`^VIX`) exceeded 21-day realized `SPY` volatility (period mean `13.51%`) on `206` of `232` rolling observations (`88.8%`), yielding an average VRP of `+5.08` vol points—before the late-November realized volatility jump (`31.37%`) temporarily compressed end-of-period VRP to `-12.99` points.

---

## 2. Contango Roll Bleed vs. Daily Compounding Drag (`SVIX` vs `VIXY`)

Exchange-traded volatility products do not hold spot `^VIX`; they roll front-month and second-month VIX futures daily. In contango, a long-futures ETP (`VIXY`) systematically sells cheaper expiring front-month contracts and buys more expensive second-month contracts—generating persistent negative roll yield. Conversely, an inverse `-1x` ETP (`SVIX`) harvests that positive roll yield in calm regimes, but suffers severe **daily compounding volatility drag** during backwardation spikes:

$$\mathbb{E}\left[\ln\left(\frac{S_T}{S_0}\right)\right] \approx \beta \mu T - \frac{1}{2}\beta^2 \sigma^2 T$$

| Ticker | Strategy & Benchmark | Expense Ratio | 1Y Total Return | Max Drawdown (MDD) | Annualized Volatility | Structural Regime Driver |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SPY** | S&P 500 Equity Benchmark | `0.09%` | **`+9.78%`** | `-11.46%` | `14.99%` | Positive equity risk premium + lower path vol |
| **SVIX** | `-1x` Short VIX Futures (Commodity Pool) | `1.47%` | **`+2.62%`** | **`-48.92%`** | `67.32%` | Harvested `92.1%` contango; crushed by `-48.92%` Nov spike |
| **VIXY** | `+1x` Long Short-Term VIX Futures | `0.85%` | **`-41.44%`** | **`-58.10%`** | `68.53%` | Severe negative roll bleed across `233` contango days |

![Contango Roll Bleed vs Volatility Drag: SPY vs SVIX vs VIXY (Indexed = 100)](/assets/images/posts/tech_svix_vixy_spy_volatility_drag_202612.png)

The 1-year paths illustrate why volatility ETPs behave asymmetrically relative to equities. Although `SVIX` outperformed `SPY` through October 2026 by compounding contango roll yield, the November `35.89` `^VIX` spike erased months of carry in days (`-48.92%` MDD), leaving `SVIX` at `+2.62%` (`-7.16%p` behind `SPY`) with `67.32%` annualized volatility. Meanwhile, `VIXY` suffered `-41.44%` cumulative erosion due to relentless front-to-second month contango roll costs.

---

## 3. Institutional Market-Structure Takeaways

1. **VIX/VIX3M `< 0.90` vs `>= 1.00` Regime Filter**: Because backwardation clusters in only `~8%` of sessions yet accounts for virtually all catastrophic short-volatility drawdowns, systematic variance-harvesting desks monitor `VIX / VIX3M >= 1.00` and `^VVIX > 110–120` as circuit-breaker signals.
2. **VRP Compression Signals Fragility**: When 21-day realized volatility (`31.37%`) exceeds implied `^VIX` (`18.38%`), negative VRP (`-12.99` points) indicates that option sellers are no longer compensated for realized tail movement until volatility either mean-reverts or reprices higher.
3. **Why Neither `SVIX` Nor `VIXY` Is a Buy-and-Hold Asset**: Both `SVIX` (`67.32%` vol) and `VIXY` (`68.53%` vol) are daily-resetting futures tools issued as Schedule K-1 partnerships; structural roll bleed and variance drag dominate multi-quarter holding horizons.

---


## Related Internal Research

- [Cumulative Volume Delta (CVD) & Institutional Order Flow: The Mechanics of Limit Order Absorption and Liquidity Sweeps](/market%20structure%20&%20technicals/2026/11/24/cumulative-volume-delta-and-institutional-order-flow.html)
- [Stock-Bond Correlation Breakdown, Equity Dispersion & VIX Regimes: Why Duration Failed While Market Breadth Outperformed](/market%20structure%20&%20technicals/2026/12/21/stock-bond-correlation-breakdown-dispersion-vix-regimes.html)


## References & Primary Sources
- [Cboe Global Markets — VIX, VIX3M, and VVIX Methodologies](https://www.cboe.com)
- [SEC EDGAR — Volatility Shares (`SVIX`) & ProShares (`VIXY`) Prospectuses](https://www.sec.gov/edgar)
- [Yahoo Finance — Historical Volatility & ETP Telemetry (`^VIX`, `^VIX3M`, `^VVIX`, `SPY`, `SVIX`, `VIXY`)](https://finance.yahoo.com)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

