---
name: grocerystock
description: Plan weekly grocery restocks with GroceryStock's tools (forecast runout, build restock list, quote basket, compare store tiers, suggest swaps, restock schedule). Use when someone asks for help with any of these.
---

# GroceryStock

The plugin connects the `grocerystock` MCP server. Pick the tool that matches the question:

- **Forecast runout** (`forecast_runout`): Forecast when each staple runs out from on-hand amount and weekly use: weeks left, runout date and ok/low/out status, plus a status count.
- **Build restock list** (`build_restock_list`): Build a shopping list of how much of each staple to buy so on-hand stock covers N weeks of use (1-8, default 2); staples already covered are flagged.
- **Quote basket** (`quote_basket`): Price a basket of known staples at typical US grocery prices: unit, unit price and line total per item, plus the basket total.
- **Compare store tiers** (`compare_store_tiers`): Compare what the same basket costs at budget (0.85x), standard (1x) and premium (1.25x) store tiers, name the cheapest tier and the saving versus premium.
- **Suggest swaps** (`suggest_swaps`): Fit a basket into a USD budget by swapping its priciest lines for cheaper staples (e.g.
- **Restock schedule** (`restock_schedule`): Compute the next N weekly restock dates (1-12, default 4) falling on a chosen weekday on or after a start date.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
