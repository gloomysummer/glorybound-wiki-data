# GloryBound Wiki Data Snapshot (2026-12-02)

Structured, machine-readable snapshots of the GloryBound Roblox game references published on [gloryboundroblox.wiki](https://gloryboundroblox.wiki). Built to make the site's tier lists and code list citable and easy to diff over time.

**Snapshot date: 2026-12-02.** This reflects the wiki's Update 5: Ascension-era content as checked on that date. The official Roblox listing announced **Update 6: Act II** on 2026-11-30, so treat this as a dated snapshot, not the latest game state. Always check the live wiki first:

- [Home](https://gloryboundroblox.wiki/)
- [Class tier list](https://gloryboundroblox.wiki/tier-list)
- [Blessings tier list & drop rates](https://gloryboundroblox.wiki/blessings-tier-list)
- [Active codes](https://gloryboundroblox.wiki/codes)
- [Update 5 Ascension patch notes](https://gloryboundroblox.wiki/update-5-ascension)

Source: `gloryboundroblox.wiki` pages above, cross-checked against the Roblox games API for universe `10768652372` on 2026-12-02. Store prices and spin odds come from the Roblox Developer Products API for the same universe. Tier placements are community-reported consensus / hands-on playtesting, not official developer rankings.

## Files

| File | Contents |
| --- | --- |
| `data/classes.csv` | 4 classes: tier, weapon, unlock requirement, role, strength |
| `data/blessings.csv` | Blessing tier list with rarity and best class pairings |
| `data/codes.csv` | 10 active codes as of 2026-12-02 with reward and release era |
| `data/sources.json` | Source URLs, universe id and verification date |

## Notes on data quality

- The wiki itself is in an index-recovery period after 2026-11-26; this snapshot is meant to be a stable citation point, not a live feed.
- Berserker's weapon is called a "two handed axe" in the official store text and "Greatsword" in player guides; both are recorded.
- Individual promo-code expiration dates are not published by the developer. Codes are labelled Active as of the snapshot date only.

MIT licensed. Do not present this snapshot as official developer data.
