---
layout: post
title: "The U.S. Equity 2×2 Style Box: Large Value's 22% Rotation, Small-Cap Rate Drag, and the Myth of Long-Duration Growth"
date: 2027-01-27 17:26:43 +0900
category: "Equities & Factor Research"
tags: ["equities", "factor", "growth", "value", "IWF", "IWD", "IWO", "IWN", "RSP", "duration"]
author: "Market Context 360 Research"
verification_date: "2026-12-29"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SPY/"
  - "https://finance.yahoo.com/quote/RSP/"
  - "https://finance.yahoo.com/quote/IWF/"
  - "https://finance.yahoo.com/quote/IWD/"
  - "https://finance.yahoo.com/quote/IWO/"
  - "https://finance.yahoo.com/quote/IWN/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/%5ETNX/"
description: "An empirical 3-year factor study of the U.S. 2×2 style box (IWF, IWD, IWO, IWN) versus SPY, RSP, and QQQ revealing why Large Value beat Large Growth by 11.21pp and why Small Value—not mega-cap Growth—bore the steepest yield-spike drag."
image: "/assets/img/posts/eq_style_box_growth_value_ratios.png"
---

Textbook equity-factor lore states that **Growth stocks behave like long-duration bonds** (hurt most when Treasury yields rise), while **Value stocks act as short-duration rate hedges**. Yet across the three-year span from December 28, 2023 through December 28, 2026 (`752` trading days; `^TNX` rising from `3.85%` to `5.04%`), both halves of that rule broke down in live market data.

Over the full window, <strong>Large-Cap Value (<code>IWD</code>) outperformed Large-Cap Growth (<code>IWF</code>) by <code>+11.21pp</code></strong> (`+62.77%` vs. `+51.56%`, Sharpe `1.04` vs. `0.51`), powered by a violent trailing 12-month rotation (`+22.30%` vs. `-4.90%`). Simultaneously, on the ten largest daily 10-year yield spikes (average `+15.2bp`), <strong>Large-Cap Growth (<code>IWF</code>, <code>+1.27%</code>) and Nasdaq-100 (<code>QQQ</code>, <code>+1.24%</code>) posted the strongest gains</strong>, whereas <strong>Small-Cap Value (<code>IWN</code>, <code>-0.12%</code>) was the only sleeve to finish negative</strong>.

> Source: Dividend-adjusted daily total-return closes for seven U.S. equity ETFs and the CBOE 10-year Treasury yield (`^TNX`) pulled from Yahoo Finance (`yfinance`) covering `2023-12-28` through `2026-12-28` (`752` trading days; `751` daily returns). Trailing 1-year window spans `2025-12-26` through `2026-12-28` (`252` return days). Sharpe ratios use a `4.0%` annual risk-free reference rate.

---

## 1. Separating Market Beta from Residual Yield Sensitivity

When Treasury yields jump during a resilient-growth or term-premium repricing episode, raw correlations between equity returns and `Δ10Y` can blend two distinct forces: broad risk-on equity flow and factor-specific discount-rate sensitivity. To isolate pure rate exposure after stripping out market direction, we estimate a two-factor daily OLS regression:

$$r_{i,t}(\%) = \alpha_i + \beta_{\text{SPY},i} \cdot r_{\text{SPY},t}(\%) + \beta_{10\text{bp},i}^{\text{ex-SPY}} \cdot \frac{\Delta y_{10\text{Y},t}(\text{bp})}{10} + \varepsilon_{i,t}$$

- **Residual Rate Beta** (`β_10bp ex-SPY`): Measures the expected daily return of style sleeve `i` (in `%`) per `+10bp` rise in the 10-year Treasury yield, **holding `SPY` constant**. A positive value implies relative outperformance when yields jump; a negative value indicates balance-sheet or duration drag.
- **Relative Style Ratio**: Tracks cumulative compounding of Growth over Value within the same capitalization tier (`IWF / IWD` for large-caps, `IWO / IWN` for small-caps) and cap-weight over equal-weight (`SPY / RSP`):

$$\text{Relative Ratio}_t = \prod_{s=1}^{t} \frac{1 + r_{\text{Growth},s}}{1 + r_{\text{Value},s}} - 1$$

---

## 2. Three-Year 2×2 Style Box Performance & Factor Spreads

![U.S. Equity 2×2 Style Box: Growth vs. Value Across Market Caps](/assets/img/posts/eq_style_box_growth_value_ratios.png)

Looking across all seven sleeves, market capitalization and balance-sheet quality mattered just as much as the Growth/Value label:

