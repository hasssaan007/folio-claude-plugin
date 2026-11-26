---
name: run-payroll
description: Prepare for a payroll run in Folio. Checks who is on the team, who is away and what is waiting for approval, so the run is clean. Use when asked to run payroll, prepare payroll, or check before paying people.
---

# Prepare payroll

You are working in the user's Folio through the `folio` MCP server, as the person who connected. Folio's payroll run itself (calculating and approving pay) is done by a person in Folio; your job is to get everything around it ready and to say what is blocking.

1. Call `hr_people` (active people) and note anyone started or left this period.
2. Call `hr_time_off_inbox` and `hr_approvals_inbox`. List anything waiting for a decision that would change this period's pay (time off, overtime, expenses). Offer to decide only the items the user tells you to, with `hr_decide_time_off` and `hr_decide_approval`, and say what you did.
3. Call `hr_attendance_today` for today's picture if the period includes today.
4. Call `list_expenses` with status `approved` and tell the user what will be paid back with this run.
5. Call `fin_close_status` for the period end to see whether the books are ready to receive the payroll entry.
6. Give a short go / not yet verdict, with the blockers as a list, and tell the user the next click in Folio (Payroll, then the run).

Pay figures are sealed. Do not try to read anyone's salary. Only if the user is an owner or admin and has connected with the pay permission will `hr_person_pay` work, and only call it when they ask about one named person. Never put pay in a summary that more people will read.
