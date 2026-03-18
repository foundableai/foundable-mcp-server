# Foundable MCP Server

Public MCP home for Foundable: docs, examples, and publishing metadata.

## Overview

Foundable lets service businesses publish structured profiles that AI systems can read and use.
This MCP server exposes those profiles through standard MCP tools over HTTP.

- Product: `Foundable`
- App URL: `https://app.foundable.xyz`
- Hosted MCP endpoint: `https://app.foundable.xyz/api/mcp`
- Discovery URL: `https://app.foundable.xyz/.well-known/mcp.json`
- Docs page: `https://app.foundable.xyz/mcp`
- OpenAPI: `https://app.foundable.xyz/api/openapi.json`

## Why this exists

This repo is the public distribution surface for Foundable MCP:

- Publish in MCP registries/directories.
- Provide clear integration docs for developers.
- Keep MCP identity/version metadata in one place.

> The app/backend implementation lives in the main product repository (`foundable-app`).

## Tooling exposed

| Tool | Purpose | Input |
| --- | --- | --- |
| `get_profile` | Fetch one profile by slug | `{ "slug": "string" }` |
| `search_profiles` | Search profiles by text/category/location | `{ "query?": "string", "category?": "string", "location?": "string" }` |
| `get_profile_schema` | Return supported profile field names | `{}` |

## Best-fit use cases

- AI assistants recommending coaches/consultants/agencies by geography or specialty.
- Internal copilots enriching leads with profile context before outreach.
- AI workflows that need a compact, machine-safe profile schema.
- Search + retrieval pipelines that need structured business data with stable fields.

## Security and data model notes

- Hosted MCP requires an API key via `x-api-key`.
- API keys are user-generated in Foundable (`/mcp` page).
- Tool outputs are public-safe; internal owner identifiers are excluded from MCP responses.
- HTTP endpoint is rate-limited.

## Quick Start (2 minutes)

### 1) Generate your API key

1. Sign in to Foundable.
2. Open `https://app.foundable.xyz/mcp`.
3. Generate/copy your API key.

### 2) Verify server connectivity

```bash
curl -sS https://app.foundable.xyz/api/mcp \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"initialize",
    "params":{}
  }'
```

### 3) List tools

```bash
curl -sS https://app.foundable.xyz/api/mcp \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/list"
  }'
```

### 4) Call a tool

```bash
curl -sS https://app.foundable.xyz/api/mcp \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{
      "name":"search_profiles",
      "arguments":{
        "query":"growth consultant",
        "location":"saudi"
      }
    }
  }'
```

## JSON-RPC methods supported

- `initialize`
- `tools/list`
- `tools/call`
- `ping`

## Client setup examples

### Claude Desktop

```json
{
  "mcpServers": {
    "foundable": {
      "type": "http",
      "url": "https://app.foundable.xyz/api/mcp",
      "headers": {
        "x-api-key": "PASTE_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### Cursor / custom MCP HTTP clients

Use:

- URL: `https://app.foundable.xyz/api/mcp`
- Header: `x-api-key: <YOUR_API_KEY>`
- Protocol: JSON-RPC 2.0

## Common response patterns

- `401 Unauthorized` -> missing/invalid `x-api-key`
- `429 Too Many Requests` -> rate limit hit (check `Retry-After`)
- JSON-RPC `-32600` -> invalid JSON-RPC request shape
- JSON-RPC `-32601` -> method not found
- JSON-RPC `-32602` -> invalid tool params

## Local development note

For local-only non-production testing, insecure MCP key bypass can be enabled in app development:

- `ALLOW_INSECURE_LOCAL_MCP=true`
- Only applies to local requests and non-production mode.

Do not use this in production.

## Discovery and listing links

- MCP Discovery JSON: `https://app.foundable.xyz/.well-known/mcp.json`
- MCP docs page: `https://app.foundable.xyz/mcp`
- Public API docs: `https://app.foundable.xyz/api-docs`

## Registry identity

- Package: `@foundableai/foundable-mcp-server`
- MCP name: `io.github.foundableai/foundable`
- Repository: `https://github.com/foundableai/foundable-mcp-server`

## Publish to MCP Registry

### Prereqs

- Node.js
- npm account
- GitHub account
- `mcp-publisher` installed

### Steps

1. Bump version in both:
   - `package.json`
   - `server.json`
2. Publish npm package:
   - `npm publish --access public`
3. Authenticate:
   - `mcp-publisher login github`
4. Publish metadata:
   - `mcp-publisher publish`

## Publish to directories (example: Glama)

Submit both listing types when possible:

- **Server listing**: source/repo metadata.
- **Connector listing**: hosted endpoint (`https://app.foundable.xyz/api/mcp`).

Keep the same description, tool list, and docs links across all listings.

## FAQ

### Is this MCP endpoint public?
Yes, it is internet-accessible, but usage is authenticated with API keys.

### Can I query private user-only fields?
No. MCP output is sanitized for safe external consumption.

### Where do I request new tools?
Open an issue in this repo or contact Foundable via `foundable.xyz`.
