# Installing the Spheron MCP server

Spheron's MCP server is hosted. Do not clone, build or run anything from this repository: it holds only documentation and client config files (a Claude Code and Cursor plugin, a Gemini CLI extension) that point at the hosted URL.

1. Add a remote MCP server with:
   - name: `spheron`
   - transport: Streamable HTTP
   - URL: `https://connect.spheron.ai/mcp`
   - no headers, no API key, no client ID or secret

   For Cline, the `cline_mcp_settings.json` entry is:

   ```json
   {
     "mcpServers": {
       "spheron": {
         "type": "streamableHttp",
         "url": "https://connect.spheron.ai/mcp"
       }
     }
   }
   ```

2. The server answers unauthenticated requests with HTTP 401 and a `WWW-Authenticate` header pointing to `https://connect.spheron.ai/.well-known/oauth-protected-resource/mcp`. The client then registers itself (OAuth dynamic client registration) and opens the Spheron sign-in page in the user's browser.

3. The user signs in to Spheron and chooses a spend limit for the connection. The user must do this step; do not try to fill in the sign-in form.

4. Check the connection by calling the `whoami` tool. It returns the signed-in account.

The user needs a Spheron account with credit and at least one SSH key saved in Settings > SSH Keys before deploying a GPU VM.
