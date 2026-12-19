---
name: OmniRoute
description: Configure and operate an OmniRoute OpenAI-compatible AI gateway for GitHub Copilot, Codex, and other coding agents.
---

# OmniRoute

Use this skill when the user wants to:
- connect a coding agent to OmniRoute;
- route models through `http://localhost:20128/v1`;
- configure Codex or GitHub Copilot Chat;
- inspect available models, providers, quotas, health, or routing;
- deploy OmniRoute locally with Docker.

## Safety

- Never print, commit, or send API keys to chat output.
- Prefer environment variables and VS Code SecretStorage for secrets.
- Do not modify global agent configuration until the user confirms the target tool.
- Default to loopback (`127.0.0.1`) unless remote deployment is explicitly requested.
- For remote deployments, require HTTPS and a scoped token.
- Never weaken authentication or expose the dashboard publicly by default.

## Start OmniRoute

Check for an existing installation:

```bash
command -v omniroute || true
curl -fsS http://localhost:20128/v1/models >/dev/null 2>&1
```

If it is not installed, use the documented Node.js package:

```bash
npm install -g omniroute
omniroute
```

For a local coding-agent container:

```bash
docker run -d --name omniroute --restart unless-stopped --stop-timeout 40 \
  -e OMNIROUTE_MEMORY_MB=8192 --memory=10g \
  -p 127.0.0.1:20128:20128 \
  -v omniroute-data:/app/data \
  cheaperinference/omniroute:latest
```

Open `http://localhost:20128`, set a password, connect providers, and create an OmniRoute API key.

## Configure clients

OmniRoute exposes an OpenAI-compatible endpoint:

- Base URL: `http://localhost:20128/v1`
- Chat Completions: `/chat/completions`
- Responses: `/responses`
- Models: `/models`
- Default routing model: `auto`

Header authentication is preferred:

```http
Authorization: Bearer $OMNIROUTE_API_KEY
Content-Type: application/json
```

Store the key as `OMNIROUTE_API_KEY`; never embed it in source files.

### Codex CLI

Run the interactive OmniRoute profile setup:

```bash
omniroute configure codex
```

To run directly:

```bash
omniroute run codex --model auto
```

### GitHub Copilot in VS Code

Use OmniCopilot rather than redirecting GitHub Copilot's own authentication:

```bash
code --install-extension diegosouzapw.omnicopilot
```

Then open Copilot Chat, choose `Manage Models`, select `OmniRoute`, and enable the desired models. OmniRoute must listen on `http://localhost:20128`.

VS Code settings should point to the local OmniRoute server, while the API key belongs in SecretStorage.

## Inspection commands

```bash
omniroute models
omniroute providers list
omniroute health
omniroute combo list
```

For a direct API check:

```bash
curl -fsS http://localhost:20128/v1/models \
  -H "Authorization: Bearer $OMNIROUTE_API_KEY"
```

For a minimal chat check:

```bash
curl -fsS http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer $OMNIROUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Reply with OK"}]}'
```

## MCP and remote operation

OmniRoute supports MCP over stdio and Streamable HTTP:

```bash
omniroute --mcp
omniroute mcp enable --transport streamable-http
```

For remote mode:

```bash
omniroute connect omniroute.example.com
omniroute models
omniroute configure codex
```

Use `read`, `write`, or `admin` scopes according to the least privilege the task needs.

## Troubleshooting

1. Confirm Node or Docker is available.
2. Confirm port `20128` is listening.
3. Confirm providers are connected and authenticated.
4. Confirm the OmniRoute key has access to the requested model.
5. Use `omniroute health` and dashboard logs.
6. For coding-agent `/v1/responses` workloads, use at least 8 GB of Node heap in Docker.

Do not expose provider keys in logs or generated files.
