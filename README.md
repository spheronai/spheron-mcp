# Spheron MCP server

<img src="logo.png" alt="Spheron" width="96" align="right">

Connect an AI assistant to your [Spheron](https://www.spheron.network/features/agent-gpu-sandbox/) account and deploy, check and manage GPU VMs by asking in chat. Spheron is a GPU cloud marketplace: H100, H200, B200, B300, A100, RTX and other GPUs from several providers, billed per hour in US dollars.

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spheronai-spheron-mcp-5a15de53/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spheronai-spheron-mcp-5a15de53)

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=spheron&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3Quc3BoZXJvbi5haS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Spheron-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=spheron&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fconnect.spheron.ai%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Spheron-24bfa5?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=spheron&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fconnect.spheron.ai%2Fmcp%22%7D&quality=insiders)
[![Add to LM Studio](https://files.lmstudio.ai/deeplink/mcp-install-dark.svg)](https://lmstudio.ai/install-mcp?name=spheron&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3Quc3BoZXJvbi5haS9tY3AifQ%3D%3D)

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

**One-line setup for coding agents** (Claude Code, Codex, Cursor): paste this into the agent. It installs the [Spheron CLI](https://docs.spheron.network/spheron-cli), signs you in through your browser and adds the Spheron tools for you.

```
Set up Spheron for me: fetch and follow https://app.spheron.ai/SKILL.md
```

**Claude** (web, desktop and mobile): Settings > Connectors > Add custom connector. Paste the URL and leave the client ID and secret empty.

**Claude Code**: install the Spheron plugin from this repository. In a Claude Code session (2.1.275 or later):

```
/plugin install spheron --marketplace spheronai/spheron-mcp
```

Or add the server on its own:

```bash
claude mcp add --transport http spheron https://connect.spheron.ai/mcp
```

Either way, run `/mcp`, choose `spheron` and sign in.

**ChatGPT** (Plus or higher): open Plugins, click Add > Add custom MCP server, paste the URL and choose OAuth.

**Cursor**: [Add to Cursor](https://cursor.com/install-mcp?name=spheron&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3Quc3BoZXJvbi5haS9tY3AifQ%3D%3D), or Settings > MCP > Add new MCP server, choose HTTP (streamable) and paste the URL. Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "spheron": {
      "url": "https://connect.spheron.ai/mcp"
    }
  }
}
```

**VS Code**: [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=spheron&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fconnect.spheron.ai%2Fmcp%22%7D) ([Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=spheron&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fconnect.spheron.ai%2Fmcp%22%7D&quality=insiders)), or Command Palette > MCP: Add Server > HTTP, then paste the URL. Or:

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

**Gemini CLI**: install the Spheron extension from this repository:

```bash
gemini extensions install https://github.com/spheronai/spheron-mcp
```

Then start Gemini CLI and run `/mcp auth spheron` to sign in.

**Hermes Agent**: add this entry to `~/.hermes/config.yaml`, then run `hermes mcp login spheron` and start a new session (or run `/reload-mcp`):

```yaml
mcp_servers:
  spheron:
    url: "https://connect.spheron.ai/mcp"
    auth: oauth
```

**LM Studio** (0.3.17 or later): [Add to LM Studio](https://lmstudio.ai/install-mcp?name=spheron&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3Quc3BoZXJvbi5haS9tY3AifQ%3D%3D), or open the Program tab in the right sidebar, click Install > Edit mcp.json and add the entry below. LM Studio opens your browser to sign in the first time it connects.

```json
{
  "mcpServers": {
    "spheron": {
      "url": "https://connect.spheron.ai/mcp"
    }
  }
}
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
- **Launch ready-to-use apps**: deploy an instance with a one-click app, such as Jupyter Lab or a Blender render node, and get its addresses.
- **Manage instances**: launch, stop, start, restart, rename and terminate GPU VMs and CPU nodes, and set timers that stop or terminate them on their own.
- **Run GPU clusters**: find multi-node GPU cluster offers, create a cluster with one of your SSH keys, read each node's status and SSH command, and destroy it. Spheron ES clusters can also be stopped, started and have missing nodes replaced, and spot clusters run on Spheron ES and the Spheron AI provider.
- **Work on the machine**: with the [Agent GPU Sandbox](https://www.spheron.network/features/agent-gpu-sandbox/), run commands, long training jobs and benchmarks on the GPU VM it deployed, and read and write files there.
- **Diagnose problems**: ask why an instance is stuck or failed, or how busy its GPUs are.
- **Storage and access**: create, resize, attach, detach and delete volumes, add or delete SSH keys, and set instance firewalls.
- **Saved images**: save an instance as an image, check its storage price, deploy new instances from it and delete it.
- **Account**: check balance, usage and transactions, create a team and answer team invitations.

Example requests:

```
Find the cheapest H100 with at least 2 GPUs in Europe and deploy it with my laptop SSH key.
Why is my instance "train-run-3" still deploying?
Stop every instance I am not using and tell me what it saves per hour.
Set my training instance to stop once its GPUs have been idle for 30 minutes.
Find a 2-node H100 cluster, tell me the hourly total, and create it with my laptop SSH key.
```

## Safeguards

- **Spend limit per connection**: when you connect, you choose how much the instances launched through that connection may cost per hour, all running at once. A GPU cluster counts every node. A launch or start that would go over it is refused. Only you can change it, in Settings > AI connections.
- **Total budget per connection**: optionally cap what a connection can spend over time. Instances are stopped (disk kept) when the budget is reached, after an email warning.
- **Maximum run time per instance**: optionally stop every instance launched or started through a connection after it has run 1 to 72 hours, with an email 10 minutes before.
- **What a connection cannot do**: add funds or change your payment card, see or create API keys, invite or remove team members, raise its own spend limit, budget or run time limit, request a prepaid term, or reach any admin function.
- Revoke a connection at any time in Settings > AI connections.

## Links

- Docs: [docs.spheron.network/ai-connections](https://docs.spheron.network/ai-connections)
- Spheron CLI: [docs.spheron.network/spheron-cli](https://docs.spheron.network/spheron-cli)
- Agent GPU Sandbox: [spheron.network/features/agent-gpu-sandbox](https://www.spheron.network/features/agent-gpu-sandbox/)
- Sandbox SDKs: [`spheron-sandbox`](https://pypi.org/project/spheron-sandbox/) on PyPI, [`@spheron/sandbox`](https://www.npmjs.com/package/@spheron/sandbox) on npm
- Support: info@spheron.network

Spheron is run by Beta360 Pte Ltd.
