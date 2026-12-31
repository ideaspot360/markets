---
layout: post
title: "Hedged vs. Unhedged International Sovereign Bonds: Dollar Variance, Yield Shocks, and the BNDX Advantage"
date: 2027-01-31 17:24:18 +0900
category: "Macro Intelligence"
tags: ["Macro", "Sovereign Bonds", "FX Hedging", "BNDX", "IGOV", "BWX", "U.S. Dollar", "Treasuries", "Duration"]
author: "Market Context 360 Research"
verification_date: "2026-12-31"
fact_check_sources:
  - "https://finance.yahoo.com/quote/BNDX/"
  - "https://finance.yahoo.com/quote/IGOV/"
  - "https://finance.yahoo.com/quote/BWX/"
  - "https://finance.yahoo.com/quote/IEF/"
  - "https://finance.yahoo.com/quote/TLT/"
  - "https://finance.yahoo.com/quote/SGOV/"
description: "3-year comparison of hedged (BNDX) vs. unhedged (IGOV, BWX) international sovereign bonds and U.S. Treasuries (IEF, TLT, SGOV): dollar R², yield beta, and shocks."
image: "/assets/img/posts/macro_intl_bonds_tr_vol.png"
---

Allocating to unhedged foreign government bonds (`IGOV`, `BWX`) is rarely a pure duration bet. Over the three years ending `2026-12-29`, daily returns of the U.S. Dollar Index ETF (`UUP`) alone explained <strong><code>69.3%</code></strong> of the variance in `IGOV` and <strong><code>68.5%</code></strong> in `BWX`—compared with just <strong><code>6.8%</code></strong> in currency-hedged `BNDX`. That tenfold gap turned a bond allocation into a disguised short-dollar trade: as `UUP` rallied <strong><code>+19.59%</code></strong> and the 10-year U.S. Treasury yield climbed <strong><code>+121.4 bp</code></strong> (`3.85%` → `5.06%`), `IGOV` lost <strong><code>-4.80%</code></strong> and `BWX` lost <strong><code>-5.06%</code></strong>, while hedged `BNDX` gained <strong><code>+5.75%</code></strong>—a <strong><code>10.55pp</code></strong> hedging spread over `IGOV` (`10.81pp` over `BWX`).

More striking for fixed-income allocators, `BNDX` also outperformed intermediate U.S. Treasuries (`IEF`: `+4.93%` 3Y, `-2.29%` 1Y) across both horizons (`+5.75%` 3Y, `-0.59%` 1Y) while cutting annualized volatility by <strong><code>34.6%</code></strong> (`3.87%` vs. `5.92%`) and maximum drawdown by more than half (`-3.22%` vs. `-6.89%`). Meanwhile, T-bills (`SGOV`) led the entire complex at <strong><code>+13.84%</code></strong> (Sharpe <strong><code>+1.62</code></strong>).

> Source: Dividend-adjusted daily total returns from `yfinance` spanning `2023-12-28` to `2026-12-29` (`753` trading days, `752` return observations; trailing 1-year window `2025-12-26` to `2026-12-29`, `252` returns). Sharpe ratios use a `4.0%` annual risk-free hurdle. Univariate OLS regressions estimate daily dollar beta (`β_UUP`), variance share (`R²`), and Treasury yield sensitivity per `+10 bp` daily move in `^TNX`.

---

## 1. Return, Volatility, and Drawdown Decomposition

![Hedged vs. Unhedged International Sovereign Bonds vs. U.S. Treasuries — 3Y Cumulative Total Return and 60D Volatility](/assets/img/posts/macro_intl_bonds_tr_vol.png)

In the lower panel, the structural divide is unmistakable. Throughout the entire sample, `IGOV`'s 60-day rolling annualized volatility tracked well above intermediate U.S. Treasuries and more than double currency-hedged `BNDX` (full-sample annualized volatility: `8.57%` for `IGOV`, `5.92%` for `IEF`, `3.87%` for `BNDX`, and `12.18%` for `TLT`).

