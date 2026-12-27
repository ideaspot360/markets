---
layout: post
title: "Credit Cycle Transmission: Investment-Grade Duration, High-Yield Spreads, and Floating-Rate Loans"
date: 2026-12-29 10:12:41 +0900
category: "Macro Intelligence"
tags: ["MacroIntelligence", "CreditSpreads", "LeveragedLoans", "HighYield", "FixedIncome"]
author: "Market Context 360 Research"
verification_date: "2026-12-16"
fact_check_sources:
  - "https://fred.stlouisfed.org/series/BAMLC0A0CM"
  - "https://fred.stlouisfed.org/series/BAMLH0A0HYM2"
  - "https://www.invesco.com/us/financial-products/etfs/product-detail?audienceType=Investor&ticker=BKLN"
  - "https://finance.yahoo.com/quote/BKLN/"
description: "An institutional fixed-income macro analysis decomposing corporate duration risk versus credit spread compression across LQD, HYG, JNK, BKLN, IEF, and SHY alongside December 2026 IG/HY OAS and leveraged loan default telemetry."
image: "/assets/img/posts/macro_credit_cycle_tr_202612_en.png"
---

Buying <strong>Investment-Grade</strong> (IG), <strong>High-Yield</strong> (HY), or <strong>Senior Floating-Rate Loans</strong> means placing very different bets on rate duration ($D_{\text{rate}}$) versus spread duration ($D_{\text{spread}}$). Through 2026, that split decided everything: 10-year yields climbed while spreads stayed tight.

As of December 2026, <strong>ICE BofA US Corporate IG OAS</strong> hovered near <strong><code>95 to 99 bp</code></strong> (<code>0.95%–0.99%</code>) and <strong>High Yield OAS</strong> sat around <strong><code>376 to 385 bp</code></strong> (<code>3.76%–3.85%</code>), alongside trailing 12-month leveraged loan defaults near <strong><code>3.0% to 4.5%</code></strong> [Source: ICE BofA / Fitch / J.P. Morgan]. Below, we track how that played out across <code>BKLN</code>, <code>SHY</code>, <code>JNK</code>, <code>HYG</code>, <code>IEF</code>, and <code>LQD</code> over 251 sessions (December 16, 2025 through December 15, 2026) [Source: Yahoo Finance].

---

## 1. Decomposing Corporate Credit Return: Rate Duration vs. Spread Carry

The total return of a corporate debt instrument over horizon $\Delta t$ separates cleanly into coupon carry, sovereign rate sensitivity, spread duration, and realized credit loss:

$$R_{\text{corp}} \approx (y_{\text{UST}} + \text{OAS}) \cdot \Delta t - D_{\text{rate}} \cdot \Delta y_{\text{UST}} - D_{\text{spread}} \cdot \Delta \text{OAS} - L_{\text{default}}$$

Here, $D_{\text{rate}}$ measures sensitivity to shifts in benchmark Treasury yields ($\Delta y_{\text{UST}}$), whereas $D_{\text{spread}}$ captures price sensitivity to credit spread widening ($\Delta \text{OAS}$). Because **Investment-Grade** (`LQD`) carries long effective rate duration (`~8+ years`) with a thin `95–99 bp` spread buffer, an upward move in Treasury yields overwhelms its spread carry. By contrast, **Senior Floating-Rate Loans** (`BKLN`) reset coupons periodically off short-term SOFR benchmarks, collapsing $D_{\text{rate}}$ toward zero while harvesting elevated short-end base rates plus loan spreads.

![Credit Cycle Transmission: Floating Loans vs High Yield vs IG Duration](/assets/img/posts/macro_credit_cycle_tr_202612_en.png)

Empirical performance over the 251 trading days from December 16, 2025 to December 15, 2026 confirms this structural hierarchy [Source: Yahoo Finance]:

