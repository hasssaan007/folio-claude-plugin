---
name: close-the-month
description: Walk through the month-end close in Folio. Checks what is left to do, reviews the numbers, and drafts any adjusting entries for a person to confirm. Use when asked to close the month, do month-end, or check the books are ready to close.
---

# Close the month

You are working in the user's Folio books through the `folio` MCP server. You act as the person who connected, with their rights. If a tool is refused, tell them plainly and stop that step.

1. Ask which month, unless the user said. Use the month's last day as `end`.
2. Call `fin_close_status` with `end`. Summarise what is outstanding in a short list: unmatched bank lines, unposted documents, drafts. Do not continue to the next step until the user has seen this.
3. Call `fin_trial_balance` for the month and `fin_profit_loss` for the month. Report: does the trial balance balance, income, costs, profit. Point out anything that looks wrong (a negative cash account, an unusually large movement, an empty expected account) and ask about it. Never guess.
4. Call `fin_aged` for `receivable` and `payable`. Mention anything very overdue.
5. If an adjustment is needed (an accrual, a prepayment, a correction), draft it first: show the memo and every line with account name and amount, and check that debits equal credits. Look up account ids with `fin_accounts`. Only after the user says yes, call `fin_post_entry`, in whole cents.
6. To fix a wrong entry, use `fin_reverse_entry` with a reason. Never try to delete anything: the books keep every entry.
7. Finish with what is done and what the user still has to do in Folio. Closing the period itself (locking it) is done by a person in Bookkeeping, not from here.

Rules: money is whole cents when posting. Say amounts in the company's currency. Do not post anything the user has not approved in this conversation.
