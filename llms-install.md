# Installing the GameFeelings MCP server

GameFeelings is a hosted remote server. There is nothing to clone, build or run.

- URL: `https://gamefeelings.web.app/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration. An unauthenticated request gets `401` with a `WWW-Authenticate` header that points to `https://gamefeelings.web.app/.well-known/oauth-protected-resource`.

## Steps

1. Add the server to the client's MCP settings. For Cline, add this to `cline_mcp_settings.json`:

   ```json
   {
     "mcpServers": {
       "gamefeelings": {
         "type": "streamableHttp",
         "url": "https://gamefeelings.web.app/mcp"
       }
     }
   }
   ```

2. Connect. The client opens GameFeelings in the browser; the user signs in (free account) and clicks Allow.
3. If the client can't do OAuth, the user creates a personal token at https://www.gamefeelings.net/settings#token and the client sends it as a header instead:

   ```json
   {
     "mcpServers": {
       "gamefeelings": {
         "type": "streamableHttp",
         "url": "https://gamefeelings.web.app/mcp",
         "headers": { "Authorization": "Bearer <token>" }
       }
     }
   }
   ```

4. Check the connection with the read-only `list_games` tool.

No API keys or environment variables are needed for the OAuth path.
