# waterloo-address-import

The **Waterloo city checkout** of the address-import family — city #8,
scaffolded 2026-08-16 by the breadth-first onboarding loop (engine
`future-work/multi-city/onboarding-queue.md`). Status: **onboarding**. No
proposal published, no uploads made; the config is a first draft for
conflation baseline runs.

The pipeline lives in the engine repo,
[`address-importer-friend`](https://github.com/skfd/address-importer-friend)
(see its README for setup). This repo carries only Waterloo's `config.toml`,
credentials (`.env.*`, gitignored, from the `.example` files), and — locally,
gitignored — `data/` with the OSM extract and `data/waterloo/tool.db`.

```bash
cd ../address-importer-friend
python run.py --city-dir ../waterloo-address-import
```

Source data: City of Waterloo address points via the sibling
[`ontario-address-changes`](https://github.com/skfd/ontario-address-changes)
tracker (`data/waterloo/waterloo.db`, 55,541 rows / ~33,401 civic addresses
at snapshot 1, 2026-06-09 — **the tracker's only materialized snapshot;
pulls stopped 2026-06-27**, a freshness question to resolve before upload).

Waterloo is the most derivation-heavy source yet, and it drove two engine
capabilities on scaffold day (2026-08-16): the source publishes **no number
field** (`number_from = "full"` derives it as the leading token of
CIVIC_ADDR) and **no unit field despite 41.9% of rows carrying one** as the
tail of CIVIC_ADDR ("29 BARREL YARDS BLVD 1205") —
`unit = "full-after-street"` derives it and the collapse policy folds the
stacks, avoiding the inflated-baseline mistake Hamilton's first run made.
Onboarding also caught a federated-hub trap: the regional search serves
Kitchener's "Planning_Communities" layer under a Waterloo banner
(point-tested 0.08%); the real fabric is the city's own 26 "District Plans"
polygons (99.81%).

Before any production upload: wiki proposal page, forum announcement, and
feedback window per the
[OSM Import Guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines)
— Toronto's [`IMPORT_PROPOSAL.mediawiki`](https://github.com/skfd/toronto-2-address-import/blob/main/IMPORT_PROPOSAL.mediawiki)
is the template.

MIT licensed.
