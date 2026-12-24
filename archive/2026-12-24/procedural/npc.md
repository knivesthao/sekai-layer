# NPC Generation

NPCs are built from **role + personality + want + secret**, then tied to a place and other people. [update]let's make a system to track NPC interaction, feelings, and stuff. According to what the character does, an NPC can turn into a hidden recruitable or boss (super, semi, final). [/update]

## Pipeline

1. Pick **settlement/region** (inherits tags).
2. Roll **culture** and **name**.
3. Roll **role** (weighted by settlement type and economy).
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
  tier: 0                       # rarity tier, see README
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
  gated: {requires: trust>=3, reveals: secret}
```

A dialogue system assembles lines from topic + trait + culture phrase bank.

## Functions

What an NPC offers gameplay-wise: `shop`, `quest_giver`, `trainer`, `transport`, `information`, `companion`, `ally_in_boss_fight`, `betrayer`. Distribute so each settlement has at least a shop, a rumor source and one hook.

## Mercenaries

Players field a **team of 3**: their main character plus up to 2 hired mercenaries ([`../gameplay/multiplayer.md`](../gameplay/multiplayer.md#teams)). A mercenary is a normal NPC with a `mercenary` function and a battle profile. The player controls them in battle.

```yaml
mercenary:
  npc: n0412
  tier: 1
  class: skirmisher            # sets stat shape and tech pool
  stats: {hp: 60, attack: 9, defense: 4, speed: 7}   # speed fills the ATB gauge
  techs:                       # 2 to 4, from the tag palette in combos.md
    - t0211                    # fire, blade, line
    - t0214                    # haste
  combo_tags: [fire, blade, haste]
  hire:
    cost: 400
    model: one_off             # one_off | upkeep (TBD)
    availability: [ashkel, tavern]
  loyalty: {start: 3, quits_if: "<1"}
  personal_arc: "Wants his brother's boat back; mission unlocks at loyalty 6"
```

### Generation

1. Roll the NPC as usual (culture, traits, want, fear, secret).
2. Pick a **class** weighted by settlement tags (a fishing port yields more harpooners).
3. Build **stats** from the tier budget, shaped by class. Speed matters in active-time battles, so keep a spread (fast and weak, slow and strong).
4. Pick **2 to 4 techs** from the class pool. Tags must give variety so mercenaries create combo options with other characters ([combos.md](combos.md)).
5. Set a **hire cost** from tier, plus a modifier from traits (greedy costs more, idealistic is cheaper for a good cause).
6. Seed a **loyalty rule** and **personal arc** from want, fear and secret.

### Rules

Gameplay rules (hiring, ownership, loyalty, death) are defined in [`../gameplay/party-members.md`](../gameplay/party-members.md). Generation rules:

- **Availability.** Each settlement offers 0 to 3 mercenaries, rarer ones in larger settlements. Rare and Epic mercenaries appear as quest rewards or in specific places.
- **Variety.** Across a world, every tag in the palette is offered by at least one purchasable mercenary, so any combo is achievable.
- **Fairness in multiplayer.** Each player gets their own **copy** of a hired mercenary (proposed), so the same mercenary can be hired by many players.
- **Combo consent.** A mercenary combos with others through its controlling player.
- **Death and quitting.** Mercenaries are knocked out, not killed. At loyalty 0 they quit and can be rehired (proposed).

### Dialogue

Mercenaries use the same topic slots as other NPCs, plus `hire_pitch` and `loyalty_event` lines.
