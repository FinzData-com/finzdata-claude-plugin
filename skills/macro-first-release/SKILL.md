---
name: macro-first-release
description: Get economic data exactly as first published, before revisions, with FinzData macro vintages. Use when the user asks about CPI, jobs, GDP, inflation, rates, housing, money supply, energy or any economic series, especially what a release showed at the time or how it was revised.
---

# Macro data as first published

FinzData keeps every vintage of 22,700+ macro series, so you can see a number as it was known on any date.

1. If the series id is unknown, call `search_datasets` with a plain phrase such as "core inflation" or "housing starts".
2. Call `get_macro_vintage` with the series and, for a past view, `as_of`. Without `as_of` you get the latest revised values.
3. When the user asks about revisions, fetch the same period at two `as_of` dates and show first print versus latest.
4. State the release date and units with each figure, and say whether the number is seasonally adjusted.

Energy and electricity series (oil inventories, natural gas storage, power demand by grid operator, electricity use by US state) are in the same tool; `search_datasets("electricity")` lists them.
