---
layout: post
title: "G6 Currency ETFs: Dollar Carry Dominance, Rate-Differential Drag, and the Safe-Haven Divide"
date: 2027-02-03 10:18:42 +0900
category: "Macro Intelligence"
tags: ["Macro", "FX", "Currencies", "UUP", "FXY", "FXF", "FXE", "FXB", "FXA", "Safe Haven", "Carry"]
author: "Market Context 360 Research"
verification_date: "2027-01-01"
fact_check_sources:
  - "https://finance.yahoo.com/quote/UUP/"
  - "https://finance.yahoo.com/quote/FXF/"
  - "https://finance.yahoo.com/quote/FXB/"
  - "https://finance.yahoo.com/quote/FXE/"
  - "https://finance.yahoo.com/quote/FXA/"
  - "https://finance.yahoo.com/quote/FXY/"
description: "3-year comparison of UUP, FXF, FXB, FXE, FXA, and FXY: total returns, yield betas, and safe-haven performance during SPY selloffs and 10Y yield spikes."
image: "/assets/img/posts/macro_g6_fx_tr_dispersion.png"
---

Over the three years ending `2026-12-30`, developed-market foreign exchange behaved like a **two-speed macro regime**—rewarding dollar carry across the full cycle while splitting sharply on acute equity-stress days. As the U.S. 10-year Treasury yield (`^TNX`) climbed <strong><code>+120.6 bp</code></strong> (`3.85%` → `5.06%`), the U.S. Dollar Index ETF (`UUP`) returned <strong><code>+19.75%</code></strong> (trailing 1Y: <strong><code>+11.05%</code></strong>), while the Japanese yen ETF (`FXY`) lost <strong><code>-14.08%</code></strong>—a <strong><code>33.83pp</code></strong> currency chasm. Only the British pound (`FXB`: <strong><code>+7.73%</code></strong>) joined the dollar in positive three-year territory, and even `FXB` slipped `-4.01%` over the trailing year.

Yet on the **10 worst `SPY` equity selloff days** (avg `-3.74%`), the ranking inverted completely: `FXY` (<strong><code>+0.79%</code></strong>, `r_SPY = -0.13`) and the Swiss franc (`FXF`: <strong><code>+0.62%</code></strong>, `r_SPY = -0.11`) led as true equity hedges, while pro-cyclical `FXA` (`-0.98%`) and `FXB` (`-0.22%`)—and even `UUP` (`-0.14%`)—finished negative.

> Source: Dividend-adjusted daily total returns from `yfinance` spanning `2023-12-28` to `2026-12-30` (`754` trading days, `753` daily return observations; trailing 1-year window `2025-12-29` to `2026-12-30`, `252` returns). Univariate OLS regressions estimate daily sensitivity to `UUP` (`β_UUP`) and per `+10 bp` daily move in `^TNX` (`β_TNX`). Over the full sample, `SPY` returned `+58.58%` and `GLD` returned `+68.29%`.

---

## 1. Three-Year Carry, Volatility, and Drawdown Spectrum

![Developed-Market G6 Currency ETFs: Carry, Dollar Dominance, and Safe-Haven Divergence](/assets/img/posts/macro_g6_fx_tr_dispersion.png)

In the right panel, the trailing 1-year regime was unambiguous: **all five non-USD G6 currencies posted negative trailing 1-year total returns** (`-1.94%` to `-9.73%`), while `UUP` rallied `+11.05%` on widening U.S. rate differentials and short-rate carry.

