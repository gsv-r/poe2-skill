# Diagnosis: symptom first, spend last

One symptom, checks in order, stop at the first failed check. Say what could not be checked. No purchase or craft recommendation until the checks pass or are marked unchecked.

## Dying

Judge defense from `character.defense_layers` with life, energy shield, and resistances: avoidance, mitigation, and recovery together, never one number alone. Check stun threshold, elemental ailment threshold, and charm coverage against the reported damage type.

Ask once, bundled: open the death recap and report the damage type and cause shown, or unknown, plus whether flask and charms were up. Player reports facts; never ask them to guess the missing resistance.

Then read together: reported damage type, `character.resistances` chaos included against the floors rule in `SKILL.md`, `character.life`, `character.energy_shield`, flasks and charms in `character.gear`, `guide.defense`, `guide.weakness`, `decision.stage`, `decision.where`, `character.level`. Stage sets the target through the guide for that stage. Without a PoB link, ask the player to open the character panel and report the resistance values exactly as shown, parentheses included, in the same ask; with a PoB link, build numbers come from PoB and a stale link is regenerated instead.

Do not buy resistance gear before damage type, PoB resistances, and flask and charm state are known.

## No damage

Check in order: `decision.stage` against `guide.variant`, `character.gems` against the guide, then main skill, Configuration, and unsupported modifiers in `references/pob.md`, then `guide.items` and `guide.weakest_slot` against `character.gear`.

Do not buy a weapon or gem before main skill, Configuration, stage variant, and uptime are checked: chance to hit for attacks, resource cost against regen, leech, and flask sustain, and whether the guide ailment, curse, exposure, or mark applies on bosses.

## Cannot equip

Check the exact requirement text against `character.attributes` and `character.level`, equip requirements in `references/items.md`, hard limits in `references/pob.md`, and the floors rule for the covering slot.

Do not buy or craft attribute gear before the requirement source and the guide stage need are checked.

## No money

Recheck `decision.money_available`, `decision.budget`, `decision.spend_posture`, `decision.goal`, and `decision.stage` together with `guide.next_upgrade` and `guide.weakest_slot`. Compare keep current, cheaper breakpoint, and craft through `references/trade.md` and `references/materials.md`.

Do not buy the guide next upgrade or slam a craft before that comparison.

## Out of waystones

Check tier, modifiers, completion, and Atlas waystone nodes with `decision.where` and `decision.stage`. Lower the tier or drop an unrunnable modifier before buying more.
