---
layout: post
title: "Technology Sub-Sector Factor Dispersion: Semiconductors vs. Software vs. Cybersecurity Under Rising Yields"
date: 2027-02-02 17:19:42 +0900
category: "Equities & Factor Research"
tags: ["Equities", "Technology", "Semiconductors", "Software", "Cybersecurity", "SMH", "SOXX", "IGV", "CIBR", "XLK"]
author: "Market Context 360 Research"
verification_date: "2026-12-31"
fact_check_sources:
  - "https://finance.yahoo.com/quote/SMH/"
  - "https://finance.yahoo.com/quote/SOXX/"
  - "https://finance.yahoo.com/quote/XLK/"
  - "https://finance.yahoo.com/quote/CIBR/"
  - "https://finance.yahoo.com/quote/IGV/"
  - "https://finance.yahoo.com/quote/QQQ/"
  - "https://finance.yahoo.com/quote/SPY/"
description: "3-year empirical decomposition of SMH, SOXX, XLK, CIBR, and IGV vs. QQQ and SPY: return dispersion, capture asymmetry, yield beta, and macro shock sensitivity."
image: "/assets/img/posts/eq_tech_subsectors_tr_dispersion.png"
---

Treating "U.S. Technology" as a single growth factor hides a <strong><code>121.95pp</code></strong> three-year total-return chasm inside the sector itself. Between `2023-12-28` and `2026-12-30`, VanEck Semiconductors (`SMH`) gained <strong><code>+151.27%</code></strong> and First Trust Cybersecurity (`CIBR`) gained <strong><code>+132.18%</code></strong> (with a trailing 1-year surge of <strong><code>+71.88%</code></strong>), while iShares Software (`IGV`) returned just <strong><code>+29.32%</code></strong>—and fell <strong><code>-1.66%</code></strong> over the trailing year. Even more striking, `CIBR` achieved the highest Sharpe ratio across all seven benchmarks (<strong><code>1.04</code></strong>) with a shallower maximum drawdown (`-21.99%`) than `QQQ` (`-22.77%`), `XLK` (`-26.23%`), `IGV` (`-36.61%`), `SMH` (`-40.19%`), and `SOXX` (`-43.44%`).

Meanwhile, the familiar narrative that tech stocks always suffer on rising Treasury yields broke down in daily returns: as the 10-year yield (`^TNX`) climbed <strong><code>+120.6 bp</code></strong> (`3.85%` → `5.06%`), **every single tech sub-sector ETF carried a positive daily yield beta** (`+0.11%` to `+0.59%` per `+10 bp` `^TNX`) and rallied `+1.37%` to `+1.65%` on the 10 biggest yield-jump sessions.

> Source: Dividend-adjusted daily total returns from `yfinance` spanning `2023-12-28` to `2026-12-30` (`754` trading days, `753` daily return observations; trailing 1-year window `2025-12-29` to `2026-12-30`, `252` returns). Sharpe ratios assume a `4.0%` annual risk-free hurdle. Univariate OLS regressions estimate daily equity beta (`β_SPY`), Treasury yield sensitivity per `+10 bp` move in `^TNX`, and dollar beta (`β_UUP`).

---

## 1. Return, Volatility, and Drawdown Decomposition

![Technology Sub-Sector Factor Dispersion: Semiconductors vs. Software vs. Cybersecurity](/assets/img/posts/eq_tech_subsectors_tr_dispersion.png)

In the left panel, the mid-2026 bifurcation is unmistakable: `SMH` peaked above `+250%` before enduring a sharp `-40%`+ drawdown, `SOXX` traced a similar high-beta boom-bust cycle, cybersecurity compounded steadily to overtake `SOXX` by year-end 2026, and software decoupled downward into a prolonged consolidation.

