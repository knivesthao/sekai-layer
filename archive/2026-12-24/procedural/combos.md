# Tech and Combo Generation
[update]we'll need to redo this, revist once other sections are updated, especially the mercenaries/recruitable character section. combos need to be set, never generated dynamically[/update]
> **TODO: simplify.** The gameplay rule is now that a combo can be activated whenever two or more characters have their ATB gauge filled, with **no percentage chance**. The generation steps below use random rolls and several extra systems, so they will change. Revisit together with [`../gameplay/combos.md`](../gameplay/combos.md).

Generates the **techs** (character abilities) and **combos** (joint attacks) described in [`../gameplay/combos.md`](../gameplay/combos.md). Combos are rules over **tech tags**, so each world gets its own set to discover.

## Tech Tag Palette

A fixed palette shared by every generator. Because it is fixed, NPCs, items and monsters can reference it without waiting on this file's output.

| Group | Tags |
|---|---|
| Element | fire, ice, lightning, earth, wind, water, light, dark |
| Style | blade, blunt, pierce, bow, fist, song, trap |
| Effect | heal, shield, haste, slow, poison, stun, drain, summon |
| Shape | single, line, circle, cone, all |

Tags are the combo currency: a tech carries 1 to 3 tags (e.g. `fire`, `blade`, `line`).

## Techs

```yaml
tech:
  id: t0211
  name: "Ember Slash"
  tags: [fire, blade, line]
  cost: {mp: 4}
  windup: 0.8            # ATB wind-up, see gameplay/combat.md
  power: 1.4
  tier: 1
  source: {type: class | item | mercenary | lore, ref: ...}
```

Techs come from three places:
- **Main character class and level.** A fixed unlock curve.
- **Mercenaries.** Generated per mercenary ([npc.md](npc.md#mercenaries)).
- **Items and lore.** Equipment affixes and cultural or faction techs ([items.md](items.md#tech-tags-and-combos)).

Rules: cost and power come from the shared tier budget (see [README](README.md#4-rarity-and-power-budget)), and a tech's name is built from its tags with a culture phrase bank.

## Combos

A combo requires 2 or 3 tech tags from different participants.

```yaml
combo:
  id: c012
  name: "Frostfire Cross"
  size: 2                # 2 = double, 3 = triple
  requires: [fire, ice]  # one tag per participant, order irrelevant
  shape: circle          # from the shapes of the participants' techs
  effect: "Heavy damage, applies Brittle"
  windup: 1.2
  cost_each: 3
  tier: 2
  cross_team_bonus: 1.2
  tags: [discovered_by: tahl]
```

### Generation

1. *(Outdated, see the TODO above: no random chance.)* For each unordered pair of **element + style + effect** tags, roll whether a combo exists (~35% for doubles).
2. *(Outdated.)* For triples, roll only from existing doubles that share a tag (~10%).
3. Derive **effect** from the tag pair with a lookup (`fire + ice` = thermal shock; `heal + light` = purge).
4. Derive **power** from tier. Triples are tier +1 over the highest participant.
5. Name from a template: `{tag_a_word} {tag_b_word} {form}` ("Frostfire Cross"). Use the discovering culture's phonemes for flavored names.
6. Guarantee **coverage**: every tag appears in at least one combo, and every main-character class has at least 2 doubles it can start with common partners.

### Per-World Variation

The combo set is seeded from the **world seed**: `hash("combos")`. Different worlds have different combos, so players visiting a world must discover its set.

### Discovery

A combo has a `discovery` method: `learn_by_use`, `taught_by_npc`, `found_in_item`, `seen_in_battle` (watching another team do it), or `lore_site`. Higher-tier combos lean toward NPCs and sites.

## Balance Constraints

- A double combo must cost more total gauge than the best single tech, so combos are a choice and not strictly better.
- `cross_team_bonus` rewards cooperation, but cap it so solo-team combos stay viable.
- No combo may be unusable because it needs a tag no obtainable character has.
- Combos with `stun` or `slow` need diminishing returns against bosses ([bosses.md](bosses.md)).

## Validation

- [ ] Every tag in the palette is reachable by some character
- [ ] No two combos share the same required pair
- [ ] Every combo is discoverable by at least one method
- [ ] Triples never outclass tier 4 items
