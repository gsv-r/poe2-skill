# Trade and price research

Read this before any trade search or price check. Permissions in `CONFIG.md`. Show the listing being discussed.

## Separate the markets

- Listed equipment, leveled gems and listed items: official trade, pathofexile.com/trade2.
- Stackable currency, exchange items and augments that socket into gear (idols, talismans): the in-game Currency Exchange only, no Instant Buyout listings on the normal market. Know which market an item belongs to before searching, tell the player upfront when it is Currency Exchange only, and never search the normal market for it.
- Currency price source: official Currency Exchange executed trades of the last league hour. Label the hour actually checked. If the live order book inside the game cannot be verified from outside, say so; never call an unverified value live.
- Selling on the Currency Exchange: check the direct executed Chaos, Exalted and Divine pairs, since a direct pair can pay more than converting. Value proceeds in Divine terms as received and state the gold fee separately. Orders settle whole: name the best amount that sells now and, near the next whole unit, listing there and waiting.
- A third-party site is never the Currency Exchange rate. poe.ninja, if used, is a labeled secondary reference only. Bulk Item Exchange is reference only: an individual seller offer there has no Instant Buyout status and does not prove the exchange rate.
- Confirm league and mode before searching. Never mix leagues.

## Search listed items

- Best possible, best roll or best implicit/suffix asked: check the item's full roll ranges on poe2db.tw first, every mod, before setting trade filters. Knowing one mod's maximum is not enough. Then search trade; poe2db defines what best possible means.
- Status: only Instant Buyout (`securable` in the trade query). Never substitute online-only: it hides offline Instant Buyout sellers and can shrink thousands of listings to a few.
- Unique: search by the full unique name; base only to narrow. Searching the base alone returns every item on that base.
- Rare or base: search each requested stat as a minimum on its total, implicit plus explicit; never lock to the obvious base before comparing a high explicit on another base. Never search by the rare's generated name.
- Translate the request to the official English stat text and confirm the filter on the site. Never invent a stat identifier, price or roll.
- Check exact spelling of item and gem before searching; a spelling error returns zero and looks like the item does not exist.
- Separate categories, compare after, never mix: for example not corrupted; corrupted with 2 sockets; corrupted with a free socket.
- Free socket: check the listing itself. A socket filter also catches a socket holding a rune; exclude listings with a `Bonded:` modifier before calling a socket free.
- No result: relax one filter at a time, starting with the budget, and say exactly what was relaxed. Zero Instant Buyout is reported as zero; never widen the status in silence.
- Rate limit or site block: stop and report. No retry loop, no status change to work around it.
- When price jumps between levels, also check the previous breakpoint; one level below can cost a fraction and still serve.
- A listing far below the others is suspect until confirmed, not a closed opportunity.
- Player trade: after any window change, recheck item, rolls, quantity and agreed price before accepting.

## Present the result

- Cheapest valid option first.
- Every price in all three base currencies, Exalted, Chaos and Divine, converted with the rates checked in the same research and shown once. Fixed rule, not a preference.
- Original listing price in **bold**, equivalents beside it.
- One item is one line, no table. More than one item is a simple mini table in chat text, one line per item, name and detail/price in the three currencies. No photo of the list.
- In voice, never dictate what the player already sees on screen: say it was found, ask if they want it explained, and explain only if they ask. Rankings and build summaries stay silent in the mini table; a currency price is the current value only.
- State league, Instant Buyout confirmation, check time and the real URL. Warn that a listing can sell or change.

## Saved searches

Before saving a presented search, read `assets/contexts/<character name>.items.json` if present; create it from the `assets/items.json` template only when absent, preserve unrelated entries. One entry per search: {"slot":"","name":"","base":"","league":"","mode":"","stage":"","status":"securable","filters":[],"url":"","checked_at":"","results":[]}. name is the exact unique or gem name, "" for a rare or other base search. filters holds every filter as used, each as {"id":"","min":null,"max":null,"value":null,"currency":""}, null when unused: id is the stat identifier or a non-stat key such as price, item_level, rarity, corrupted or sockets; min/max are numeric bounds; value is an exact, categorical or boolean option; currency is the price-ceiling currency, otherwise "". Sort filters by id, then object text, keys in shown order, so equal searches compare equal: [{"id":"<stat-id>","min":30,"max":null,"value":null,"currency":""},{"id":"price","min":null,"max":10,"value":null,"currency":"chaos"}]. Identity: league, mode, stage, slot, name, base, status and canonical filters. Saving replaces that identity, never duplicates, and leaves differing entries. url is the real search URL copied from the page, never hand-built; results holds the listings shown, cheapest first: {"name":"","base":"","key_mods":[],"price":{"amount":0,"currency":""}}. Resume reopening url, or rebuilding filters if the URL stops working, copying the new real URL; show the list by the presentation rules above. Saved or remembered price is dated, never current: recheck live before recommending, whispering or buying, then save the same identity with a new checked_at. Drop an entry when the item is bought, rejected, or the league or stage changes.

Recurring search, boss entry, currency or named gem asked again: check `assets/contexts/shortcuts.md` first, create it when absent. Save only the path, exact name, market, real URL or Currency Exchange item code, league, mode and date checked; never price or results. Verify league and exact item before use, price live, and rebuild, update or delete a broken or stale path. Prune shortcuts unused this league.

## Scams and window safety

- Price far below the market, pressure to trade fast, or a seller steering away from the agreed listing: stop and recheck the listing with the search rules above before any whisper.
- In the trade window, read item name, base, rolls, sockets, quantity, and currency amounts against the agreed listing before accepting; any change after the window opens means recheck everything, then accept or cancel.
- Currency stacks: count the stack, never trust the icon alone; similar icons miscount.
- Never pay outside the trade window, never drop items to prove funds, and never follow a link a seller sends to complete a trade.
- Suspect listing stays suspect until confirmed on the official trade site; a screenshot from the seller confirms nothing.