| Ticker (Mandate) | 3Y Total Return | 1Y Total Return | CAGR | Ann. Vol | Sharpe (`rf=4%`) | Max Drawdown | `r(UUP)` | `r(SPY)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SGOV** (US 0–3M T-Bill) | <strong><code>+13.84%</code></strong> | <strong><code>+3.77%</code></strong> | `+4.44%` | `0.21%` | <strong><code>+1.62</code></strong> | `-0.01%` | `+0.04` | `-0.02` |
| **BNDX** (Intl USD-Hedged) | <strong><code>+5.75%</code></strong> | `-0.59%` | `+1.89%` | <strong><code>3.87%</code></strong> | `-0.53` | <strong><code>-3.22%</code></strong> | `-0.26` | `+0.10` |
| **IEF** (US 7–10Y Tsy) | `+4.93%` | `-2.29%` | `+1.63%` | `5.92%` | `-0.37` | `-6.89%` | `-0.38` | `+0.01` |
| **IGOV** (Intl Unhedged) | `-4.80%` | `-7.44%` | `-1.63%` | `8.57%` | `-0.62` | `-10.65%` | `-0.83` | `+0.14` |
| **BWX** (Intl Unhedged) | `-5.06%` | `-6.51%` | `-1.72%` | `8.15%` | `-0.66` | `-10.22%` | `-0.83` | `+0.09` |
| **TLT** (US 20Y+ Tsy) | `-9.29%` | `-5.13%` | `-3.21%` | `12.18%` | `-0.54` | `-16.59%` | `-0.29` | `+0.08` |

*Note: Over the same 3-year window, `UUP` returned `+19.59%` (trailing 1Y: `+10.94%`), `SPY` returned `+60.03%` (trailing 1Y: `+7.84%`), and the 10-year Treasury yield (`^TNX`) moved from `3.85%` to `5.06%` (`+121.4 bp`; trailing 1Y start: `4.14%`). All fixed-income funds except `SGOV` posted negative Sharpe ratios versus the `4.0%` hurdle during this rising-rate, strong-dollar regime.*

Three mechanical results stand out:

1. <strong>Currency hedging eliminated 90% of dollar variance</strong>: Moving from unhedged `IGOV` (`R² = 69.3%`) to hedged `BNDX` (`R² = 6.8%`) collapsed daily dollar variance share by `62.5 percentage points` (`90.2%` relative reduction), lowering realized volatility from `8.57%` to `3.87%` and shrinking the trailing 1-year loss from `-7.44%` to `-0.59%`.
2. <strong>Why <code>BNDX</code> beat <code>IEF</code> in a rising-yield cycle</strong>: `BNDX`'s empirical sensitivity to U.S. 10-year yield moves (`-0.35%` per `+10 bp` `^TNX`) was **half** that of `IEF` (`-0.69%`) and nearly one-quarter that of `TLT` (`-1.32%`). Diversified foreign central-bank cycles partially decoupled non-U.S. sovereign yields from the U.S. belly shock, while currency hedging preserved U.S. short-rate carry via forward points.
3. <strong>Unhedged sovereigns carried equity-like drawdown pain without equity returns</strong>: Both `IGOV` (`-10.65%` MDD) and `BWX` (`-10.22%` MDD) suffered deeper drawdowns than `IEF` (`-6.89%`) while delivering negative total returns over both 1-year and 3-year horizons.

---

## 2. Factor Decomposition and Shock-Day Stress Matrix

To separate **currency shocks**, **rate shocks**, and **equity risk-off shocks**, we average each bond ETF's daily return across the 10 worst macro stress sessions in the 3-year sample: top-10 `UUP` surge days (avg `+1.15%`), top-10 `^TNX` yield jumps (avg `+15.2 bp`), and worst-10 `SPY` equity selloffs (avg `-3.74%`).

![International Sovereign Bonds: FX Shock Exposure vs. U.S. Duration Hedging](/assets/img/posts/macro_intl_bonds_shocks_fx_r2.png)

| Ticker | `β_UUP` (Daily) | `R²` vs. `UUP` | `β_TNX` (per `+10 bp`) | Top-10 `UUP` Days (`+1.15%`) | Top-10 `^TNX` Days (`+15.2 bp`) | Worst-10 `SPY` Days (`-3.74%`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **BNDX** | `-0.15` | <strong><code>6.8%</code></strong> | <strong><code>-0.35%</code></strong> | `-0.19%` | `-0.48%` | `+0.17%` |
| **IGOV** | <strong><code>-1.07</code></strong> | <strong><code>69.3%</code></strong> | `-0.66%` | <strong><code>-1.31%</code></strong> | `-1.06%` | `+0.31%` |
| **BWX** | `-1.02` | `68.5%` | `-0.65%` | `-1.18%` | `-1.18%` | <strong><code>+0.35%</code></strong> |
| **IEF** | `-0.34` | `14.8%` | `-0.69%` | `-0.44%` | `-0.99%` | `+0.29%` |
| **TLT** | `-0.53` | `8.3%` | <strong><code>-1.32%</code></strong> | `-0.81%` | <strong><code>-1.79%</code></strong> | `+0.29%` |
| **SGOV** | `0.00` | `0.2%` | `0.00%` | <strong><code>+0.02%</code></strong> | <strong><code>+0.02%</code></strong> | `+0.02%` |

Three cross-asset transmission mechanisms emerge cleanly:

1. <strong>Unhedged sovereigns have a near-unit negative dollar beta</strong>: `IGOV` (`β_UUP = -1.07`) and `BWX` (`β_UUP = -1.02`) effectively mirror the U.S. dollar one-for-one. On top-10 dollar-rally days (`+1.15%`), `IGOV` dropped `-1.31%`—even worse than long-duration `TLT` (`-0.81%`)—proving FX risk dominates duration during dollar squeezes.
2. <strong>Why <code>IGOV</code> and <code>BWX</code> still dipped on U.S. yield spikes</strong>: On `+15.2 bp` `^TNX` jump days, `IGOV` fell `-1.06%` and `BWX` fell `-1.18%`, worse than `IEF` (`-0.99%`). Because higher U.S. yields widen rate differentials and push the dollar higher simultaneously, unhedged foreign bonds suffer a **double hit**—global yield repricing plus currency translation loss.
3. <strong>Classic equity risk-off hedging remained intact across sovereigns</strong>: On the 10 worst `SPY` sessions (`-3.74%`), every sovereign ETF delivered positive ballast: `BWX` (`+0.35%`), `IGOV` (`+0.31%`), `IEF` (`+0.29%`), `TLT` (`+0.29%`), and `BNDX` (`+0.17%`), with near-zero full-sample equity correlations (`+0.01` to `+0.14`).

---

## 3. Institutional Portfolio Construction Takeaways

- **Treat unhedged foreign bonds (`IGOV`, `BWX`) as an active FX call, not core ballast**: With nearly `70%` of daily variance driven by `UUP`, unhedged international Treasuries belong in portfolios only when an allocator deliberately seeks short-dollar exposure—not as a low-volatility stabilizer. Conversely, in a sustained U.S. dollar depreciation regime, that same near-unit negative beta would allow `IGOV` and `BWX` to meaningfully outperform currency-hedged `BNDX`.
- **Use currency-hedged global debt (`BNDX`) for genuine yield-curve diversification**: Hedging back to USD cuts U.S. 10-year yield sensitivity in half versus `IEF` (`-0.35%` vs. `-0.69%` per `+10 bp`) and removes nine-tenths of dollar-driven variance while retaining positive risk-off convexity.
- **Anchor rising-rate regimes with T-bills (`SGOV`) rather than fighting carry**: Until term premia stabilize or growth slows enough to invert rate pressure downward, `SGOV` (`+13.84%` 3Y, `0.21%` volatility, `-0.01%` drawdown) remains the unmatched hurdle that longer-duration sovereign exposures must clear.

---

## Related Research

- [Gold, Silver, Miners & Broad Commodities: The Dollar-Shock Divide, Miner Leverage, and Real-Asset Reversal](/macro%20intelligence/2027/01/28/gold-silver-miners-broad-commodities-macro-shocks.html)
- [TIPS vs. Nominal Treasuries: Real-Rate Duration Drag, the Breakeven Cushion, and Yield-Shock Hedges](/macro%20intelligence/2027/01/25/tips-vs-nominal-treasuries-duration-breakeven-cushion.html)
- [Global Equity Regional Leadership: Dollar Beta, Diversification Illusions, and the 2026 Japan Rotation](/equities%20&%20factor%20research/2027/01/30/global-equity-regional-leadership-dollar-beta.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
