<div align="center">

# Hong Kong AI Labs

**Official Hong Kong data, ready for agents.** Rust CLIs, MCP servers and agent skills for the city's flights, transport, weather, air quality, food, culture and racing.

[![Index](https://img.shields.io/badge/index-awesome--hongkong-0f766e?style=flat-square)](https://github.com/hongkong-ai-labs/awesome-hongkong)
[![MCP](https://img.shields.io/badge/protocol-MCP-5b21b6?style=flat-square)](https://modelcontextprotocol.io)
[![Rust](https://img.shields.io/badge/rust-1.89%2B-dea584?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![License](https://img.shields.io/badge/license-MIT-2563eb?style=flat-square)](https://github.com/hongkong-ai-labs/awesome-hongkong/blob/main/LICENSE)

[Install agent skills](https://github.com/hongkongkiwi-ai-lab/.github/blob/main/SKILLS.md) · [Browse the full index](https://github.com/hongkong-ai-labs/awesome-hongkong) · [All repositories](https://github.com/orgs/hongkong-ai-labs/repositories)

</div>

## What we build

Each repository packages one slice of Hong Kong — flights, trains, buses, ferries, weather, air, food, culture or racing — so an agent can answer from a source instead of a guess.

Every skill is a single Rust binary with three faces:

- **A CLI** for people and scripts, with `--json` and `--csv` output.
- **An MCP server** over stdio, for Claude, Cursor and other MCP clients.
- **A `SKILL.md`** that teaches an agent when to call which tool and what the data cannot tell it.

## Skills

| Domain | Repository | Binary | What it covers |
| --- | --- | --- | --- |
| Airport | [hongkong-airport-skill](https://github.com/hongkong-ai-labs/hongkong-airport-skill) | `hkia` | Live HKG flights, cancellations, AEL, A-route buses, trip planning, and runway in use from the official CAD ATIS. |
| MTR | [hongkong-mtr-skill](https://github.com/hongkong-ai-labs/hongkong-mtr-skill) | `mtr-hk` | Line status, delays, next trains, journey planning, fares, Light Rail, MTR Bus and station accessibility. |
| Buses | [hongkong-bus-skill](https://github.com/hongkong-ai-labs/hongkong-bus-skill) | `hkbus` | KMB/LWB, Citybus, green minibus, NLB and MTR Bus routes, stops and live arrivals. |
| Cross-border | [hongkong-chinabus-skill](https://github.com/hongkong-ai-labs/hongkong-chinabus-skill) | `hkchinabus` | Border queues, cross-border coaches, China Ferry and Macau Ferry berthings, East Rail and high-speed rail. |
| Ferries | [hongkong-ferry-skill](https://github.com/hongkong-ai-labs/hongkong-ferry-skill) | `hkferry` | HKKF and Sun Ferry routes, timetables, fares and live ETAs. |
| Ma Wan | [hongkong-pitcl-skill](https://github.com/hongkong-ai-labs/hongkong-pitcl-skill) | `mawan` | Park Island buses and ferries with timetables, fares and a combined weather/traffic/notice status. |
| Weather | [hongkong-weather-skill](https://github.com/hongkong-ai-labs/hongkong-weather-skill) | `hkweather` | Observatory readings, district rainfall, UV, warnings, and local and nine-day forecasts. |
| Air quality | [hongkong-pollution-skill](https://github.com/hongkong-ai-labs/hongkong-pollution-skill) | `hkpollution` | AQHI, pollutants, forecasts, street-level model data and official health advice. |
| Restaurants | [hongkong-restaurant-skill](https://github.com/hongkong-ai-labs/hongkong-restaurant-skill) | `hkrestaurant` | FEHD licensed restaurants, OpenRice search and nearby Foodpanda delivery. |
| Events | [hongkong-events-skill](https://github.com/hongkong-ai-labs/hongkong-events-skill) | `hkevents` | LCSD cultural programmes with exact performance dates and venues. |
| Racing | [hongkong-jockeyclub-skill](https://github.com/hongkong-ai-labs/hongkong-jockeyclub-skill) | `hkjc` | HKJC race meetings, cards, results, odds and Mark Six draws. |

The LCSD and SCAMeter repositories are created but not yet implemented.

## Install

**As an agent skill:**

```bash
npx skills add hongkong-ai-labs/hongkong-airport-skill
```

**As an MCP server:**

```json
{
  "mcpServers": {
    "hkia": { "command": "hkia", "args": ["mcp"] }
  }
}
```

**As a CLI:**

```bash
cargo install --git https://github.com/hongkong-ai-labs/hongkong-airport-skill
hkia departures --limit 10
```

## Quality

- **319 tests** across the eleven implemented skills, all passing, with `fmt`, `clippy -D warnings`, tests and a locked release build in CI on every `main`.
- **Provenance over invention**: static facts carry `source` and `checked_on`; when a live feed is unavailable the skill says so, and runway in use is never guessed from wind.
- **No scraping of closed apps**: only official or public keyless endpoints, and no consumer API means no integration (Keeta, for example).
- **MIT licensed.**

## Disclaimer

These projects are unofficial and are not affiliated with or endorsed by the Hong Kong Airport Authority, MTR, the Transport Department, the Observatory, the Environmental Protection Department, LCSD, HKJC or any transport operator. Confirm anything important with the operator.
