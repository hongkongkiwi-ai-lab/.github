# Public agent skills

Choose one skill and run its command in the project where you want it available. The examples target Codex. Review the source first and follow the linked repository instructions for any separate CLI, configuration or data requirements. The two MTR entries cover the same tasks, so install only one.

| Task | Skill source | Install in this project |
| --- | --- | --- |
| Air and beach water quality | [hongkong-pollution-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-pollution-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-pollution-skill --skill hongkong-pollution-skill -a codex` |
| Airport flights and terminals | [hongkong-airport-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-airport-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-airport-skill --skill hongkong-airport-skill -a codex` |
| City and minibus arrivals | [hongkong-bus-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-bus-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-bus-skill --skill hongkong-bus-skill -a codex` |
| Cross-border travel and queues | [hongkong-chinabus-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-chinabus-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-chinabus-skill --skill hongkong-chinabus-skill -a codex` |
| Cultural events | [hongkong-events-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-events-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-events-skill --skill hongkong-events-skill -a codex` |
| Ferry timetables and departures | [hongkong-ferry-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-ferry-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-ferry-skill --skill hongkong-ferry-skill -a codex` |
| Git and GitHub attribution review | [shameless](https://github.com/hongkongkiwi-ai-lab/no-shameless-promotion/blob/HEAD/.agents/skills/shameless/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/no-shameless-promotion --skill shameless -a codex` |
| Horse racing fixtures and results | [hongkong-jockeyclub-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-jockeyclub-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-jockeyclub-skill --skill hongkong-jockeyclub-skill -a codex` |
| Local browser session transfer for one site | [cookie-bridge](https://github.com/hongkongkiwi-ai-lab/cookie-bridge/blob/HEAD/skills/cookie-bridge/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/cookie-bridge --skill cookie-bridge -a codex` |
| MTR and ferries, alternate skill name | [mtr-hk](https://github.com/hongkongkiwi-ai-lab/hongkong-mtr-skill/blob/HEAD/skills/mtr/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-mtr-skill --skill mtr-hk -a codex` |
| MTR trains, buses and ferries | [hongkong-mtr-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-mtr-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-mtr-skill --skill hongkong-mtr-skill -a codex` |
| Ma Wan and Park Island transport | [ma-wan-bus](https://github.com/hongkongkiwi-ai-lab/hongkong-pitcl-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-pitcl-skill --skill ma-wan-bus -a codex` |
| Public leisure facilities | [hongkong-lcsd-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-lcsd-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-lcsd-skill --skill hongkong-lcsd-skill -a codex` |
| Restaurant search | [hongkong-restaurant-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-restaurant-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-restaurant-skill --skill hongkong-restaurant-skill -a codex` |
| Weather forecasts and warnings | [hongkong-weather-skill](https://github.com/hongkongkiwi-ai-lab/hongkong-weather-skill/blob/HEAD/SKILL.md) | `npx skills add hongkongkiwi-ai-lab/hongkong-weather-skill --skill hongkong-weather-skill -a codex` |

## Maintain a skill

Follow the [packaging guide](RELEASING.md#public-agent-skills) to test the install and include an archive with releases. [Skills.sh](https://skills.sh/docs/faq) and [SkillsMP](https://skillsmp.com/about) index independently. A working GitHub install can precede a directory listing.
