# Biggy

Biggy is BigPanda's AI agent for IT operations teams. This plugin connects Claude to your Biggy organization and teaches Claude how to work an incident with it: what is open and getting worse, what changed before a service degraded, who is on call, and where the runbook is.

Every answer comes from the ITSM, on-call, observability and knowledge tools your organization already connected to Biggy. Every request runs with your own Biggy permissions and is attributed to you.

## What you need

- A Biggy account in an organization that allows AI clients. If your team does not use Biggy yet, start at <https://www.bigpanda.io/our-product/ai-incident-assistant/>.
- Organizations hosted in the EU do not use this plugin. Follow the custom connector steps at <https://app.eu.biggy.io/connect> instead.

## Set it up

1. Install the plugin.
2. Connect the Biggy connector. On claude.ai and in Cowork it is listed under Connectors on the plugin's page. In Claude Code, run `/mcp`, choose `biggy` and authenticate.
3. Sign in with your own Biggy account when the browser opens.

## Use it

Ask in plain language. For example:

- What incidents are open right now, and which ones are getting worse?
- Which changes deployed in the last 24 hours could explain the database latency?
- Who is on call for the payments service right now?
- Find the runbook for restarting the checkout service.
- Draft an executive summary of today's major incident for leadership.

## What is in the plugin

| Skill | Use it to |
| --- | --- |
| `investigate-incident` | Find what is broken, how bad it is and the likely cause |
| `find-related-changes` | Rank the recent changes that could explain a problem |
| `check-on-call` | See who is on call for a team or a service |
| `find-runbook` | Find the documented procedure or knowledge article for a task |
| `summarize-incident` | Write a status update, a handoff note or an executive summary |
| `propose-action` | Ask Biggy to change something, which runs only after you approve it |
| `get-started` | Connect Biggy, learn what to ask and fix a connection that does not work |

The connector is the Biggy MCP server at `https://mcp.biggy.io/mcp`. Its main tools are `ask_biggy` (questions and investigation, read-only) and `get_conversation` (read an answer again or wait for a long one). Your organization's settings decide which direct lookup tools are listed, such as `who_is_on_call`, `find_related_changes` and `search_knowledge`.

## Actions need your approval

Questions are read-only. When the `ask_biggy_act` tool is available on your connection, Biggy can also propose a change, such as an update to a ticket or a page to a team. Biggy shows the plan and waits. Nothing runs until you approve it yourself.

## Data and privacy

- The plugin contains only text and its icon: skills, this README and the connector address. It has no hooks, no scripts and no local server, and it runs no code on your computer.
- When Claude calls a Biggy tool, Claude sends your question, and the conversation id for a follow-up, to `https://mcp.biggy.io/mcp` over HTTPS. You sign in through OAuth at `https://app.biggy.io`. The plugin holds no password, token or API key.
- Biggy reads from the tools your organization connected and returns the answer with links to the sources. Biggy keeps the conversation in your Biggy organization, where you can open it again.
- The plugin sends data to no other service.

Privacy policy: <https://app.biggy.io/privacy>. Terms: <https://www.bigpanda.io/terms-of-service/>.

## Support

<https://www.bigpanda.io/customer-support/> or `support@bigpanda.io`. Product documentation: <https://docs.bigpanda.io/en/ai-incident-assistant--ia->.

## License

MIT. See `LICENSE`.
