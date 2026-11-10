---
name: dealer-gamma-levels
description: Read options dealer gamma (GEX) levels such as the gamma flip, call wall and put wall with FinzData. Use when the user asks about gamma exposure, dealer positioning, zero-gamma or flip levels, call or put walls, or volatility regimes for SPX, SPY, QQQ, single stocks or ETFs.
---

# Dealer gamma levels

FinzData publishes end-of-day, point-in-time dealer gamma for 11,200+ stocks, ETFs and indexes since 2010.

1. Call `get_gex` with the ticker. For a history, pass `start` and `end`; for a past day, pass `as_of`.
2. Report net gamma, the gamma flip (zero-gamma level), call wall and put wall with the date, and where the latest close sits relative to the flip.
3. Explain the read in one or two sentences: above the flip, dealer hedging tends to dampen moves; below it, hedging tends to amplify them.
4. Present it as context, not a trade signal. GEX rows are end-of-day values.
