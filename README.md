# INOSX/AITeam-mcps

Public catalog of Model Context Protocol (MCP) servers consumed by the
**AITEAM-X** desktop app. Entries listed here show up in the **MCPs →
Catalog** tab inside the app and can be installed with one click.

## Layout

`index.json` at the repo root is the single source of truth. The AITEAM-X
client fetches it via `https://raw.githubusercontent.com/INOSX/AITeam-mcps/main/index.json`
and caches it for 10 minutes per process.

Each entry has this shape:

```json
{
  "id": "stripe",
  "displayName": "Stripe",
  "description": "Public Stripe MCP server …",
  "transport": "http",
  "url": "https://mcp.stripe.com",
  "authKey": "STRIPE_API_KEY",
  "authScheme": "bearer",
  "icon": "💳",
  "tags": ["payments", "billing"],
  "homepage": "https://stripe.com/docs/mcp"
}
```

### Stdio entries

```json
{
  "id": "github",
  "transport": "stdio",
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "envKeys": ["GITHUB_PERSONAL_ACCESS_TOKEN"]
}
```

The user is prompted for each `envKeys` value at install time. Secrets are
stored in the Windows Credential Manager (via keytar), never in plain text
on disk.

### Remote entries (`http` / `sse`)

```json
{
  "id": "stripe",
  "transport": "http",
  "url": "https://mcp.stripe.com",
  "authKey": "STRIPE_API_KEY",
  "authScheme": "bearer"
}
```

`authScheme` is one of `bearer` (default), `x-api-key`, or `basic`.

## Contributing

PRs welcome — append a new entry to `mcps[]` and bump nothing else. The
client validates structure before install, so a malformed entry will be
rejected with an explicit error in the UI.

## Maintained by

INOSX, Inc. · <support@inosx.com>
