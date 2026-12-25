# AGENTS.md

For an agent editing this repository. The project is a skill: text an AI agent loads to guide a Path of Exile 2 player beside them. `SKILL.md` is the skill; this file, `README.md` and `CONTRIBUTING.md` are repository only. Read `CONTRIBUTING.md` before editing: quality bar, commit practice and workflow live there.

## Map

- `SKILL.md`: rules that always apply. Keep lean; it loads every time.
- `CONFIG.md`: permissions.
- `references/`: detail read on demand (`pob.md` Path of Building, the app; `trade.md` trade and prices; `materials.md` crafting).
- `assets/context.json`: clean template only.

## Flow

1. Read `CONTRIBUTING.md`, this file, and the files the change touches. Follow them strictly: quality bar, writing standard and checklist are not suggestions, and automated changes get no exemption.
2. State the one behavior change before editing. One thing at a time, even across several files.
3. Put the rule in its one home: always-applies in `SKILL.md`, permission in `CONFIG.md`, detail in `references/`. Other files point, never repeat.
4. Cut duplication the change exposes. Added text pays for itself by removing text elsewhere.
5. Verify, then commit and open the pull request as `CONTRIBUTING.md` describes.

## Boundaries

- Only transversal content: any player, build and league. No personal data, no volatile data as fact; prices, gear, level and budget are dated context.
- Build viewing is the PoB link only. Never add profile, inventory login or PC control.
- Never commit a real player's context, PoB link or screenshot.

## Verify before committing

- Frontmatter valid: `name: poe2-skill`, description says what and when.
- Every referenced file exists; `assets/context.json` parses as JSON and stays clean.
- No personal or volatile data in the diff; touched rule in exactly one place.
