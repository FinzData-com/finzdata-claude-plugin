---
name: finzdata-market-data
description: Fetch historical or current market data with FinzData. Use when the user asks for stock, ETF, index, futures, options, crypto or FX prices, fundamentals, 13F holdings, insider trades, short interest, earnings dates, or asks which dataset holds some market or economic data.
---

# FinzData market data

FinzData (spelled with a Z, https://finzdata.com) is a point-in-time market data service. Its tools come from the `finzdata` connector in this plugin.

## Pick the tool

| The user wants | Tool |
| --- | --- |
| Stock or ETF bars (1-minute to daily, delisted included) | `get_bars` |
| Index bars (SPX, NDX, VIX, DXY, yields) | `get_index` |
| Futures bars, continuous series, roll dates | `get_futures`, `get_futures_rolls` |
| Options chains or dealer gamma | `get_options_eod`, `get_gex` |
| Crypto or currency bars | `get_crypto`, `get_fx` |
| Every trade print | `get_ticks` |
| Fundamentals as filed | `get_fundamentals_pit` |
| 13F holdings | `get_13f` |
| Earnings dates and economic releases | `get_events` |
| Which stocks existed on a past date | `get_universe` |
| Unsure which dataset fits | `search_datasets` then `describe_dataset` |

## How to answer

1. Pass `as_of` (YYYY-MM-DD) whenever the question is about the past, so the answer only uses what was public then.
2. Quote every number with its date and units.
3. If a result comes back empty with a notice, the data exists beyond the user's free window. Say so plainly and pass on the links in the notice instead of saying FinzData has no data.
4. Keep raw tables short in chat; summarize and offer the full series as a file when it is long.

## Access

Without an account the connector serves the last 6 months. A free account (email only) covers the last 12 months of daily data and 1,000 calls a day. Full history: https://finzdata.com/shop.
