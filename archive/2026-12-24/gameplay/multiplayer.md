# Multiplayer

Multiplayer is core. Players share a world, see each other, and fight and combo together.

## Decided

- Players share the same maps and can see each other's monsters, battles and positions.
- A player can **join an ongoing battle** against monsters another player is fighting.
- Characters from different players' teams can **combo** together ([combos.md](combos.md)).

## Teams

Each player fields a **team of 3**:

- **1 main character**, the player's own, permanent.
- **Up to 2 mercenaries**, hired by the player and controlled by them in battle.

Consequences:
- A battle with 3 players has up to 9 allies. Set a **max participants** cap. [update]regular monster battles can have up to 3 players. elite monsters can have up to 5. for bosses there is no limit.[/update]
- Mercenaries are generated NPCs ([`../procedural/npc.md`](../procedural/npc.md)), with a role, traits, techs and a hire cost. They are the main way new techs and combo tags enter a team. [update]No, this has changed. Mercs are set recruitable player that exist as incarnation of different classes. Each world will offer 3-5 of them, the rest may be discovered elsewhere.[/update]
- Combos can use any member of any team ([combos.md](combos.md)). Combo consent applies to the **controlling player**, so a merc's player decides.[update]No consent needed, as soon as the needed character is done performing an action it can participate in the combo. Until then the action is queued and waiting.[/update]
- Mercenary rules are in [party-members.md](party-members.md).

## World Model

**Player-owned worlds.** Every player has their own world, generated from its own seed when it's needed. Others can visit it.

**The lounge.** One persistent world shared by everyone. For now it's only a social space for players who have conquered their first world.

**Hosting.** We want to keep server costs low, so:
- By default, a world runs only while its owner is playing, and others can join only during that time.
- With a **paid subscription**, we host the world on our server, so it stays open when the owner is away.

A paid player can also **lock** their world to control who enters. Which paid tier includes this is still open (M1 in [open-questions.md](../open-questions.md#paid-features)).

Design rules:
- Treat a world as a unit with an **owner**, a **seed**, a **state** and an **access list**.
- Player characters and teams live **outside** any one world, so they can travel between worlds.
- Visitor rules (what a visitor can take, change or loot) are TBD.
- Pricing is TBD. The plan is both a one-time purchase and a subscription.

## Open Questions

| Question | Options | Impact |
|---|---|---|
| Player count per world | 2 to 4, up to 16, or MMO-scale | server architecture, battle size limits |
| Server model | dedicated servers, host-based co-op, peer-to-peer | cost, cheating, latency |
| PvP | none, duels, arenas | balance, combat design |
| Progression sharing | per-player, shared | loot rules |
| Visiting another world | does your progress, loot and gear carry? | economy, exploit risk |

## Joining Battles

1. A battle shows a **join indicator** to nearby players.
2. A joining player enters at a defined spot, scaled to the current battle state.
3. A **maximum participant count** applies, with a queue or lock after that.
4. The joiner gets a share of rewards based on contribution (TBD).

Edge cases to design for: joining mid-boss-phase, leaving mid-battle, disconnects (character becomes AI-controlled or is removed), and a monster dying on a joiner's turn.

## Authority and Seeds

- **World seed is shared**, so every client regenerates the same world.
- **The server is authoritative** for battles, loot and combos. Clients send inputs and render results.
- Generated data is **deterministic**, so only the seed and changes (world state flags, defeated monsters) need syncing.

## Turn Synchronization

- Each battle is a **shared state machine** hosted by the server, which advances the ATB gauges.
- Wait mode (pausing gauges) is allowed only when the player is alone in the world. The server enforces this.
- Idle players can't stall anyone, because gauges keep filling and an unchosen action is skipped or defaults to Defend (TBD).
- Combo requests must resolve across players cleanly (accept, decline, timeout) without pausing time.

## Loot and Rewards

| Model | Description |
|---|---|
| Personal loot | each player rolls independently, simple and fair |
| Shared pool | party rolls and divides, slower but social |
| Contribution-based | split by damage, healing and support |

Recommended starting point: **personal loot** plus shared XP.

## Social Features (TBD)

Friends list, parties, chat or emotes, trading, guilds tied to the world's factions.
