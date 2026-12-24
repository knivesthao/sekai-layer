# Sekai Layer

A multiplayer RPG about a hero who travels between worlds to save them. It combines the active-time battles of *Chrono Trigger*, the classes of *Bravely Default* and the loot of *Diablo*.

- **Your own world.** Each player owns a world with its own theme, story and bosses. Defeat the lieutenants, then the generals, then the overlord.
- **Fight together.** Monsters are visible on the map. Anyone nearby can join a battle, and characters can combine attacks, even across teams.
- **Then travel.** Conquering your first world lets you visit other players, meet in a shared lounge and take on harder worlds.
- **Don't fall too often.** Lose too many times and your world is abandoned. Its bosses grow stronger, and other heroes can take them on.

> Status: early design. See [open-questions.md](open-questions.md) for what's undecided.

## Pillars

1. **Prepared worlds, endless combinations.** Each world is built from a bank of content for its theme.
2. **Repeatable.** The same seed always builds the same world.
3. **Hand-designed where it matters.** Combos, legendary items, bosses and the main story are written by us.
4. **Better together.** Helping others is always rewarded, and players never compete for drops.

## Documentation

| Where | What's in it |
|---|---|
| [gameplay/](gameplay/README.md) | how the game plays, including [paid features](gameplay/paid-features.md) |
| [procedural/](procedural/README.md) | how worlds are built, including the [10 themes](procedural/themes.md) |
| [assets.md](assets.md) | free art and sound, and which licenses are safe |
| [architecture.md](architecture.md) | servers, languages and who runs each world |
| [open-questions.md](open-questions.md) | what's undecided |
| `archive/` | older versions of these docs |

## How the Pieces Fit

```
gameplay/      defines what the player does
    │              (verbs, loop, progression, combat style)
    ▼
procedural/    defines what the player does it in
                   (themes, worlds, lore, NPCs, items, monsters, bosses, quests)
```

Gameplay decisions constrain generation. For example, turn-based combat changes how monster stats and boss patterns are built. Generation specs should be revisited once gameplay is settled.
