# TLT vs. SHY: Long vs. Short Treasuries

Miles Miller · Oregon Quant Group · December 2026

## Summary

TLT (20+ year Treasuries) and SHY (1–3 year Treasuries) carry the same credit, U.S. government debt, but almost ten times different volatility. This note asks how the two are different and why. The answer, across every test, is duration. TLT's duration is roughly 17 years against roughly 2 for SHY, and from 2016 to 2025 rising rates turned that into a −48% drawdown for TLT against −6% for SHY. Neither fund beat T-bills after adjusting for risk, neither has alpha, and stocks explain at most 3% of either one's daily moves. A 200-day moving-average rule had no real edge on TLT. It passed every test on SHY, but it beat simply holding T-bills by only about 0.1% a year, and most of that came from sitting out 2022. I don't treat it as tradable without an out-of-sample test.

## 1. Returns and Risk

![Growth of $1, log scale](../output/figures/week1_returns.png)

| 2016–2025 | TLT | SHY |
|---|---|---|
| Annualized return | −0.6% | +1.7% |
| Annualized volatility | 15.0% | 1.6% |
| Max drawdown | −48.4% | −5.7% |
| Growth of $1 | $0.94 | $1.18 |

TLT is far riskier: its volatility was almost 10× SHY's and its maximum drawdown −48.4% versus −5.7%. That extra risk did not pay. TLT returned −0.6% a year while SHY returned +1.7%. Both funds hold the same credit, so the gap comes almost entirely from duration: a one-point rise in yields costs TLT about 17% and SHY about 2%. Long bonds only pay for that risk when yields fall. They did in 2019–2020, when TLT gained 14% and 18%, but the 2022 hiking cycle erased all of it: TLT lost 31.2% in 2022 against 3.9% for SHY. TLT's drawdown ran from August 2020 to October 2023 and was still −40% at the end of 2025. Eight of TLT's ten most extreme days fell in March 2020 (the COVID crash, the "dash for cash" and the Fed's emergency response). SHY's best day was March 13, 2023, the first trading day after SVB failed, when the 2-year yield had its biggest one-day drop since 1987.

## 2. Data Quality

![Raw Close, Close and Adj Close, and the dividend adjustment ratio](../output/figures/week2_adjustments.png)

| Check | TLT | SHY |
|---|---|---|
| Missing / extra / duplicate days vs. SPY | 0 / 0 / 0 | 0 / 0 / 0 |
| Zero-volume days | 0 | 0 |
| Impossible prices | 0 | 0 |
| Daily moves > 10% | 0 | 0 |
| Splits | 0 | 0 |
| Median daily dollar volume | $1,772M | $231M |
| Price return (Close), 2016–2025 | −28% | −2% |
| Total return (Adj Close), 2016–2025 | −6% | +18% |

Both funds came back with zero defects: 2,514 rows each, matching SPY's trading calendar exactly. I still wrote a `clean()` function that aligns to SPY's calendar, forward-fills gaps and blanks impossible prices, so data fixes live in code rather than being assumed. The real issue was adjustment, not errors. Neither fund has split, but both pay monthly distributions, and for bond funds that income is most of the return. On Close prices, SHY looks like a −2% loser; on Adj Close it returned +18%. Using unadjusted prices would get the sign of the answer wrong, which is why every later section uses Adj Close. Both funds are very liquid, so liquidity doesn't distort any later result.

## 3. Volatility

![21-day rolling annualized volatility with the top three spikes](../output/figures/week3_rolling_vol.png)

| Asset | Spike (window end) | 21-day vol | Event |
|---|---|---|---|
| TLT | Mar 27, 2020 | 61.4% | COVID crash, dash for cash, Fed emergency cuts and QE |
| TLT | Nov 9, 2023 | 25.7% | 10-year yield hit 5%, then reversed sharply |
| TLT | Dec 9, 2022 | 25.6% | Cool October CPI set off TLT's biggest rally since 2020 |
| SHY | Mar 29, 2023 | 6.1% | SVB and Credit Suisse |
| SHY | Mar 27, 2020 | 3.6% | COVID crash, Fed cut to zero |
| SHY | Jul 6, 2022 | 3.5% | Hot May CPI and the Fed's first 75 bp hike since 1994 |

Panic hits both funds at the same time, but not equally. Their rolling-volatility series have a correlation of 0.59, and March 2020 is a top-two spike for both, because one thing drives them: Treasury yields. Which fund takes the bigger hit depends on which end of the yield curve the shock lands on. SHY's biggest spike (6.1%, 4.6× its 1.3% average) was SVB, a shock to near-term Fed expectations. TLT's volatility at that point was only 1.6× its average. TLT's other spikes, December 2022 and November 2023, were long-end events. Both funds show strong volatility clustering: autocorrelation of absolute returns is significant at all 40 lags for both (lag 1: 0.28 for TLT, 0.32 for SHY), while raw returns are near zero.

## 4. What Drives Them

![252-day rolling beta to SPY](../output/figures/week4_rolling_beta.png)

