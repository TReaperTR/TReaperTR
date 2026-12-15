[![TReaperTR · Game systems and community tools](./assets/profile.svg)](https://reaperguild.com/)

[**Türkçe**](./README.tr.md)　·　[ReapeR](https://reaperguild.com/)　·　[Discord community](https://discord.com/servers/549470467522560011)

I design game systems and build the Discord bot and website for **ReapeR**, a Turkish-speaking anime and gaming community. I’m also developing two Roblox games. I use ChatGPT and Codex to turn player scenarios into working features and tests.

## Open source · [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards)

A player checks Discord, opens a reward page on their phone and taps twice. **What should the second tap do?**

My answer is to show the original receipt. The open-source library stores one daily grant per player and community. It also handles a trickier case. When an old tab retries after midnight, the player keeps the new day’s reward.

| Try it | What to look for |
| --- | --- |
| [Run the bilingual demo](https://github.com/TReaperTR/reaper-rewards#try-it-in-a-minute) | Two requests, one receipt and a total of 10 points. |
| [Read the integration example](https://github.com/TReaperTR/reaper-rewards/blob/main/examples/bot-and-web.js) | A bot reads the status while a web session claims the reward. |
| [Inspect the tests](https://github.com/TReaperTR/reaper-rewards/blob/main/test/ledger.test.js) · [View runs](https://github.com/TReaperTR/reaper-rewards/actions/workflows/test.yml) | Eight connections compete for the same stamp in one SQLite file. |

I maintain this project. It’s a new implementation inspired by [ReapeR’s daily stamp](https://reaperguild.com/rehber/gunun-muhru). The public package uses fictional data and runs independently of the community.

## What I build for players

**[Discord bot](https://reaperguild.com/rehber/sezon)** · Players check season progress, follow weekly goals and collect rewards in Discord.

**[Community website](https://reaperguild.com/hakkimizda)** · Members discover anime, take quizzes and follow their game progress on the web. The [player guides](https://reaperguild.com/rehber) explain how the systems work in Turkish.

**Roblox** · I’m working on two games in parallel. Both are in development.

The bot, website and game source code remain private. For questions about the public library, [open an issue in English or Turkish](https://github.com/TReaperTR/reaper-rewards/issues/new/choose).
