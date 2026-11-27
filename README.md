# MapBulk for AI agents

MapBulk is a Google Maps lead scraper that adds the emails businesses publish on their own websites, plus website context, for cold outreach.

This repository connects AI agents to MapBulk. It holds the MapBulk remote MCP server configuration (`https://api.mapbulk.com/mcp`) and a skill that teaches the agent how to:
- build a lead list for a niche and location;
- confirm the credit limit before spending;
- find published emails;
- follow a list and read its results;
- export CSV, JSON or XLSX.

It works with Claude Code, Codex, Gemini CLI, OpenClaw, Hermes Agent and other clients that read Agent Skills or MCP configuration.

## What you need

- A MapBulk account: https://mapbulk.com
- **Claude.ai and ChatGPT:** add MapBulk as a connector and sign in with OAuth. No paid plan is needed, and new accounts start with welcome credits.
- **Local agents** (Claude Code, Codex, Gemini CLI, OpenClaw, Hermes): an API key from https://app.mapbulk.com, under "API, MCP & CLI". API keys need the Scale or Max plan. Put the key in the environment variable `MAPBULK_API_KEY`, never in a prompt or a file you share.

Searches and email lookups use credits: 0.5 per business and 0.5 per email found. Reading lists, results and usage is free.

## Install

**Claude Code**

```bash
claude plugin marketplace add mapbulk/mapbulk-google-maps-mcp
claude plugin install mapbulk@mapbulk
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/mapbulk/mapbulk-google-maps-mcp
```

On install, Gemini CLI asks for your MapBulk API key and stores it in the system keychain.

**Codex**

```bash
codex mcp add mapbulk --url https://api.mapbulk.com/mcp --bearer-token-env-var MAPBULK_API_KEY
```

Then copy `skills/mapbulk` into your skills folder.

**OpenClaw / Hermes Agent / other Agent Skills clients:** install the skill from `skills/mapbulk`. Add the MCP server `https://api.mapbulk.com/mcp` (Streamable HTTP) with the header `Authorization: Bearer $MAPBULK_API_KEY`.

## Files

| File | For |
| --- | --- |
| `skills/mapbulk/SKILL.md` | The skill (Agent Skills format) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `plugin.json`, `mcp.json` | Agent Plugins (Codex, ChatGPT desktop) |
| `gemini-extension.json` | Gemini CLI |

## Links

- Docs: https://mapbulk.com/docs/?article=mcp and https://mapbulk.com/auth.md
- Support: https://mapbulk.com/contact
- Privacy: https://mapbulk.com/privacy-policy
- Terms: https://mapbulk.com/terms-of-service

MapBulk is operated by Strejaru Mihai PFA. MIT licensed (this repository's files only; the MapBulk service has its own terms).
