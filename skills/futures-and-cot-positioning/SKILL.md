---
name: futures-and-cot-positioning
description: Analyze futures prices and trader positioning with FinzData, including CFTC Commitments of Traders. Use when the user asks about futures contracts, continuous futures, roll dates, open interest, or how speculators, managed money or commercials are positioned in a market.
---

# Futures and COT positioning

1. Futures prices: call `get_futures` with the root symbol (for example ES, NQ, CL, GC, ZN). Ask for a continuous series for long histories; use `get_futures_rolls` for roll dates. Every contract since 2007 is available.
2. Positioning: call `get_cot` with the market. Report net positions for the relevant groups (managed money, producers and swap dealers for commodities; leveraged funds, asset managers and dealers for financial futures), the change from the prior week and a one-year percentile.
3. Tie price and positioning together only as context, and give the report date for COT figures (data as of Tuesday, released Friday).
