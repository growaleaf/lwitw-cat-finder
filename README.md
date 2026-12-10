# Little Witch in the Woods: Cat Fish Finder

Static page. A "by fish" lookup lets you type a fish name and see which cats love or like it. A full sortable, searchable table of all cats sits below it, filterable by personality.

## Data

Parsed directly from the Next.js data payload embedded in `../source.html` (bloxodes.com, "All 15 Cats and How to Befriend Them in Little Witch in the Woods", https://bloxodes.com/wiki/little-witch-in-the-woods/cats, fetched 2026-12-10; page itself says "Updated on November 1, 2026"), cross-checked against `../source.txt`, into `../parsed.json`, then embedded in `data.js`.

15 cats parsed across Active (7) and Lazy (8), matching both the source's own per-section counters and its title, "All 15 Cats". Every cat has an appearance, a personality, exactly one loved fish and exactly three liked fish, with no missing fields, placeholders, or "Read more" truncations in the source.

## Files

- `index.html` — the page
- `data.js` — the 15 cats' appearance/personality/loved-fish/liked-fish data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
