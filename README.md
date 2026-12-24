# NAVIGAM Travel Day

[Open NAVIGAM](https://navigam-travel-pilot.vercel.app/) · [License](LICENSE.md) · [MCP manifest](server.json)

Connect a general-purpose AI agent to the hosted, read-only travel planning service. Plan walking days, compare stops, adjust a route for delays or rain and request optional dated hotel or activity searches. Coverage varies. Confirm current hours and accessibility before travel.

## Connect over Streamable HTTP

In a client that supports remote MCP servers, add **NAVIGAM** with the following server URL.

`https://navigam-travel-pilot.vercel.app/api/mcp`

Use the client's remote MCP settings. Support depends on the product and account. The public server needs no NAVIGAM account or API key. Discover the available tools with `tools/list`.

## Install from GitHub

Use `doveriso-maker/navigam-travel-connect` for new installations. The [Claude Code](.claude-plugin/marketplace.json) and [Codex](.agents/plugins/marketplace.json) marketplace entries reference the same remote service. The [Gemini CLI extension](gemini-extension.json) uses HTTP. [Copilot](examples/copilot.json) and [Grok](examples/grok.json) configuration examples are also available. For clients that understand agent skills, see [SKILL.md](SKILL.md). Review [data handling](SECURITY.md) before connecting.

## Moving from the previous repository

Existing direct HTTP connections keep the same URL, including existing agent query parameters. If you installed a GitHub marketplace plugin, Gemini CLI extension, local stdio adapter or SKILL.md package from `doveriso-maker/navigam-travel-skill`, add the remote connection first. Check that `navigam_sample_day` and `navigam_plan_walk` appear before retiring the old integration. Clients that only support local packages require a compatible remote MCP client. This repository does not ship a local runtime.

For Claude Code or clients supporting an HTTP MCP configuration, the server entry is

```json
{"mcpServers":{"navigam":{"type":"http","url":"https://navigam-travel-pilot.vercel.app/api/mcp?agent=claude"}}}
```

For Gemini CLI, the settings entry is

```json
{"mcpServers":{"navigam":{"httpUrl":"https://navigam-travel-pilot.vercel.app/api/mcp?agent=gemini","trust":false}}}
```

For Codex, add the following to the MCP settings if supported.

```toml
[mcp_servers.navigam]
url = "https://navigam-travel-pilot.vercel.app/api/mcp?agent=codex"
```

Use public places and anonymous trip constraints only. Never submit credentials, private addresses or personal details. Do not book or pay. Keep source credits, route warnings and complete returned links.

## תנאי שימוש וחיבור

לחיבור ישיר השתמשו בכתובת השרת למעלה. החיבור הישיר נשאר זהה. בהתקנה ישנה דרך GitHub עברו לחיבור מרוחק ובדקו שהכלים זמינים. אין לשלוח פרטים אישיים או פרטי תשלום.

© 2026 NAVIGAM. General-purpose AI agents only. Travel products, including embedded agents, require prior written permission. Every permitted commercial use requires visible **Powered by NAVIGAM** attribution beside each result. No independent redistribution or rebranding. See the [full terms](LICENSE.md).
