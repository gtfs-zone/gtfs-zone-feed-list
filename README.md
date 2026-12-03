# gtfs.zone feed list

Every public GTFS and GTFS Realtime feed listed by the feed catalogs below, in
one place, as plain JSON. This repository is a read-only mirror of the catalog
files published at <https://data.gtfs.zone/>, updated automatically.

## What this is, and what it is not

- **An index of aggregators, not another aggregator.** It works like a
  browser's root store, which lists certificate authorities without being
  one. No feed is curated, added or ranked here: every GTFS and GTFS Realtime
  entry with a URL in each catalog is included as that catalog publishes it.
- **An unopinionated superset.** Entries that describe the same feed are
  joined into one, by fixed rules only (a shared URL, identical schedule data,
  a catalog's own link between a realtime feed and its schedule; the full list
  is in the catalog's
  [architecture notes](https://github.com/gtfs-zone/gtfs-zone-feed-catalog/blob/main/docs/architecture.md#logical-feeds)),
  never by name matching. Every feed keeps its `members`: the catalog and id
  of each entry behind it. Nothing is dropped for being down, outdated or
  duplicated; those are reported, not filtered.
- **A mirror.** The files in `data/` are byte-for-byte copies of the CDN files,
  each checked against the sha256 in `data/manifest.json` before it is
  committed. The data is built by
  [gtfs-zone-feed-catalog](https://github.com/gtfs-zone/gtfs-zone-feed-catalog);
  this repository holds no other code than the mirror script.

## Sources

| Catalog | License |
|---|---|
| [Transitland Atlas](https://github.com/transitland/transitland-atlas) | CC-BY-4.0 |
| [Mobility Database](https://mobilitydatabase.org) | CC0-1.0 |
| [National Transit Database (FTA)](https://data.transportation.gov/d/2u7n-ub22) | Public Domain U.S. Government |
| [Transitous](https://github.com/public-transport/transitous) | CC0-1.0 |

Know another catalog of GTFS feeds that should be included? Open an issue,
here or in
[gtfs-zone-feed-catalog](https://github.com/gtfs-zone/gtfs-zone-feed-catalog/issues).

## Stats

Rendered from `data/` by the mirror on every update.

<!-- stats:start -->
From catalog run `419d2fa5-f008-4ad3-b2a9-a741ab14147a`, published 2026-12-03 12:35 UTC.

| | |
|---|---:|
| Catalog entries (one per listed URL) | 16,782 |
| Feeds, after joining entries for the same feed | 8,161 |
| Feeds with realtime | 2,107 |
| Countries | 102 |

| Catalog | Entries |
|---|---:|
| Mobility Database | 6,758 |
| Transitland Atlas | 4,851 |
| Transitous | 3,920 |
| National Transit Database (FTA) | 1,253 |

| Feed state | Feeds |
|---|---:|
| up | 5,877 |
| partial | 65 |
| down | 1,744 |
| unknown | 475 |

| Schedule download | Feeds |
|---|---:|
| ok | 5,057 |
| not_zip | 142 |
| missing_files | 26 |
| http_error | 18 |
| parse_error | 10 |
| timeout | 4 |
| empty | 1 |

### Overlap between catalogs

Feeds with a schedule, by catalog, and how many no other catalog lists.

| Catalog | Feeds | Only in this catalog |
|---|---:|---:|
| Mobility Database | 4,653 | 1,891 (41%) |
| Transitland Atlas | 3,857 | 1,139 (30%) |
| Transitous | 2,548 | 454 (18%) |
| National Transit Database (FTA) | 1,197 | 162 (14%) |

| Listed by | Feeds |
|---|---:|
| Mobility Database | 1,891 |
| Mobility Database + Transitland Atlas + Transitous | 1,208 |
| Transitland Atlas | 1,139 |
| Mobility Database + Transitous | 496 |
| Transitous | 454 |
| Mobility Database + Transitland Atlas | 427 |
| National Transit Database (FTA) + Transitland Atlas | 373 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas | 320 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas + Transitous | 257 |
| National Transit Database (FTA) | 162 |
| Transitland Atlas + Transitous | 102 |
| Mobility Database + National Transit Database (FTA) | 54 |
| National Transit Database (FTA) + Transitland Atlas + Transitous | 31 |

| Pair | Feeds in both | Schedule URLs in both | Identical zips in both |
|---|---:|---:|---:|
| Mobility Database + Transitland Atlas | 2,212 | 1,410 | 2,123 |
| Mobility Database + Transitous | 1,961 | 545 | 639 |
| Transitland Atlas + Transitous | 1,598 | 286 | 432 |
| National Transit Database (FTA) + Transitland Atlas | 981 | 907 | 953 |
| Mobility Database + National Transit Database (FTA) | 631 | 560 | 600 |
| National Transit Database (FTA) + Transitous | 288 | 3 | 3 |

### Duplication

3,488 of 8,161 feeds join more than one catalog entry. Entries are joined when they share:

| Evidence | Feeds |
|---|---:|
| cleanedHash | 2,887 |
| reference | 1,382 |
| sha256 | 2,912 |
| url | 2,566 |
<!-- stats:end -->

## When and how it is updated

1. **Daily at 09:00 UTC** the gtfs.zone catalog pipeline reads every catalog,
   checks every URL and downloads every schedule zip once. It publishes to
   data.gtfs.zone when it finishes, usually about an hour later, and writes
   `manifest.json` last.
2. **Every hour at :17 UTC** the [Mirror workflow](.github/workflows/mirror.yml)
   runs [`scripts/mirror.py`](scripts/mirror.py). If `manifest.json` names a
   run this repository does not have yet, it downloads each file, checks its
   size and sha256 against the manifest, writes `data/` and the stats above,
   and commits as `chore(data): catalog run <run_id>`. Any mismatch fails the
   run and nothing is committed; the next hour tries again.

GitHub can start scheduled workflows some minutes late. The mirror only reads
the public CDN: nothing on the gtfs.zone side can write to this repository.

## Files

| File | What it holds |
|---|---|
| `data/manifest.json` | Run id, publish time, attribution, and the bytes and sha256 of every file |
| `data/feeds.json` | One entry per feed: name, place, URLs, state, schedule facts, `members` |
| `data/sources.json` | Every catalog entry as the catalog lists it, with its check result |
| `data/search.json` | A compact form of `feeds.json` for search boxes |
| `data/summary.json` | The counts behind the stats above |
| `data/snapshots/index.json` | Index of the daily status snapshots on data.gtfs.zone |

`status.json` (every URL's latest check) changes on every run and is not
mirrored; read it from <https://data.gtfs.zone/status.json>.

To check a file yourself:

```sh
sha256sum data/feeds.json
python3 -c "import json; print(json.load(open('data/manifest.json'))['artifacts']['feeds.json'])"
```

## License

The data in `data/` comes from the catalogs above under their licenses
(Transitland Atlas requires attribution), as listed in
`data/manifest.json` `attribution`. Each feed belongs to its publisher and is
licensed on the publisher's terms. The mirror script is AGPL-3.0
(`LICENSE.txt`).
