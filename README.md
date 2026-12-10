# Spheron MCP server

<img src="logo.png" alt="Spheron" width="96" align="right">

Connect an AI assistant to your [Spheron](https://www.spheron.network/features/agent-gpu-sandbox/) account and deploy, check and manage GPU VMs by asking in chat. Spheron is a GPU cloud marketplace: H100, H200, B200, B300, A100, RTX and other GPUs from several providers, billed per hour in US dollars.

This is a hosted, remote MCP server. There is nothing to install or run:

```
https://connect.spheron.ai/mcp
```

- Transport: Streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration. You sign in with your Spheron account once; there is no API key to create or paste.
- Registry name: [`ai.spheron/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.spheron/mcp) in the official MCP Registry

## Before you connect

- A Spheron account with credit on it ([sign up](https://app.spheron.ai)).
- At least one SSH key saved in Settings > SSH Keys, so the assistant can launch instances you can log in to.
- A client that supports remote MCP servers with OAuth sign-in.

## Connect a client

Every client uses the same URL: `https://connect.spheron.ai/mcp`. After you add it, sign in to Spheron in the browser window that opens and choose a spend limit for the connection.

**Claude** (web, desktop and mobile): Settings > Connectors > Add custom connector. Paste the URL and leave the client ID and secret empty.

**Claude Code**

```bash
claude mcp add --transport http spheron https://connect.spheron.ai/mcp
```

**ChatGPT**: Settings > Apps and connectors > Advanced, turn on developer mode. Click Create, paste the URL and choose OAuth.

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=spheron&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3Quc3BoZXJvbi5haS9tY3AifQ==), or Settings > MCP > Add new MCP server, choose HTTP (streamable) and paste the URL. Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "spheron": {
      "url": "https://connect.spheron.ai/mcp"
    }
  }
}
```

**VS Code**: Command Palette > MCP: Add Server > HTTP, then paste the URL. Or:

```bash
code --add-mcp '{"name":"spheron","type":"http","url":"https://connect.spheron.ai/mcp"}'
```

**Codex CLI**

```bash
codex mcp add spheron --url https://connect.spheron.ai/mcp
```

```bash
codex mcp login spheron
```

**Cline**: open the MCP Servers panel, choose Configure MCP Servers and add this entry to `cline_mcp_settings.json`:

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

**Other clients**: add the URL in any client that supports remote MCP servers with OAuth.

## What the assistant can do

- **Find capacity**: search GPU offers and CPU nodes by GPU model, count, price and region.
- **Manage instances**: launch, stop, start, restart, rename and terminate GPU VMs and CPU nodes, and set timers that stop or terminate them on their own.
- **Work on the machine**: with the [Agent GPU Sandbox](https://www.spheron.network/features/agent-gpu-sandbox/), run commands, long training jobs and benchmarks on the GPU VM it deployed, and read and write files there.
- **Diagnose problems**: ask why an instance is stuck or failed, or how busy its GPUs are.
- **Storage and access**: create, resize, attach, detach and delete volumes, add or delete SSH keys, and set instance firewalls.
- **Account**: check balance, usage and transactions, create a team and answer team invitations.

Example requests:

```
Find the cheapest H100 with at least 2 GPUs in Europe and deploy it with my laptop SSH key.
Why is my instance "train-run-3" still deploying?
Stop every instance I am not using and tell me what it saves per hour.
Set my training instance to stop once its GPUs have been idle for 30 minutes.
```

## Safeguards

- **Spend limit per connection**: when you connect, you choose how much the instances launched through that connection may cost per hour, all running at once. A launch or start that would go over it is refused. Only you can change it, in Settings > AI connections.
- **Total budget per connection**: optionally cap what a connection can spend over time. Instances are stopped (disk kept) when the budget is reached, after an email warning.
- **What a connection cannot do**: add funds or change your payment card, see or create API keys, invite or remove team members, raise its own limits, or reach any admin function.
- Revoke a connection at any time in Settings > AI connections.

## Links

- Docs: [docs.spheron.network/ai-connections](https://docs.spheron.network/ai-connections)
- Agent GPU Sandbox: [spheron.network/features/agent-gpu-sandbox](https://www.spheron.network/features/agent-gpu-sandbox/)
- Sandbox SDKs: [`spheron-sandbox`](https://pypi.org/project/spheron-sandbox/) on PyPI, [`@spheron/sandbox`](https://www.npmjs.com/package/@spheron/sandbox) on npm
- Support: info@spheron.network

Spheron is run by Beta360 Pte Ltd.
