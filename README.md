# NIFTY Options: Pricing, Implied Volatility and Delta Hedging

A study of NIFTY 50 index options built from raw NSE F&O bhavcopy data: January 2025 to November 2026, 469 trading days, about 794,000 NIFTY futures and options rows. It covers the core of options analytics: pricing, Greeks, implied volatility, the volatility skew, the volatility risk premium, put-call parity, delta hedging on real data and in simulation, and a Monte Carlo study of the risk of option positions.

Everything is in one notebook, `NIFTY_Options_Pricing_and_Hedging.ipynb`. Each step explains in plain language what it does and why, shows the formulas behind it, and ends with an interpretation of the result.

**Tools:** Python, NumPy, pandas, SciPy, Matplotlib

## Main results

| Question | Result |
| --- | --- |
| Do the three pricing methods agree? | Yes. On a real 19-day at-the-money call, the binomial tree (1,000 steps) is within 0.03 index points of Black-Scholes, and Monte Carlo (1,000,000 paths) is within 0.16 points, well inside its 95% interval. |
| Are the closed-form Greeks correct? | Yes. All five Greeks match numerical estimates to within 2.3e-08. |
| Is there a volatility skew? | Yes. On liquid strikes, downside skew is positive in all 23 month-ends, averaging +3.1 volatility points, with a peak of +7.0 at the end of April 2025. The one odd month-end, 30 March 2026, is explained below. |
| Do option buyers overpay for volatility? | Not reliably. Implied volatility averaged 0.6 points above the volatility that followed, but the monthly t-statistic is 0.70. Averaged by month, the premium was +1.3 points in 2025 (t = 1.43, still below 2) and -0.4 points in 2026. |
| Do options agree with futures? | Yes. The put-call parity forward is a median 5.4 index points (2.2 bps) from the futures price. |
| Does delta hedging work on real options? | Yes. Across 23 monthly expiries, daily hedging cut the standard deviation of a short call's P&L from 622 to 91 index points and the worst month from -2,275 to -129. What remains tracks the gap between implied and realised volatility (correlation 0.83). |
| How does hedging error scale? | In simulation it falls roughly with the square root of the number of rebalances (fitted exponent -0.47, theory -0.5), while trading costs grow with it. |
| What does the risk of an option position look like? | A long option can lose at most its premium (VaR 95% = premium). A short straddle has a median gain of +72 points but an Expected Shortfall of 838 points, about 12 times the typical gain. |

### Implied and realised volatility

![Implied and realised volatility](images/implied_vs_realised.png)

The premium (bottom panel) turns sharply negative just before both sell-offs, in early 2025 and early 2026, when the market had not priced the moves that followed. It jumps positive right after each spike, when implied volatility stays high while the index calms down.

### Delta hedging real options

![Real hedging results](images/real_hedging.png)

Each bar is one monthly expiry. The daily-hedged short call (orange) is far less variable than the unhedged one (blue), and what is left depends on whether the index moved more or less than the implied volatility at the time of sale (right panel).

### Volatility skew at each month-end

![Smile by month](images/smile_by_month.png)

Out-of-the-money puts (red) trade at higher implied volatility than out-of-the-money calls (blue) in almost every month.

### Why the 30 March 2026 smile looks different

![30 March 2026 smile by price source](images/smile_mar30_investigation.png)

The 30 March 2026 panel is much higher than every other month, and several put points are scattered far below the curve, which pushed the measured skew to -1.7 points. Two separate things overlap:

- **A real sell-off.** NIFTY fell 11.3% during March and was 15.2% below its January peak. Realised volatility was 24.6% (median 11.4%) and at-the-money implied volatility was 29.4%, the highest month-end in the sample. The call side falls steadily from 29.4% at the money to 25.0% at 110% moneyness with no upturn, the steepest call slope of any month-end. In a sell-off, put protection is expensive and a rebound is expected to come with falling volatility, so the usual mild smile becomes a straight, steep skew.
- **Prices that were not set by trading.** As the index fell, NSE listed many new lower strikes, and most of them did not trade. Their settlement prices, and those of two strikes that traded only 2 and 4 contracts, come from the exchange's model at a flat 14.0% volatility (the grey dots and red crosses on the left). Three more strikes traded fewer than 35 contracts at stale prices (orange squares).

Using only liquid strikes (at least 100 contracts traded and settlement equal to the traded close), the 30 March skew is **+4.9 points**, second only to April 2025. That filter changes no other month-end, and the skew becomes positive in all 23. Raising the threshold to 1,000 contracts moves no month by more than 0.08 points. Section 12.1 of the notebook has the full investigation.

### Hedging error against rebalancing frequency

![Hedging error in simulation](images/hedging_error_simulation.png)

### Simulated index paths and the risk of option positions

![Monte Carlo paths](images/mc_paths.png)

![P&L paths for long call, long put and long straddle](images/mc_pnl_paths.png)

![Terminal P&L distributions](images/mc_risk_distribution.png)

