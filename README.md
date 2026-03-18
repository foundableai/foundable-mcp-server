# Foundable MCP Server

Public MCP repository for Foundable listings and publishing metadata.

## What this is

This repository is the public-facing MCP home for Foundable.

- Product: Foundable
- App URL: `https://app.foundable.xyz`
- Hosted MCP endpoint: `https://app.foundable.xyz/api/mcp`
- Discovery URL: `https://app.foundable.xyz/.well-known/mcp.json`

## Current tools

- `get_profile(slug)`
- `search_profiles(...)`
- `get_profile_schema()`

## Authentication

Hosted MCP calls require:

- Header: `x-api-key: <your_key>`
- User-managed API keys generated from the Foundable app MCP page.

## Publishing targets

This repo is intended for:

- MCP Registry server publishing metadata.
- Third-party MCP directories/listings (for example Glama).

## Registry identity

- Package name: `@foundableai/foundable-mcp-server`
- MCP name: `io.github.foundableai/foundable`

## Publish flow

1. Update version in `package.json` and `server.json`.
2. Publish npm package:
   - `npm publish --access public`
3. Authenticate publisher:
   - `mcp-publisher login github`
4. Publish to MCP Registry:
   - `mcp-publisher publish`

## Notes

- The backend/API implementation lives in the main Foundable app repository.
- This repository is focused on public MCP distribution metadata and docs.
