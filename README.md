# Stadiq MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-snenenenenenene-stadiq-mcp-server-1e4f1eb5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-snenenenenenene-stadiq-mcp-server-1e4f1eb5)

An [MCP](https://modelcontextprotocol.io) server for the [Stadiq](https://stadiq.app?utm_source=github&utm_medium=directory&utm_campaign=listing-2026-10) API: road works, De Lijn transit disruptions, air quality and operations briefings for any point in Flanders.

[Glama connector](https://glama.ai/mcp/connectors/io.github.snenenenenenene/stadiq) · [Glama server listing and quality score](https://glama.ai/mcp/servers/snenenenenenene/stadiq-mcp-server)

The hosted server (0.1.6) exposes seven public tools over Streamable HTTP without a key. In Claude, add a custom connector with `https://stadiq.app/api/mcp`. In Claude Code, run:

```sh
claude mcp add --transport http stadiq https://stadiq.app/api/mcp
```

See the [install guide](https://stadiq.app/developers/mcp) for the public tools and other clients. The table below describes the older source in this mirror. The published npm package (0.1.4) also includes `stadiq_history`.

Registry name: `io.github.snenenenenenene/stadiq` · npm: [`stadiq-mcp`](https://www.npmjs.com/package/stadiq-mcp)

## Tools

| Tool | What it returns |
| --- | --- |
| `stadiq_locations` | The saved locations on the account behind your API key, with ids and coordinates. |
| `stadiq_disruptions` | Road works within 2 km of a point and De Lijn disruptions affecting it, plus counts of active, planned and imminent works. |
| `stadiq_air_quality` | The latest NO2/PM reading from the nearest IRCELINE station, compared to WHO and EU limits, and whether the point is inside the Antwerp low-emission zone. |
| `stadiq_briefing` | A briefing for a point: risk level, key facts, the best and worst windows in the next 24 hours, and the next rush-hour NO2 peak. |

The location tools take either `locationId` (from `stadiq_locations`) or both `lat` and `lng`. Coordinates must be inside Flanders.

## Local install (stdio)

You need Node.js 20 or newer and a Stadiq API key. Get a free developer key at [stadiq.app/developers](https://stadiq.app/developers).

### Claude Code

Set `STADIQ_API_KEY` in the environment that launches Claude Code using your secret manager. Keep it out of shell history and project files. Use this user-scoped setup instead of the hosted command above:

```sh
claude mcp add --scope user stadiq -- npx -y stadiq-mcp@0.1.4
```

For other stdio clients, configure `npx` with arguments `-y` and `stadiq-mcp@0.1.4` in your private user settings and pass the key through the client’s secret settings.

## Configuration

| Variable | Required | Default | Notes |
| --- | --- | --- | --- |
| `STADIQ_API_KEY` | yes | | Your Stadiq API key (`sq_live_...`). |
| `STADIQ_BASE_URL` | no | `https://stadiq.app` | API host. |

## Develop

```sh
npm install
npm test                          # protocol smoke test
```

## Links

- [Stadiq](https://stadiq.app?utm_source=github&utm_medium=directory&utm_campaign=listing-2026-10)
- [API docs](https://stadiq.app/api-docs)
- [MCP setup guide](https://stadiq.app/developers/mcp)

## License

[MIT](LICENSE) © 2026 Okapi Works
