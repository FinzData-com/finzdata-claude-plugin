# FinzData plugin for Claude

FinzData gives Claude point-in-time market data and server-side backtests. Ask about prices, fundamentals, options dealer gamma, futures positioning or economic releases, and Claude answers with data as it was known on the date you care about, so research is free of look-ahead and survivorship bias.

## What it covers

- 16,000+ US stocks traded on NYSE and Nasdaq since 2000, delisted companies included, and 5,100+ ETFs, from tick trades to daily bars
- 139 futures markets with every contract since 2007, continuous series and roll calendars
- Options chains and dealer gamma (GEX) for 11,200+ stocks, ETFs and indexes since 2010
- 512 crypto pairs, 79 FX pairs and 123 indexes
- SEC fundamentals as filed, 13F holdings, insider trades, short interest and CFTC Commitments of Traders since 1986
- 22,700+ macro series with every vintage, including inflation, jobs, GDP, housing, rates, energy and electricity
- Global Macro Pulse: ship transits through 28 chokepoints, port calls for 2,000+ ports, flights, and toll and congestion traffic

## Install

In Claude Code:

```
/plugin install finzdata --marketplace FinzData/finzdata-claude-plugin
```

On claude.ai and in Cowork, add it from Customize > Plugins.

## What's inside

- **Connector:** the FinzData MCP server at `https://api.finzdata.com/mcp`. Claude Code connects directly; on claude.ai and in Cowork, connect it from the plugin's Connectors tab and sign in with FinzData.
- **Skills:** `finzdata-market-data`, `backtest-without-lookahead`, `macro-first-release`, `dealer-gamma-levels`, `futures-and-cot-positioning` and `real-economy-pulse`. They tell Claude which FinzData tool fits a question and how to present the answer.

## Use it

Try asking:

- "What is SPX dealer gamma today, and where is the gamma flip?"
- "How are speculators positioned in crude oil versus a year ago?"
- "What did September CPI show as first published, before revisions?"
- "Backtest 12-month momentum on US stocks since 2005 and check it for survivorship bias."
- "How many ships crossed the Suez Canal last week compared with a year ago?"

## Access and pricing

No sign-up is needed to try it: without an account the connector serves the last 6 months. A free FinzData account (email only) covers the last 12 months of daily data with 1,000 calls a day. Full history is available at https://finzdata.com/shop.

### Prices (USD)

| What | Price |
|---|---|
| Try it, no account | Free: last 6 months |
| Free account (email only) | Free: last 12 months of daily data, 1,000 data calls and 5 backtests a day |
| Data call beyond the free allowance | $0.001 per call |
| Backtest beyond the free allowance | $0.05 per run (a repeat of the same spec is free) |
| Export | $0.50 |
| Daily updates | $19.95 a month |
| Equity history bundle | $195 for the first 5 years, $95 for each further 5 years |
| Equity data, one ticker | $19 for 5 years, $69 for 30 years |
| Futures Complete, all 139 markets | $79 |
| GEX Complete, whole market | $79 (one ticker from $29) |
| Crypto Complete, all 497 pairs | $79 |
| FX Complete, all 79 currency pairs | $79 |
| Indexes Complete, all 123 indexes | $79 |
| S&P 500 Special or Nasdaq-100 Special | $195 each |
| Options end-of-day chains | $49 for one underlying, $495 for Magnificent 7 + SPY + QQQ, $2,950 for every underlying |
| Tick data, 5 years | $49 for one ticker, $295 for Magnificent 7 + SPY + QQQ, $1,495 for the Top 100, $4,950 Complete |
| Global Macro Pulse | $29 for one theme, $145 for four themes, $195 for one dataset |
| Buyback Data | $149 |
| Corporate Actions, Fundamentals & Valuation, Security Master | $299 each |
| Research Master | $599 |
| Institutional | $975 one-time, then $59.95 a month for updates |

One-time prices unless a month is stated. Shop and checkout: https://finzdata.com/shop

## Data and privacy

The plugin contains only instructions (Markdown skills) and a reference to the FinzData connector; it runs no code on your machine. When Claude calls a FinzData tool, the tool name and its arguments (for example tickers, dates and strategy specs) are sent to api.finzdata.com, which returns the data. If you sign in, requests are tied to your FinzData account for usage limits and billing. The plugin sends nothing to any other service. Privacy policy: https://finzdata.com/privacy. Terms: https://finzdata.com/terms.

Results are historical data and simulations, not investment advice.

## Support

The FinzData team, info@finzdata.com. Documentation: https://finzdata.com/docs and https://finzdata.com/agents.