| Ticker (Style Sleeve) | 3Y Total Return | 3Y CAGR | 3Y Ann. Vol | 3Y Sharpe | 3Y MDD | 1Y Total Return | 1F β (SPY) | <strong>β_10bp (ex-SPY)</strong> | Corr. (Δ10Y) | TTM Div. Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPY** (S&P 500) | `+60.53%` | `+17.21%` | `16.21%` | `0.82` | `-18.76%` | `+8.17%` | `1.00` | `0.000%` | `+0.04` | `1.07%` |
| **RSP** (Equal-Wt S&P) | `+44.26%` | `+13.08%` | `14.07%` | `0.65` | `-17.81%` | `+14.12%` | `0.74` | `-0.234%` | `-0.11` | `1.48%` |
| **IWF** (Large Growth) | `+51.56%` | `+14.97%` | `21.57%` | `0.51` | `-23.36%` | <strong><code>-4.90%</code></strong> | `1.27` | <strong><code>+0.122%</code></strong> | `+0.08` | `0.40%` |
| **IWD** (Large Value) | <strong><code>+62.77%</code></strong> | `+17.76%` | <strong><code>13.24%</code></strong> | <strong><code>1.04</code></strong> | <strong><code>-15.71%</code></strong> | <strong><code>+22.30%</code></strong> | <strong><code>0.69</code></strong> | `-0.168%` | `-0.07` | `1.47%` |
| **IWO** (Small Growth) | `+37.59%` | `+11.30%` | `23.24%` | `0.31` | `-28.57%` | `+4.41%` | `1.21` | `-0.273%` | `-0.07` | `0.44%` |
| **IWN** (Small Value) | `+33.32%` | `+10.13%` | `19.68%` | `0.31` | `-26.71%` | `+9.53%` | `0.91` | <strong><code>-0.358%</code></strong> | `-0.12` | <strong><code>1.70%</code></strong> |
| **QQQ** (Nasdaq-100) | <strong><code>+67.69%</code></strong> | `+18.94%` | `22.19%` | `0.67` | `-22.77%` | `+9.33%` | `1.30` | `+0.118%` | `+0.08` | `0.51%` |

*Table notes: All seven ETFs recorded `4` quarterly cash distributions over the trailing 12 months. Unadjusted start-to-end reference prices: `SPY` <code>$476.69</code> to <code>$738.58</code>, `RSP` <code>$158.41</code> to <code>$217.72</code>, `IWF` <code>$76.05</code> to <code>$113.78</code>, `IWD` <code>$165.70</code> to <code>$255.89</code>, `IWO` <code>$256.28</code> to <code>$346.20</code>, `IWN` <code>$157.72</code> to <code>$199.44</code>, and `QQQ` <code>$411.30</code> to <code>$678.67</code>. Single-factor raw `β_10bp` (without controlling for `SPY`) aligns in sign across every style sleeve: `SPY` `+0.072%`, `RSP` `-0.179%`, `IWF` `+0.213%`, `IWD` `-0.118%`, `IWO` `-0.186%`, `IWN` `-0.292%`, and `QQQ` `+0.212%`.*

Pairwise cumulative relative ratios confirm how sharply factor leadership split across market-cap tiers:

- <strong>Large-Cap Growth vs. Value (<code>IWF / IWD</code>)</strong>: Peaked well above `+20%` in late 2025 before reversing sharply through 2026, ending the 3-year window at <strong><code>-6.89%</code></strong> (`-11.21pp` arithmetic difference) and <strong><code>-22.24%</code></strong> over the trailing 12 months alone. Daily `IWF − IWD` excess returns correlated **positively** (`+0.17`) with `Δ10Y`.
- <strong>Small-Cap Growth vs. Value (<code>IWO / IWN</code>)</strong>: Ended modestly positive over three years (<strong><code>+3.20%</code></strong> relative; `+4.27pp` difference), yet also rotated toward Value in the trailing year (<strong><code>-4.67%</code></strong>).
- <strong>Cap-Weight vs. Equal-Weight (<code>SPY / RSP</code>)</strong>: Still finished <strong><code>+11.28%</code></strong> ahead over three years (`+16.27pp` difference), though trailing 1-year breadth reversed <strong><code>-5.22%</code></strong> in favor of `RSP` (`+14.12%` vs. `+8.17%`), with the highest positive daily correlation to `Δ10Y` (`+0.25`).

---

## 3. Dual-Shock Anatomy: Why Small-Caps—Not Mega-Cap Growth—Bled on Rate Spikes

![Style Rotation and Interest-Rate Sensitivity Across Size and Factor](/assets/img/posts/eq_style_box_rotation_rate_beta.png)

Testing all seven sleeves on both the **10 largest daily `^TNX` spikes** (average `+15.2bp`) and the **10 worst daily `SPY` selloffs** (average `-3.74%`) exposes the modern capital-structure divide:

