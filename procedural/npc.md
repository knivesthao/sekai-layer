# NPC Generation

NPCs are built from **role + personality + want + secret**, then tied to a place and other people.

NPCs come from the prepared bank for the world's [theme](themes.md). The steps below are for filling that bank, and the seed picks from it.

## Pipeline

1. Pick **settlement/region** (inherits tags).
2. Roll **culture** and **name**.
3. Pick a **role** (weighted by settlement type and economy).
4. Roll **traits**, **want**, **fear**, **secret**.
5. Roll **appearance** hooks and **speech tic**.
6. Link **relationships** to 1 to 3 other NPCs or a faction.
7. Assign **function** (what the player can do with them).

## Schema

```yaml
npc:
  id: n0412
  name: "Dahn Ruskel"
  culture: tahl
  age: middle
  role: ferryman
  traits: [wary, generous]
  want: "Buy back his drowned brother's boat"
  fear: "The river taking another family member"
  secret: "Smuggles people past the Ledger's toll"
  faction: pale_ledger          # may be null
  appearance: ["missing two fingers", "salt-bleached coat"]
  speech: "Ends sentences with 'aye, aye.'"
  relationships:
    - {with: n0098, type: debtor_of}
    - {with: n0377, type: secretly_aids}
  functions: [transport, rumors, hidden_quest]
  feelings: 0                   # toward the world owner
  can_become: [recruit, lieutenant]
  tags: [poor, river, honest_criminal]
```

## Roles

Weighted by settlement. Examples:

- **Common**: farmer, ferryman, innkeeper, smith, guard, fisher, beggar, priest
- **Skilled**: apothecary, cartographer, scribe, shipwright, tutor, bounty clerk
- **Notable**: guildmaster, magistrate, hedge-witch, retired hero, cult recruiter
- **Rare**: ghost with a task, exiled noble, disguised power, last of a line

Rarer roles only appear in larger settlements or places with matching tags.

## Personality

Roll **two traits** and ensure they are not opposites unless flagged as a deliberate contradiction (which is interesting, so allow ~15%).

| Axis | Pole A | Pole B |
|---|---|---|
| Disposition | warm | cold |
| Approach | cautious | reckless |
| Honesty | candid | deceptive |
| Outlook | hopeful | bitter |
| Social | gregarious | reclusive |

Traits modify dialogue choice, prices, willingness to help and what they reveal.

## Wants, Fears, Secrets

Pull from category tables so they map onto world content.

| Category | Examples |
|---|---|
| Want | wealth, revenge, safety for family, forbidden knowledge, redemption, a lost thing |
| Fear | exposure, a creature or place, aging, a specific person, being forgotten |
| Secret | crime, hidden identity, forbidden love, cult membership, knows a truth from [lore](lore.md) |

A **secret** may be tagged `plot_hook`; those become [scenario](scenarios.md) seeds.

## Relationships

Generate a small graph per settlement:

`family | rival | lover | debtor_of | mentor | employer | secretly_aids | blackmails`

Ensure each settlement graph is connected and has at least one cycle (gossip loops make towns feel alive).

## Dialogue Hooks

Instead of full scripts, generate **topic slots**:

```yaml
topics:
  greeting: tone=wary
  rumor: "{settlement.problem}"
  personal: want
  gated: {requires: feelings>=3, reveals: secret}
```

A dialogue system assembles lines from topic + trait + culture phrase bank.

## Functions

What an NPC offers gameplay-wise: `shop`, `quest_giver`, `trainer`, `transport`, `information`, `companion`, `ally_in_boss_fight`, `betrayer`. Distribute so each settlement has at least a shop, a rumor source and one hook.

## Feelings System

NPCs remember what the world's **owner** does and feel differently because of it. Party members recruited in that world use the same system. Summoned ones don't.

With enough good or bad feeling, an NPC can become:

- a **hidden recruit**, or
- a **boss**: a lieutenant, a general or the overlord ([lore](lore.md#betrayal))

**Details TBD.** The inspiration is the nemesis system from the *Middle-earth: Shadow of Mordor* games, where enemies remember past encounters. Warner Bros. holds a US patent on that system, so ours needs its own design and a legal check before release.

## Recruitable Party Members

Each world offers 3 to 5, set by its theme. Rules are in [party-members.md](../gameplay/party-members.md).

```yaml
party_member:
  title: "The Heavenly Demon"
  class: TBD
  theme: murim
  recruit_by: battle        # quest | story | battle | tavern
  want: "To be defeated by someone worthy"
  secret: "Destroyed the sect they claim to avenge"
  can_become: [general]
```
