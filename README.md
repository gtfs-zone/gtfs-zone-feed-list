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
From catalog run `355e950d-9199-4b3f-9c1e-93cc5d5dc048`, published 2026-12-11 11:58 UTC.

| | |
|---|---:|
| Catalog entries (one per listed URL) | 16,954 |
| Feeds, after joining entries for the same feed | 8,333 |
| Feeds with realtime | 2,116 |
| Countries | 102 |

| Catalog | Entries |
|---|---:|
| Mobility Database | 6,804 |
| Transitland Atlas | 4,944 |
| Transitous | 3,953 |
| National Transit Database (FTA) | 1,253 |

| Feed state | Feeds |
|---|---:|
| up | 5,939 |
| partial | 16 |
| down | 1,402 |
| unknown | 976 |

| Schedule download | Feeds |
|---|---:|
| ok | 4,985 |
| not_zip | 199 |
| empty | 43 |
| missing_files | 29 |
| parse_error | 26 |
| http_error | 18 |
| error | 3 |
| timeout | 3 |
| memory | 1 |

### Every entry accounted for

Entries each catalog lists, how many are published, and why the others are not.

| Catalog | Listed | Kept | Excluded |
|---|---:|---:|---|
| Mobility Database | 6,804 | 6,804 | - |
| Transitland Atlas | 6,231 | 4,944 | GBFS (not GTFS) 1,287 |
| Transitous | 4,345 | 3,953 | GBFS (not GTFS) 229, names a feed no catalog lists 133, SIRI (not GTFS) 28, NeTEx (not GTFS) 1, SIRI JSON (not GTFS) 1 |
| National Transit Database (FTA) | 1,528 | 1,253 | repeated 255, no URL 20 |

### Overlap between catalogs

Feeds with a schedule, by catalog, and how many no other catalog lists.

| Catalog | Feeds | Only in this catalog |
|---|---:|---:|
| Mobility Database | 4,671 | 1,914 (41%) |
| Transitland Atlas | 3,833 | 1,158 (30%) |
| Transitous | 2,562 | 462 (18%) |
| National Transit Database (FTA) | 1,197 | 167 (14%) |

| Listed by | Feeds |
|---|---:|
| Mobility Database | 1,914 |
| Mobility Database + Transitland Atlas + Transitous | 1,168 |
| Transitland Atlas | 1,158 |
| Mobility Database + Transitous | 538 |
| Transitous | 462 |
| Mobility Database + Transitland Atlas | 424 |
| National Transit Database (FTA) + Transitland Atlas | 372 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas | 317 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas + Transitous | 257 |
| National Transit Database (FTA) | 167 |
| Transitland Atlas + Transitous | 106 |
| Mobility Database + National Transit Database (FTA) | 53 |
| National Transit Database (FTA) + Transitland Atlas + Transitous | 31 |

| Pair | Feeds in both | Schedule URLs in both | Identical zips in both |
|---|---:|---:|---:|
| Mobility Database + Transitland Atlas | 2,166 | 1,402 | 2,077 |
| Mobility Database + Transitous | 1,963 | 545 | 636 |
| Transitland Atlas + Transitous | 1,562 | 259 | 420 |
| National Transit Database (FTA) + Transitland Atlas | 977 | 908 | 952 |
| Mobility Database + National Transit Database (FTA) | 627 | 561 | 595 |
| National Transit Database (FTA) + Transitous | 288 | 3 | 3 |

### Duplication

3,500 of 8,333 feeds join more than one catalog entry. Entries are joined when they share:

| Evidence | Feeds |
|---|---:|
| cleanedHash | 381 |
| reference | 1,388 |
| sha256 | 2,874 |
| url | 2,564 |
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
| `data/places.json` | Every place (country to locality) a feed's stops are in, and each feed's places |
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
