# Folio for Claude (plugin and MCP connector)

Connect Claude to your Folio company. Claude signs in as you, so it can only do what you can do in Folio, and you choose what it may do.

What is here:

- `.claude-plugin/marketplace.json`: a marketplace called `folio-tools` with one plugin, `folio`.
- `plugins/folio/`: the plugin. It adds the Folio connection (`.mcp.json`) and four workflows (skills): `close-the-month`, `run-payroll`, `send-a-campaign`, `check-stock`.

The connection is `https://folio-lyart-one.vercel.app/api/mcp`. If your Folio lives somewhere else, change the address in `plugins/folio/.mcp.json`.

## Install in Claude Code

```
claude plugin marketplace add hasssaan007/folio-claude-plugin
claude plugin install folio@folio-tools
```

Then in Claude Code run `/mcp`, pick `folio`, and choose **Authenticate**. Your browser opens Folio: sign in, pick the company and what Claude may do, press Allow. The skills show up as `/folio:close-the-month`, `/folio:run-payroll`, `/folio:send-a-campaign` and `/folio:check-stock`.

## Just the connection, without the plugin

```
claude mcp add --transport http folio https://folio-lyart-one.vercel.app/api/mcp
```

## With an API key (scripts and CI)

OAuth needs a browser. For scripts, make a key in Folio under Settings, Connect Claude, API keys, keep it in an environment variable and never in a file:

```
export FOLIO_API_KEY=folio_sk_...
claude mcp add --transport http folio https://folio-lyart-one.vercel.app/api/mcp \
  --header "Authorization: Bearer $FOLIO_API_KEY"
```

`plugins/folio/mcp-apikey.json` is the same thing as a plugin config. To use it, replace `.mcp.json` with its contents. It is kept separate because a header with no key would stop the browser sign-in from working.

A key acts as the person who made it, with only the scopes ticked when it was made. Keys made before Folio 169 have the old two scopes (read, read and write) and do not reach finance, stock, people, marketing or sign.

## Claude.ai and Claude Desktop

Customize, Connectors, Add custom connector, name `Folio`, address `https://folio-lyart-one.vercel.app/api/mcp`, then Connect. Folio opens to sign you in. (Claude asks for the address to be reachable from the internet over HTTPS on port 443.)

## What Claude can reach

Tools are grouped by app and scope: `read` and `write` (projects, tasks, milestones, client updates, leads), `finance:read` and `finance:write`, `stock:read` and `stock:write`, `mfg:read`, `hr:read`, `hr:write` and `hr:pay`, `marketing:read` and `marketing:write`, `sign:read`. A write scope includes that app's read scope. `find_tools` searches the tools a connection can use.

Fixed rules:

- Money is only posted with `fin_post_entry` (balanced, whole cents) and corrected with `fin_reverse_entry`. Nothing is deleted.
- Stock changes only through counts and transfers, recorded as stock moves.
- Pay is sealed. It is returned only to an owner or admin who connected with the pay permission, one person at a time, and each opening is written into the audit log.
- Marketing emails are drafted by Claude and sent by a person in Folio.
- Signing links are never returned.
- Every call is written to Folio's audit log under the app's name and the person's.

## Disconnect

Settings, Connect Claude, Connected apps, Disconnect. It stops working immediately. Revoking a key does the same for the key.

## Check the plugin

```
claude plugin validate .
claude plugin validate ./plugins/folio
```