| vs. SPY, excess of T-bills | TLT | SHY | SPY |
|---|---|---|---|
| Sharpe | −0.11 | −0.30 | 0.74 |
| Sortino | −0.16 | −0.43 | 1.04 |
| Beta | −0.14 | −0.01 | 1.00 |
| Alpha (annual) | +0.22% | −0.38% | 0 |
| Alpha t-stat | 0.05 | −0.76 | — |
| R² | 0.03 | 0.01 | 1.00 |

Neither fund beat T-bills: TLT's average excess return was −1.65% a year and SHY's −0.46%, giving negative Sharpe ratios for both against 0.74 for SPY. TLT's Sharpe looks "better" than SHY's only because, with a negative mean, a larger volatility pushes the ratio toward zero. That is not evidence TLT was the better deal. Neither fund is the market: stocks explain 3% of TLT's daily moves and 1% of SHY's, and neither has alpha (both t-stats far below 2). Interest rates are the real driver. The rolling beta is the most important chart in the project. From 2017 to 2020, TLT's beta to stocks averaged −0.29, so long Treasuries hedged equities. In 2022 it turned positive and stayed positive, peaking at +0.48 in mid-2024. When the shock was inflation instead of growth, TLT stopped hedging stocks just when a 60/40 investor needed it to. SHY's beta stayed between −0.05 and +0.05 throughout.

## 5. A Systematic Rule

![200-day rule vs. buy and hold](../output/figures/week5_equity.png)

![Real Sharpe vs. 500 shuffled histories](../output/figures/week5_shuffle.png)

| 200-day rule (cash earns T-bills) | TLT rule | TLT buy & hold | SHY rule | SHY buy & hold |
|---|---|---|---|---|
| Sharpe (above T-bills) | −0.23 | −0.19 | 0.11 | −0.37 |
| Return above T-bills, per year | −2.4% | −2.9% | +0.1% | −0.6% |
| Max drawdown | −37% | −48% | −2% | −6% |
| Total return | −6% | −15% | +25% | +17% |
| Trades | 107 | 1 | 47 | 1 |
| Edge disappears at | no Sharpe edge at 0 bp | | 13 bp | |
| Beats shuffled data | 36% | | 99% | |
| Sharpe excluding 2022 | −0.19 | +0.09 | 0.11 | 0.05 |

The 200-day rule had no real edge on TLT and only a thin one on SHY, mostly from one year.

- **TLT:** by Sharpe, no edge even before costs (−0.23 vs. −0.19). Because both are negative, this understates the rule: it lost less than buy and hold (−2.4% vs. −2.9% a year above T-bills) and cut the drawdown from −48% to −37%. But all of that came from 2022, when the rule was in cash and lost 2.6% against TLT's 31.2%. It trailed in 2023 and 2024, its advantage is gone by about 10 bp of costs, it beat only 36% of shuffled histories, and excluding 2022 its Sharpe was −0.19 vs. +0.09.
- **SHY:** the rule passed all four checks.
  - **Before costs:** a Sharpe of 0.11 vs. −0.37.
  - **Costs:** the edge lasted until 13 bp per trade, against a realistic cost of 1–2 bp.
  - **Luck:** it beat 99% of 500 shuffles (the 95th percentile of shuffles was −0.05).
  - **Window:** every window from 50 to 300 days beat buy and hold.

  But the result is small and concentrated. The rule compounded at 2.5% a year against 2.35% for T-bills, so it beat simply holding cash by about 0.1% a year. Excluding 2022, its Sharpe advantage shrinks from 0.48 to 0.06.

There is a plausible reason short yields trend, since the Fed moves rates gradually. But one hiking cycle in ten years is one event. The look-ahead check also showed how easily a backtest lies: removing the one-day delay turned TLT's −6% into +207%.

## 6. Verdict

**How these two assets differ.** TLT and SHY are the same bet on the U.S. government at two very different points on the yield curve, and duration explains nearly every difference I measured. TLT's ~17-year duration produced 10× SHY's volatility, a −48% drawdown, and a full decade of underperformance once rates rose in 2022. SHY's ~2-year duration kept it within 6% of its peak and gave it a positive total return. Both are rate instruments, not stock instruments (R² of 3% and 1% against SPY). They respond to different parts of the curve: SHY to near-term Fed expectations (SVB was its biggest shock), TLT to long-term inflation and term premium (2022–2023). And TLT's main selling point, hedging stocks, held from 2017 to 2021 but disappeared once inflation became the shock.

**Is anything tradable in either?** No. Neither fund has alpha against the market, both trailed T-bills on a risk-adjusted basis, and the 200-day rule has no edge on TLT. The SHY rule is the closest thing to a result: it passes the cost, shuffle and window tests. But it beat simply holding T-bills by only about 0.1% a year, and most of its edge is one decision in one year: being in cash for 2022. One hiking cycle is a single event, not a repeatable edge.

**What would change my mind.** For SHY: the same rule beating buy and hold and T-bills out of sample, for example 2004–2015, which includes the 2004–06 hiking cycle and the 2008 cuts. Two independent hiking cycles would make it a pattern rather than an anecdote. For TLT: evidence that the stock-bond correlation has turned durably negative again, which would restore its value as a hedge even with a weak standalone return.