| Fixed-Income ETF | Asset Class & Rate Profile | Start -> End Price | 1Y Total Return | Annualized Volatility | 1Y Max Drawdown | Daily Corr. vs. IEF |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **BKLN** | Invesco Senior Loan ETF (Floating) | <code>$19.73</code> -> <code>$20.50</code> | +3.93% | 3.13% | -3.07% | +0.03 |
| **SHY** | iShares 1-3 Year Treasury Bond ETF | <code>$80.04</code> -> <code>$81.50</code> | +1.82% | 1.49% | -0.91% | +0.87 |
| **JNK** | SPDR Bloomberg High Yield Bond ETF | <code>$90.90</code> -> <code>$91.04</code> | +0.16% | 3.98% | -3.27% | +0.54 |
| **HYG** | iShares iBoxx High Yield Corporate ETF | <code>$76.00</code> -> <code>$76.07</code> | +0.09% | 3.96% | -3.04% | +0.57 |
| **IEF** | iShares 7-10 Year Treasury Bond ETF | <code>$92.77</code> -> <code>$92.17</code> | -0.64% | 5.29% | -6.81% | +1.00 |
| **LQD** | iShares iBoxx Investment Grade Corp ETF | <code>$105.45</code> -> <code>$104.07</code> | -1.31% | 5.70% | -6.01% | +0.90 |

---

## 2. Excess Credit Performance & Drawdown Separation

Dividing each credit ETF by intermediate Treasuries (`IEF`) isolates pure credit-over-Treasury performance from parallel rate moves:

![Credit Excess Performance vs Duration-Matched Treasuries and Drawdown Paths](/assets/img/posts/macro_credit_spread_ratios_202612_en.png)

Three empirical insights emerge from the relative credit ratios and underwater drawdown paths:

1. **Zero-Duration Floating Carry Dominance** (`BKLN` `+3.93%`): `BKLN` outperformed every fixed-rate credit and Treasury proxy, delivering `+3.93%` total return with `3.13%` annualized volatility and a `-3.07%` drawdown. Crucially, its daily return correlation to `IEF` was **`+0.03`** (effectively uncorrelated to Treasury duration), lifting the `BKLN / IEF` excess ratio to **`104.60`** (`+4.60%`, range `95.53–107.85`).
2. **High-Yield Coupon Buffer** (`HYG` `+0.09%`, `JNK` `+0.16%`): Despite `IEF` declining `-0.64%` (`-6.81%` MDD), high-yield bonds preserved flat positive total returns (`+0.09%` and `+0.16%`) with less than half the drawdown of Treasuries (`-3.04%` and `-3.27%`), as `HYG / IEF` closed at `100.74` (`+0.74%`).
3. **IG Duration Trap** (`LQD` `-1.31%`, Corr. `+0.90`): Because `LQD` exhibits a **`+0.90`** daily correlation to `IEF` and tight `95–99 bp` OAS spreads, it suffered a `-1.31%` 1-year return (`-6.01%` MDD) and underperformed `IEF` (`LQD / IEF` closing at `99.34`, down `-0.66%`).

---

## 3. Macro Credit Positioning Takeaways

1. **Separate Rate Risk From Default Risk**: With IG OAS near `95–99 bp`, `LQD` (`+0.90` correlation to `IEF`) behaves primarily as a long-duration rate proxy rather than a pure credit diversifier.
2. **Respect Default-Rate Thresholds in Floating Loans**: While `BKLN` (`+3.93%`, `+0.03` correlation to `IEF`) thrives when short-term rates stay elevated, trailing leveraged loan default rates (`3.0%–4.5%`) mean senior secured loans remain vulnerable if corporate EBITDA coverage deteriorates sharply.
3. **Monitor High-Yield OAS Expansion** (`376–385 bp`): Stable spreads paired with shorter duration and elevated coupon carry cushioned `HYG` and `JNK` through 2026, yet any macro shock widening HY OAS toward `500+ bp` would hit spread duration ($D_{\text{spread}}$) directly.

---


## Related Internal Research

- [Global FX Liquidity, Dollar Regime Dynamics (DXY), and Cross-Asset Commodity Transmission](/macro%20intelligence/2026/12/26/global-fx-liquidity-dollar-regime-commodity-transmission.html)
- [Global Monetary Divergence, Yen Carry Dynamics, and Cross-Border Dollar Funding Liquidity](/macro%20intelligence/2027/01/01/global-monetary-divergence-yen-carry-dollar-liquidity.html)


<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
