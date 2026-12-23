---
layout: post
title: "Bear-Steepening, Positive ACM Term Premium, and Credit Spread Resilience: Fixed Income vs Equities"
date: "2026-12-05 19:15:57 +09:00"
status: RESERVED
platform: markets
category: Macro Intelligence
tags: ["Market Context 360", "Macro Intelligence", "Term Premium", "Yield Curve", "Credit Spreads", "HY OAS", "TLT", "HYG"]
slug: term-premium-bear-steepening-and-credit-spreads
verification_date: "2026-12-03"
sources: ["Board of Governors of the Federal Reserve System (federalreserve.gov)", "Federal Reserve Bank of New York — ACM Term Premium Model (newyorkfed.org)", "ICE BofA US High Yield Index Option-Adjusted Spread (BAMLH0A0HYM2)", "Yahoo Finance Daily Close & Adjusted Total Return Telemetry (2025-12-01 ~ 2026-12-02)"]
fact_check_sources: ["https://www.federalreserve.gov (Federal Funds Target Range & FOMC Policy)", "https://www.newyorkfed.org (ACM 10-Year Treasury Term Premium Data)", "https://finance.yahoo.com (^TNX, ^IRX, TLT, IEF, SHY, HYG, LQD, SPY Telemetry)"]
image: "/assets/images/posts/macro_term_premium_yield_curve_202612.png"
description: "As of early December 2026, U.S. fixed-income markets are operating in a structurally distinct regime from the post-GFC era: bear-steepening combined with..."
---

As of early December 2026, U.S. fixed-income markets are operating in a structurally distinct regime from the post-GFC era: **bear-steepening combined with a persistently positive term premium**. Heading into the December 9, 2026 FOMC meeting—where market pricing anticipates a 25 bps hike from the `3.75%–4.00%` target range to `4.00%–4.25%`—the benchmark 10-year U.S. Treasury yield (`^TNX`) has climbed back above the `5.00%` psychological threshold to `5.08%` (after peaking at `5.31%` on October 5, 2026). Yet despite a `+98 bps` surge in 10-year yields over the past 253 trading days, corporate high-yield credit spreads (`ICE BofA HY OAS`) remain compressed near `3.68%–3.77%` (`368–377 bps`), and the S&P 500 (`SPY`) delivered a `+9.78%` total return.

---

## 1. Decomposing the 2026 Yield Curve: Bear-Steepening & ACM Term Premium

A nominal Treasury yield $$y_t^{(n)}$$ of maturity $$n$$ can be decomposed into two distinct economic components: the expected path of future short-term policy rates and the **term premium** ($$\text{TP}_t^{(n)}$$) demanded by investors for bearing duration and inflation-volatility risk:

$$y_t^{(n)} = \frac{1}{n} \sum_{i=0}^{n-1} \mathbb{E}_t \left[ r_{t+i} \right] + \text{TP}_t^{(n)}$$

Using the New York Fed's Adrian-Crump-Moench (ACM) framework, the 10-year Treasury term premium has stabilized in a **positive `0.61%–0.68%` regime** in late 2026 (after fluctuating within `0.6%–0.9%` through autumn). Unlike the bull-steepening typically observed prior to recessions (where front-end yields fall faster than long-end yields), 2026 has been characterized by **bear-steepening**: long-end rates rising faster than short-end bills.

![U.S. Treasury Bear-Steepening: 10-Year (^TNX) vs 3-Month (^IRX) & Term Spread](/assets/images/posts/macro_term_premium_yield_curve_202612.png)

* **Front-End (`^IRX`, 13-Week T-Bill)**: Rose `+52 bps` from `3.69%` (2025-12-01) to `4.22%` (2026-12-02), anchored by persistent growth and hawkish FOMC expectations.
* **Long-End (`^TNX`, 10-Year Treasury)**: Surged `+98 bps` from `4.10%` to `5.08%`, touching a 12-month peak of `5.31%` on October 5, 2026.
* **Curve Slope (`10Y - 3M` & `10Y - 2Y`)**: The `10Y - 3M` spread widened from `+40 bps` to `+86 bps`, while the widely tracked `10Y - 2Y` spread sits positively sloped near `+0.19% to +0.21%` (`19–21 bps`).

---

## 2. Credit Spreads vs. Duration Risk: Why HYG Outperformed TLT

When long-end Treasury yields rise by nearly a full percentage point, the primary determinant of fixed-income total return is **modified duration** ($$D_{\text{mod}}$$) versus **carry and spread compression**:

