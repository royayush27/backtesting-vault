# Backtesting Vault

**156 trading ideas, tested honestly. 109 failed, 6 were withdrawn, 4 are on watch, 2 trade live.**

By Ayush Roy · [Open the live dashboard](https://royayush27.github.io/backtesting-vault/)

[Study N2 on liquidity and breakout confirmation](https://royayush27.github.io/research-pipeline/7-closed/n2-liquidity-and-breakout-confirmation.html) found that waiting for confirmation cost more than it saved.

[Study N1 on order flow before a Nasdaq breakout](https://royayush27.github.io/research-pipeline/7-closed/n1-order-flow-before-a-k8-entry.html) compared five filters with random skips. None showed a reliable improvement.

![Overview](overview.png)

## Why I built it

Almost any trading idea can be made to look good on old data. I wanted to know which ones survive honest testing, so I kept a record of every idea I tried, including the ones that failed. This dashboard is that record.

The studies cover US and Indian stocks, options and futures: chart indicators, volatility around earnings, option flow, published academic strategies, biotech events and prop-firm account rules.

## What is inside

| Tab | What it shows |
|---|---|
| Overview | How all 156 studies ended, a map of settings, one year replayed 2,000 ways, equity curves |
| Strategies | The 14 best ideas in detail, and a searchable archive of every study |
| Lean Rules | Real trading days, and six strategies in plain words |
| Tests | Eight pass/fail checks, a stress lab, a cost test, a placebo test, and results that later broke |
| Learn | Why testing many ideas misleads you, why volatility crush does not pay, how published edges shrink, bet sizing, and the mistakes I made |

Every study has its own link, for example [`#study-124`](https://royayush27.github.io/backtesting-vault/#study-124).

## The eight checks

The 14 best ideas each faced the same questions, after costs:

1. **Profit:** is the 95% range of the average trade above zero?
2. **Luck:** is the t-statistic 3 or more? The usual 2 is too easy after many tries.
3. **Signal:** does it beat a placebo with the signal removed?
4. **Own edge:** is it more than market exposure?
5. **Costs:** does it still make money at double the cost?
6. **Steady:** were at least 70% of years positive, early years too?
7. **Not a few trades:** does it survive without its best 2% of trades?
8. **Alive:** was it positive over the last 24 months?

Passing is not proof. Three ideas passed all eight and still did not hold up. One made 7.4% a trade where it was found, then lost 11.9% a trade on 76 unseen trades.

## What I learned

- **One solid effect.** The Nasdaq future tends to keep going after a strong morning. My main strategy, K8, has a net Sharpe ratio of 1.52 since 2019 and was positive in all eight years. The same rules failed on the S&P 500, Russell 2000, oil and gold futures, which is a real reason for caution.
- **A real effect can pay nothing.** Volatility does collapse after earnings, but option prices already allow for it. Across 2,385 reports the seller lost 3.5% of the premium after costs.
- **Published edges shrink.** For 36 well-known strategies, the average return fell from 5.7% a year in the study period to 1.1% afterwards, before costs.
- **Data errors look like profit.** Missing exits, midpoint prices, free stock borrowing and one filter that used future volume all produced strong results that disappeared once fixed.

- **"Failed" and "not proven" are different.** Some ideas work only in certain years. Four of them are on a regime watch: three have a frozen rule, a paper test and a stop line written before the first trade, and one is dormant. Simple rules for spotting a good regime while it is happening did not help across 30 Korean stock pairs.

## Limits

This is historical research, not a live track record and not investment advice. Fills are modelled. The same Nasdaq years were searched many times, so even the best result carries selection risk.

The exact settings of the two live strategies are private. Market data is not included, so the page can be read and explored but not rebuilt from this repository.

## Files

- `index.html`: the whole dashboard in one file, with no libraries. It also works offline.
- `studies.csv`: the list of 156 studies.
- `OFL.txt`: licence of the Inter Tight font, which is embedded in the page.

© 2026 Ayush Roy. All rights reserved, except the font.
