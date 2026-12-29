# catalog: what the Xenograph library holds and where

The catalog of the Xenograph library: every repository of the library (the shelf list), one card per record, and
the small address index that permanent addresses, the search box and the MCP servers read. A record's permanent
address (`https://xenograph.org/records/<id>/`) never names a repository; this catalog decides where it leads.

This edition describes the archive's `main` at release v0.247.0: **66,211 cards**, all live, one stacks shelf
(`ufo-records`, today the present public repository), nine planned reading rooms and three planned generated
repositories (`api`, `data`, `records`).

## Files

| File | Written by | What |
|---|---|---|
| `shelves.yaml` | hand (or the librarian commands) | every repository: name, kind, topic, what belongs there, rule, limit, status |
| `pins.yaml` | hand | records placed by hand, against the rule (none yet) |
| `log.jsonl` | the librarian commands | the move log, one line per step (empty: nothing has moved yet) |
| `reservations/<key>.json` | `library reserve` / `release` | a case reserved before it is written: `key`, `holder` (a neutral label), `since`, `expires` |
| `wants/want-<slug>.json` | `library wants add` / `close` | what the archive still needs: `kind` (pages, source, case, check, other), `title`, `about`, `status` |
| `cards/<shard>.jsonl` | `library catalog build` | one card per record, 256 shards |
| `where/parts.json`, `where/<shard>.json` | `library catalog build` | the address index, 256 shards |
| `catalog.json` | `library catalog build` | counts, the stacks commit the cards come from, measured and estimated sizes |

Generated files are never edited by hand. To rebuild after the records change:

```sh
pip install "xenograph-library @ git+https://github.com/xenograph-org/core@v0.2.2"
library catalog build --shelves shelves.yaml --stacks ufo-records=<checkout of the stacks> --out .
library catalog check . --stacks ufo-records=<checkout of the stacks>      # must say 0 problems
```

Building twice from the same records gives the same bytes. Build from a clean checkout of the stacks: the sizes and
the commit come from the committed tree, the cards from the files on disk.

## Cards (format 1)

`cards/<shard>.jsonl`: JSON Lines, one card per line, sorted by ID. The shard is the FNV-1a (32-bit) hash of the
record's file ID, modulo 256, in two hex digits; the file ID is the record ID with every character outside
`A-Za-z0-9._-` replaced by `-` (the same rule as the website's file names). The same rule picks the address index
shard, so a program finds a card or an address with one small read.

```json
{"id":"evt-roswell-1947","type":"event","title":"Roswell, New Mexico, 1947: the 'flying disc' recovery and its retellings","date":"1947-06-04","place":"Lincoln and Chaves counties, New Mexico; Fort Worth, Texas","topics":["ufo"],"stacks":"ufo-records","path":"data/events/1947/roswell.yaml","room":"ufo-1940s","status":"live","earlier":[]}
```

| Key | Meaning |
|---|---|
| `id` | the record ID; used once in the whole library, never reused |
| `type` | report, document, person, analysis, context, link, event, collection, claim, topic, source, picture |
| `title` | the record's name as the website lists it (people who are not public: their label, never a name) |
| `date` | the record's own date (event start, observation, document date ...), as precise as it gives it; null when it gives none |
| `place` | event region, report location as written, or context site; else null |
| `topics` | the topics the record carries: its stacks' topic, plus any a pin adds |
| `stacks`, `path` | the stacks shelf that holds the record and the file's path in it: its one home |
| `room` | the reading room that shows its page (by the partition rule and the pins) |
| `status` | `live`; or, for an ID that left (kept so it is never reused): `withdrawn`, `merged` (with `merged_into`), `moved` (out of the library, with `moved_to`) |
| `earlier` | earlier locations from finished log operations: `{shelf, until, log}` |

## Address index

`where/parts.json` lists the rooms (`name`, `topic`, `base`, `status`) and how to find a record; `where/<shard>.json`
maps file ID to a room's position in that list. It is the format the split trial's front door published at
`/api/v1/parts.json` and `/api/v1/where/`, which the website's search script and both MCP servers already read; the
front desk will publish these files there. A room's position never changes: rooms are added at the end of
`shelves.yaml` and retired, never removed or reordered. Only live cards are in it. While the rooms are `planned`, the
website is still the single site and nothing reads this index yet.

The room build reads it directly: `library build site --split-index where --part ufo-early` builds the ufo-early room.

## Sizes (this edition)

- 514 generated files plus the three lists, 26.3 MB: cards 23.2 MB (mean card 350 bytes, shards 73-108 KB), address index 3.0 MB (shards 9.5-14.1 KB).
  Largest file: a card shard of 108 KB.
- One record edited: its card's shard changes if the title, date, place or path changed, and `catalog.json` changes
  (it names the stacks commit). The address index changes only if the record changes room.
- 1,000 records moved to another room (for example the first 1,000 of the 1940s room): 248 card shards, 248 address
  shards and `catalog.json`.
- At 500,000 records with the same 256 shards: about 175 MB of cards, shards of about 700 KB, address shards of about
  90 KB. Both shard counts are settings in `shelves.yaml` (`card_shards`, `address_shards`); raising them to 1,024
  is one rebuild and one large commit, worth doing when shards pass about 500 KB.
- Room sizes in `catalog.json` are estimates (average page bytes per record type, marked `estimated`) until a room
  is built and measured. The alarm is at 700 MB, the limit 1,000 MB (GitHub Pages allows 1 GB per site).

## Generated repositories

Shelves of kind `generated` are built from the others and served as project sites under the root address, so
`/api/...` and `/data/...` keep their addresses without a server in front: `api` (the JSON API, with every record's
JSON and the address index), `data` (the JSON under `/data/`) and `records` (the pages at `/records/<id>/`: forwarding
pages to the rooms, withdrawn notices, merged forwarders). Each has `serves: /<name>/`, `from` and a limit like a
room's. `catalog.json` estimates their size (api about 4,500 bytes per live card, data about 3,050, records about
760); at that rate `api` reaches its 700 MB alarm at about 155,000 records and `data` at about 229,000. When they are
open, `where/parts.json` names them (`generated`) and rooms stop relinking `/api/` and `/data/` links. No room or
generated repository may be named like a folder of the front desk.

## Reservations

Before a case is written up, `library reserve --date 1966-03-20 --place "Dexter, Michigan" --holder <branch> --apply`
commits a file in `reservations/`; push it at once. Two reservations of the same case made at the same time add the
same new file, so the second push is refused and its rebase stops on the conflict: whoever pushed second picks
another case. A reservation expires after 14 days unless its holder reserves the case again; `library release` removes it when the work is merged.

## Checks

`library catalog check .` (and the `check` workflow) finds: an ID in two places (or two IDs sharing one address); a
card without a record and a record without a card (with `--stacks`); a card that differs from its record; a shelf
over its limit (a warning at its alarm); a pin or a log line naming an unknown record or shelf; a pin the cards do not
follow; cards in the wrong shard or out of order; an address index or summary that does not match the cards; a
generated shelf whose `serves` is not `/<name>/`; a room or generated shelf named like a front-desk folder;
reservations that expired or name the same case twice; wants in the wrong form or about unknown records.

Licence: CC BY 4.0, like the records ([LICENSE](LICENSE)).
