# AGENTS.md

Maintaining the poe2-skill. The skill is `SKILL.md`; this file is only for editing the repository.

## Map

- `SKILL.md`: rules that always apply. Keep lean.
- `CONFIG.md`: permissions.
- `references/`: detail read on demand (`pob.md`, `trade.md`, `materials.md`).
- `assets/context.json`: clean template only.

## Boundaries

- Only transversal content: any player, build and league. No personal data, no volatile data as fact; prices, gear, level and budget are dated context.
- A rule lives in one file; others point to it. Detail goes to `references/`, not into `SKILL.md`.
- Build viewing is the PoB link only. Never add profile, inventory login or PC control.
- Never commit a real player's context.

## Verify before committing

- Frontmatter valid: `name: poe2-skill`, description says what and when.
- Every referenced file exists; `assets/context.json` parses as JSON.
- No personal or volatile data in the diff.
