# Lore

Two layers of story:

1. **The main backstory** explains how all worlds are connected. It's the same for every player. To be written.
2. **Each world's own story** comes from its theme.

## Main Backstory (spoilers)

The hero wakes with no memory except losing a battle and believing they died. They slowly learn that they did die. Because they were judged a hero, the goddess restored their body and placed a new soul in it, choosing them to save worlds.

After their first final boss, the hero learns of this larger calling. Their soul is no longer bound to one world, and they can transmigrate to others ([ability of the heavens](../gameplay/multiplayer.md#ability-of-the-heavens)).

**Don't hint at this too early in the first world.**

## World Stories

Each world has **one theme** from [themes.md](themes.md), picked from a prepared bank. When a world is built, it only uses what's in the bank.

Every world is good against evil, with this structure:

| Rank | Count | Unlocked by |
|---|---|---|
| **Lieutenants** | the rest of the 10 to 15 | available from the start, in any order |
| **Generals** | 2 to 4 | defeating all of that general's lieutenants |
| **Overlord** (final boss) | 1 | defeating every general |

- A world has **10 to 15** story bosses in total.
- They're spread across the world, and finding them isn't linear.
- **Superbosses** are optional and sit outside this structure ([bosses.md](bosses.md)).

### Betrayal

Bosses are chosen when the world is built, but player actions can change them. An NPC or a party member recruited in that world can become a lieutenant, a general or even the overlord ([feelings system](npc.md#feelings-system)).

## What the Bank Holds

- **Cultures:** values, taboos and naming style
- **History:** 3 to 6 past eras, each ended by a major event
- **Factions:** goals, methods, rivals and secrets. These are story only, and there's no player reputation with them
- **Places and relics** left behind by that history

### Myths and Truth

Each culture can tell the same event differently. Keep the truth separate, so players can piece it together.

```yaml
event: fall_of_the_sun_court
truth: "The queen traded the sun's name for her son's life."
tellings:
  tahl: "The sun court was punished for arrogance."
  korun: "A traitor stole the sun."
```
