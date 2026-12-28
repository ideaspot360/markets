---
layout: post
title: "International Equity Factor Returns: Currency Translation Drag, Hedged vs. Unhedged Dispersion, and USD Beta Across SPY, EFA, HEFA, VGK, EWJ, and EEM"
date: 2027-01-18 09:47:23 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Factor Research", "International Equities", "FX Hedging", "EFA", "HEFA", "US Dollar", "UUP", "Currency Drag"]
author: "Market Context 360 Quantitative Research"
verification_date: "2026-12-28"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/EFA/"
  - "https://finance.yahoo.com/quote/HEFA/"
  - "https://finance.yahoo.com/quote/VGK/"
  - "https://finance.yahoo.com/quote/EWJ/"
  - "https://finance.yahoo.com/quote/EEM/"
  - "https://finance.yahoo.com/quote/UUP/"
description: "An empirical total-return decomposition of US versus developed ex-US, Europe, Japan, and emerging market equities, isolating the -9.46 percentage point FX drag between unhedged EFA and currency-hedged HEFA."
image: "/assets/img/posts/equities_intl_fx_hedged_vs_unhedged_curves.png"
---

Look only at unhedged US-dollar ticker returns over the past year (<code>2025-12-29</code> through <code>2026-12-24</code>), and the headline story sounds familiar: the S&amp;P 500 (<code>SPY</code>, <code>+8.81%</code>) beat developed ex-US equities (<code>EFA</code>, <code>+6.82%</code>), Europe (<code>VGK</code>, <code>+4.46%</code>), and emerging markets (<code>EEM</code>, <code>+6.50%</code>). Remove the foreign-exchange overlay, however, and that conclusion flips completely upside down.

Over the exact same 250 trading sessions, the currency-hedged developed ex-US counterpart (<code>HEFA</code>) compounded <strong><code>+16.28%</code></strong>—outperforming <code>SPY</code> by <strong><code>+7.47</code> percentage points</strong> and crushing its unhedged twin <code>EFA</code> by <strong><code>+9.46</code> percentage points</strong>, all while carrying lower annualized volatility (<code>14.63%</code> vs. <code>17.44%</code>) and a shallower maximum drawdown (<code>-9.52%</code> vs. <code>-11.64%</code>).

> Source: Yahoo Finance adjusted close total-return series for `SPY`, `EFA`, `HEFA`, `VGK`, `EWJ`, `EEM`, and `UUP` (`2025-12-29` to `2026-12-24`, `250` trading sessions).

---

## 1. Exact Currency Translation Decomposition

For a USD-based investor holding an international equity basket denominated in foreign currency <em>f</em>, total dollar return combines local-currency equity performance and spot exchange-rate movement multiplicatively:

$$1 + R_{\text{USD}} = \left(1 + R_{\text{local}}\right)\left(1 + R_{\text{FX}}\right)$$

Expanding the product separates the pure equity return, the standalone currency return, and their cross-term:

$$R_{\text{USD}} = R_{\text{local}} + R_{\text{FX}} + \left(R_{\text{local}} \cdot R_{\text{FX}}\right)$$

In practice, a currency-hedged ETF such as `HEFA` owns the same underlying MSCI EAFE basket as `EFA` while rolling one-month FX forward contracts to neutralize spot currency moves. Under covered interest rate parity, the forward hedge also embeds the **short-term interest-rate differential** between the United States and hedged foreign economies (typically a positive carry tailwind when US short rates exceed Eurozone, Japanese, or Swiss policy rates). Therefore, the realized spread:

$$\Delta_{\text{FX + Carry}} = R_{\text{EFA}} - R_{\text{HEFA}}$$

captures unhedged FX translation plus the inverse of the hedge carry and minor tracking/fee differences.

To quantify total-risk exposure to currency shocks across regions, we also estimate each ETF's daily regression beta against the US Dollar Index proxy (`UUP`):

$$\beta_{\text{UUP}, i} = \frac{\operatorname{Cov}\!\left(r_i, r_{\text{UUP}}\right)}{\operatorname{Var}\!\left(r_{\text{UUP}}\right)}$$

