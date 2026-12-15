[← TReaperTR](../README.md)　·　[Türkçe](./README.tr.md)　·　[Discord community](https://discord.com/servers/549470467522560011)　·　[Command guide](https://reaperguild.com/rehber/komutlar)

# An evening with Kahya Jr. on ReapeR

One friend needs a dungeon party. Another wants to check an auction. You came to voice chat for a quick guessing game. Kahya Jr. is the Discord bot I build for [ReapeR](https://reaperguild.com/hakkimizda) to let people play at their own pace in the same server. The linked player guides are in Turkish.

## How a party enters a dungeon

[![Meet in a web lobby, gather in a voice room and make decisions in the expedition’s Discord thread.](../assets/expedition-en.png)](https://reaperguild.com/rehber/zindan)

1. **Find a party on the web.** Browse dungeons by party size, time or the item you want. The first six dungeon types let you create or join a lobby from the website.
2. **Get ready in Discord.** Everyone joins the same voice room and marks themselves ready. The run starts from the Discord dungeon panel. Open `/hunter` → Aktiviteler → Savaşlar → Zindan to get there.
3. **Decide together.** The bot opens a thread for the expedition. The group sees the encounter, action buttons and chat in one place. When results are delivered, the thread is archived. If Discord can’t open a thread, the run continues on its channel card.

Two parties might enter the same dungeon at the same time. I keep each conversation and set of decisions tied to the party’s own expedition. That lets one team take a risk while the other plays it safe.

[Dungeon guide](https://reaperguild.com/rehber/zindan) · [A new player’s first week](https://reaperguild.com/rehber/baslangic)

## Different paths for one character

- **First hunt.** Open `/hunter` to choose a warrior, assassin, mage, healer, tank or archer. Assign skills and equip your character. The bestiary in `/avlan` tracks the creatures you encounter. [Classes](https://reaperguild.com/rehber/rpg) · [Gate hunts](https://reaperguild.com/rehber/avlan) · [Shadow army](https://reaperguild.com/rehber/golge-ordusu)
- **Competition.** Choose a duel or a 2v2 match in `/arena`. Pick your move and its target each turn. Solo and team matches have separate rankings. [Arena](https://reaperguild.com/rehber/arena)
- **Exploration.** Choose a route through 20 floors with `/kule`. In Threat Operations, make field decisions and see how different groups of enemies respond. [Tower](https://reaperguild.com/rehber/kule) · [Threat Operations](https://reaperguild.com/rehber/boss)
- **Seasons.** Open `/sezon` to compare this week’s standings with your monthly reward track. Only points earned that week count toward the weekly ranking. [Season guide](https://reaperguild.com/rehber/sezon)

## From a mine to a market

A miner gathers materials through `/meslek`. A player looking for those materials posts a buy order in `/pazar`. Sellers can set a fixed price or start an auction. Two friends who already have an agreement can use `/takas` for a direct transfer that requires the recipient’s approval.

Clans build together, run caravans and compete for territory. One group can focus on a hunting goal while another advances the clan’s weekly mission.

[Professions](https://reaperguild.com/rehber/meslekler) · [Blacksmith](https://reaperguild.com/rehber/demirci) · [Market](https://reaperguild.com/rehber/pazar) · [Clans](https://reaperguild.com/rehber/klanlar) · [Clan objectives](https://reaperguild.com/rehber/klan-cepheleri)

## For people who came to chat

**A quick game with friends.** Start a five-image round of `/tahmin-et`. Play individually or split into two equal teams. Mix anime, characters, movies and TV shows in the same quiz. For a longer game, [Vampir Köylü](https://reaperguild.com/rehber/vampir) brings hidden roles, night decisions and daytime debate to voice chat.

**Rooms and profiles.** Use `/ozel-oda` to set up a time-limited room for five and manage its members and shared points pool. Check time in voice channels with `/ses`, compare chat activity over different periods with `/mesaj` and see your profile with `/bilgi`.

**Server staff.** Members use `/rapor` to report problems. Depending on their roles, staff can run events, take attendance, track assignments and review moderation records. The [46 documented commands](https://reaperguild.com/rehber/komutlar) include both member and staff tools.

## What is open source?

Kahya Jr. and the [ReapeR website](https://reaperguild.com/) share player records. I use TypeScript and discord.js for the bot, Next.js for the website and PostgreSQL for storage.

The bot and the website have private source code. [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards) is a separate library I wrote around one daily reward mechanic. You can try the interaction between a bot and a web page using fictional data, without a Discord account or member records.

[How to join](https://reaperguild.com/rehber/katil) · [All player guides](https://reaperguild.com/rehber) · [Back to my profile](../README.md)
