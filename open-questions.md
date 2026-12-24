# Open Questions

Only what's still undecided. Everything you need to answer is explained here, so you don't have to open other files.

**To answer:** write on the `Answer:` line, or write "ok" to accept the suggestion. Claude then updates the linked doc and moves the question to [Answered](#answered).

IDs are permanent. Don't renumber or reuse them.

---

## Needs Your Decision

**M4. How do free players play?**
You said buying the game lets people download it and host their own world. So how does a free player get in, and who runs their world? If we do, free players cost us money.
Suggestion: everyone downloads the same app for free, and free worlds also run on the player's device. Paying unlocks features instead of the download.
Affects: [paid features](gameplay/paid-features.md#ways-to-pay)
Answer:

**W6. Which visual style?**

| Style | Examples | Cost to make |
|---|---|---|
| Pixel art, seen from above | *Chrono Trigger*, *FF6 Pixel Remaster*, *Sea of Stars* | low |
| Pixel characters in a 3D world ("HD-2D") | *Octopath Traveler*, *Triangle Strategy* | medium |
| Hand-drawn 2D | *Child of Light* | medium to high, since every frame is drawn |
| Angled view (isometric) | *Final Fantasy Tactics*, *Hades* | medium |
| Cartoon-shaded 3D ("cel-shaded") | *Zelda: Wind Waker*, *Genshin Impact* | high |

You mentioned both cel shading and FF6. Those are different: cel shading is a 3D technique, while the FF6 remaster is pixel art.
Suggestion: pixel art from above, with modern lighting. It's light, suits phones, and makes combo animations cheaper. "Better graphics" for paid players could be extra lighting and effects.
Affects: [genre](gameplay/genre.md#look)
Answer:

**W5. Which game engine?**

| Engine | Good for | Downside |
|---|---|---|
| Godot | light 2D games, free with no license fees | fewer ready-made assets and services |
| Unity | 2D and 3D, phones, a huge asset store | heavier, with license fees once you earn enough |
| GameMaker | simple 2D | weaker for a large multiplayer game |
| Unreal | high-end 3D | far too heavy for this |

Suggestion: Godot if you choose pixel art, Unity if you choose any 3D style. This is from general knowledge, so we should build a small test before committing.
Affects: [genre](gameplay/genre.md#look)
Answer:

**W3. Which server technology?**
The same world program has to run on a player's PC, on a phone and on our servers.
- **Go:** fast enough for this kind of game, simple to write, and easy to run anywhere.
- **Rust:** the fastest, but slower to develop.
- **Elixir:** excellent for chat and many connections, but hard to run on a player's phone.

Suggestion: Go for everything, with a PostgreSQL database for accounts, characters and trading. One limit to know about: phones pause apps in the background, so a world hosted on a phone stops when the player switches apps.
Affects: [multiplayer](gameplay/multiplayer.md#world-model)
Answer:

**K9. When two skills could make both an element combo and a weapon combo, which one happens?**
For example, a fire sword skill plus a water bow skill could be fire + water or blade + bow.
Suggestion: give each skill only **one** tag, either an element or a weapon. Two element skills make an element combo, two weapon skills make a weapon combo, and mixed kinds don't combo.
Affects: [combos](gameplay/combos.md#what-decides-the-combo)
Answer:

**E1. What is the core loop?**
This means the things a player repeats, and why they keep going. Suggestion:
- **Every few minutes:** explore, fight a group, collect loot.
- **Every session (about an hour):** finish a quest, beat a lieutenant, upgrade gear or recruit someone.
- **Every world (about 10 hours):** beat the generals and the overlord, then unlock a harder world.

Does that match what you want?
Affects: [gameplay README](gameplay/README.md#still-to-write)
Answer:

**W14. Who runs an abandoned world, and can someone claim it?**
Any hero can enter one, but it has no owner. So nobody is hosting it, and nobody owns its quests.
Suggestion: the first hero to enter claims it as a challenge world, hosts it, and can invite others.
Affects: [multiplayer](gameplay/multiplayer.md#abandoned-worlds)
Answer:

**M3. Are we comfortable selling power?**
Bought gold can pay for prayers, so players can effectively buy unlimited lives. With trading, it can also buy gear. That's common in free games, but some players will call it pay-to-win. There's no PvP, which helps.
Suggestion: keep it, but limit prayers to a few per world so deaths still matter.
Affects: [paid features](gameplay/paid-features.md#sold-separately)
Answer:

**M1. What are the prices?**
Suggestion: decide after we know hosting costs. My starting guess is $15 to $20 for the game and $4 to $5 a month. Also, what happens when a subscription ends? I'd let the player keep their world but host it themselves.
Affects: [paid features](gameplay/paid-features.md#ways-to-pay)
Answer:

## Did I Read These Right?

I wrote these into the docs, but your answers could be read more than one way. "ok" is enough.

**S2. The world is abandoned on the 3rd death (5th if paid), not the one after.**
Answer:

**S3. When a visitor's team falls, nobody loses a death.** The visitor is only ejected.
Answer:

**W13. Visitors can start boss battles if the world's owner has paid.** The other reading is that the visitor has to have paid.
Answer:

**C6. After the limiter is removed, only class and gear bonuses can pass 99.** How far past isn't set.
Answer:

**S14. The final boss absorbs a portion of the hero's levels, but the hero keeps them all.** How big a portion? I suggest 10%.
Answer:

**I7. A few legendary items can drop, but most are craft-only.** You said "only crafted" in one answer and "most" in another.
Answer:

**E5. Factions are story only, with no player reputation.**
Answer:

**I1. I removed the old rarity scale.**
An early draft of mine ranked everything from Common to Legendary and gave each rank points to spend. A "Rare" sword had 4 points, so strong bonuses had to be balanced by drawbacks, such as "+4 fire damage, but drains 1 HP per kill". Your four item tiers replace it, and drawbacks are gone.
Answer:

## Suggestions to Check

You asked me to come up with these. They're marked **(proposed)** in the docs, and we can tune them by playtesting.

| ID | What | Summary |
|---|---|---|
| C2 | [Gauge rules](gameplay/combat.md#gauge-rules-proposed) | 8 seconds to fill at the lowest speed, 3 at the highest |
| C5 | [HP, MP and damage](gameplay/combat.md#hp-mp-and-damage-proposed) | HP goes from 69 at level 1 to about 9,960 at level 100 |
| C7 | [Elements](gameplay/combat.md#elements-proposed) and [status effects](gameplay/combat.md#status-effects-proposed) | water beats fire, fire beats wind, wind beats earth, earth beats water. Light and dark oppose each other. Effects: poison, stun, slow, silence, regen, haste, shield, focus |
| C10 | [Map advantage](gameplay/combat.md#map-advantage-proposed) | attack from behind to start with full gauges. If ambushed, yours start empty |
| C14 | [Join range](gameplay/exploration.md#joining-a-battle) | your idea, plus a minimum of 5 tiles |
| E2 | [Respawns](gameplay/exploration.md#respawn) | regular 5 minutes, elite 30 minutes, bosses never |
| S8 | [Boss ranks](procedural/bosses.md#ranks) | lieutenant, general, overlord |
| S11 | [10 themes](procedural/themes.md) | murim, superheroes, celestial court and 7 more |
| W2 | [Player limit](gameplay/multiplayer.md#world-model) | 2 for free worlds is reasonable: enough to try co-op. "Unlimited" for paid worlds still needs a technical limit |
| W4 | [Cheating and mods](gameplay/multiplayer.md#cheating-and-mods) | modded characters can never return to verified play |

## Later

| ID | What |
|---|---|
| P2 | The class list. Weapon × element makes 36 classes. I suggest launching with 12 |
| K1 | The full combo list. All pairs and threes make 154, or 54 with only matching ultimates ([the math](gameplay/combos.md#how-many-there-are)) |
| S10 | The world-shattering bosses, based on popular myths |
| S13 | The main backstory |
| E4 | How the NPC feelings system works. The *Shadow of Mordor* nemesis system is patented in the US, so ours must be its own design |
| W8 | Speed targets for loading a world |
| W15 | **Building the worlds.** How we actually make them, from filling a theme's bank to a finished, playable world ([what to work out](procedural/world.md#still-to-design-building-the-worlds)) |

---

## Answered

All of these are now in the docs.

| ID | Decision | Doc |
|---|---|---|
| W1 | Player-owned worlds, plus a shared lounge | [multiplayer](gameplay/multiplayer.md#world-model) |
| W4 | Self-hosting means running your own world. Tamper checks, with a separate modded mode | [multiplayer](gameplay/multiplayer.md#cheating-and-mods) |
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
| K1 | Combos are decided by skill tags | [combos](gameplay/combos.md#what-decides-the-combo) |
| K2, K3 | Full gauges for everyone involved, plus each skill's MP | [combos](gameplay/combos.md#rules) |
| K4 | Learn by being in the battle, with the right class | [combos](gameplay/combos.md#learning-combos) |
| K5, K7 | Cross combos need at least one of your characters. It no longer has to be the main character | [combos](gameplay/combos.md#types) |
| K6, K8 | No limit on cross combos, and paid players can borrow free players' characters | [combos](gameplay/combos.md#rules) |
| I2 | Identify through an NPC or the Heaven's Looking Glass | [items](procedural/items.md#identifying-items) |
| I3, I6 | Legendaries have a fixed power with rolled numbers, and are mostly crafted | [items](procedural/items.md#legendary-items) |
| I4 | Gloves and shoulders replace the hand slots | [items](procedural/items.md#gear-slots) |
| I5 | Permanent items have a cooldown | [items](procedural/items.md#other-items) |
| E3 | Fast travel, a world mount and a celestial mount | [exploration](gameplay/exploration.md#travel) |
| M2 | Paid benefits now have their own doc | [paid features](gameplay/paid-features.md) |