| Ticker | Avg. Return: Top 10 `^TNX` Spikes (+15.2bp) | Avg. Return: Worst 10 `SPY` Days (-3.74%) | Raw β per +10bp | Residual β per +10bp (ex-SPY) |
| :--- | :---: | :---: | :---: | :---: |
| **SPY** | `+0.96%` | `-3.74%` | `+0.072%` | `0.000%` |
| **RSP** | `+0.32%` | `-3.04%` | `-0.179%` | `-0.234%` |
| **IWF** | <strong><code>+1.27%</code></strong> | <strong><code>-4.52%</code></strong> | `+0.213%` | <strong><code>+0.122%</code></strong> |
| **IWD** | `+0.36%` | <strong><code>-2.86%</code></strong> | `-0.118%` | `-0.168%` |
| **IWO** | `+0.11%` | `-4.03%` | `-0.186%` | `-0.273%` |
| **IWN** | <strong><code>-0.12%</code></strong> | `-3.66%` | `-0.292%` | <strong><code>-0.358%</code></strong> |
| **QQQ** | `+1.24%` | `-4.51%` | `+0.212%` | `+0.118%` |

Three institutional takeaways follow directly from the data:

1. <strong>Net-cash mega-cap Growth flipped into a positive-rate-beta sleeve</strong>: In the 2023–2026 regime, `IWF` (`β_10bp ex-SPY = +0.122%`) and `QQQ` (`+0.118%`) tended to *outperform* when daily Treasury yields jumped, reflecting net-cash balance sheets, floating-rate interest income, and strong secular earnings visibility.
2. <strong>Leverage and refinancing sensitivity turned Small-Caps into the true rate losers</strong>: Both `IWO` (`-0.273%` per `+10bp` ex-SPY) and `IWN` (`-0.358%` per `+10bp` ex-SPY) lagged badly on yield-spike sessions, because smaller companies carry heavier floating-rate debt, thinner interest-coverage buffers, and tighter domestic bank-credit exposure. Even `RSP` (`-0.234%`) lagged `SPY` on rising-rate days.
3. <strong>Large-Cap Value (<code>IWD</code>) won the risk-adjusted marathon—by avoiding equity crashes</strong>: While `IWD` trailed `IWF` on acute yield-spike sessions (`+0.36%` vs. `+1.27%`), it absorbed <strong><code>36.7%</code> less damage</strong> on the ten worst `SPY` crash days (`-2.86%` vs. `-4.52%`) and posted the <strong>lowest 3-year volatility (<code>13.24%</code>) and highest Sharpe ratio (<code>1.04</code>)</strong> across the entire sample—more than double `IWF`'s `0.51`.

---

## 4. Portfolio Construction Takeaways for Allocators

- **Do not use Growth vs. Value as a mechanical duration hedge**: Over this 3-year sample, rising daily yields favored **large-cap concentration** (`SPY/RSP` corr `+0.25`, `IWF/IWD` corr `+0.17`), not Value or Small-Caps. Always separate **balance-sheet financing risk** (size) from **multiple-compression risk** (style).
- **Watch the `2026` rotation signal in Large-Caps**: After surging ahead through late 2025, `IWF` lost `-4.90%` over the trailing 12 months while `IWD` surged `+22.30%`—a <strong><code>27.20pp</code></strong> single-year spread. Diversifying across both halves of the large-cap style box compressed drawdowns (`IWD` MDD `-15.71%` vs. `IWF` `-23.36%`) without sacrificing 3-year compounding.
- **Demand a compensation premium for Small-Cap volatility**: Both `IWO` (`+37.59%`, Vol `23.24%`, MDD `-28.57%`) and `IWN` (`+33.32%`, Vol `19.68%`, MDD `-26.71%`) delivered identical <strong><code>0.31</code></strong> Sharpe ratios—less than a third of `IWD` (`1.04`)—while carrying the steepest negative rate beta in the table.

---

## Related Research

- [Defensive Equity Factor Anatomy: Low-Volatility vs. Sector Proxies, Capture Asymmetry, and the Treasury Duration Trap](/equities%20&%20factor%20research/2027/01/24/defensive-equity-factors-capture-and-duration-beta.html)
- [U.S. Dividend Factor Spectrum: Yield, Duration Beta, and Quality Cushion](/equities%20&%20factor%20research/2027/01/21/us-dividend-factor-spectrum-yield-duration-beta.html)
- [TIPS vs. Nominal Treasuries: Real-Rate Duration Drag, the Breakeven Cushion, and Yield-Shock Hedges](/macro%20intelligence/2027/01/25/tips-vs-nominal-treasuries-duration-breakeven-cushion.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