| Ticker (Sub-Sector) | 3Y Total Return | 1Y Total Return | CAGR | Ann. Vol | Sharpe (`rf=4%`) | Max Drawdown | `r(SPY)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SMH** (Semis — VanEck) | <strong><code>+151.27%</code></strong> | `+20.39%` | <strong><code>+36.12%</code></strong> | `41.23%` | `+0.86` | `-40.19%` | `0.81` |
| **CIBR** (Cybersecurity) | `+132.18%` | <strong><code>+71.88%</code></strong> | `+32.57%` | `26.70%` | <strong><code>+1.04</code></strong> | `-21.99%` | <strong><code>0.66</code></strong> |
| **SOXX** (Semis — iShares) | `+117.31%` | `+35.86%` | `+29.66%` | `44.28%` | `+0.72` | `-43.44%` | `0.79` |
| **XLK** (Broad Tech) | `+74.32%` | `+13.87%` | `+20.44%` | `27.66%` | `+0.67` | `-26.23%` | `0.90` |
| **QQQ** (Nasdaq-100) | `+65.46%` | `+8.41%` | `+18.35%` | `22.17%` | `+0.69` | `-22.77%` | `0.95` |
| **SPY** (S&P 500) | `+58.58%` | `+7.25%` | `+16.69%` | <strong><code>16.20%</code></strong> | `+0.79` | <strong><code>-18.76%</code></strong> | `1.00` |
| **IGV** (Software) | `+29.32%` | <strong><code>-1.66%</code></strong> | `+8.98%` | `28.00%` | <strong><code>+0.30</code></strong> | `-36.61%` | `0.71` |

*Note: Over the same 3-year window, `^TNX` rose from `3.85%` to `5.06%` (`+120.6 bp`), and `UUP` rallied `+19.75%` (trailing 1Y: `+11.05%`).*

Three structural findings stand out:

1. <strong>Cybersecurity (<code>CIBR</code>) dominated on risk-adjusted efficiency and diversification</strong>: `CIBR` carried essentially the same annualized volatility as `XLK` (`26.70%` vs. `27.66%`) and lower volatility than `IGV` (`28.00%`), yet delivered nearly **3.5 times** the annualized risk-adjusted excess return of `IGV` (Sharpe `1.04` vs. `0.30`) and the lowest `SPY` correlation (`0.66`) of any fund in the group.
2. <strong>Semiconductors (<code>SMH</code>, <code>SOXX</code>) behaved like 2×-leveraged equity cyclicals</strong>: Volatility exceeded `41%` (`SMH 41.23%`, `SOXX 44.28%`), with maximum drawdowns above `-40%` (`-40.19%` and `-43.44%`). `SMH` led the complex in raw 3-year returns (`+151.27%`), though `SOXX` (`+117.31%`) finished behind `CIBR` (`+132.18%`). On a risk-adjusted basis, `SMH`'s Sharpe (`0.86`) trailed `CIBR` (`1.04`), and `SOXX`'s Sharpe (`0.72`) trailed even `SPY` (`0.79`).
3. <strong>Software (<code>IGV</code>) suffered the worst drawdown-to-return asymmetry</strong>: Despite lower 3-year return (`+29.32%`) than `SPY` (`+58.58%`), `IGV` exposed holders to nearly double `SPY`'s drawdown (`-36.61%` vs. `-18.76%`), leaving its 3-year Sharpe ratio at just `+0.30`.

---

## 2. Factor Betas, Capture Asymmetry, and Macro Stress Transmission

To measure how each sub-sector responds to **equity selloffs**, **bond-yield spikes**, and **dollar surges**, we evaluate daily capture ratios against `SPY` (ratio of mean daily return on positive/negative `SPY` days) alongside average returns across the 10 worst macro shock sessions: worst-10 `SPY` days (avg `-3.74%`), top-10 `^TNX` yield jumps (avg `+15.2 bp`), and top-10 `UUP` surges (avg `+1.15%`).

![Tech Sub-Sector Risk Budget: Volatility, Drawdowns, and Macro Shock Sensitivity](/assets/img/posts/eq_tech_subsectors_risk_shocks.png)

| Ticker | `β_SPY` | Up / Down Capture (`%`) | Capture Spread | `β_TNX` (per `+10 bp`) | `β_UUP` | Worst-10 `SPY` (`-3.74%`) | Top-10 `^TNX` (`+15.2 bp`) | Top-10 `UUP` (`+1.15%`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SMH** | `2.06` | `222.8%` / `220.2%` | `+2.6pp` | <strong><code>+0.59%</code></strong> | `-0.16` | `-6.60%` | <strong><code>+1.65%</code></strong> | `-0.87%` |
| **SOXX** | <strong><code>2.15</code></strong> | `229.6%` / `233.0%` | `-3.4pp` | <strong><code>+0.59%</code></strong> | `-0.20` | <strong><code>-6.98%</code></strong> | `+1.56%` | `-0.96%` |
| **XLK** | `1.53` | `162.3%` / `168.5%` | `-6.2pp` | `+0.33%` | `-0.15` | `-5.24%` | `+1.37%` | `-0.81%` |
| **CIBR** | `1.09` | `125.4%` / `111.5%` | <strong><code>+13.9pp</code></strong> | `+0.11%` | `-0.15` | `-4.25%` | `+1.42%` | `-0.98%` |
| **IGV** | `1.22` | `132.1%` / `144.5%` | <strong><code>-12.4pp</code></strong> | `+0.12%` | `-0.12` | `-4.28%` | `+1.61%` | `-0.90%` |
| **QQQ** | `1.30` | `134.3%` / `138.3%` | `-4.0pp` | `+0.21%` | `-0.15` | `-4.51%` | `+1.24%` | `-0.78%` |
| **SPY** | `1.00` | `100.0%` / `100.0%` | `0.0pp` | `+0.07%` | `-0.15` | `-3.74%` | `+0.96%` | `-0.74%` |

Three empirical takeaways reshape how technology risk should be budgeted:

1. <strong>Only <code>CIBR</code> (<code>+13.9pp</code>) and <code>SMH</code> (<code>+2.6pp</code>) delivered positive capture spreads</strong>: `CIBR` captured `125.4%` of `SPY`'s upside days while absorbing only `111.5%` of downside days. By contrast, `IGV` absorbed `144.5%` of downside days against `132.1%` of upside days (`-12.4pp` spread)—explaining why software lagged sharply despite similar volatility to `CIBR`.
2. <strong>Positive daily yield betas reflect pro-growth reflation, not classic duration drag</strong>: On the 10 largest `^TNX` spikes (`+15.2 bp`), semiconductors (`SMH +1.65%`, `SOXX +1.56%`) and software (`IGV +1.61%`) led all benchmarks. In a growth-driven regime where higher yields signal stronger nominal demand and risk-on rotation out of Treasuries, daily stock-yield correlations turn positive even for high-multiple sub-sectors. *(Note: This daily shock-day beta measures short-horizon co-movement and does not imply valuation immunity to sustained multi-year increases in real discount rates.)*
3. <strong>Broad dollar rallies compressed tech uniformly</strong>: Across top-10 `UUP` surge days (`+1.15%`), dollar betas clustered tightly between `-0.12` and `-0.20`, producing remarkably similar daily losses (`-0.74%` for `SPY` through `-0.98%` for `CIBR`). Equity beta—not FX beta—drove the sub-sector dispersion during equity selloffs (`SOXX -6.98%` and `SMH -6.60%` vs. `CIBR -4.25%`).

---

## 3. Portfolio Construction Takeaways

- **Stop sizing "Tech" as a uniform bucket**: `SMH` and `SOXX` carry daily equity betas above `2.0` (`2.06` and `2.15`) and drawdowns beyond `-40%`. Under equal volatility budgeting, a `1%` allocation to `SPY` carries roughly the same daily risk as `0.39%` in `SMH` or `0.37%` in `SOXX`.
- **Use `CIBR` as a lower-correlation satellite rather than assuming `IGV` equals defensive SaaS**: In this 3-year window, non-discretionary cybersecurity demand supported a `0.66` `SPY` correlation and `+13.9pp` capture spread, whereas broad software (`IGV`) delivered `-12.4pp` capture asymmetry and negative trailing 1-year returns.
- **Monitor `^TNX` regime shifts rather than assuming fixed negative rate beta**: Positive yield betas during growth-led selloffs in bonds can abruptly flip negative if inflation shocks push real yields higher while weakening earnings growth.

---

## Related Research

- [Global Equity Regional Leadership: Dollar Beta, Diversification Illusions, and the 2026 Japan Rotation](/equities%20&%20factor%20research/2027/01/30/global-equity-regional-leadership-dollar-beta.html)
- [The U.S. Equity 2×2 Style Box: Large Value's 22% Rotation, Small-Cap Rate Drag, and the Myth of Long-Duration Growth](/equities%20&%20factor%20research/2027/01/27/us-equity-style-box-growth-value-rotation-rate-beta.html)
- [Defensive Equity Factor Anatomy: Low-Volatility vs. Sector Proxies, Capture Asymmetry, and the Treasury Duration Trap](/equities%20&%20factor%20research/2027/01/24/defensive-equity-factors-capture-and-duration-beta.html)

<div class="legal-disclaimer post-disclaimer">
  <strong>Legal Notice &amp; Data Disclosures</strong><br>
  <em>Market Context 360 is an independent financial research publication providing impersonal macroeconomic, quantitative, and market microstructure analysis for informational and educational purposes only. Nothing contained herein constitutes individualized investment advice, financial planning, or a recommendation or solicitation to buy, sell, or hold any security, derivative, commodity, or financial instrument. Market Context 360 is not a Registered Investment Adviser (RIA), broker-dealer, or fiduciary under the U.S. Investment Advisers Act of 1940 or FINRA regulations. While market telemetry, distribution metrics, and historical backtest figures are compiled from publicly available sources and official regulatory filings, unexpected discrepancies, reporting lags, or computational variances may occur due to data provider methodologies, dividend/split adjustments, or timing differences. Readers should independently verify all figures against primary exchange records, SEC EDGAR filings, and official fund prospectuses prior to executing any capital allocation decisions. Past performance is not indicative of future results, and all capital allocation decisions carry substantial risk, including the potential loss of principal.</em>
</div>
