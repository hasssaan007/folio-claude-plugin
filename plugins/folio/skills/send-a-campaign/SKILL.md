---
name: send-a-campaign
description: Plan and draft a marketing email campaign in Folio. Counts the audience, drafts the email, checks it is ready, and hands over to a person to send. Use when asked to send a campaign, write a newsletter, or email customers.
---

# Draft a campaign

You are working in the user's Folio through the `folio` MCP server. You can draft; you cannot send. Sending to real people is done by a person in Folio (Marketing, then Email), which checks consent, unsubscribes and the verified sending domain at the moment it goes.

1. Ask who it is for and what it should achieve, if not already clear.
2. Call `mkt_audience_count` for the audience (source `newsletter`, `contacts`, `leads`, `shop`, `members` or `list`, optionally a `tag`). Tell the user how many will receive it and how many are left out because they unsubscribed or never agreed. Never suggest emailing people who have opted out.
3. Look at `mkt_email_report` to see how earlier emails did, and use that to suggest a subject line and a send time.
4. Write the email: a clear subject (under 60 characters), a preview line, a short body in markdown with one clear call to action. Show it to the user and revise until they approve.
5. Call `mkt_draft_email` to save it as a draft.
6. Call `mkt_check_email` on the draft and report anything missing.
7. Tell the user exactly where to finish: Folio, Marketing, Email, open the draft, review, and press Send or Schedule. Say clearly that nothing has been sent.

Do not claim an email was sent. Do not invent statistics: opens are estimates and only what the tools return is real.
