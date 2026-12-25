# AGENTS.md

Instructions for any agent editing this repository. The skill itself is `SKILL.md`; this file is only about maintaining it.

## Rules

- Only transversal content: what serves any player, build and league. Nothing personal to one player, character or build, and no volatile data fixed as fact. Prices, gear, level and budget are dated context, checked at the time.
- Keep `SKILL.md` lean. Detail that only some tasks need goes in `references/`, read on demand. Every line must change behavior; if the model would do the same without it, cut it.
- The build is viewed only through the Path of Building link the player generates. Never add account profile, inventory login or controlling the player's PC as a way to see the build.
- Do not duplicate: a rule lives in one file and the others point to it. `CONFIG.md` holds permissions, `references/pob.md` the PoB guide, `references/trade.md` trade and price research, `references/materials.md` crafting materials.
- `assets/context.json` in this repository is a clean template. Never commit a real player's context, prices or gear.
- Frontmatter stays valid: `name: poe2-skill`, matching the directory name, and a description that says what the skill does and when to use it.
- Before committing, check that every referenced file exists and that no personal or volatile data slipped in.
