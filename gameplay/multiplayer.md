# Multiplayer

## World Model

**Player-owned worlds.** Each player owns one world at a time. Others can visit it.

**The lounge.** One shared world for everyone who has conquered their first world. It's for meeting people, special events, and recruiting. Later it may get a super map with difficult monsters.

**Hosting**

| | Who runs the world | When others can visit |
|---|---|---|
| Free | our server | while the owner is playing |
| Bought the game | the owner's device | while the owner is playing |
| Subscriber | our server | any time |

See [paid-features.md](paid-features.md) for what each option includes, and [architecture.md](../architecture.md) for how the servers fit together.

**Player limit:** 2 players in a free player's world, counting the owner. 5 in a paid player's world **(proposed)**. Five teams is already 15 characters in one boss battle, which is about as much as a phone screen can show. The lounge isn't limited this way.

## World Tiers

| Tier | Levels |
|---|---|
| E (starter) | 1 to 20 |
| D | 20 to 40 |
| C | 40 to 60 |
| B | 60 to 80 |
| A | 80 to 95 |
| S | 95 to 100 |

Monsters stay within their world's level range. A player can only get a world up to the highest tier their level allows.

## Getting a World

- We **pregenerate** a pool of worlds, so players never wait for one.
- Free and paid players both receive worlds from the pool.
- Paid players can also **generate a new world** using items, for example to make sure a certain class or legendary item's materials appear in it.
- A **conquered** world is reset and marked as conquered. It's given to someone else only when unused worlds run out.

## Abandoned Worlds

When the owner uses their last death, the world is abandoned, not deleted.

- The hero moves to another world and **loses nothing**: levels, items and everything else carry over.
- **Nobody runs it.** The hero and the transmigrator were both defeated, so it has no owner and can't be claimed.
- It becomes a **free world** that any hero can enter.
- Its final boss absorbs **10% of the hero's levels**, and the world can rise in tier as a result.
- S tier bosses can't pass level 100, so they gain HP instead:

| Hero teams defeated | 1 | 2 | 3 | 4 | 5 (max) |
|---|---|---|---|---|---|
| Boss HP | ×2 | ×2.5 | ×2.75 | ×3 | ×3.25 |

- HP only increases after the battle ends.
- Drop rates climb steeply with it. A fully maxed boss drops **everything** it can, though never craft-only legendaries.

## Ability of the Heavens

Unlocked by conquering your first world, or bought to have it from the start. It lets you:

- visit other players' worlds
- summon party members from classes you've unlocked

Players without it can't visit, but they can still be visited.

## Visitors

- Visitors help kill monsters. They **can't change the story**, and quests belong to the owner.
- Only the owner can start boss battles. If the owner has paid, visitors can start them too.
- Everyone in a battle gets full EXP and their own drops.
- Paid owners also get a portion of the EXP from monsters their visitors kill elsewhere in the world.
- A visitor whose team falls is **ejected** and must wait before returning: 10 minutes **(proposed)**. It doesn't use up the owner's deaths or their own. A special item removes the wait.

## Cheating and Mods

Self-hosted worlds run on the player's own device, so we need tamper checks. Players choose a mode:

| | Verified | Modded |
|---|---|---|
| Monitoring | always on | off |
| Mods and cheats | no | yes |
| Can play with | verified players | modded players |

- A character that has been modded can't return to verified play **(proposed)**. Otherwise cheated items would leak in.
- Monitoring alone can be bypassed. For verified characters, our server should store the character and roll all valuable items **(proposed)**.

## Battles

- Our server or the host's device runs each battle. Players send actions and see the results.
- Combos across teams need no permission ([combos.md](combos.md)).
- An idle player never holds up anyone else.

## Social Features

Friends list, parties, chat, emotes and trading. No PvP for now.
