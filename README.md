# CoPantry MCP

[![Listed on PickAPlugin](https://pickaplugin.com/badge/copantry.svg)](https://pickaplugin.com/p/copantry)

Connect your AI assistant to [CoPantry](https://www.copantry.com): your household's recipes,
pantry, meal plan and shopping lists.

Ask what you can cook with what you have, save a recipe from a link or a PDF, see what
expires soon, plan the week on the shared household calendar, and turn the plan into a
shopping list for what is missing. Every change appears in the CoPantry apps on web,
Android and iOS, shared with your household.

This repository holds **configuration only**: the hosted server runs at CoPantry. Nothing
is installed or executed on your machine.

| | |
|---|---|
| Endpoint | `https://api.copantry.com/mcp` (Streamable HTTP) |
| Sign-in | OAuth 2.1 with PKCE and dynamic client registration — sign in with your CoPantry account; no API key |
| Registry | [`com.copantry/copantry`](https://registry.modelcontextprotocol.io/?q=com.copantry) in the official MCP Registry |
| Docs | https://www.copantry.com/mcp |
| Privacy / Terms | https://www.copantry.com/privacy · https://www.copantry.com/terms |
| Support | info@copantry.com |

## Connect

- **Claude** (web, desktop, mobile): find CoPantry in the connectors directory — https://claude.ai/directory/connectors/copantry
- **ChatGPT**: find CoPantry in the plugin directory — https://chatgpt.com/plugins/plugin_asdk_app_6ade72d5746081919dc41ffd942dacff
- **Any assistant that accepts a remote MCP server** (Le Chat, Grok, Gemini, Perplexity, Raycast, LM Studio, Zed, VS Code…): add a custom connector with the URL `https://api.copantry.com/mcp` and sign in.
- **Claude Code:** `claude mcp add --transport http copantry https://api.copantry.com/mcp`
- **Gemini CLI:** `gemini extensions install https://github.com/copantry/copantry-mcp`
- **Codex:** add `[mcp_servers.copantry]` with `url = "https://api.copantry.com/mcp"` to `~/.codex/config.toml`

## Contents

| File | For |
|---|---|
| `server.json` | The official MCP Registry entry |
| `.mcp.json` | Plugin hosts that read an MCP config (Grok Build, Claude Code plugins) |
| `.grok-plugin/plugin.json`, `.claude-plugin/plugin.json` | Plugin manifests |
| `gemini-extension.json` | Gemini CLI extension |
| `skills/copantry/SKILL.md` | How an agent should use the CoPantry tools |
| `assets/` | The CoPantry logo |

The server's network endpoint is `api.copantry.com` only; it needs your CoPantry sign-in and
nothing else. Licence: MIT for the files here (see `LICENSE`); the CoPantry name and logo
are trademarks of Copantry Ltd.

[![M8ven Score](https://m8ven.ai/badge/mcp/copantry-copantry-mcp-s8h6y7?v=cf034a616d34a726e2916e864de5f65d&variant=verified)](https://m8ven.ai/mcp/copantry-copantry-mcp-s8h6y7?s=readme)
