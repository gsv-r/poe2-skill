# Contributing

A skill for AI agents guiding Path of Exile 2 players. Contributions are text that changes agent behavior. Read `AGENTS.md` too; point your agent at both.

## Map

- `SKILL.md`: rules that always apply. Keep lean.
- `CONFIG.md`: permissions.
- `references/`: detail on demand. `pob.md` is Path of Building, the app; `trade.md` trade and prices; `materials.md` crafting; `items.md` judging one piece; `economy.md` keep, sell, or discard.
- `references/`: detail on demand. `pob.md` is Path of Building, the app; `trade.md` trade and prices; `materials.md` crafting; `items.md` judging one piece; `diagnosis.md` symptom check order.
- `references/`: detail on demand. `pob.md` is Path of Building, the app; `trade.md` trade and prices; `materials.md` crafting; `items.md` judging one piece; `diagnosis.md` symptom check order; `gems.md` engraving and gem spending; `farm.md` farm comparison.
- `assets/context.json`: clean template, never a real player's data.
- `README.md`, `AGENTS.md`, this file: repository only.

## Rules that do not break

- PoB is central: the player's share link is the only way to see their build. No profile, inventory login or PC control. Teach PoB instead.
- Everything is a comparison: candidate against what the character has, what the guide wants, and what stage, money and goal allow.
- Three clean contexts in JSON: character, build guide, decision.
- Validated sources only (`SKILL.md` lists them). League, patch, price and meta are checked at the time, never written as fact.
- Trade research is read-only; buying, whispering or travelling only on explicit order.
- Transversal only: any player, build and league. No personal or dated data.

Customizing: fork (MIT). Your character, budget, preferences and filled context stay in your copy. Upstream takes only what helps any player.

## Quality bar

Accepted: a change that makes the agent act better in a real player situation, proven by a source or a test you ran, with no duplication and no core rule broken. Shorter is better; added text pays for itself by removing text elsewhere.

Not accepted: personal preference, dated prices or meta, generic advice, a rule repeated in a second file, or a mechanic claim without a validated source.

## Writing

Skill text is read by an agent mid-game: short, direct, essential, no detour. Concrete fact over generic claim. Every line must change behavior; a line that only sounds good is cut.

Not accepted, however correct it looks:

- Inflated importance, empty praise, ready-made conclusion, formulaic structure.
- "Not X, but Y" contrasts, shallow gerund analysis, clusters of AI vocabulary.
- Vague sources, invented citations, chatbot residue, placeholders.
- Em dashes, curly quotes, bold labels, excess bold, emoji markers, useless tables.

Write it plain, then cut it again. If a sentence survives only because it sounds polished, it goes.

## Editing and commits

- A rule lives in one file; others point to it. Duplication is a bug.
- Detail goes to `references/`. Every line must change behavior; cut the rest.
- English, direct, concrete. Frontmatter valid: `name: poe2-skill`, description saying what and when.
- One change per commit. Never commit a filled context, PoB link, screenshot or dated price. Read the diff first.

Commit message, same standard as the history:

    type: short summary of the one change

- Type: `feat` new rule or capability, `fix` wrong behavior, `refactor` same behavior with less or clearer text, `docs` repository text only, `chore` templates and housekeeping. An area prefix (`pob:`, `trade:`) replaces the type when the change is local to one reference.
- Summary: lowercase, imperative, no final period, one line. It says what changed, not that something changed.
- Body only when the why does not fit the summary: blank line, then the reason in plain sentences.

Good, from this history: `refactor: one home per rule, CONFIG owns permissions, drop duplication`. Bad: `updates`, `fix stuff`, `WIP`, `feat: various improvements to the skill`.

## Keeping it current

Each patch or league, recheck what ages: `references/items.md`, `references/materials.md`, `references/trade.md` and the source list in `SKILL.md`, against the validated sources. One pull request per fix, same as any change.

## Check a proposal first

Before branching, point your agent at a current `main` checkout and paste this with your proposal:

```text
Check this proposal against this repository. Edit nothing; do not branch, commit, or open a pull request.

Read CONTRIBUTING.md, AGENTS.md, SKILL.md, .github/pull_request_template.md, and every other file the proposal touches. Judge only by the rules in those files.

Reply with one verdict: fits, fits with changes, does not fit, or needs evidence. Name the exact file and place, any duplication or conflict, missing evidence, and any risk of wrong spending or crafting.

When it fits, with or without changes, draft the pull request title and every field in the template, plus the checklist items still to verify after the edit. When it needs evidence, name the exact evidence needed. When it does not fit, give the smallest fix, or say why to stop.

Proposal:
```

## Workflow

1. Fork, or branch from `main`, named after the change.
2. Add one thing at a time: one pull request, one behavior change, even if it touches several files. Unrelated changes wait for their own pull request.
3. Smallest change that does the job; prefer cutting duplication over adding text.
4. Verify: frontmatter valid, referenced files exist, `context.json` parses and stays clean, no personal or volatile data in the diff, touched rule in one place.
5. Pull request against `main`, in the template structure: title `type: short summary` (same as the commit), then Proposal, Change, Behavior before and after, Evidence, Text cost, and the checklist fully checked. A pull request that skips the structure or leaves checklist items unchecked is not ready for review.
