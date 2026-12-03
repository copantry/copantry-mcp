# Installing CoPantry (for AI agents such as Cline)

CoPantry is a **hosted remote MCP server**. There is nothing to install, build or run locally,
and no API key to create.

1. Add a remote MCP server named `copantry` with the URL `https://api.copantry.com/mcp`
   (transport: Streamable HTTP). For Cline, add it to `cline_mcp_settings.json`:

   ```json
   {
     "mcpServers": {
       "copantry": {
         "type": "streamableHttp",
         "url": "https://api.copantry.com/mcp"
       }
     }
   }
   ```

2. On first use the client opens CoPantry's sign-in page in the browser (OAuth 2.1 with PKCE and
   dynamic client registration). The user signs in with their CoPantry account — free sign-up at
   https://app.copantry.com — and clicks **Allow**.
3. Check the connection by calling `list_pantry` or `search_recipes`.

Clients that cannot do OAuth can use a CoPantry API key instead (created in the CoPantry app under
AI agents), sent as `Authorization: Bearer <key>`.

Docs: https://www.copantry.com/mcp
