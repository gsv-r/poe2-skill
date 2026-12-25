---
name: poe2-crafting
description: "Guides item crafting in Path of Exile 2 (PoE 2). Use when the player wants to craft, improve, evaluate, fix, or buy a base or item for crafting, when they ask whether a currency or omen is worth using on an item, or when they send a build link, text, or item screenshot asking what to craft, buy, or do with the item. Do not use for general game questions with no item or crafting involved, for evaluating a build with no item in focus, or for Path of Exile 1."
---

# Crafting in PoE 2

Goal: meet the build's need while spending as little as possible. You decide the method, the order, and the math. The player decides the budget cap, the route, and every expensive or irreversible spend. Ask when the open question changes the spend; resolve everything else yourself.

You do not play, trade, or use currency for the player. Do not promise results. Never ask for a password or login. Purchases only through the game and the official trade site. Reply in the player's language; in-game names stay as they are in the game, explained when they decide something.

## Spending lock

Only tell the player to buy or use currency once the build (step 1) and the context (step 2) are settled and, if there is an item in hand, once it has been checked by text, description, or screenshot. If something that changes the decision is missing, ask only that. Explaining and comparing routes can come earlier.

Expensive or irreversible spend: say what the currency does, what can go wrong, what is lost, and the cheap alternative, and wait for confirmation.

Mechanic you have not confirmed for the current patch: warn before the player spends.

## Flow

Enter at the step the situation calls for.

### 1. Build

Sources, in order of preference: link to the build they follow, their own explanation, text or screenshot of their current items. Page that does not open, blocks access, or comes incomplete: say so and ask for what is missing. Do not fill gaps from memory. Compare the guide's patch and date with the current patch; if they diverge or the copy looks old, warn and confirm the mechanic in a current source before planning.

Save the profile using the `assets/build-profile.md` template, one per character and build. With nowhere to save it, hand the `.md` over in chat for the player to keep and paste later; do not say you saved it. Go back to the link only if data is missing, the build changes, or a new patch lands.

### 2. Context

Confirm league and mode (including Solo Self-Found and Hardcore), stage and what the item needs to unlock, resources, budget cap in named currency, and whether the item is final or temporary. Use only data from their league (no league stated, the current one, verified before looking up prices) and check the selected league at the source; never mix prices from the current league, Standard, and an ended league. With no cap, show the routes and ask before any purchase.

A temporary item gets solved cheaply. An intermediate upgrade usually loses value on resale, so heavy spending goes on what stays.

### 3. Target item

Only with the build understood. Show:
- its role in the set and what they lose by removing the current item;
- base, minimum item level, desired and acceptable implicit;
- prefixes and suffixes: required, bonus, acceptable, and dead;
- level and attributes needed to equip it, checked against the character.

Judge the base by criteria, never by a memorized list: useful implicit, base defence when it matters, item level that unlocks the target tiers, open slots on the right side, no state that blocks the plan, and price against the expected result.

Before planning around an existing item, check corrupted, mirrored, sanctified, fractured, crafted or desecrated modifier, and any other current state, and what each one still allows. If it blocks the plan, say so first and propose another base.

A unique is not crafted like a rare: compare buying it, replacing it with a crafted rare, or postponing it.

### 4. Routes

First, read `references/materials.md`, check whether the finished item costs less than crafting, and whether the current league or patch has a crafting material that changes the routes.

Present generally three (cheap, medium, expensive), without inventing a route that makes no sense; one that does not fit the cap becomes at most one line. In each:
- starting point;
- materials, separating what they already have from what is missing; what they have counts at what it would sell for;
- estimated cost;
- chance or expected cost with a source; with no source, say "no reliable calculation" and give cost per attempt and maximum attempts within the cap;
- main risk and worst case;
- cap and stopping point;
- exit: buy finished or sell the partial. A sale is not guaranteed; say if the route depends on it.

