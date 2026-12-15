[![TReaperTR · Finance apps and game systems](./assets/profile.svg)](https://reaperguild.com/)

[**Türkçe**](./README.tr.md) · [Vardenk](https://github.com/TReaperTR/Vardenk) · [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards) · [Community](https://reaperguild.com/)

I design finance tools and game systems. I use AI to help write code and tests for situations people run into, like a shopkeeper switching between household and business accounts or a player tapping a reward button twice.

I maintain two open-source projects, **Vardenk** and **ReapeR Rewards**. Both include examples you can try with fictional data.

## [Vardenk](https://github.com/TReaperTR/Vardenk) · Personal and small business finance

<img src="./assets/vardenk.svg" align="right" width="68" height="68" alt="Vardenk">

**Can someone run a shop and keep a household budget on the same phone?** Vardenk keeps those records in separate profiles. Its Turkish interface runs on Android, desktop and the web. Users can record expenses offline, search Turkish text and export spreadsheets.

I opened the source at version 8.0.0. The [development history](https://github.com/TReaperTR/Vardenk/blob/main/CHANGELOG.md) covers the earlier private versions. The first public release includes automated checks for profile separation, saved records after a restart and search across 10,000 synthetic transactions.

[Try the interactive tour in Turkish](https://treapertr.github.io/Vardenk/) · [English setup guide](https://github.com/TReaperTR/Vardenk/blob/main/README.en.md) · [Türkçe kılavuz](https://github.com/TReaperTR/Vardenk) · [Checks](https://github.com/TReaperTR/Vardenk/actions/workflows/verify.yml) · [Core modules](https://github.com/TReaperTR/Vardenk/tree/main/src/core)

## [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards) · Daily points for communities

A player checks Discord, opens a reward page on their phone and taps twice. **What should the second tap do?**

My answer is to show the original receipt. The open-source library stores one daily grant per player and community. It also handles a trickier case. When an old tab retries after midnight, the player keeps the new day’s reward.

| Try it | What to look for |
| --- | --- |
| [Run the bilingual demo](https://github.com/TReaperTR/reaper-rewards#try-it-in-a-minute) | Two requests, one receipt and a total of 10 points. |
| [Read the integration example](https://github.com/TReaperTR/reaper-rewards/blob/main/examples/bot-and-web.js) | A bot reads the status while a web session claims the reward. |
| [Inspect the tests](https://github.com/TReaperTR/reaper-rewards/blob/main/test/ledger.test.js) · [View runs](https://github.com/TReaperTR/reaper-rewards/actions/workflows/test.yml) | Eight connections compete for the same stamp in one SQLite file. |

I maintain this project. It’s a new implementation inspired by [ReapeR’s daily stamp](https://reaperguild.com/rehber/gunun-muhru). The public package uses fictional data and runs independently of the community.

## What I build for players

**[Discord bot](https://reaperguild.com/rehber/sezon)** · I build the bot for [ReapeR](https://discord.com/servers/549470467522560011), a Turkish-speaking anime and gaming community. Players check season progress, follow weekly goals and collect rewards in Discord.

**[Community website](https://reaperguild.com/hakkimizda)** · Members discover anime, take quizzes and follow their game progress on the web. The [player guides](https://reaperguild.com/rehber) explain how the systems work in Turkish.

**Roblox** · I’m working on two games in parallel. Both are in development.

The bot, website and game source code remain private. I welcome feedback in English or Turkish on [Vardenk](https://github.com/TReaperTR/Vardenk/issues/new/choose) and [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards/issues/new/choose). Use fictional data in reports.
