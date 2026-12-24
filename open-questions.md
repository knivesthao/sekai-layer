# Open Questions

Only what's still undecided. Everything you need to answer is explained here, so you don't have to open other files.

**To answer:** write on the `Answer:` line, or write "ok" to accept the suggestion. Claude then updates the linked doc and moves the question to [Answered](#answered).

IDs are permanent. Don't renumber or reuse them.

---

## Needs Your Decision

**M5. Should players be able to turn paid currency into real money?**
You said yes, minus our 10%. There are four problems:
- **We could lose money.** App stores take up to 30%. On a $10 purchase we'd receive $7, then pay out $9.
- **Gold could leak into money.** A free player could sell farmed items for paid currency, then cash out. You said in-game gold must never become money.
- **Fraud.** Someone buys with a stolen card, cashes out, and we owe the refund.
- **Licenses.** In the US it can make us a "money transmitter", which needs registration and state licenses.

Suggestion: no cash-out at launch. Take the 10% as a fee on shop sales between players instead.
Affects: [economy](gameplay/economy.md#cashing-out-not-settled)
Answer:

**W5. Godot or Unity?**
You said to balance between them. We have to pick one, or we'd build the app twice.
Suggestion: build the battle prototype in Godot, and move to Unity only if it falls short on phones, performance or tools.
Affects: [architecture](architecture.md#client-engine)
Answer:

**W2. Is 5 players the right limit for paid worlds?**
You asked what I think. I like 5, counting the owner. It's 15 characters in a boss battle, which is about as much as a phone can show clearly, and it keeps hosting affordable. It also matches the elite limit. The downside is that "unlimited" was a selling point, and big boss rushes would be capped at 5 teams.
Suggestion: 5 for worlds, with larger battles saved for lounge events.
Affects: [multiplayer](gameplay/multiplayer.md#world-model)
Answer:

**W16. Is it OK if self-hosted worlds still connect through our servers?**
With three languages, a player can't easily run the whole system. So they'd run only the Rust world server, and visitors would reach it through our gateway. The downside is that buyers need to be online for verified play.
Suggestion: yes, and allow fully offline play in modded mode.
Affects: [architecture](architecture.md#self-hosting-proposed)
Answer:

**W17. What can heroes do in an abandoned world?**
Nobody owns it, so nobody owns its quests or story.
Suggestion: monsters and bosses only, no quests. When a hero beats the final boss, the world counts as conquered, and is reset and reused like any other.
Affects: [multiplayer](gameplay/multiplayer.md#abandoned-worlds)
Answer:

**A1. Which art set do we build on?**
Free packs come in different sizes and don't mix well.
- **Ninja Adventure:** 16×16, everything matches, free of conditions. Small characters with less detail.
- **LPC:** larger characters with layered hair, armor and weapons. Needs credits, and we must skip about 16% of the files, including every spear.

Suggestion: use Ninja Adventure for the prototypes, then choose once you've seen a battle running.
Affects: [assets](assets.md#which-set-to-build-on-proposed)
Answer:

## Did I Read These Right?

"ok" is enough.

**M3. There's no limit on prayers.** I suggested a few per world. You said you're comfortable selling power but didn't mention the limit.
Answer:

**K9. Every skill has both a weapon and an element.** The weapon sets the animation and the element sets the effect. Skills without an element use a plain effect.
Answer:

**K4. Players learn element mixes, not weapon mixes.** Once you know fire + water, it works with any weapons.
Answer:

## Suggestions to Check

You asked me to come up with these. They're marked **(proposed)** in the docs, and we can tune them by playtesting.

| ID | What | Summary |
|---|---|---|
| C2 | [Gauge rules](gameplay/combat.md#gauge-rules-proposed) | 8 seconds to fill at the lowest speed, 3 at the highest |
| C5 | [HP, MP and damage](gameplay/combat.md#hp-mp-and-damage-proposed) | HP goes from 69 at level 1 to about 9,960 at level 100 |
| C7 | [Elements](gameplay/combat.md#elements-proposed) and [status effects](gameplay/combat.md#status-effects-proposed) | now two lists. Added Weaken (deals 25% less), Vulnerable (takes 25% more) and Empower (deals 25% more), which map advantage needed |
| C10 | [Map advantage](gameplay/combat.md#map-advantage-proposed) | attack from behind for full gauges, plus Empower for you and Vulnerable for them for 10 seconds |
| C14 | [Join range](gameplay/exploration.md#joining-a-battle) | your idea, plus a minimum of 5 tiles |
| E2 | [Respawns](gameplay/exploration.md#respawn) | regular 5 minutes, elite 30 minutes, bosses never |
| E7 | [Testable parts](gameplay/prototypes.md) | 8 prototypes, starting with battle and combos |
| S8 | [Boss ranks](procedural/bosses.md#ranks) | lieutenant, general, overlord |
| S11 | [10 themes](procedural/themes.md) | murim, superheroes, celestial court and 7 more |
| W4 | [Cheating and mods](gameplay/multiplayer.md#cheating-and-mods) | modded characters can never return to verified play |

## Later

| ID | What |
|---|---|
| P2 | The class list. Weapon × element makes 36 classes. I suggest launching with 12 |
| K1 | The full combo list. 77 element effects, played with 24 reusable animation pieces ([the math](gameplay/combos.md#animations)). I suggest launching with 27 |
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
| K1 | Combos are decided by the skills' weapons and elements | [combos](gameplay/combos.md#what-decides-the-combo) |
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
| W3 | Rust for worlds and generation, Go for web services, Elixir for connections, with one address for the app | [architecture](architecture.md) |
| W6 | Pixel art from above, with modern lighting | [genre](gameplay/genre.md#look) |
| W14 | Nobody runs an abandoned world, and it can't be claimed | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| M1 | Starting guess: $15 to $20 to buy, $4 to $5 a month | [paid features](gameplay/paid-features.md#ways-to-pay) |
| M3 | Selling power is fine. Gold and paid currency are separate | [economy](gameplay/economy.md) |
| M4 | Free players only play online, on our servers | [paid features](gameplay/paid-features.md#ways-to-pay) |
| K9 | Weapons decide the animation, elements decide the effect | [combos](gameplay/combos.md#what-decides-the-combo) |
| E1 | The core loop, built around a basic story and scenarios | [core loop](gameplay/core-loop.md) |
| E5 | Factions are story only | [lore](procedural/lore.md) |
| S2 | Abandoned on the 3rd death, or the 5th if paid | [party members](gameplay/party-members.md#death) |
| S3 | A visitor's defeat costs nobody a death | [multiplayer](gameplay/multiplayer.md#visitors) |
| S14 | The final boss absorbs 10% of the hero's levels, and the hero keeps them | [multiplayer](gameplay/multiplayer.md#abandoned-worlds) |
| W13 | Visitors can start boss battles if the owner has paid | [multiplayer](gameplay/multiplayer.md#visitors) |
| C6 | Only class and gear bonuses can pass 99 | [combat](gameplay/combat.md#stats) |
| I1 | Four item tiers, no drawbacks | [items](procedural/items.md#tiers) |
| I7 | Two legendary tiers: droppable and craft-only. All can be crafted | [items](procedural/items.md#legendary-items) |
