# Public agent skills

Choose a task, review its linked skill file and run the command in the project where you want to use it. The examples target Codex. Check the project README for required binaries, accounts and data sources.

[Developer tools](#developer-tools-and-everyday-tasks) · [Hong Kong](#hong-kong) · [Project directory](profile/README.md)

## Developer tools and everyday tasks

| Project and skill source | Task | Install for Codex |
| --- | --- | --- |
| [Audible MCP](https://github.com/hongkongkiwi-ai-lab/audible-mcp/blob/HEAD/SKILL.md) | Browse audiobooks and export notes | `npx skills add hongkongkiwi-ai-lab/audible-mcp --skill audible-mcp -a codex` |
| [Beacon Gateway](https://github.com/hongkongkiwi-ai-lab/beacongateway/blob/HEAD/SKILL.md) | Manage shared MCP servers | `npx skills add hongkongkiwi-ai-lab/beacongateway --skill beacongateway -a codex` |
| [Cookie Bridge](https://github.com/hongkongkiwi-ai-lab/cookie-bridge/blob/HEAD/skills/cookie-bridge/SKILL.md) | Local browser session transfer for one site | `npx skills add hongkongkiwi-ai-lab/cookie-bridge --skill cookie-bridge -a codex` |
| [Pass the Crumbs](https://github.com/hongkongkiwi-ai-lab/pass-the-crumbs/blob/HEAD/skills/pass-the-crumbs/SKILL.md) | Share source-checked project notes | `npx skills add hongkongkiwi-ai-lab/pass-the-crumbs --skill pass-the-crumbs -a codex` |
| [Pi Bridge](https://github.com/hongkongkiwi-ai-lab/pi-bridge/blob/HEAD/SKILL.md) | Run and steer a Pi coding session | `npx skills add hongkongkiwi-ai-lab/pi-bridge --skill pi-bridge -a codex` |
| [qroute](https://github.com/hongkongkiwi-ai-lab/ai-browser-search/blob/HEAD/SKILL.md) | Route local browser searches | `npx skills add hongkongkiwi-ai-lab/ai-browser-search --skill qroute -a codex` |
| [Shameless](https://github.com/hongkongkiwi-ai-lab/no-shameless-promotion/blob/HEAD/.agents/skills/shameless/SKILL.md) | Git and GitHub attribution review | `npx skills add hongkongkiwi-ai-lab/no-shameless-promotion --skill shameless -a codex` |
| [Tea for Three · Browser](https://github.com/hongkongkiwi-ai-lab/teaforthree-browser/blob/HEAD/skills/tea-browser/SKILL.md) | Request a supervised browser task | `npx skills add hongkongkiwi-ai-lab/teaforthree-browser --skill tea-browser -a codex` |
| [Tea for Three · Widgets](https://github.com/hongkongkiwi-ai-lab/teaforthree-browser/blob/HEAD/skills/tea-widgets/SKILL.md) | Create comparison tables and interactive widgets | `npx skills add hongkongkiwi-ai-lab/teaforthree-browser --skill tea-widgets -a codex` |

## Hong Kong

[Awesome Hong Kong](https://github.com/hongkongkiwi-ai-lab/awesome-hongkong) has example commands for each project. Choose one of the two MTR entries because they cover the same tasks.

| Project and skill source | Task | Install for Codex |
| --- | --- | --- |
| [Hong Kong Air Quality](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/pollution/SKILL.md) | Air and beach water quality | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-pollution-skill -a codex` |
| [Hong Kong Airport](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/airport/SKILL.md) | Airport flights and terminals | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-airport-skill -a codex` |
| [Hong Kong Buses](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/bus/SKILL.md) | City and minibus arrivals | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-bus-skill -a codex` |
| [Hong Kong Cross-Border Travel](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/chinabus/SKILL.md) | Cross-border travel and queues | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-chinabus-skill -a codex` |
| [Hong Kong Events](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/events/SKILL.md) | Cultural events | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-events-skill -a codex` |
| [Hong Kong Ferries](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/ferry/SKILL.md) | Ferry timetables and departures | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-ferry-skill -a codex` |
| [Hong Kong Jockey Club](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/jockeyclub/SKILL.md) | Horse racing fixtures and results | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-jockeyclub-skill -a codex` |
| [Hong Kong Leisure Facilities](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/lcsd/SKILL.md) | Public leisure facilities | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-lcsd-skill -a codex` |
| [Hong Kong MTR](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/mtr/SKILL.md) | MTR trains, buses and ferries | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-mtr-skill -a codex` |
| [Hong Kong MTR · Alternate skill](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/mtr/skills/mtr/SKILL.md) | MTR and ferries, alternate skill name | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill mtr-hk -a codex` |
| [Hong Kong Restaurants](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/restaurant/SKILL.md) | Restaurant search | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-restaurant-skill -a codex` |
| [Hong Kong Weather](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/weather/SKILL.md) | Weather forecasts and warnings | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill hongkong-weather-skill -a codex` |
| [Ma Wan and Park Island](https://github.com/hongkongkiwi-ai-lab/hongkong-mcp/blob/HEAD/crates/pitcl/SKILL.md) | Ma Wan and Park Island transport | `npx skills add hongkongkiwi-ai-lab/hongkong-mcp --skill ma-wan-bus -a codex` |

## Maintain a skill

Follow the [packaging guide](RELEASING.md#public-agent-skills) to test the install and include an archive with releases. [Skills.sh](https://skills.sh/docs/faq) and [SkillsMP](https://skillsmp.com/about) index independently. A working GitHub install can precede a directory listing.