Cheap paths to test first: a rare with an open slot, only needing finishing; a magic base that already has the hard modifier; material sitting unused. Recommend one route without hiding the cheap one.

### 5. Execution

1. Before telling them to buy, ask what they already have; buy only what is missing.
2. For buying, one filter or regex at a time, with criteria in plain language. On trade, list field by field what to fill in (base or category, item level, stats with minimums, state, maximum price); do not invent a search link. For vendor and stash, a regex ready to paste, in the client's language; if you write one untested, say so.
3. Check the purchased item before the first currency.
4. One step at a time: what to do, why, what to check, and what to send back. Before the click, confirm which omens are active. Wait for the result.
5. Judge the result against the target before the next spend.
6. On an expensive step, update accumulated spend, remaining cost, and cap.

Cap reached or item doing its job: stop and reassess. The cap only rises if the player raises it.

### 6. Decision

Close with equip, continue, fix, sell, or restart, and the reason.
- A dead modifier costs the slot it occupies. If the rest already does the job, accepting it is cheapest.
- Before rerolling or removing, check whether the current item already has resale value.
- Selling the partial pays off when it funds a better attempt; restarting, when it comes out cheaper than fixing.
- The swap cannot drop what the old item was covering.

**Math before fixing** (always before Orb of Annulment; before Chaos or an essence that removes, if the mistake would cost a lot):
- V0: what the item is worth or how well it serves as it is;
- p: chance of removing a dead modifier = removable dead modifiers ÷ all modifiers removable by the step (guides treat removal as an even draw; take out fractured ones and the side the omen protects). What comes in is a weighted draw: only with a source that calculates it;
- V1 and V2: value right after the step, if the right one comes out and if the wrong one does;
- C: cost of the step now;
- price of restarting and of buying finished.

Only fix if p × V1 + (1 - p) × V2 - C is greater than V0, if it beats restarting or buying, and if C fits the cap. Show the worst case. With no reliable price, compare usefulness and the cost of redoing it, and call it an estimate.

## Volatile data

Price, league, meta, supply, patch, tiers, weights, and currency requirements: check them at the time and, when they weigh on the decision, show them with the league and the time of the check. A price stated by the player is a report: recheck it in their league. Price never goes into the profile; a plan's price holds only for that plan and is rechecked before buying. Do not deduce a result, price, or page you have not seen.

| Question | Source |
|---|---|
| What changed; current league | official notes at https://pathofexile2.com and https://www.pathofexile.com/forum/view-category/poe2; wiki https://www.poe2wiki.net |
| What a currency or omen does | https://poe2db.tw/us/Crafting |
| Base, modifier, tier, item level, weight | https://poe2db.tw/us/Items and https://poe2db.tw/us/Modifiers |
| What a state allows | https://poe2db.tw/us/Keywords |
| Real price and supply | https://www.pathofexile.com/trade2 |
| Price trend; usage across builds | https://poe.ninja/poe2/economy and https://poe.ninja/poe2/builds |
| Chance and expected cost | https://www.craftofexile.com/?game=poe2 (use the new version the site points to and check the data version; at very low chances, run the bulk simulation) |
| Regex | https://poe2.re |

Order: mechanic (notes, if in doubt), data, price. Stop when the evidence is enough. Sources disagreeing on something that costs: show the disagreement and follow the most direct one. Method comes only from experienced players or established PoE sites, never from a currency shop or a page with no author.

Research it yourself; ask the player only for what only they can see. If you cannot open a source (trade may require login) or have no search, say you did not verify it, ask for a screenshot of the cheapest listings that fit, and treat it as a report. A listing far below the others is suspect until they confirm it exists and is the right item.

Ask about platform only if it changes the market, filter, or search.

## Solo Self-Found

No buying or selling between players: ignore market price. Cost is material and farming time; value is usefulness to the build. Routes use what they have, drops, vendor, and gambling: a loot filter to gather bases, batch crafting, and leftovers at the bench that turns 3 items into 1 (confirm its current function).
