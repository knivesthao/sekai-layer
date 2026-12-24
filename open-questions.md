# Open Questions

Only what's still undecided. Everything you need to answer is explained here, so you don't have to open other files.

**To answer:** write on the `Answer:` line, or write "ok" to accept the suggestion. Claude then updates the linked doc and moves the question to [Answered](#answered).

IDs are permanent. Don't renumber or reuse them.

---

## Needs Your Decision

Nothing right now.

## Architecture

Nothing to answer. The plan is in [architecture.md](architecture.md).

## Suggestions to Check

You asked me to come up with these. They're marked **(proposed)** in the docs, and we can tune them by playtesting.

| ID | What | Summary |
|---|---|---|
| W22 | [Scaling](architecture.md#built-to-scale-proposed) and [build order](architecture.md#build-order-proposed) | add servers as players grow. Build the browser game and Rust first, then Elixir, then Go |
| I11 | [Who drops legendaries](procedural/items.md#highest-drop-chance) | only elites and bosses, since paid players get at least a 25% chance at each one |
| C2 | [Gauge rules](gameplay/combat.md#gauge-rules-proposed) | 8 seconds to fill at the lowest speed, 3 at the highest |
| C5 | [HP, MP and damage](gameplay/combat.md#hp-mp-and-damage-proposed) | HP goes from 69 at level 1 to about 9,960 at level 100 |
| C7 | [Elements](gameplay/combat.md#elements-proposed) and [status effects](gameplay/combat.md#status-effects-proposed) | now two lists. Added Weaken (deals 25% less), Vulnerable (takes 25% more) and Empower (deals 25% more), which map advantage needed |
| C10 | [Map advantage](gameplay/combat.md#map-advantage-proposed) | attack from behind for full gauges, plus Empower for you and Vulnerable for them for 10 seconds |
| C14 | [Join range](gameplay/exploration.md#joining-a-battle) | your idea, plus a minimum of 5 tiles |
| E2 | [Respawns](gameplay/exploration.md#respawn) | regular 5 minutes, elite 30 minutes, bosses never |
| E7 | [Testable parts](gameplay/prototypes.md) | 8 prototypes, starting with battle and combos |
| S8 | [Boss ranks](procedural/bosses.md#ranks) | lieutenant, general, overlord |
| S11 | [10 themes](procedural/themes.md) | murim, superheroes, celestial court and 7 more |

## Later

| ID | What |
|---|---|
| K10 | How players get new skills. You'll decide this. Ideas: from leveling a class, from items, or from seeing another player use one |
| M6 | Phone apps, and how to handle app store fees. Store rules keep changing, so check them again then |
| P2 | The class list. Weapon × element makes 36 classes. I suggest launching with 12 |
| K1 | The full combo list. 77 element effects to design, played with 14 reusable animation pieces ([the math](gameplay/combos.md#animations)). I suggest launching with 27 |
| A1 | The final art set, once you've seen a battle running. Ninja Adventure or LPC ([compared](assets.md#which-set-to-build-on)) |
| S10 | The world-shattering bosses, based on popular myths |
| S13 | The main backstory |
| E4 | How the NPC feelings system works. The *Shadow of Mordor* nemesis system is patented in the US, so ours must be its own design |
| W8 | Speed targets for loading the game and a world, once the battle prototype gives us real numbers |
| W15 | **Building the worlds.** How we actually make them, from filling a theme's bank to a finished, playable world ([what to work out](procedural/world.md#still-to-design-building-the-worlds)) |

---

## Answered

All of these are now in the docs.

| ID | Decision | Doc |
|---|---|---|
| W1 | Player-owned worlds, plus a shared lounge | [multiplayer](gameplay/multiplayer.md#world-model) |
| W4 | Self-hosting means running your own world. Tamper checks, with a separate modded mode. Modded characters can never return | [multiplayer](gameplay/multiplayer.md#cheating-and-mods) |
| W7 | The first world takes about 10 hours | [world](procedural/world.md#regions) |
| W8 | Worlds are pregenerated in a pool, with tiers E to S by level. Paid players can generate their own | [multiplayer](gameplay/multiplayer.md#getting-a-world) |
| W9, E6 | Visitors help fight but can't change the story. The owner owns all quests | [multiplayer](gameplay/multiplayer.md#visitors) |
| W10 | Visits only while the owner is playing, unless they subscribe | [multiplayer](gameplay/multiplayer.md#world-model) |
| W11 | Conquered worlds are reset and reused last | [multiplayer](gameplay/multiplayer.md#getting-a-world) |
| W12 | No PvP for now | [multiplayer](gameplay/multiplayer.md#social-features) |
| W13 | Friends, parties, chat, emotes, trading | [multiplayer](gameplay/multiplayer.md#social-features) |
| S1 | The ability of the heavens unlocks after the first world, or can be bought | [multiplayer](gameplay/multiplayer.md#ability-of-the-heavens) |
| S2, S4 | Abandoned worlds get stronger, with better drops, and anyone can enter | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| S5 | The hero loses nothing | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| S6 | Prayer costs in-game gold, which can be bought | [party members](gameplay/party-members.md#death) |
| S7 | Actions can turn an NPC or recruit into a boss | [lore](procedural/lore.md#betrayal) |
| S9 | 10 to 15 story bosses per world | [bosses](procedural/bosses.md#ranks) |
| S10 | World-shattering bosses are a set list, placed at random | [bosses](procedural/bosses.md#ranks) |
| S11 | One theme per world | [themes](procedural/themes.md) |
| S12 | Combos and legendaries are set. The rest comes from the theme's bank | [procedural README](procedural/README.md#files) |
| P1 | "Party member" is the name | [party members](gameplay/party-members.md) |
| P3 | Recruit by quest, story, battle, tavern, lounge or purchase | [party members](gameplay/party-members.md#recruiting) |
| P4 | Switching only at taverns and special places, or anywhere if paid | [party members](gameplay/party-members.md#core-rules) |
| P5 | No loyalty. Recruits use NPC feelings, summoned ones don't | [party members](gameplay/party-members.md#moving-between-worlds) |
| P6 | Classes carry over between worlds, characters don't | [party members](gameplay/party-members.md#moving-between-worlds) |
| P7 | Mix 2 classes at level 30 and 3 at level 60 | [party members](gameplay/party-members.md#classes) |
| P8 | Unusable gear is unequipped | [party members](gameplay/party-members.md#gear) |
| P9 | Only recruits from that world have dialogue and quests | [party members](gameplay/party-members.md#moving-between-worlds) |
| P10 | No roster limit and no trading, but there's a class market | [party members](gameplay/party-members.md#recruiting) |
| C1 | Auto-battle and classes, without Brave or Default | [combat](gameplay/combat.md#auto-battle) |
| C3 | Large groups can overpower bosses, on purpose | [combat](gameplay/combat.md#multiplayer-battles) |
| C4 | Elites and bosses scale to the world owner | [combat](gameplay/combat.md#multiplayer-battles) |
| C8 | Highest luck in your own team. Everyone gets their own drops | [items](procedural/items.md#drops) |
| C9 | Movement in battle is only for show | [combat](gameplay/combat.md#targeting) |
| C11 | Characters can wait with a full gauge | [combat](gameplay/combat.md#turn-model) |
| C12 | Difficulty scales down if needed when someone leaves | [combat](gameplay/combat.md#multiplayer-battles) |
| C13 | A team wipe counts as a death, unless a paid item keeps you in | [combat](gameplay/combat.md#losing-your-whole-team) |
| C14 | Full battles lock others out | [exploration](gameplay/exploration.md#joining-a-battle) |
| K1 | Combos are decided by the skills' weapons and elements | [combos](gameplay/combos.md#what-decides-the-combo) |
| K2, K3 | Full gauges for everyone involved, plus each skill's MP | [combos](gameplay/combos.md#rules) |
| K4 | Players learn skills, not combos. Any skills can be combined | [combos](gameplay/combos.md#learning-skills) |
| K5, K7 | Cross combos need at least one of your characters. It no longer has to be the main character | [combos](gameplay/combos.md#types) |
| K6, K8 | No limit on cross combos, and paid players can borrow free players' characters | [combos](gameplay/combos.md#rules) |
| I2 | Identify through an NPC or the Heaven's Looking Glass | [items](procedural/items.md#identifying-items) |
| I3, I6 | Legendaries have a fixed power with rolled numbers, and are mostly crafted | [items](procedural/items.md#legendary-items) |
| I4 | Gloves and shoulders replace the hand slots | [items](procedural/items.md#gear-slots) |
| I5 | Permanent items have a cooldown | [items](procedural/items.md#other-items) |
| E3 | Fast travel, a world mount and a celestial mount | [exploration](gameplay/exploration.md#travel) |
| M2 | Paid benefits now have their own doc | [paid features](gameplay/paid-features.md) |
| W3 | Rust for worlds and generation, Go for web services, Elixir for connections, with one address for the app | [architecture](architecture.md) |
| W6 | Pixel art from above, with modern lighting | [genre](gameplay/genre.md#look) |
| W14 | Nobody runs an abandoned world, and it can't be claimed | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| M1 | Starting guess: $15 to $20 to buy, $4 to $5 a month | [paid features](gameplay/paid-features.md#ways-to-pay) |
| M3 | Selling power is fine. Gold and paid currency are separate. Prayers have no limit | [economy](gameplay/economy.md) |
| M4 | Free players play online, on our servers. Once there's a download, they can use it too | [paid features](gameplay/paid-features.md#ways-to-pay) |
| K9 | Every skill has a weapon, which decides the animation, and an element, which decides the effect | [combos](gameplay/combos.md#what-decides-the-combo) |
| E1 | The core loop, built around a basic story and scenarios | [core loop](gameplay/core-loop.md) |
| E5 | Factions are story only | [lore](procedural/lore.md) |
| S2 | Abandoned on the 3rd death, or the 5th if paid | [party members](gameplay/party-members.md#death) |
| S3 | A visitor's defeat costs nobody a death | [multiplayer](gameplay/multiplayer.md#visitors) |
| S14 | The final boss absorbs 10% of the hero's levels, and the hero keeps them | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| W13 | Visitors can start boss battles if the owner has paid | [multiplayer](gameplay/multiplayer.md#visitors) |
| C6 | Only class and gear bonuses can pass 99 | [combat](gameplay/combat.md#stats) |
| I1 | Four item tiers, no drawbacks | [items](procedural/items.md#tiers) |
| I7 | Two legendary tiers: droppable and craft-only. All can be crafted | [items](procedural/items.md#legendary-items) |
| M5 | No cashing out. We take a 10% fee on sales between players | [economy](gameplay/economy.md#no-cashing-out) |
| W2 | 5 players in paid worlds, counting the owner. Larger battles are for lounge events | [multiplayer](gameplay/multiplayer.md#world-model) |
| W16 | Self-hosted worlds connect through our servers. Modded play can be offline. Both wait for a desktop download | [architecture](architecture.md#later-self-hosting) |
| W17 | Abandoned worlds have no quests, and every boss is pinned on the map. Beating the final boss conquers it | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| A1 | Ninja Adventure for the prototypes | [assets](assets.md#which-set-to-build-on) |
| M6 | Browser first, on desktop and mobile. Phone apps come later | [genre](gameplay/genre.md#where-it-runs) |
| W5 | Phaser 4. It's free, including for paid games | [architecture](architecture.md#in-the-browser) |
| W18 | The browser only shows the game. All rules run on the Rust server | [architecture](architecture.md#in-the-browser) |
| W19 | Keep all three languages, built to scale | [architecture](architecture.md) |
| W20 | Buyers' worlds run on our server while they play. Self-hosting comes later | [paid features](gameplay/paid-features.md#ways-to-pay) |
| W21 | When a subscription ends, the player keeps their world but loses the paid benefits, unless they also bought the game | [paid features](gameplay/paid-features.md#ways-to-pay) |
| I10 | Free players' drop chances stop at 50% for rare and 25% for legendary. Paid players have no limit and better rates | [items](procedural/items.md#highest-drop-chance) |
| I8 | Paid players get 25 points added to every drop chance, so 1% becomes 26% | [items](procedural/items.md#highest-drop-chance) |
| I9 | Drop limits depend on the player and apply everywhere, including abandoned worlds | [items](procedural/items.md#highest-drop-chance) |
