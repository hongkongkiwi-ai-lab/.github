![Hong Kong / Open source · City and code](readme.svg)

# Hongkongkiwi AI Lab

**Open tools for Hong Kong and the agents on your computer.** Check a ferry before leaving home, compare tabs in your browser or hand work to another coding agent.

[Hong Kong field guide](https://github.com/hongkongkiwi-ai-lab/awesome-hongkong) · [Install agent skills](https://github.com/hongkongkiwi-ai-lab/.github/blob/main/SKILLS.md) · [Homebrew formulas](https://github.com/hongkongkiwi-ai-lab/homebrew-tap#formulas) · [All repositories](https://github.com/orgs/hongkongkiwi-ai-lab/repositories)

## Start in Hong Kong

[Awesome Hong Kong](https://github.com/hongkongkiwi-ai-lab/awesome-hongkong) and the [Hong Kong MCP monorepo](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp) bring together twelve public projects. Each one has a terminal command, an agent skill and a Model Context Protocol (MCP) server.

| What are you planning? | Projects |
| --- | --- |
| Get across town | [Hong Kong MTR](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/mtr) · [Hong Kong Buses](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/bus) · [Hong Kong Ferries](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/ferry) |
| Catch a flight or cross the border | [Hong Kong Airport](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/airport) · [Hong Kong Cross-Border Travel](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/chinabus) |
| Spend the day on Ma Wan | [Ma Wan and Park Island](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/pitcl) · [Hong Kong Weather](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/weather) |
| Go for a swim | [Hong Kong Leisure Facilities](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/lcsd) · [Hong Kong Air Quality](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/pollution) |
| Find a performance, dinner or a race meeting | [Hong Kong Events](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/events) · [Hong Kong Restaurants](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/restaurant) · [Hong Kong Jockey Club](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/jockeyclub) |

**Try a live departures board** with Rust 1.89 or newer.

```sh
cargo install --git https://github.com/hongkongkiwi-ai-lab/hongkong-mcp hongkong-airport-skill --locked
hkia departures --limit 5
```

The same binary serves an MCP client over stdio with `hkia mcp`. The [airport guide](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/crates/airport#install) covers other installation options.

## Browsing and everyday tools

| Project | What you can do |
| --- | --- |
| [qroute](https://github.com/hongkongkiwi-ai-lab/ai-browser-search) | Send an address-bar search to a repository, bookmark or issue tracker using local rules. |
| [Tea for Three](https://github.com/hongkongkiwi-ai-lab/teaforthree-browser) | Compare tabs in an independent Chromium side panel for T3 Code. |
| [Cookie Bridge](https://github.com/hongkongkiwi-ai-lab/cookie-bridge) | Preview a site-specific test login transfer between browser profiles you control. |
| [Audible MCP](https://github.com/hongkongkiwi-ai-lab/audible-mcp) | Check your listening position and export audiobook notes to Markdown. |

## Coding agents

| Project | What you can do |
| --- | --- |
| [Pass the Crumbs](https://github.com/hongkongkiwi-ai-lab/pass-the-crumbs) | Leave notes for the next agent and check whether the files behind a note still match. |
| [Pi Bridge](https://github.com/hongkongkiwi-ai-lab/pi-bridge) | Start, inspect and steer a Pi coding session from a terminal or MCP client. |
| [AI Remote Computer](https://github.com/hongkongkiwi-ai-lab/ai-remote-computer) | Give an agent access to a designated remote desktop with per-device permissions. |
| [Shameless](https://github.com/hongkongkiwi-ai-lab/no-shameless-promotion) | Review AI vendor promotions in Git commits and GitHub posts. |
| [Command Code Fleet](https://github.com/hongkongkiwi-ai-lab/commandcode-fleet) | Route coding clients across Command Code accounts with session continuity and failover. |
| [Proxy CLI Helpers](https://github.com/hongkongkiwi-ai-lab/proxy-bin-helpers) | Run a coding CLI through pxpipe with an optional upstream proxy. |

## Gateways and infrastructure

| Project | What you can do |
| --- | --- |
| [Beacon Gateway](https://github.com/hongkongkiwi-ai-lab/beacongateway) | Share MCP servers across clients with a local Rust gateway or host HTTP tools on Cloudflare Workers. |
| [Password Manager MCP](https://github.com/hongkongkiwi-ai-lab/password-manager-mcp) | Grant scoped access to 1Password or Bitwarden vault items with approval policies. |
| [Tailscale MCP](https://github.com/hongkongkiwi-ai-lab/tailscale-mcp-rust) | Inspect devices and routes or review tailnet policy. |
| [Namecheap Domain Tools](https://github.com/hongkongkiwi-ai-lab/namecheap-domain-tools-mcp) | Review domains and DNS records with separate permissions for changes and purchases. |

## Install and maintain

- **Install a binary** from the [Hongkongkiwi AI Lab Homebrew Tap](https://github.com/hongkongkiwi-ai-lab/homebrew-tap) on macOS or Linux. It replaces the former taps for [qroute](https://github.com/hongkongkiwi-ai-lab/homebrew-ai-browser-search), [Cookie Bridge](https://github.com/hongkongkiwi-ai-lab/homebrew-cookie-bridge), [Pass the Crumbs](https://github.com/hongkongkiwi-ai-lab/homebrew-pass-the-crumbs) and [RustDesk AI Remote](https://github.com/hongkongkiwi-ai-lab/homebrew-rustdesk-ai-remote).
- **Add a skill** with the [public skill catalogue](https://github.com/hongkongkiwi-ai-lab/.github/blob/main/SKILLS.md). Each entry links to its instructions and installation command.
- **Publish a project** with the [shared release and packaging workflows](https://github.com/hongkongkiwi-ai-lab/.github/blob/main/RELEASING.md).

[Hong Kong SCAMeter](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/tree/main/docs/scameter) is planned. It does not offer a lookup service yet.

These projects are independent of the operators and services they cover. Check the latest operator notice before relying on time-sensitive information.
