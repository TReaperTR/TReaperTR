[![TReaperTR · Systems designer. A traveller holds a lantern above a bridge at sunset.](./assets/profile-en.png)](https://reaperguild.com/)

[**Türkçe**](./README.tr.md) · [Kahya Jr.](./reaper/README.md) · [ReapeR RPG](./roblox/reaper/README.md) · [Tidebound Rails](./roblox/tidebound-rails/README.md) · [AetherPlayer](https://github.com/TReaperTR/aether-player) · [Vardenk](https://treapertr.github.io/Vardenk/)

I build the Discord bot and website for [ReapeR](https://reaperguild.com/hakkimizda), a Turkish anime and gaming community. Players keep the same character and progress as they move between the two. I also design two games on Roblox, an action RPG and a tower defense game.

## Kahya Jr. · ReapeR’s Discord bot

**If two parties enter the same dungeon, whose decision counts?** Kahya Jr. opens a Discord thread for each expedition. The party’s chat, encounters, choices and results stay together. The other group can take a completely different route.

<a href="https://reaperguild.com/rehber/komutlar"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/TReaperTR/TReaperTR/main/assets/kahya-mobile-en.png"><img alt="The ReapeR guide covers 46 commands, 16 dungeon types, 6 character classes and 6 professions." src="./assets/kahya-en.png"></picture></a>

| Inside Discord | What players and staff can do |
| --- | --- |
| [Hunter](https://reaperguild.com/rehber/rpg) | Pick a class and gear in `/hunter`. Track your hunts in the `/avlan` bestiary. |
| [Arena](https://reaperguild.com/rehber/arena) and [Tower](https://reaperguild.com/rehber/kule) | Duel, team up for 2v2, or choose a route through the 20 floors of Hiçlik Kulesi. |
| [Clans](https://reaperguild.com/rehber/klanlar) | Start a clan, upgrade buildings, join caravans and compete for territory on the Ancient Map. |
| [Crafting](https://reaperguild.com/rehber/meslekler) and [trade](https://reaperguild.com/rehber/pazar) | Gather materials, post buy orders, bid in auctions or send items with the recipient’s approval. |
| [Party games](https://reaperguild.com/rehber/vampir) | Guess the anime, character, film or series in `/tahmin-et`, or play Vampir Köylü in voice chat. |
| [Community](https://reaperguild.com/rehber/komutlar) | Members manage rooms and report issues. Staff run events, take attendance and moderate the server. |

**[Explore Kahya Jr. in detail](./reaper/README.md)** · [All 46 commands](https://reaperguild.com/rehber/komutlar) · [Player guides in Turkish](https://reaperguild.com/rehber)

## ReapeR on the web

A party can form a [dungeon lobby](https://reaperguild.com/rehber/zindan) on the website and start its run in Discord. I use TypeScript and discord.js for the bot and Next.js for the site. Both use the same player records in PostgreSQL.

Away from the game, members [track anime and manga](https://reaperguild.com/rehber/anime-takibi), [share recommendations](https://reaperguild.com/rehber/sosyal-akis), [build tier lists](https://reaperguild.com/rehber/araclar) and [take quizzes](https://reaperguild.com/rehber/quiz).

## Roblox

I’m designing both games in English and Turkish. Neither is open to the public yet. Select a cover to explore the game.

[![ReapeR cover illustration. A traveller follows a floating lantern toward a dungeon gate by the harbor.](./assets/reaper-harbor.png)](./roblox/reaper/README.md)

**[ReapeR](./roblox/reaper/README.md) · 3D action RPG**

Two quick taps, then one long ring. Beacon knows that sound. Borak, the missing blacksmith, is calling for help from the Bone Crypt. Track him down solo or with friends. As the missing craftspeople return to the harbor, their workshops reopen.

[Explore the first rescue and six character classes →](./roblox/reaper/README.md)

[![Tidebound Rails cover illustration. A train with glowing windows crosses a viaduct over the sea at midnight.](./assets/tidebound-rails.png)](./roblox/tidebound-rails/README.md)

**[Tidebound Rails](./roblox/tidebound-rails/README.md) · Single-player tower defense**

A train missing for twelve years returns at midnight. A ticket on board bears your name and tomorrow’s date. As you follow the train, each crew you leave behind keeps defending its station. If you take your best hero with you, who holds the first line?

[Meet the first two crews and explore the junction →](./roblox/tidebound-rails/README.md)

## Open source

### [AetherPlayer](https://github.com/TReaperTR/aether-player)

<img align="right" width="94" alt="AetherPlayer obsidian squircle icon with a geometric A play prism" src="./assets/aether-player.png">

A fast, lightweight Windows desktop app I built for watching movies and series with Stremio. It finds the fastest free streams without needing a paid Debrid service, switches across up to five backup sources automatically if one stalls, and plays inside a clean, borderless cinema player. Sync your Stremio library with automatic local backups, follow upcoming episodes on a release calendar, pick self-healing Turkish subtitles from four free sources, or translate English subtitles into natural Turkish in seconds with AI.

Available as a portable Windows download at [version 0.4.0](https://github.com/TReaperTR/aether-player/releases/tag/v0.4.0). Browse immediately as a guest, or connect your Stremio account in one click.

[Download v0.4.0](https://github.com/TReaperTR/aether-player/releases/tag/v0.4.0) · [Screenshots & features](https://github.com/TReaperTR/aether-player#screenshots) · [Changelog](https://github.com/TReaperTR/aether-player/blob/main/CHANGELOG.md)

### [Vardenk](https://github.com/TReaperTR/Vardenk)

<img align="right" width="94" alt="A home above a small shop" src="./assets/shop.png">

I built Vardenk for shopkeepers who manage a household budget and a cash register on one phone. Records stay on the device, with separate profiles for home and work. The Turkish app supports offline entries, Turkish text search and spreadsheet export on Android, desktop and the web.

I opened the source at [version 8.0.0](https://github.com/TReaperTR/Vardenk/blob/main/CHANGELOG.md). Tests cover profile separation, saved records after a restart and search across 10,000 synthetic transactions.

[Try a purchase and a sale](https://treapertr.github.io/Vardenk/) · [Setup in English](https://github.com/TReaperTR/Vardenk/blob/main/README.en.md) · [Automated checks](https://github.com/TReaperTR/Vardenk/actions/workflows/verify.yml)

### [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards)

<img align="right" width="94" alt="A reward chest with one stamped coin" src="./assets/rewards.png">

A standalone Node.js and SQLite library I wrote around one idea from [ReapeR’s daily rewards](https://reaperguild.com/rehber/gunun-muhru). Tap twice and both requests return the same receipt. Points are added once. Retrying yesterday’s request after midnight leaves today’s reward available.

[Run the bilingual demo](https://github.com/TReaperTR/reaper-rewards#try-it-in-a-minute) · [Bot and web example](https://github.com/TReaperTR/reaper-rewards/blob/main/examples/bot-and-web.js) · [Concurrency tests](https://github.com/TReaperTR/reaper-rewards/blob/main/test/ledger.test.js)

---

The Roblox games, Kahya Jr. and the community website have private source code. I use AI to help write code and tests.

Feedback in English or Turkish is welcome on [AetherPlayer](https://github.com/TReaperTR/aether-player/issues/new), [Vardenk](https://github.com/TReaperTR/Vardenk/issues/new/choose) and [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards/issues/new/choose). Please use fictional data in examples.
