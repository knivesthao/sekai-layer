# Combat

Turn-based battles that start from contact with a visible map monster.

## Starting a Battle

1. Player touches, approaches or attacks a monster on the map.
2. Nearby monsters in the same group join the battle (**aggro group**). [update]monsters can also spawn other creatures that aren't previously on map.[/update]
3. The battle plays out **in place** on the map, with no scene change. Combatants take battle positions. [update]characters are not locked in place, the user doesn't have the ability to reposition them, but the characters can move around. This is to show a more animated battle[/update]
4. Battle ends in victory, defeat or escape. Defeated monsters drop loot and are removed or respawn per map rules.

### Map Advantage (TBD)
Hitting a monster from behind or while it's unaware may give a first-turn bonus, and being ambushed may give the monster one. This rewards map awareness.

## Turn Model (Decided)

**Active Time Battle.** Each combatant has a gauge that fills at a rate set by their speed. When it fills, that combatant can act.

- **Wait mode** pauses the gauges while a player is choosing from menus. It exists **only when no other player is in the world with that player**. With other players present, time never pauses, so nobody is stalled.
- Menu time is therefore real time in multiplayer. Menus must be quick to use.
- The full team of 3 is controlled by one player, so several of that player's gauges can fill at once. Show a queue so they pick in order.
- Mercenaries are controlled by their hiring player (see [multiplayer.md](multiplayer.md#teams)).

Why: keeps the *Chrono Trigger* pacing, and joiners slot in without special turn-order rules.

Still TBD: the speed-to-gauge formula, action wind-up or cast times, and whether a hit can interrupt a gauge.

## Actions

| Action | Description |
|---|---|
| Attack | basic, no cost |
| Tech | character ability, costs a resource |
| Combo | joint attack with another character, see [combos.md](combos.md) |
| Item | consumable use |
| Defend | reduce damage, may build a resource |
| Escape | chance-based, may be blocked on bosses |

### Auto-Battle

Players can give each character set actions to perform automatically, based on the auto-battle in the first *Bravely Default*. Character classes also follow that game (see [party-members.md](party-members.md#classes)).

## Positioning

Characters and monsters occupy spots on the field. Attacks have **shapes**: single target, line, circle, cone, all. Grouped enemies are vulnerable to area attacks, and monsters may move or reposition.

## Stats and Elements (TBD)

Core stats, elemental wheel and status effects are undecided. Keep the set small, since the combo system multiplies the combinations.
[update]let's go with generic core stats for now
min 10 - max 99
strength: determines physical damage
vitality: determines physical defense
magic: determines magic damage
spirit: determines magic defense
speed: determines atb gauge speed
luck: determines critical hit rates as well as steal and item drop rates, only the highest team party member's luck stat is factored into the drop rate for items.

max for any stat is 99, but character classes and items can go above this AFTER the hero has unlocked their limiter remover.
[/update]

## Monster Design Requirements

- Each monster has a **readable weakness** (see [`../procedural/monsters.md`](../procedural/monsters.md)).
- Monsters come in **formations** with roles (front, back, support).
- Bosses use **phases** and telegraphed patterns, adapted to ATB: telegraphs become visible wind-ups (a cast bar or gauge) that players can react to or interrupt, with enough time to be readable at menu speed.

## Scaling With Joiners

When players join an ongoing battle:
- Monster HP scales up modestly per participant. [update]this cannot happen mid battle, monsters's stats are determined once a player engages them in battle.[/update]
- New arrivals enter at a set spot with their gauges starting empty or partly filled (TBD).
- Joining ends wait mode for everyone in the battle.
- Rewards are split or duplicated per player (TBD), with contribution tracking to prevent leeching. [update]No, everyone gets the exp regardless. No need to make this grind longer than necessary. Monsters drops depend on the player's luck, regardless.[/update]