---

## 2. Regional Total Return Trajectories and the -9.46pp FX Drag

![Global equity regional total return trajectories and EFA minus HEFA spread versus UUP](/assets/img/posts/equities_intl_fx_hedged_vs_unhedged_curves.png)

In the lower panel above, the teal curve plots the cumulative spread between unhedged `EFA` and currency-hedged `HEFA` against the amber dashed `UUP` trajectory. The mirror-image symmetry is striking: as `UUP` marched `+10.01%` higher across the year, `EFA - HEFA` slid almost monotonically to **`-9.46` percentage points** (`daily correlation = -0.852`).

| ETF Ticker | Mandate / Region | Start → End Price | 1Y Price Return | 1Y Total Return | Ann. Volatility | Max Drawdown | Return / Vol | Calmar Ratio |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** | US Large-Cap (S&P 500) | <code>$687.85</code> → <code>$740.23</code> | `+7.62%` | `+8.81%` | `15.91%` | `-11.62%` | `0.55` | `0.76` |
| **EFA** | Developed ex-US (Unhedged) | <code>$96.28</code> → <code>$100.62</code> | `+4.51%` | `+6.82%` | `17.44%` | `-11.64%` | `0.39` | `0.59` |
| **HEFA** | Developed ex-US (FX-Hedged) | <code>$41.38</code> → <code>$47.13</code> | `+13.90%` | **`+16.28%`** | **`14.63%`** | **`-9.52%`** | **`1.11`** | **`1.71`** |
| **VGK** | Europe Equities (Unhedged) | <code>$83.67</code> → <code>$85.61</code> | `+2.32%` | `+4.46%` | `17.37%` | `-12.09%` | `0.26` | `0.37` |
| **EWJ** | Japan Equities (Unhedged) | <code>$81.09</code> → <code>$89.87</code> | `+10.83%` | `+11.88%` | `23.35%` | `-16.00%` | `0.51` | `0.74` |
| **EEM** | Emerging Markets (Unhedged) | <code>$54.66</code> → <code>$57.11</code> | `+4.48%` | `+6.50%` | `29.37%` | `-24.39%` | `0.22` | `0.27` |
| **UUP** | US Dollar Index Proxy | <code>$26.98</code> → <code>$29.68</code> | `+10.01%` | `+10.01%` | `6.38%` | `-3.50%` | `1.57` | `2.86` |

*Note: Start and end prices reflect unadjusted daily closes; 1Y Total Return, volatility, drawdown, and regression metrics use dividend-adjusted closes (`250` aligned sessions). The `EFA - HEFA` spread reflects cumulative arithmetic difference (`6.82% - 16.28% = -9.46 pp`).*

Three empirical conclusions stand out:

1. **Developed ex-US underlying fundamentals beat the S&P 500**: Neutralizing FX drag lifted developed ex-US total return from `+6.82%` (`EFA`) to **`+16.28%`** (`HEFA`)—more than doubling `SPY`'s Return-to-Volatility ratio (`1.11` vs. `0.55`) and Calmar ratio (`1.71` vs. `0.76`).
2. **Unhedged diversification paid a hidden volatility tax**: Holding `EFA` instead of `HEFA` did not just sacrifice `9.46` percentage points of total return; it *added* **`+2.81` percentage points** of annualized volatility (`17.44%` vs. `14.63%`) and deepened the worst drawdown by **`-2.12` percentage points** (`-11.64%` vs. `-9.52%`).
3. **Japan led unhedged markets while EM bore severe drawdown risk**: `EWJ` delivered `+11.88%` even without hedging, though at `23.35%` volatility. `EEM` surged past `+30%` mid-year before surrendering most of its gains—ending at `+6.50%` with a **`-24.39%`** maximum drawdown and the worst risk-adjusted ratio (`0.22`).

---

## 3. Cross-Regional Risk Profiles and US Dollar (UUP) Beta

![Cross-regional equity risk profile and daily regression beta versus UUP](/assets/img/posts/equities_intl_fx_risk_dollar_beta.png)

