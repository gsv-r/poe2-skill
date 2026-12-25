# poe2-skill

Path of Exile 2 guide skill for AI agents: build, gear, leveling, trade, prices, crafting, bosses and Atlas, beside the player.

## Install

Clone this repository, then copy only the skill files into a folder named `poe2-skill` where your agent loads skills: `SKILL.md`, `CONFIG.md`, `references/` and `assets/`. The rest is repository only.

    git clone https://github.com/gsv-r/poe2-skill

Works best with an agent that has a browser. Without one, it still guides from the PoB link and what you report, and says what it could not check.

## Use

Ask for PoE2 help. The skill reads your build from a Path of Building share link (Build Sharing, pobb.in, Share, Copy) and teaches PoB if you do not know it yet. Trade research is read-only; prices come in Exalted, Chaos and Divine.

Rules live in `SKILL.md`, permissions in `CONFIG.md`, detail in `references/`.

## Contributing

See `CONTRIBUTING.md`. License: MIT, see `LICENSE`.