| Ticker (Currency) | 3Y Total Return | 1Y Total Return | CAGR | Ann. Vol | `CAGR / Vol` | Max Drawdown | `r(SPY)` | `r(GLD)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **UUP** (US Dollar) | <strong><code>+19.75%</code></strong> | <strong><code>+11.05%</code></strong> | <strong><code>+6.22%</code></strong> | `6.63%` | <strong><code>+0.94</code></strong> | `-10.05%` | `-0.06` | `-0.40` |
| **FXB** (British Pound) | `+7.73%` | `-4.01%` | `+2.52%` | <strong><code>6.62%</code></strong> | `+0.38` | <strong><code>-8.44%</code></strong> | `+0.21` | `+0.39` |
| **FXE** (Euro) | `-0.42%` | `-9.20%` | `-0.14%` | `6.68%` | `-0.02` | `-11.25%` | `+0.05` | `+0.39` |
| **FXA** (Aussie Dollar) | `-1.25%` | `-1.94%` | `-0.42%` | `8.79%` | `-0.05` | `-13.02%` | <strong><code>+0.48</code></strong> | <strong><code>+0.47</code></strong> |
| **FXF** (Swiss Franc) | `-4.06%` | `-9.73%` | `-1.38%` | `8.14%` | `-0.17` | `-13.12%` | `-0.11` | `+0.37` |
| **FXY** (Japanese Yen) | <strong><code>-14.08%</code></strong> | `-3.57%` | `-4.95%` | `9.64%` | <strong><code>-0.51</code></strong> | `-14.91%` | <strong><code>-0.13</code></strong> | `+0.25` |

*Note: `CAGR / Vol` reports raw return-to-volatility efficiency (without subtracting a USD risk-free rate) because currency ETFs embed local short-rate carry directly into total return.*

Three structural takeaways emerge from the return-risk table:

1. <strong>Carry dominated spot hedging over multi-year horizons</strong>: `UUP` generated `+6.22%` annualized with just `6.63%` volatility (`CAGR / Vol = +0.94`), outperforming the best-performing non-USD peer (`FXB`: `+2.52%`) by `3.70pp/year` and the lowest-yielding safe haven (`FXY`: `-4.95%`) by `11.17pp/year`.
2. <strong>The Swiss franc and yen offered negative carry with higher volatility than the dollar</strong>: Both `FXF` (`8.14%` vol, `-13.12%` MDD) and `FXY` (`9.64%` vol, `-14.91%` MDD) carried heavier realized volatility and deeper drawdowns than `UUP` (`6.63%` vol, `-10.05%` MDD) while bleeding total return.
3. <strong>Every non-USD G6 currency co-moved positively with gold</strong>: While `UUP` exhibited a `-0.40` daily correlation with `GLD`, all five foreign currencies posted positive `GLD` correlations (`+0.25` for `FXY` to `+0.47` for `FXA`), consistent with gold acting heavily as an anti-dollar asset even in a 3-year window where both `SPY` (`+58.58%`) and `GLD` (`+68.29%`) rallied strongly.

---

## 2. Stress Test: Equity Risk-Off Ballast vs. Rate-Differential Shocks

To distinguish **equity selloffs**, **U.S. yield jumps**, and **dollar surges**, we measure mean daily returns across the 10 worst `SPY` sessions (`-3.74%`), the 10 largest `^TNX` jumps (`+15.2 bp`), and the 10 strongest `UUP` rallies (`+1.15%`).

![G6 Currency Micro-Macro Test: Equity Risk-Off Ballast vs. Rate-Differential Shocks](/assets/img/posts/macro_g6_fx_shocks_corr.png)

| Ticker | `r(UUP)` | `β_UUP` | `β_TNX` (per `+10 bp`) | Worst-10 `SPY` (`-3.74%`) | Top-10 `^TNX` (`+15.2 bp`) | Top-10 `UUP` (`+1.15%`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **UUP** | `+1.00` | `+1.00` | <strong><code>+0.30%</code></strong> | `-0.14%` | <strong><code>+0.69%</code></strong> | <strong><code>+1.15%</code></strong> |
| **FXF** | `-0.82` | <strong><code>-1.00</code></strong> | `-0.40%` | `+0.62%` | `-0.77%` | `-1.12%` |
| **FXB** | `-0.82` | `-0.82` | `-0.25%` | `-0.22%` | `-0.59%` | `-0.98%` |
| **FXE** | <strong><code>-0.94</code></strong> | `-0.95` | `-0.26%` | `+0.15%` | `-0.60%` | `-1.16%` |
| **FXA** | `-0.66` | `-0.88` | `-0.20%` | <strong><code>-0.98%</code></strong> | `-0.62%` | <strong><code>-1.44%</code></strong> |
| **FXY** | `-0.68` | `-0.98` | <strong><code>-0.55%</code></strong> | <strong><code>+0.79%</code></strong> | <strong><code>-0.92%</code></strong> | `-0.96%` |

Three macro transmission channels stand out cleanly:

1. <strong>Only <code>FXY</code> and <code>FXF</code> functioned as true equity risk-off ballasts</strong>: On `-3.74%` `SPY` days, `FXY` gained `+0.79%` and `FXF` gained `+0.62%`—reflecting carry-trade unwinding and funding-currency short covering when global volatility spikes (while `FXE` eked out only `+0.15%` alongside a slightly positive full-sample equity correlation of `+0.05`). By contrast, commodity-linked `FXA` fell `-0.98%` (`r_SPY = +0.48`), behaving like a cyclical risk asset.
2. <strong>U.S. yield spikes crushed the yen more than any peer</strong>: `FXY` posted the steepest negative sensitivity to `^TNX` (`-0.55%` per `+10 bp`), dropping `-0.92%` on `+15.2 bp` yield-jump sessions—more than double the rate sensitivity of `FXA` (`-0.20%`) and `FXB` (`-0.25%`). Meanwhile, `UUP` was the **only** G6 currency to rise (`+0.69%`) on rate shocks.
3. <strong>Dollar surges swept all five foreign currencies uniformly downward</strong>: Across `+1.15%` `UUP` days, all five non-USD ETFs fell `-0.96%` to `-1.44%`. `FXE` exhibited the tightest inverse mirror to `UUP` (`r = -0.94`, `β_UUP = -0.95`)—largely because the euro carries a `57.6%` weight inside the ICE U.S. Dollar Index (`DXY`) tracked by `UUP`—while `FXA` (outside the `DXY` basket) still absorbed the deepest tail hit (`-1.44%`) via cyclical risk beta.

---

## 3. Portfolio Allocation Takeaways

- <strong>Separate <em>carry hedging</em> (<code>UUP</code>) from <em>equity-crash hedging</em> (<code>FXY</code>/<code>FXF</code>)</strong>: `UUP` excelled during rising yields and multi-year carry accumulation (`+19.75%` 3Y, `+0.69%` on `^TNX` spikes), yet slipped `-0.14%` on worst-10 equity selloffs. Conversely, `FXY` and `FXF` cushioned equity shocks (`+0.79%`, `+0.62%`) but carried steep negative carry drag when yields rose.
- **Avoid funding-currency drift without a catalyst**: Holding `FXY` passively while `^TNX` rose `+120.6 bp` cost `-14.08%` over three years (`-4.95%` annualized). Funding currencies belong in portfolios as **tactical tail hedges or rate-reversal trades**, not unmonitored static allocations.
- **Treat `FXA` as a high-beta risk proxy, not a diversifier**: With a `+0.48` correlation to `SPY`, `-0.98%` drop on equity selloffs, and `-1.44%` loss on dollar surges, `FXA` amplifies portfolio risk-on/risk-off swings rather than offsetting them.

---

## Related Research

- [Hedged vs. Unhedged International Sovereign Bonds: Dollar Variance, Yield Shocks, and the BNDX Advantage](/macro%20intelligence/2027/01/31/hedged-vs-unhedged-international-sovereign-bonds-fx-beta.html)
- [Gold, Silver, Miners & Broad Commodities: The Dollar-Shock Divide, Miner Leverage, and Real-Asset Reversal](/macro%20intelligence/2027/01/28/gold-silver-miners-broad-commodities-macro-shocks.html)
- [TIPS vs. Nominal Treasuries: Real-Rate Duration Drag, the Breakeven Cushion, and Yield-Shock Hedges](/macro%20intelligence/2027/01/25/tips-vs-nominal-treasuries-duration-breakeven-cushion.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