A common portfolio construction mistake is treating an unhedged international equity ETF as a pure regional stock allocation. In reality, unhedged foreign funds bundle **two distinct macro bets**: local corporate earnings and a short-USD currency position.

| ETF Ticker | Beta vs. SPY | Corr vs. SPY | Beta vs. UUP | Corr vs. UUP | Portfolio Factor Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **SPY** | `1.00` | `1.000` | `-0.61` | `-0.243` | Core US Equity Benchmark |
| **EFA** | `0.88` | `0.799` | **`-1.40`** | **`-0.513`** | Developed Equity + Short USD |
| **HEFA** | **`0.76`** | `0.824` | **`-0.60`** | **`-0.261`** | Pure Developed Equity (FX Neutralized) |
| **VGK** | `0.80` | `0.730` | **`-1.49`** | **`-0.546`** | Europe Equity + Heavy Short EUR/GBP/CHF |
| **EWJ** | `1.17` | `0.799` | `-1.31` | `-0.359` | High-Beta Japan Equity + Short JPY |
| **EEM** | **`1.50`** | `0.815` | `-1.30` | `-0.283` | Leveraged Global Beta + EM FX Risk |

Notice the razor-sharp difference between `EFA` and `HEFA` in the dollar sensitivity columns:

- **`EFA`** exhibits a daily `UUP` beta of **`-1.40`** (`correlation = -0.513`)—more than **double** the dollar sensitivity of `SPY` (`-0.61`). Every `+1%` daily rally in the US dollar coincided, on average, with a `-1.40%` drop in `EFA`.
- **`HEFA`** slashes that dollar beta right down to **`-0.60`** (`correlation = -0.261`)—virtually identical to `SPY` (`-0.61`). That remaining negative beta reflects global risk-off equity correlation (equities fall when safe-haven USD rises), not unhedged currency translation.
- **`VGK`** carried the highest dollar beta in the entire sample (**`-1.49`**, `correlation = -0.546`), which explains why European equities lagged at `+4.46%` in USD terms during a `+10.01%` dollar upswing.

---

## 4. Portfolio Allocation Takeaways

1. **Separate equity selection from your FX view**: Judging international equity valuations solely on unhedged USD performance conflates stock fundamentals with currency cycles. If you want pure ex-US valuation and dividend exposure without taking a leveraged short-USD bet, hedged structures (`HEFA`) isolate the equity sleeve cleanly (`β_UUP = -0.60` vs. `-1.40`).
2. **Remember that currency hedging is regime-dependent**: During this 1-year strong-dollar regime (`UUP +10.01%`), hedging produced a massive `+9.46 pp` tailwind and cut volatility by `2.81 pp`. In a sustained weak-dollar cycle, unhedged `EFA`, `VGK`, and `EEM` would flip into positive FX tailwinds. Splitting international exposure—or actively aligning hedge ratios with rate differentials and macro liquidity—prevents unintended all-or-nothing FX bets.
3. **Budget EM risk separately from developed ex-US**: With a `SPY` beta of **`1.50`**, `29.37%` annualized volatility, and a `-24.39%` drawdown, `EEM` behaved like a leveraged global cyclical factor rather than a defensive diversifier.

*Methodological caveat: One-year samples (`250` sessions) capture a single strong-dollar regime (`UUP +10.01%`). Past realized FX spreads, interest-rate carry differentials, and betas do not guarantee future performance.*

---

## Related Quantitative Research

- [Global FX Liquidity, Dollar Regime Shifts, and Cross-Asset Commodity Transmission](/macro%20intelligence/2026/12/26/global-fx-liquidity-dollar-regime-commodity-transmission.html)
- [US Equity Factor Dispersion: Quality, Value, Momentum, and Minimum Volatility Risk-Adjusted Payoffs](/equities%20&%20factor%20research/2027/01/09/us-equity-factor-dispersion-quality-value-momentum-minvol.html)
- [Equity Size, Weighting Concentration, and Rate Sensitivity: QQQ, SPY, RSP, and IWM Empirical Regimes](/equities%20&%20factor%20research/2027/01/15/equity-size-weighting-concentration-rate-sensitivity.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
