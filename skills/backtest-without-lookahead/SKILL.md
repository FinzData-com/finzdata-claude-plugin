---
name: backtest-without-lookahead
description: Run a trading-strategy backtest that avoids survivorship and look-ahead bias using FinzData. Use when the user asks to backtest, test a strategy, check if a signal works, compare strategies, or asks whether a backtest result is trustworthy.
---

# Backtest without look-ahead

Use the `finzdata` connector's server-side backtester rather than pulling raw bars into the chat.

1. Restate the strategy as a spec: universe, signal, rebalance frequency, long-only or long/short, start and end dates. Ask only if a choice changes the answer materially.
2. Call `run_backtest` with that spec. The universe on each date includes companies that later delisted, and fundamentals are taken as filed.
3. Report CAGR, volatility, Sharpe, maximum drawdown, turnover and the deflated Sharpe. Keep the run ID so the result can be replayed.
4. Run `survivorship_audit` when the user's universe is a current index list or hand-picked tickers, and show how much the result changes.
5. To compare variants, run each and call `compare_runs` with the run IDs.
6. Say clearly that results are historical simulations, not investment advice, and name the main caveats (costs, capacity, period chosen).

For listed community strategies, `list_strategies` and `run_strategy` re-run them on full history.
