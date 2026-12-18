# Biggy AI tools

Plugins that connect AI tools to [Biggy](https://www.bigpanda.io/our-product/ai-incident-assistant/),
BigPanda's AI agent for IT operations teams.

## What is here

| Folder    | What it is                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------------ |
| `claude/` | The Biggy plugin for Claude (claude.ai, Cowork and Claude Code). See its [README](./claude/README.md). |

The plugin contains only text and its icon: skills, a README and the address of the Biggy MCP server
(`https://mcp.biggy.io/mcp`). It has no hooks, no scripts and no local server.

## Install in Claude Code

```bash
claude plugin marketplace add bigpandaio/biggy-ai-tools
claude plugin install biggy@bigpanda-biggy
```

Then run `/mcp`, choose `biggy` and sign in with your Biggy account.

## These files are generated

BigPanda generates every file in this repository from one source. Do not edit a file here, and do not
open a pull request against it: the next release replaces the files. Report a problem at
<https://www.bigpanda.io/customer-support/> or `support@bigpanda.io`.

## License

MIT. See [LICENSE](./LICENSE).