20,000 risk-neutral paths from one real contract (11 December 2025, strike 26,000), re-priced each day. Long options lose money in about two paths out of three, but their loss is capped at the premium. The short straddle has the opposite shape: small, frequent gains and rare, large losses.

### Option value against index level and volatility

![Sensitivity heatmap](images/sensitivity_heatmap.png)

Near the money, volatility drives the value. Deep in the money, the index level does.

## What the notebook covers

1. **Data pipeline.** NIFTY index options and futures from NSE bhavcopy data, dates read with explicit formats, settlement prices, and data checks (date order, trading-day count, months present, plausible index, volatility and carry values).
2. **Interest rate.** RBI 91-day Treasury-bill auction cut-off yields, using the latest auction known on each trade date. Weeks with no published 91-day yield keep the previous rate.
3. **Carry adjustment.** The yield input `q` is solved from the futures price, `q = r - ln(F/S)/T`, so the model forward matches the futures price. Expiries with fewer than 15 days left are excluded because the formula becomes unstable.
4. **Pricing.** Black-Scholes-Merton, a Cox-Ross-Rubinstein binomial tree and Monte Carlo with antithetic variates, applied to a real at-the-money contract, with a liquidity check.
5. **Greeks.** Closed-form Delta, Gamma, Vega, Theta and Rho, checked against finite differences.
6. **Convergence.** Tree error against the number of steps, and Monte Carlo standard error against the number of paths.
7. **Implied volatility.** Brent's method with no-arbitrage bounds and a round-trip test; smile and skew from traded out-of-the-money options at each month-end, an investigation of the unusual 30 March 2026 smile, and a stricter liquidity filter checked across all month-ends.
8. **Volatility risk premium.** Daily at-the-money implied volatility against realised volatility over the next 21 trading days, with t-tests on monthly averages for each year and for both years.
9. **Put-call parity.** The option-implied forward compared with the futures price on every day.
10. **Delta hedging on real data.** A short at-the-money call is sold about 30 days before each monthly expiry at its real price and hedged daily, weekly or not at all, using actual NIFTY closing levels.
11. **Delta hedging in simulation.** Hedging error against rebalancing frequency, transaction costs and volatility mismatch.
12. **Monte Carlo risk.** Simulated index paths, mark-to-model P&L for a long call, long put and long straddle, and terminal risk measures (mean, median, percentiles, probability of loss, VaR 95%, Expected Shortfall 95%) including a short straddle.
13. **Sensitivity.** Call and put value over a grid of index levels and volatilities.

## Repository contents

| File | Contents |
|---|---|
| `NIFTY_Options_Pricing_and_Hedging.ipynb` | The full analysis, with all outputs saved. |
| `data/RBI_91Day_TBill_Auction_Yields_2025_2026.csv` | RBI 91-day T-bill auction yields (`auction_date`, `yield_percent`, `risk_free_rate` as a decimal). |
| `requirements.txt` | Library versions used for the saved run. |
| `images/` | Charts used in this README, exported from the notebook. |

It contains the rows of the daily NSE F&O bhavcopy files (UDiFF format) where `TckrSymb` is `NIFTY` and `FinInstrmTp` is `IDO` (index options) or `IDF` (index futures), with the columns `TradDt`, `FinInstrmTp`, `TckrSymb`, `XpryDt`, `StrkPric`, `OptnTp`, `ClsPric`, `UndrlygPric`, `SttlmPric`, `OpnIntrst` and `TtlTradgVol`.

## How to run

```
pip install -r requirements.txt
jupyter notebook NIFTY_Options_Pricing_and_Hedging.ipynb
```

1. Put `NIFTY_FnO_2025_2026.csv` and `RBI_91Day_TBill_Auction_Yields_2025_2026.csv` in a `data` folder next to the notebook (the RBI file is already there). To use another location, change `DATA_DIR` in the setup cell.
2. Run all cells from top to bottom (about a minute). The data checks in section 7 should print `OK` on every line.

Every simulation uses `SEED = 100`, so a rerun on the same data gives the same numbers.

## Limitations

- End-of-day settlement prices, not simultaneous bid and ask quotes. For strikes that barely trade, the settlement price can be the exchange's model price instead of a traded one (see 30 March 2026), so the skew is checked with a stricter liquidity filter.
- Monthly expiries only, because only they have a matching futures contract. Weekly options are a large share of NIFTY trading.
- Black-Scholes, the tree and the simulations assume constant volatility, which the skew contradicts.
- About two years of data. The volatility-premium results are specific to this period and not statistically significant.
- The real hedging test has 23 monthly samples, one path each, hedges in the index at closing prices and ignores trading costs. The simulation has no jumps or overnight gaps, so real hedging error is larger than it shows.
- On 3 August 2026 the index close in the data is about 125 points above the futures price, while options and futures agree with each other. It is a single day and does not affect implied volatilities, because the model forward is tied to the futures price.
- The Monte Carlo risk study uses one contract on one date with constant volatility, before lot size, costs and margin.
- Nothing in this project is investment advice or evidence of a profitable strategy.

## Data sources

National Stock Exchange of India (F&O bhavcopy files) and Reserve Bank of India (Treasury-bill auction results).
