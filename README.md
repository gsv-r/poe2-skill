# poe2-skill

A Path of Exile 2 guide skill for AI agents: help beside the player with build, gear, leveling, trade, price checks, crafting, bosses, Atlas and game doubts. Not for Path of Exile 1.

## How it works

- The build is seen through Path of Building (PoB). The player generates a share link in PoB (Build Sharing, pobb.in, Share, Copy) and the skill reads the character from it: gear, gems, life, Energy Shield, resistances, Spirit. The skill teaches PoB to players who do not know it yet.
- Three clean contexts drive every recommendation: the character from the PoB link, the build guide the player follows, and the decision context (stage, level, money available, goal, weakest slot).
- Few questions. The skill resolves from context first and asks only what changes the decision.
- Crafting starts from the player's situation: what they want, their stage, how much they have and want to spend, save or invest. Never a recipe pushed blind, never saving pushed always.
- Trade research is read-only, Instant Buyout only, cheapest first, with the real listing URL. Every price comes converted to Exalted, Chaos and Divine; a table only when showing more than one item.
- Currency prices come from the official Currency Exchange, executed trades of the last league hour, labeled with the hour checked.
- The browser is research only, maximum 2 tabs, for what is not in PoB or in the skill: prices, patch notes, mechanics, bases and mods.

## Install

Place this directory where your agent loads skills, keeping the name `poe2-skill`. The agent reads `SKILL.md` and loads the references on demand.

## Structure

- `SKILL.md`: the skill, lean, with the rules that always apply.
- `CONFIG.md`: permissions. Read-only by default; no buying, selling or whispering without the player's explicit order.
- `references/pob.md`: Path of Building guide, from installing to generating the share link and reading the numbers.
- `references/trade.md`: trade and price research rules.
- `references/materials.md`: crafting materials reference.
- `assets/context.json`: clean template for the character, guide and decision contexts.
- `AGENTS.md`: rules for agents editing this repository.

Only transversal rules live here. Prices, gear, level and budget change per player and league, so they are checked at the time and kept as dated context, never fixed in the skill.