$$\frac{\Delta P}{P} \approx -D_{\text{mod}} \cdot \Delta y + \frac{1}{2} C \cdot (\Delta y)^2$$

Because **ICE BofA US High Yield OAS** held tight at `3.68%–3.77%`, high-yield credit avoided the dual shock of rising risk-free rates and widening default premia. Over the 253-trading-day window (`2025-12-01` to `2026-12-02`), realized ex-dividend reinvested total returns across major fixed-income and equity benchmarks diverged sharply by duration exposure:

| Ticker | Asset Class / Segment | 1Y Total Return (Adj Close) | Max Drawdown (MDD) | Annualized Volatility | Primary Return Driver (2025–2026) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SPY** | U.S. Large-Cap Equities | **`+9.78%`** | `-11.46%` | `14.99%` | Earnings resilience absorbing `5%+` discount rates |
| **SHY** | 1–3 Year U.S. Treasury | **`+1.27%`** | `-0.91%` | `1.56%` | Minimal duration exposure + front-end coupon carry |
| **HYG** | U.S. High Yield Corporate | **`+0.15%`** | `-3.15%` | `3.96%` | Short effective duration + tight `368–377 bps` OAS carry |
| **IEF** | 7–10 Year U.S. Treasury | **`-3.02%`** | `-6.81%` | `5.31%` | Intermediate duration drag from `+98 bps` 10Y yield rise |
| **LQD** | Investment Grade Corporate | **`-3.08%`** | `-6.01%` | `5.78%` | Long-duration rate sensitivity outweighing IG spread |
| **TLT** | 20+ Year U.S. Treasury | **`-6.21%`** | `-12.47%` | `9.99%` | Severe long-duration mark-to-market drawdown |

![Duration Bleed vs Credit Resilience: 1-Year Total Return (Indexed = 100)](/assets/images/posts/macro_duration_vs_credit_202612.png)

Notice a counterintuitive empirical result: **long-duration sovereign bonds (`TLT`) suffered a deeper maximum drawdown (`-12.47%`) than the S&P 500 (`SPY`, `-11.46%`)** while delivering `-15.99%p` worse total return. Meanwhile, **IG Corporate (`LQD`, `-3.08%`)** tracked intermediate Treasuries (`IEF`, `-3.02%`) almost identically because investment-grade corporate indices carry substantial duration, whereas **High Yield (`HYG`, `+0.15%`)** preserved principal via shorter average maturity and higher coupon carry.

---

## 3. Macro Transmission & Institutional Risk Implications

1. **Positive Term Premium Eliminates Free Duration Hedging**: When the ACM term premium sits above `+0.60%` and the curve bear-steepens, long-duration Treasuries (`TLT`) behave as a source of portfolio volatility (`9.99%` annualized) rather than an automatic equity hedge.
2. **Credit Spreads as the True Recession Canary**: Tight `HY OAS` (`3.68%–3.77%`) alongside positive `10Y - 2Y` (`+19–21 bps`) and `10Y - 3M` (`+86 bps`) slopes signals that credit markets are not pricing imminent systemic default stress—explaining why equities (`SPY +9.78%`) absorbed `5.08%` 10-year yields.
3. **Asymmetry Monitoring Ahead of December 9 FOMC**: If policy tightening or growth deceleration begins pushing `HY OAS` materially above `450–500 bps`, corporate refinancing costs at `5%+` base Treasury yields would tighten financial conditions rapidly, shifting the regime from benign bear-steepening to credit-driven equity multiple compression.

---


## Related Internal Research

- [The 10-Year Treasury Yield and Equity Valuation: The Mechanical Transmission Channels to S&P 500 Multiples](/macro%20intelligence/2026/11/22/10-year-treasury-yield-and-equity-valuation-transmission.html)
- [Dollar Surge (DXY 104.84), Anchored Breakevens, and Real-Asset Compression: UUP vs GLD vs TIP vs EEM](/macro%20intelligence/2026/12/08/dollar-strength-gold-and-breakeven-inflation.html)


## References & Primary Sources
- [Board of Governors of the Federal Reserve System — Monetary Policy & Target Range](https://www.federalreserve.gov)
- [Federal Reserve Bank of New York — Treasury Term Premia (ACM Model)](https://www.newyorkfed.org)
- [Yahoo Finance — Daily Market & ETF Total Return Telemetry (`^TNX`, `^IRX`, `TLT`, `IEF`, `SHY`, `HYG`, `LQD`, `SPY`)](https://finance.yahoo.com)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>

