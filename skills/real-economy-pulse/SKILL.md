---
name: real-economy-pulse
description: Track real-world activity with FinzData Global Macro Pulse and energy data. Use when the user asks about shipping or tanker traffic through Suez, Panama, Hormuz or other chokepoints, port calls, flights by airport or airline, road, toll or congestion traffic, or electricity demand and power use.
---

# Real-economy pulse

These daily series often move before official statistics.

1. Ships and ports: call `get_global_pulse` with dataset `chokepoints` (28 chokepoints since 2019) or `ports` / `port_calls` (2,000+ ports), and a `match` such as "Suez Canal" or "Singapore".
2. Flights: dataset `air` with `dim` set to airport, airline, country or region; `air_us` for US flights, cancellations and delays since 1987.
3. Road traffic: dataset `road` for toll and congestion-zone counts (New York, Buenos Aires, Hong Kong, Stockholm, Gothenburg, Taiwan).
4. Electricity: use `get_macro_vintage`; `search_datasets("electricity")` lists US state consumption, prices and bills, demand for 87 countries, and grid demand by operator.
5. Compare against the same period a year earlier and say what the change suggests, with dates and units.
