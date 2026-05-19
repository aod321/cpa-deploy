# CPA Deploy

Docker Compose deployment for [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) + [CPA-Manager](https://github.com/seakee/cpa-manager).

Multi-account AI proxy with round-robin load balancing and usage dashboard.

## Quick Start

```bash
# 1. Configure secrets
cp .env.example .env
# Edit .env — set a strong MANAGEMENT_KEY

# 2. Edit config.yaml
# - Set the same secret-key as MANAGEMENT_KEY
# - Add api-keys for your users
# - (Optional) Add static API keys for backend providers

# 3. Start (choose one)
# Bridge mode (default, port-mapped):
docker-compose up -d
# Host mode (recommended for servers, better OAuth callback support):
docker-compose -f docker-compose.host.yml up -d

# 4. Add backend accounts via OAuth (repeat per account)
curl -H 'Authorization: Bearer <MANAGEMENT_KEY>' \
  http://localhost:8317/v0/management/codex-auth-url
# Open the returned URL in browser, log in with your account.
```

## Services

| Service | Port | Description |
|---|---|---|
| cli-proxy-api | 8317 | AI proxy (OpenAI/Claude/Gemini/Codex compatible) |
| cpa-manager | 18317 | Management dashboard + usage analytics |

## Architecture

```
Users (api-key) ──→ CLIProxyAPI (:8317) ──→ Backend accounts (round-robin)
                         │
                         │ usage queue
                         ▼
                   CPA-Manager (:18317)
                     ├─ Account quota view
                     ├─ Per-key usage tracking
                     └─ Config management UI
```

## User Onboarding

1. Add a key to `api-keys` in `config.yaml` (or via management API)
2. Give the user:
   ```bash
   export OPENAI_BASE_URL=http://your-server:8317/backend-api/codex
   export OPENAI_API_KEY=<their-key>
   ```

## Network Modes

| File | Mode | When to use |
|---|---|---|
| `docker-compose.yml` | Bridge | Local dev, port isolation needed, or running multiple instances |
| `docker-compose.host.yml` | Host | Servers, OAuth login via SSH tunnel, simpler networking |

Host mode binds directly to the host's network stack — no port mapping needed, OAuth callbacks work seamlessly with SSH tunnels. Bridge mode uses Docker's internal network with explicit port mappings.

## Ports

| Port | Purpose |
|---|---|
| 8317 | Main API |
| 18317 | CPA-Manager dashboard |
| 8085 | Alt API |
| 1455 | Codex OAuth callback |
| 54545 | Claude OAuth callback |
| 51121 | Antigravity OAuth callback |
| 11451 | RESP usage queue |

## Volumes

| Volume | Purpose |
|---|---|
| cpa-auths | OAuth credential files |
| cpa-logs | Application logs |
| manager-data | Usage SQLite database |

## Management

- **Dashboard**: `http://your-server:18317`
- **API docs**: See [Management API](https://github.com/router-for-me/CLIProxyAPI) documentation

## License

See upstream projects for license details.
