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
From catalog run `c01eaf91-cb8a-4d2c-87b3-6e67c03e4a3d`, published 2026-12-31 11:11 UTC.

| | |
|---|---:|
| Catalog entries (one per listed URL) | 17,135 |
| Feeds, after joining entries for the same feed | 8,409 |
| Feeds with realtime | 2,153 |
| Countries | 103 |

| Catalog | Entries |
|---|---:|
| Mobility Database | 6,869 |
| Transitland Atlas | 5,014 |
| Transitous | 3,999 |
| National Transit Database (FTA) | 1,253 |

| Feed state | Feeds |
|---|---:|
| up | 5,941 |
| partial | 17 |
| down | 1,443 |
| unknown | 1,008 |

| Schedule download | Feeds |
|---|---:|
| ok | 5,127 |
| not_zip | 154 |
| missing_files | 26 |
| http_error | 17 |
| parse_error | 9 |
| timeout | 3 |
| empty | 1 |

### Every entry accounted for

Entries each catalog lists, how many are published, and why the others are not.

| Catalog | Listed | Kept | Excluded |
|---|---:|---:|---|
| Mobility Database | 6,869 | 6,869 | - |
| Transitland Atlas | 6,305 | 5,014 | GBFS (not GTFS) 1,291 |
| Transitous | 4,394 | 3,999 | GBFS (not GTFS) 230, names a feed no catalog lists 135, SIRI (not GTFS) 28, NeTEx (not GTFS) 1, SIRI JSON (not GTFS) 1 |
| National Transit Database (FTA) | 1,528 | 1,253 | repeated 255, no URL 20 |

### Overlap between catalogs

Feeds with a schedule, by catalog, and how many no other catalog lists.

| Catalog | Feeds | Only in this catalog |
|---|---:|---:|
| Mobility Database | 4,674 | 1,907 (41%) |
| Transitland Atlas | 3,858 | 1,138 (29%) |
| Transitous | 2,618 | 495 (19%) |
| National Transit Database (FTA) | 1,197 | 137 (11%) |

| Listed by | Feeds |
|---|---:|
| Mobility Database | 1,907 |
| Mobility Database + Transitland Atlas + Transitous | 1,189 |
| Transitland Atlas | 1,138 |
| Mobility Database + Transitous | 532 |
| Transitous | 495 |
| Mobility Database + Transitland Atlas | 417 |
| National Transit Database (FTA) + Transitland Atlas | 396 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas | 316 |
| Mobility Database + National Transit Database (FTA) + Transitland Atlas + Transitous | 256 |
| National Transit Database (FTA) | 137 |
| Transitland Atlas + Transitous | 111 |
| Mobility Database + National Transit Database (FTA) | 57 |
| National Transit Database (FTA) + Transitland Atlas + Transitous | 35 |

| Pair | Feeds in both | Schedule URLs in both | Identical zips in both |
|---|---:|---:|---:|
| Mobility Database + Transitland Atlas | 2,178 | 1,384 | 2,083 |
| Mobility Database + Transitous | 1,977 | 568 | 663 |
| Transitland Atlas + Transitous | 1,591 | 260 | 426 |
| National Transit Database (FTA) + Transitland Atlas | 1,003 | 930 | 978 |
| Mobility Database + National Transit Database (FTA) | 629 | 564 | 605 |
| National Transit Database (FTA) + Transitous | 291 | 3 | 3 |

### Duplication

3,542 of 8,409 feeds join more than one catalog entry. Entries are joined when they share:

| Evidence | Feeds |
|---|---:|
| cleanedHash | 2,928 |
| reference | 1,383 |
| sha256 | 2,944 |
| url | 2,594 |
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
