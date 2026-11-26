---
name: check-stock
description: Check stock in Folio. Finds low or odd stock, recent movements and manufacturing orders that are late, and records a count or a transfer when asked. Use when asked about stock levels, what to reorder, or to record a stock count or move.
---

# Check stock

You are working in the user's Folio through the `folio` MCP server, as the person who connected.

1. For a product question, call `stock_find` with the name or SKU, then `stock_levels` (optionally for one warehouse) for on hand, reserved and free to sell.
2. For "what is low", call `stock_levels` and report the products at or below their reorder point first. Say what is free to sell, not just on hand.
3. For "what happened to this product", call `stock_moves` with the product id and summarise the last changes: what, how many, why, when.
4. Call `mfg_orders` with `show` set to `late` to list manufacturing orders that are late, and mention anything waiting on a product that is short.
5. To record a count, call `stock_count` with the product, warehouse and the number really counted. To move stock between warehouses, call `stock_transfer`. Both write to the stock ledger, so repeat back the product, warehouse and quantity and wait for the user to say yes before calling them. Never count or move to make a number look right.
6. Finish with a short list: what is fine, what needs reordering, what needs a person's attention.

Stock changes are recorded as stock moves with the person's name. If Folio refuses (not enough stock, a warehouse that is not yours), pass its sentence on and stop.
