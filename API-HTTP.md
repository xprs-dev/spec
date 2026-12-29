# XPRS station HTTP API

Reference for the HTTP interface an XPRS station may offer on its local
network. Implementations that follow it stay compatible: a tool written
against one station works against every other, whether the station is a
desktop application or a microcontroller.

This is a convenience interface, not the protocol. The wire protocol needs
no HTTP: stations speak 250-byte text packets over their bearers, and a
station reachable over IP answers on port 4242 (XPRS.md section 24.4), where
everything is an ordinary packet. The HTTP API exists for people and tools on
the same network: browsing what a station heard, reading its log, handing it
a packet to transmit. Nothing here adds vocabulary to the protocol.

Reference implementations: the XPRS application (desktop and phone) and the
XPRS station firmware. Where they differ today, the table at the end says which
side has to move.

## General rules

- Port 80, plain HTTP. The audience is the operator's own LAN; a station on
  a hostile network turns the API off, not the encryption on.
- Responses are JSON, `Content-Type: application/json`, with
  `Access-Control-Allow-Origin: *` so browser tools work from anywhere.
- Every response carries `"ok": true` or `"ok": false` plus `"error"` with a
  short reason.
- Timestamps are UTC epoch seconds. A station without a synchronised clock
  reports what it has: `0` in row timestamps, `"+<milliseconds since boot>"`
  in log timestamps, and `"time": "unsynced"` in any response that carries
  timestamps, so a client is never left guessing which scale it is reading.
- Unknown query parameters are ignored. Unknown endpoints are 404. A station
  states what it implements in `/api/services`; a client asks that first
  rather than probing.
- Budgets and limits are the station's own. A small station may cap `limit`
  lower than this document's defaults; the response's `count` tells the
  client what it actually got.

## Endpoints

### GET /api/status

Who and how this station is.

```json
{
  "ok": true,
  "app": "xprs-esp32",
  "board": "m5stack-core",
  "callsign": "X3LTSH",
  "uptime_s": 4211,
  "heap_free": 41200,
  "time": { "synced": true, "epoch": 1755556270, "tz": "+00:00" },
  "radios": { "espnow": true, "lan": true },
  "archiver": { "enabled": true, "count": 132, "epoch": "A" }
}
```

`app`, `callsign`, `uptime_s` and `time` are required; the rest is what the
station has. The application reports its own shape today (see the table); its `app`
and callsign fields are the stable part.

### GET /api/services

What this station serves and what can be asked of it -- the HTTP mirror of
the `t:service serve:` announcement (XPRS.md sections 24 and 36).

```json
{
  "ok": true,
  "serve": ["index", "history", "mailbox"],
  "features": { "digipeater": false, "bridge": true, "igate": true,
                "archiver": true, "share": false },
  "api": ["status", "services", "history", "mail", "send", "log"]
}
```

- `serve` is exactly the list the station would put in its `serve:` field on
  the air. Empty when it serves nothing.
- `features` are the station's own switches, named as its settings name them.
- `api` lists the endpoint names from this document that the station
  implements, so a client feature-detects with one request.
- `station` is the station's own callsign, which the web chat shows beside its
  title. A station that leaves it out is asked `/api/status` (`callsign`).
- `page` says what the web chat page may offer here (the portal repo's
  README): `tabs`, `session` (a visitor can prove their key, `/api/session`),
  `mailbox` (the station offers to hold a visitor's mail and takes their
  signed `t:mailbox` and `t:receipt` through `/api/xprs/send`, below),
  `admin` (this station has an administrator, `/api/admin`), `moderation`
  (its rooms have moderators, XPRS.md section 10.10), `rooms` (it hosts
  closed groups of its own, `/api/rooms`, section 10.10.1), `alerts` (who may
  post a `t:warning` or `t:info` through it: `moderators` or `everyone`,
  section 10.10.2; the page lists the ones it holds as a feed), every
  `page_<name>` setting the administrator set on `/api/admin` as `<name>`
  (the page's banner, stylesheet and logo), and `app`.
- `urls` and `urls_pending` say where the internet reaches this station's web
  chat, on a host with the public-name service (the server edition): the
  addresses that work now (`https://` once a certificate is served, else
  `http://`), and the names its public addresses give that nobody can reach
  yet, because the router has not let TCP ports 80 and 443 in for that
  address or the test from outside has not run. Such a station adds
  `station` to `page.tabs`; the page lists both on its Station view. A
  station without the service leaves both out.
- `rns` describes the Reticulum node on the station's TCP port (XPRS.md 13.4):
  `{"port": 4242, "reachable": true, "dial": "x3ptzm.xprs.dev"}`. `reachable`
  is what the names keeper found from outside (`null` until it has tested),
  `dial` is what the station announces as `dial:` because of it, absent while
  it announces none. The page shows it on its Station view.
- `file` says the station keeps and serves files by reference
  (`/api/xprs/file/<ref>`, below): `{"get": true, "put": true, "max": 2097152}`,
  `max` the largest it takes or hands out through this API, in bytes. A
  station without it serves none, and the page offers no upload there.
- `maps` lists the map files (`.pmtiles`) the station shares from a folder
  on its disk: `[{"ref": "<b64u>.pmtiles", "name": "world-z10-20261125.pmtiles",
  "size": 3818549299}]`, each read by range from `/api/xprs/file/<ref>`. The
  page draws its base map from the most detailed `world-z<N>-<day>` one at
  once. A station that shares none of its own but reaches, over a Reticulum
  visit, an archive it hears that does, lists that archive's `world-z` maps
  with `"from": "<callsign>"`, and answers `GET /api/xprs/file/<ref>` for
  them by reading the range asked (256 KB at most a call, `206`; the page
  reads on from a short answer) from that archive: its visitors see the same
  map. The first `/api/services` after a start waits up to 8 s for that
  answer; the list is kept an hour, and asked again a minute after finding
  none. A station without either (a board) leaves `maps` out or empty; the
  page then looks for the station's `t:file` announcements of such a file.
- `page.storage: true` says the station has the storage for collections (a
  computer, a board with a memory card) and hosts `gallery`, `music` and
  `library` rooms (below). `page.gallery: true` is the same, its first name.
  A board on its own flash leaves both out, and the page shows the Gallery,
  Music and Library disabled there.
- `page.place: {"pos": "49█████,8█████", "acc": 100000}` is where the station
  says it is, exactly as it airs it (`pos_share`, `pos_range` below): the
  square, never the point. Absent when it shares none.

### GET /api/xprs/history

The station's archive of packets, newest first.

Query parameters, all optional:

- `since`, `until` -- epoch seconds, or the packet timestamp form
  `YYYY-MM-DD_hh:mm:ss` (XPRS.md section 4.3). Both accepted everywhere.
- `only` -- one packet type name (`message`, `observation`, `status`, ...).
- `kind` -- packet type names separated by commas (`identity,message`). A
  visitor reads conversation and identities; `service` (XPRS.md 12.9, who
  serves what) only when named here, never in the default listing. It is how
  a browser with no station of its own finds archives to keep its mail.
- `call` -- only packets FROM this callsign (base form matches suffixed).
- `dir` -- `in` (heard) or `out` (this station transmitted it).
- `room` -- `local`, `regional` or `global`: one chat room (XPRS.md 9.11),
  undirected records heard in range, by the scope their author wrote before
  `m:` (no scope, `scope:global` or a country is `global`). A page asks a room
  at a time so one busy room cannot fill the window; an unknown room matches
  nothing. A hosted room's callsign (below) reads that room. A torrent's
  X6 callsign (XPRS.md 10.11) reads the torrent this station holds: the
  lines `cmd:history only:<X6>` is answered with (its identity, its archive,
  a `t:file` per file with its path in `m:`), or 404 when it does not hold
  it. With `kept=1` an archive that holds none of its files but keeps its
  list, as the index of who holds what (XPRS.md 12.9.2), answers with that
  list, `"kept": true` and `"holders"`, the devices the torrent names: it is
  how a reader sees what there is while the device that has it is away. The
  files are asked of the holders. Without `kept=1` it answers 404, as it does
  for a torrent whose newest identity has no `nick:` (a private one) and for
  a list signed by another key than the one the `X6` is known by. A holder
  that answers 404 itself is believed before any kept list. The row of a file its owner described also has `about`: that file's
  description as XPRS.md 7.7.1 writes it, a `t:file` with the same `file:`,
  its title and description in `m:` and its topics in `tag:`. The row of a
  picture its catalog has a thumbnail for has `"thumb": 1` (read it with
  `GET /api/xprs/file/{ref}?thumb=1`). A private
  torrent is read with `session=` by a callsign it is shared
  with, and only the folder it was shared with when it was one; anybody
  else gets the 404. `invite=<secret>` (from an invitation link,
  `https://xprs.dev/in/<x6>#invite=<secret>`, which carries it after `#` so
  no server is sent it on the way) first lets the
  session's callsign in, the part the link was made for, until the holder
  cancels the link. The station keeps only the secret's SHA-256. The files
  of such a torrent are read at `/api/xprs/file/<ref>?session=<token>`,
  with `Cache-Control: private`.
- `root` -- a thread (XPRS.md 7.4, 18.5): the packet with this identifier
  and every row carrying `root:<id>` or `r:<id>`, oldest first within the
  window. With `room=`, inside that room.
- `limit` -- rows to return; default 30, cap 200.
- `after` -- the `cursor` of an earlier answer of this station: only the
  rows it filed after that answer, among those the other parameters select.
  A station that cannot place the mark (it restarted, the mark is older than
  what it remembers, it knows no `after`) answers as if it were absent.

```json
{
  "ok": true,
  "count": 2,
  "held": 132,
  "time": "synced",
  "cursor": "mhz3k2a.4711",
  "rows": [
    { "ts": 1755556210, "bearer": "espnow", "rssi": -49,
      "from": "X1RD89", "to": "", "type": "observation",
      "sig": "unverified", "own": false,
      "wire": "t:observation f:X1RD89 link:ble peers:1 ..." },
    { "ts": 1755556190, "bearer": "lan", "rssi": 0,
      "from": "X16JK8", "to": "X3LTSH", "type": "command",
      "sig": "verified", "own": false,
      "wire": "t:command f:X16JK8 d:X3LTSH cmd:history ..." }
  ]
}
```

Row keys are the application's: `ts` (the sender's claim, 0 when it made none),
`bearer`, `rssi` (0 when the bearer has none), `from`, `to` (empty for a
broadcast), `type`, `sig` (`verified`, `unverified`, `forged`, `none`),
`own` (true when this station originated it), `wire` (the packet verbatim --
the author's bytes, the author's signature). `held` is the archive's total.

`cursor` marks where the station's filing stood when it answered: a string
the asker hands back unread as `after`. It is how a page that asks again
every few seconds is told a packet once. `since` cannot do it alone: it
compares the sender's timestamp, and a packet arrives when it arrives (an
archive hands it on an hour later, a relay's copy comes after the answer),
so an asker has to reach back some minutes, and without `after` every row of
those minutes comes back at every ask. Both are sent together: `since`
bounds what the station reads, `after` what it sends. A station that keeps
no such mark leaves `cursor` out. Also in `/api/xprs/mail`.

`try` (asked with one callsign in `call`): the archives that keep that
callsign's words, best first, never this station. It is the redirect a
`cmd:history` miss names in `m:try` (XPRS.md 12.9): the callsign's own
declared holders (`t:mailbox hold:`), then the archives whose directories
list it, then where gossip last saw it. It is how a page finds a person
whose own devices are off. A station that keeps no directory leaves it out;
an empty list means it knows of none.

Mail (a record carrying `d:`) in the general listing follows the radio rule
(XPRS.md 12.7): it belongs to its two parties. A request with no `session`
gets the public rows only. A `session` (`/api/session`, a proven key) adds
the mail its callsign sent or received; the station's owner or administrator
reads all of it. An earlier edition of this document let an HTTP API on the
operator's own LAN show everything it held, and both reference stations did;
a hotspot full of strangers is not the operator's LAN, and the ESP32 station
now applies the rule like the Dart core.

### GET /api/xprs/groups

Public groups ranked across this station's archives (XPRS.md 12.9.7), where
`/api/services` says `page.groups`: `?by=active` (the default: posts this week
and the last), `members` or `growing` (joins in the last four weeks); an open
group ranks under `active` only.

```json
{ "ok": true, "by": "active", "sources": 2, "rows": [ { "g": "X5A3F2",
  "name": "Reading circle", "open": false, "members": 4, "posts": 7,
  "posters": 3, "joins": 1 } ] }
```

Counts are estimates (about 13%). `sources` is how many archives' indexes
went into it. Fifty rows at most.

`?g=<name>` asks about ONE group, an open group's name or a closed one's `X5`
callsign: which archives list it in their index, this station first when it
does itself, and its row of the ranking when it has one. It is how a link to a
group is resolved: somebody who never heard the group is sent to a station
that keeps it. A torrent's `X6` (XPRS.md 10.11) answers the devices its own
key declared as holding it (`t:mailbox hold:`): a torrent link
`https://xprs.dev/in/<x6>` names nothing else.

```json
{ "ok": true, "g": "X5A3F2", "holders": ["X3PTZM", "X3ARC2"],
  "row": { "g": "X5A3F2", "name": "Reading circle", "open": false,
           "members": 4 } }
```

A group no index lists answers `holders: []` and no `row`, not an error: a
private group is in no index (12.9.7) and is still reached by whoever was
invited to it. Anything that is not a group name is `400`.

### GET /api/xprs/torrents

What an archive knows of torrents (XPRS.md 10.11). It answers for the torrents
that name it as one of their archives, and for no others.

- `q` -- 2 to 100 characters: torrents and files whose names have every word.
  `n` -- how many, 50 at most.
  `{"ok":true,"rows":[{"address","x6","name","files","bytes","path"?,"size"?}]}`.
  `address` is the address of the torrent with its whole key (and the file in it);
  a row with a `path` is a file. 404 where nothing is indexed.
- `archives=1` -- which archives to ask about the torrents this one has heard
  of: the fewest that together answer for all of them, the one that answers for
  the most first. `not` -- callsigns separated by commas that were not reached;
  other archives of the same torrents take their place.
  `{"ok":true,"torrents":412,"archives":[{"call":"X3ARC1","n":300},...]}`, `n`
  being how many torrents no archive before it in the list answers for.

A search asks the nearest archives `archives=1` and `q` together, then `q` of
the archives they name.

- `holds=X6ABC` -- what this device has of a torrent, for a follower that picks the
  files the fewest others have: `{"ok":true,"whole":true}`, or `"whole":false` with
  `have`, the first ten hexadecimal digits of the hash of each file it has whole.
  404 for one it does not hold, a private one, and one its owner follows
  privately.
- `q` may also be the SHA-256 of a file (hexadecimal, or as a `file:` reference
  has it): the torrents that have it; or `like:` and sixteen hexadecimal digits:
  the pictures that look like it. The digits are a difference hash: the picture
  averaged to 9 by 8 grey dots, one bit for each dot brighter than its right
  neighbour, row by row; alike are pictures that differ in at most ten bits.

### GET /api/xprs/archives

Who the other archives are and how to reach them, as each signed it:
`{"ok":true,"wires":[...]}`. For every archive heard of in the last three hours
its newest `t:service`, its observation, its `t:identity` with `k:` and its
statement of a Reticulum identity (XPRS.md 13.0.5, 6.3.3). A device asks the
archives it knows, and through them finds the ones it does not.

### GET /api/xprs/hosts

`call` -- a callsign. `{"ok":true,"call","archives":[...],"hosts":[...]}`: the
archives it named, and the devices that follow it and host it (XPRS.md 12.9.2),
the one heard last first.

### POST /api/xprs/hosts

An archive says what it follows and gives to others: `{"session","calls":[...]}`,
the whole list, which replaces the one it gave before. The session proves its key.
`{"ok":true,"took":n}`: for how many of them this station is an archive. A device
that is no archive for everybody says it with a `t:service` instead (XPRS.md
12.9.2).

### GET /api/xprs/copies, POST /api/xprs/copies

Two archives of the same people compare their copies (XPRS.md 12.9.9). The
session proves the key of an archive (`X3`). Everything is answered only for
people whose newest signed declaration names both it and this station: 403 when
there is none, or for anybody else.

- `GET ?weeks=8` -- per person and week, how many records are held and the first
  32 hexadecimal digits of the SHA-256 over their identifiers (XPRS.md 5),
  sorted, joined by line feeds. A week is numbered from the Monday before
  1970-01-01, UTC. At most 60 weeks.
  `{"ok":true,"people":{"X1ABC":{"2973":[12,"9f..."]}},"lists":{"X6ABC":["<ref>",40960]}}`;
  `lists`: the reference and length of the list of each torrent both keep.
- `GET ?call=X1ABC&week=2973` -- the identifiers of that week.
- `POST {"session","call","have":[ids]}` -- which of them are not here:
  `{"ok":true,"want":[ids]}`. 500 at most.
- `POST {"session","call","want":[ids]}` -- those records as they were signed:
  `{"ok":true,"wires":[...]}`. 100 at most.
- `POST {"session","call","wires":[...]}` -- records the other one lacked:
  `{"ok":true,"took":n}`. Each is checked on the key of its author.

Compared are messages, reactions, statuses and blog posts said by or to the
person, except those a `scope:` keeps off the internet and e-mail.

### GET /api/xprs/mail

Store-and-forward: what the station holds FOR a callsign.

- `call` -- required; the callsign whose waiting mail is listed.
- `session` -- required unless the station's documentation says otherwise:
  a session proving `call` itself, or the owner's or administrator's;
  anything else is `403`.
- `limit` -- as above.

Response is the history shape, filtered to records that carry `d:` naming
that callsign. This is the question a returning station asks first, and the
question an operator asks when deciding whether the mailbox is doing its
job.

### GET /api/session, POST /api/session

A visitor proves their key. `GET` gives a one-time nonce; `POST` takes
`{"wire": "t:session f:<call> ts:<stamp> m:<nonce> sig:<..>"}`, signed with
the key the station has heard bound to that callsign (a `t:identity k:`
through `/api/xprs/send` first; `409` until it has). The reply names the
session and, on a station that is an archive, where the visitor's mail is
kept (XPRS.md 9.12, 12.8.3):

```json
{ "ok": true, "session": "<token>", "call": "X1QZ3N",
  "holders": [], "offer": "X3RLY7", "mail": 0 }
```

- `holders` -- the callsigns holding this visitor's mail: the `hold:` of the
  active declarations the station verified, and the station itself when it
  serves the visitor.
- `offer` -- present only when `holders` is empty and the station has room:
  it offers to be the visitor's mailbox and serves them from this moment
  (their mail is kept longest, 12.11). Only the visitor's key may say where
  their mail goes (9.12), so the page answers with a signed
  `t:mailbox f:<call> ts:<stamp> hold:<offer> until:<+30d> sig:<..>` through
  `/api/xprs/send`; every other archive learns of it from that packet.
- `mail` -- messages the station holds for the visitor, acknowledged ones
  excluded.

A `t:mailbox` or `t:receipt` through `/api/xprs/send` must verify against a
key the station knows (`409` when it has none for `f:`, `400` when the
signature does not hold): both are acted on by whoever hears them, and a
forged one misroutes or deletes somebody else's mail. The page acknowledges
the mail it shows with `t:receipt ... r:<id> s:ack` (9.7.1), which is what
lets every holder release its copy.


### POST /api/text

The text screen of one wapp of the station, for a visitor who proved their
key (`session`): what a terminal shows of that wapp over SSH, for a page or
an application that draws it itself. Offered where `page.text` says so.

```json
{ "session": "<token>", "wapp": "games", "id": "<screen>",
  "lock": "<64 hex>", "cols": 60, "rows": 24, "in": "2", "wait": 15000 }
```

- `wapp` -- the folder of the wapp on the station (`[a-z0-9-]`).
- `id` -- the screen a first call opened; without it, or with one that
  ended, a new one is opened in the folder of the wapp. One screen per
  visitor and wapp: a new one closes the older.
- `lock` -- on the call that opens: what opens the things the wapp keeps for
  this person on the station, made by their device from their key
  (HMAC-SHA256, key text `xprs-person-kv-v1`, over the 64 hex digits of the
  private key). The key itself is never sent; with no `lock` the wapp keeps
  nothing for them. Nothing is said or signed as the visitor by the station (see `post` below).
- `in` -- keys typed, as a terminal sends them (`\r` for Enter).
- `wait` -- milliseconds the station may hold the call until it has
  something to show (at most 15 s); without it the answer comes at once,
  after what `in` caused.

```json
{ "ok": true, "id": "<screen>", "out": "<text with terminal escapes>", "ended": false }
```

`post`, when present, is a list of things the wapp asked to say as the
visitor (a letter of a game), each with the fields of the application's
`hal_xprs_post` (`to`, `text`, `want`). The station has no key of theirs:
the client says each one itself, as an ordinary XPRS message composed and
signed with the visitor's key (XPRS.md 7), and the station treats it as on
its way. A client takes only words addressed to one callsign.

`out` is what the shell wrote since the last call: plain text, CR LF, and
the escapes of 6.1 of wapps.md (cursor moves, clear, colours). `ended` says
the screen closed (`exit`, or nobody called for three minutes). Errors:
`403` without a session or for a callsign the station does not admit, `404`
for a wapp it does not run, `429` when it holds as many screens as it may.

### GET /api/names, POST /api/names

The names keeper (XPRS.md 13.0.3), on the one station that keeps a zone for
the others. A station without it answers 404.

`GET` gives a challenge: `{"ok": true, "zone": "xprs.dev", "station":
"X3PTZM", "nonce": "<16 hex>", "you": "<the address the request came from>"}`.
The nonce is good for five minutes, once. `you` is what a claim must name:
a client behind a NAT or a proxy sees another address there and makes no
claim.

`POST` takes the signed claim as the body, one packet:
`t:service f:<call> d:<station> ts:<now> dial:<you> k:<npub> m:<nonce> sig:<..>`.
`200 {"ok": true, "name": "x3ptzm.xprs.dev", "next": 604800}` names the
station (`next`: seconds until it should claim again; `"dns": "pending"` when
the zone's API asked to wait and the keeper will write it from its sweep;
`"rns": "open"` or `"closed"` with `"rns_port": 4242`, whether the keeper's
signed ping to that port from outside came back from the claimant, XPRS.md
13.0.3).
Refusals: `400` malformed or not a claimable label, `403` with the reason
(`not signed by k:`, `f: is not derived from k:`, `no such challenge`, `ts: is
not now`, `ts: is not after the last claim`, `dial: is not where this request
came from` with `you`, `that address cannot be a station here`), `409 held by
another key` with `until`, `413` body over 2 KB, `429` the per-address limit or
the day's new-label cap. Everything is checked before anything is stored or
written; the rules are the spec's.

### GET /api/xprs/devices

Who is in reach: the stations heard recently, which is what a station's own
screen shows and what a visitor on its hotspot most wants to know.

- No parameters. The window is the station's own -- the reference ESP32
  uses 300 seconds, the same one its Reachable panel uses.

```json
{"ok":true,"heard":1843,"count":2,"devices":[
  {"call":"X1QZ3N","bearer":"lora","rssi":-92,"dist_m":84,"hops":0,"age_s":14},
  {"call":"X1MB7K","bearer":"lan","rssi":0,"dist_m":-1,"hops":0,"age_s":62}]}
```

`heard` counts every packet since boot. `rssi` is 0 where the bearer has
none, and `dist_m` is then -1. Where there is a signal, `dist_m` is an
estimate from it and nothing better: a log-distance model knows nothing
about the wall in the way. `hops` is the `via:` length when last heard, so
0 is a neighbour and 1 is somebody a relay carried.

### GET /api/stats

Traffic over time: the three series a station charts for itself.

- `view` -- 0 ten-minute buckets, 1 hourly, 2 daily. Default 0.

```json
{"ok":true,"view":0,"bucket_s":600,"points":24,
 "devices":[2,3,1],"rx":[41,50,12],"tx":[3,9,0]}
```

Oldest bucket first, `points` entries in each array. A station that has no
wall clock has nothing to bucket by and answers `points":0` with empty
arrays -- it is not an error, and the caller should say so rather than draw
a flat line.

### POST /api/xprs/send

Hand the station a finished packet to transmit. The body is the packet
itself: either raw text, or JSON `{"wire": "..."}`.

The station validates syntax and nothing else: the packet parses under
XPRS.md section 4, is at most 250 bytes, and carries `t:` first and an `f:`.
It does not compose, complete, sign or rewrite -- the caller owns the
content, including the callsign it chose to write into `f:`. A station MAY
refuse wires whose `f:` is not its own; the reference implementations
transmit what they are given, because the API answers only on the
operator's network and the operator already owns the radio.

```json
{ "ok": true, "id": "a3f21c", "wire": "t:status f:X1AB3 ts:... hello" }
```

`id` is the section 5 identifier of what was aired. A packet that fails
validation gets HTTP 400 and `{"ok": false, "error": "<reason>"}`; nothing
is transmitted.

A post longer than one packet (`t:blog`, XPRS.md 7.6) is sent as its parts,
in order, each a call of its own and each aired as given. A part alone
carries no verifiable signature: the last one's `sig:` covers the whole
(9.1.1), so a station that insists on a signature on what it airs lets a
part (`n:` present) through unsigned and unverified, as it would any part it
heard on the air. Whoever reads the set joins it and judges the signature on
the whole, which is what the web chat page does for its Blog feed.

### GET /api/xprs/file/{ref}, POST /api/xprs/file/{ref}

A file by its content reference: the `ref` of XPRS.md 7.7, the SHA-256 as 43
base64url characters (or 64 hex), a dot, the type. It is the store the
station's file lanes already end in, offered over HTTP; nothing here knows a
post, a page or a feature. A formatted text (XPRS.md 4.11) names its images
this way, and a reader on this API fetches them here.

`GET` answers the bytes, `Content-Type` from the type, with
`Cache-Control: public, max-age=31536000, immutable` (`private` for a file
not open to everyone) and the hex digest as `ETag` (the bytes under a
reference never change). It answers 404 `{"ok": false, "error": "not held"}`
when the station does not hold them, 403 `not a public file` when the
visitor may not have them, 413 when it is larger than `file.max`, and 400 for
a value that is not a reference.

`?thumb=1` answers a picture's thumbnail instead (`image/jpeg`, at most
320 pixels on its longer side), taken from the catalog of a torrent this
station holds that lists the picture (the catalog's `zx_media` row of kind
`thumbnail`, keyed by the picture's SHA-256). A public torrent's thumbnail
goes to anybody; a private torrent's only with the `session=` of a callsign
the picture is shared with. 404 `no thumbnail here` otherwise: the page
shows the picture itself or an icon.

A 404 may say who does hold them: `try`, the callsigns a `q:have` miss names
in `m:try` (XPRS.md 8.1, 12.9.2: the holders this station's index knows, else
a few other archives), and `size`, the exact size the holders said. The
asker reads the same reference there, on this API, and checks the bytes
against the hash; the station fetches nothing on its behalf. Left out when
the station knows nobody.

Who may have the bytes is the reach of the words that carried them (XPRS.md
11.2: the hash is public, the bytes are not). A file posted in a hosted room
(a chat room's picture, a Gallery photo, a Music track, a Library file: the
`file:` of any packet the room took, field or text) is that room's: served
to whoever may read the room, decided at each ask, so a room made private
closes its old files too, and the newest post of a file decides. The visitor
proves who they are with `?session=<token>`, the same token as everywhere on
this API; the page adds it to every file address it draws. A file posted in
no room is open to anyone. A private file outside the hosted rooms (a closed
group's, a pair's) goes to the callsign a session proves, as a signed
`cmd:file` would.

`GET` answers `Range: bytes=...` with 206 and `Content-Range` (a film
seeks), and every file answer carries `Accept-Ranges: bytes`; a station
streams a file, it does not hold it whole.

`POST` stores the request body (raw bytes, any `Content-Type`) under the
reference, and only when the bytes hash to it:

```json
{ "ok": true, "ref": "nYxKzGm4vT2pQ8dW5jR7cL0aFbNs9hUe3oXiC6EkM1w.jpg", "size": 48213 }
```

400 when the bytes do not match the reference or there are none, 413 past
`file.max` (or past the free storage), 429 past the same per-visitor rate as `/api/xprs/send`. What is
stored is a stranger's deposit (XPRS.md 12.11): the station may evict it
under its own storage policy. `?room=<call>` names the hosted room the upload is for, with the uploader's
`?session=`: the file is that room's from the moment it is stored, before the
post that names it (a private picture is never open in between), unless a
post already bound it. 403 `not a room you read` when the session may not read
that room. `?preview=1` says the file is a picture's preview (XPRS.md
7.7.7); a station that keeps files in folders keeps those in `.thumbnails/`
beside the originals, and serves both under their references alike. `?session=<token>` of the station's administrator, a moderator, or a
moderator of a room it hosts makes the file the station's own (a gallery's
photographs and films): kept, never evicted, and limited only by the storage,
not by `file.max`, which stays the limit for everyone else. The body is
streamed into storage and checked as it arrives; nothing that size is held. Storing a file airs nothing; whoever wants the
bytes asks for them by the reference (XPRS.md 8.1, 11.2).

### GET /api/admin, POST /api/admin

The station's administrator and the settings it holds for visitors. The
administrator is a visitor who proved their key with a session (`/api/session`,
the portal repo's README), so the station never holds a password; it keeps the
callsign and the key it was claimed with, and a session for that callsign
signed by another key is not the administrator.

`GET /api/admin?session=<token>`:

```json
{ "ok": true, "admin": "X1ALIC", "owners": ["X1ALIC"], "you": true, "local": true,
  "claimable": false,
  "rooms": { "regional": { "read": "everyone", "write": "asked",
                           "may_read": true, "may_write": true, "asked": false },
             "local": { ... }, "global": { ... } },
  "settings": { "room_local_read": "local", "room_regional_write": "asked", ... },
  "asks": [ { "call": "X1BOBB", "room": "global", "at": "2026-11-29T10:58:00Z",
              "local": true } ],
  "writers": { "local": [], "regional": ["X1BOBB"], "global": [] } }
```

- `admin` is null when the station has none. `you` says whether the session is
  the administrator's; only then are the `settings` included.
- `owners` (with or without a session) lists the people the station belongs
  to, as its `s:policy` answer names them on the air (XPRS.md 11.9): on a phone
  or a desktop, the profiles on the device. Empty on a station that is its own
  identity. A person's page opened through one of their devices checks it is
  theirs here, since a phone has owners from its first start and an
  administrator only once somebody claimed it.
- `local` says whether the asker is on the station's own network: a private
  address (RFC 1918, loopback, link-local, IPv6 unique-local), or an address in
  one of the IPv6 prefixes the station itself holds.
- `claimable` is true when there is no administrator and the asker is local.
- `rooms` (with or without a session) says, for each chat room, its rules
  (`read`, `write`, as in the settings below) and what this asker may do
  there (`may_read`, `may_write`; with a session, `asked`: they asked to
  write and wait). A page shows a room it may not write in read-only, with
  an Ask to write where the room takes asks.
- `asks` and `writers` (the administrator only): who asked to write in which
  room, and who was let in, per room.
- `public_moderators` (with or without a session) lists the `npub`s whose
  removals this station honours in the Regional and Global rooms (XPRS.md
  10.10.3); empty when its operator turned that off. A visitor whose own key
  is listed signs `t:moderate f:<callsign> ts:<now> r:<id> remove:message`,
  with no `d:`, and posts it to `/api/xprs/send`; anybody else's is refused
  with 403. Removed identifiers are in `moderation.removed` on
  `/api/xprs/history`, as a station moderator's are. The conformance suite
  checks the listing and the refusals on every station; given a key the
  station under test lists (`XPRS_PUBLIC_MOD_KEY`), it checks the removal
  too.

`POST /api/admin` with JSON `{"action": ..., "session": "<token>"}`:

- `claim`: become the administrator. Only while there is none, and only from
  the station's own network: the moment after a board is flashed or a server
  installed. From the internet it is refused (403), or the first stranger to
  find a public station would own it.
- `set` with `"settings": {...}`: the administrator changes settings. Unknown
  names or values are refused (400) and nothing changes.
- `release`: the administrator gives the station up; it is claimable again.
- `ask` with `"room": "local" | "regional" | "global"`: a visitor with a
  session asks to write in a room whose `write` is `asked` (409 otherwise).
  Asking twice lists them once; paced like a post. The administrator sees it
  in `asks`.
- `allow`, `refuse`, `revoke` with `"room"` and `"call"`: the administrator
  lets somebody in to write in a room (their ask goes), declines an ask, or
  takes a permission back.
- `locate`: the station asks its owners' phones in reach where they are
  (XPRS.md 8, `t:request d:<owner> q:pos`, signed); a phone answers a station
  its owner owns with its own fix. The answer, taken only from a phone asked,
  signed by its key and within two minutes, becomes `pos_at`; sharing stays
  as chosen. Answered with the state at once (`pos_asking: true` while it
  waits), 409 when no owner's phone is in reach or the station cannot ask.
  A station that can reports `pos_locate: true` in its settings, and saying
  yes to `pos_share` with no `pos_at` asks once by itself.
- `appoint`, `dismiss`, `lift` with `"call": "<callsign>"`: on a station whose
  rooms are moderated (XPRS.md section 10.10), the station signs, as itself,
  `grant:<call> role:mod` (appoint) or `grant:<call>` (dismiss a moderator, or
  lift a removal), files it and airs it. Only the administrator may ask.

Claiming also has the station offer the new administrator `role:mod`, which
their page accepts with their own signature, so the administrator moderates
like anybody appointed.

On such a station the state also carries the asker's place in the record:
`station` (the callsign that is `d:` of every act), `role` (`admin`, `mod`,
`invited` or `none`) and, when invited, `offer` (the identifier of the grant
to accept). A moderator or the administrator also gets `moderators`,
`invited`, and `away` (`[{"call": ..., "until": ...}]`, no `until` meaning
until lifted).

Moderators do not go through `/api/admin`: they sign `t:moderate` acts about
the station's rooms in the browser and post them to `/api/xprs/send` like any
wire. The station takes one only when `d:` is its own callsign, the signature
verifies against a key it holds, and the signer is a moderator now (or is
accepting an offer made to them, `r:<grant> accept:mod`); a grant from anybody
but the station is refused. It then enforces the record on what it serves: a
removed message (`r:<id> remove:message`) and the publications of somebody sent
away (`revoke:<call>`, with or without `until:`) are left out of
`/api/xprs/history`, except `sos`, `warning` and `info`; a post from somebody
sent away is refused (403); and the history answer carries
`"moderation": {"removed": [ids], "away": [callsigns]}` so a page already
showing them takes them down.

Each answers with the state, as GET does. The settings:

| Setting | Values | Default | What it does |
|---|---|---|---|
| `room_local_read`, `room_regional_read`, `room_global_read` | `everyone`, `local`, `nobody` | `local`, `everyone`, `everyone` | who reads the chat room (an undirected `t:message` by its `scope:`; none is Global) through this page. A room the asker may not read: its rows are left out of `/api/xprs/history` (for Local, every `scope:local` row), and asked for `room=<r>` the answer has no rows and `"private": true`. The administrator and the moderators always read |
| `room_local_write`, `room_regional_write`, `room_global_write` | `everyone`, `asked`, `local`, `nobody` | `asked` | who `/api/xprs/send` takes a message in that room from (403 otherwise, naming why): anybody, people the administrator let in (their signature verified against the key they asked with), the station's network, nobody. What a visitor writes goes out on the station's radios, so by default nobody does until let in. The administrator and the moderators always write, and nobody writes in a room they may not read |
| `local_private`, `who_may_post` | as before | | accepted from older pages and stored as the rooms' own: `local_private` sets `room_local_read` (`local` or `everyone`), `who_may_post` sets the three `room_<r>_write`; a station whose administrator had chosen `local`/`nobody` (or a public Local) keeps that choice |
| `who_may_alert` | `moderators`, `everyone` | `moderators` | who may post a `t:warning` or `t:info` through `/api/xprs/send` (XPRS.md 10.10.2); the administrator and the moderators always may, and an author always withdraws their own |
| `reach_alerts`, `reach_posts`, `reach_chat` | `local`, `regional`, `global` | `regional`, `regional`, `global` | how far away a kind may come from and still be kept, shown, relayed and served (the bearer classes of XPRS.md 9.11): a `t:warning`/`t:info`, an undirected `t:blog`, an undirected `t:message`/`t:status`/`t:reaction` heard on a wider bearer is delivered if addressed and otherwise goes no further; never a `sos`, a followed author's, or an answer to the station's own ask |
| `follow` | callsigns or `npub1…` keys, space-separated, at most 64 | empty | whose words are kept from anywhere and fetched from their own station across the internet |
| `peers_mode` | `open`, `named`, `mesh` | `open` | `named`: records are exchanged only with `peers`; another station asking for history gets this station's own publications only, and an alert or a post heard on the air is kept only when its author or a station in its `via:` is a peer |
| `peers` | station callsigns, space-separated, at most 32 | empty | the trusted stations of `peers_mode: named` |
| `pos_share` | true, false | false, and unchosen | whether the station says where it is: the same choice as a phone's Settings > Location, one setting whichever screen makes it. Nothing is aired until its administrator says (`pos_chosen` reports whether they have); a station never shares by default |
| `pos_at` | `lat,lon` in degrees, at most 5 decimals, or empty | empty | the station's exact point, kept on the station and never aired nor shown to a visitor |
| `pos_range` | metres: `100000`, `10000`, `1000`, `100` or `10` | `100000` | how much everyone may read: the beacon and the identity carry the square of that size that holds `pos_at`, its digits past the range barred (XPRS.md 6.2.1, 15.1: `49█████,8█████` with `acc:100000`) |
| a host switch, e.g. `auto_update` | true, false | the host's | a switch the station's program defines and reads for itself; only a station that has it reports it in `settings`, and one that has not refuses the name (400). The server edition's `auto_update`: look for a newer release every six hours and install it (its `update` command and timer) |
| `page_<name>` | text, at most 8000 characters | unset | what the web chat page defines for itself and its administrator writes: the station stores the string as given and reports it as `page.<name>` on `/api/services`; set to empty it is gone. The page uses `page_banner` (HTML under the header), `page_css` (a stylesheet of its own), `page_logo` (HTML in place of the logo); a station need know none of these. An older page's `page_pos`, `pos` and `acc` become `pos_share`, `pos_at` and `pos_range` once, at the next range up (25 km is 100 km) |

### GET /api/rooms, POST /api/rooms

The closed groups this station hosts (XPRS.md section 10.10.1): ordinary `X5`
groups whose key the station holds and whose traffic it files and serves but
never airs. `GET /api/rooms?session=<token>` lists the rooms the asker may see:
every public room, and the private rooms the asker is in (or all of them, to
the administrator).

```json
{ "ok": true, "rooms": [ { "call": "X5A3F2", "name": "Block C", "about": "residents",
  "kind": "chat", "visibility": "public", "posting": "members",
  "shared": false, "state": "open", "role": "member", "can_post": true } ] }
```

`kind` is `chat` (the default: a conversation), `forum` (topics and
comments, XPRS.md 18.5, with the conversation beside them), or a collection:
`gallery` (photographs and films), `music` (albums of tracks) or `library`
(shelves of any files), below. `shared` says
whether other stations may hold a copy (below); a room this station mirrors
from another carries `owner` (that station's callsign) instead, and
`mirrored: true`.

`role` is the asker's place in the room (`admin`, `mod`, `member`, `invited`
with the `offer` to accept, or `none`); `can_post` says whether a message from
the asker would be taken. `state` is `closed` while the room takes new posts
from its moderators only (XPRS.md 10.4.2), else `open`.

A group by name: `GET /api/xprs/history?room=<GROUP>` with an open group's
name in capitals (XPRS.md 7.3, e.g. `LISBOA`) or the callsign of a closed group
this station does not host (`X5…`, section 10) returns the rows addressed to
it that the station holds. For a closed group the rows are shown as 10.7
displays them (what members wrote at that moment, less what moderators took
down; an unverifiable record fails open) and the answer carries
`group: {state, verified, name, n, subs, role, offer, offer_role}` (`n`: how
many messages the station holds for the group, all told, where the rows are
only a page; `subs`: the groups this one lists as part of itself, section
10.2, as `[{g, name, n}]`, present when there are any, each read by its own
callsign, `n` again its count of held messages. A station that does not
count leaves `n` out and the page shows no number. What is new since a
visitor last looked is the page's own arithmetic, kept in the browser; the
station keeps nothing per visitor; then the asker's
place, when a session is given and the station keeps the group's record) and
`moderation` (`removed`, and `edits`: `{id: text}`, a moderator's correction
of each publication, 10.4.1; hosted rooms carry `edits` too). A visitor's
signed `t:moderate` about such a group (an acceptance, a leave, a moderator's
act) goes through `/api/xprs/send` like a post to it; its record judges it. A private group's rows stay
sealed. Writing to a group is an ordinary signed post with `d:<GROUP>`.

Asking to join (XPRS.md 10.3): in a public room where only members post, a
`t:message` from somebody who is no member is taken as a request: filed,
answered `"request": true`, at most once an hour per person and room (else
429). In the room's history such a row (by an author who was no member at its
`ts:`) is served only to the room's moderators, the administrator and its own
author, marked `"request": true`; members never see it. Staff answer with a
grant: `add` here, or a moderator's own signed `grant:` (a room moderator may
grant membership, never appoint). A moderator or the administrator also gets `members`,
`moderators` and `invited`.

`POST /api/rooms` is the administrator's (JSON, `session` required):

- `create` with `name`, optional `about`, `kind` (`chat`, `forum`,
  `gallery`, `music` or `library`, default chat), `visibility` (`public` or `private`, default public) and `posting`
  (`members` or `anyone`; a private room is always `members`). The station
  founds the group with its own `X3` key, naming itself in `hold:` (XPRS.md
  10.1, 10.10.1), and offers the administrator `role:mod`, which their page
  accepts. The answer names the new room in `room`.
- `update` with `call` and any of `name`, `about`, `kind`, `visibility`,
  `posting`, `state` (`closed` or `open`: the station signs `state:` in the
  room's record as its admin, XPRS.md 10.4.2).
- `share` with `call`, `shared` (true or false) and `peers` (callsigns of the
  stations that may hold a copy; required for a private room, optional for a
  public one, where an empty list means any station). The station then
  answers `cmd:history only:<call>` to those stations and asks them the same
  (XPRS.md 10.10.1). Sharing a private room is served-to-members at two
  operators, and the page says so before it asks. `mesh` (true or false)
  shares the room with every trusted station instead (`peers_mode: named`,
  `peers` on `/api/admin`): it is served to each of them, its identity goes
  out in the answer to their neighbour ask, and a station that meets a
  trusted peer's room that way mirrors it on its own, so a mesh converges on
  the same forum categories. The room's JSON carries `mesh`.
- A room of kind `mesh` is a mesh group: its roster is the station's trusted
  set when `peers_mode` is `mesh` (docs/plan-mesh-trust.md, the app repo).
  A station holds at most one, created here or joined with `mirror`. `add`,
  `appoint` and `remove` grant and revoke stations; at a station that
  co-administers a mirrored mesh they are signed by the station's own key.
  `accept` with `call` accepts the offer the mesh's record holds for this
  station, signed by its key. A mesh takes no posts; its JSON carries
  `station_role` (`owner`, `mod`, `member`, `invited`, `none`) and, when
  invited, `station_offer`.
- `keep` with `person` (an `X1`), `owner` (the `X3` that hosts the rooms) and
  `rooms`, a list of `{call, name, about, kind, posting, identity}`: the public rooms
  of that person, handed to an archive they declared (XPRS.md 10.10.1). Not the
  administrator's: the session is `owner`'s or `person`'s, and the person's signed
  `t:mailbox` must name both `owner` and this station, else `403`. `identity` is the
  room's founding `t:identity`, whose `hold:` names `owner`. The whole list each time;
  a room no longer in it is let go. Answers `{"ok":true,"kept":["X5..."]}`. Each
  room then carries `people` (whose it is) and `kept_by` (the other stations that
  keep it). The board engine answers `400`.
- `mirror` with `call` (the room's `X5`), `owner` (the station that holds
  its key) and optionally `name`, `about`, `kind`, `visibility`, `posting`
  (the copy's own serving options): this station fetches the group's
  identity from the owner, then its record and its posts, and serves the room
  as the owner's record says, with no authority of its own in it. `unmirror`
  with `call` stops that and forgets the copy's options; what was filed stays
  filed. `sync` with `call` asks the room's peers now rather than at the next
  period. A peer's `cmd:history only:<call>` that finds nothing in its window
  is answered `404 m:try` naming the room's other holders, so a third station
  finds one (XPRS.md 12.9). A shared room lists `peers` and `seen` (stations
  that asked for it and were answered); a mirrored one carries
  `mirrored: true` and `owner`.
- `close` with `call`: the station stops serving the room and forgets its
  options; the key and the signed record stay.
- `add`, `appoint`, `remove` with `call` and `member`: the station signs, as
  the room, `grant:<member>`, `grant:<member> role:mod` or `revoke:<member>`.
  A grant is an offer the person accepts by posting
  `t:moderate f:<them> d:<room> r:<offer> accept:member` (or `accept:mod`)
  through `/api/xprs/send` (XPRS.md 10.3.1).

Reading a room is `GET /api/xprs/history?room=<call>&session=<token>` (a
private room answers 404 to anybody not in it); posting is a signed
`t:message` (or `t:reaction`) with `d:<call>` through `/api/xprs/send`, taken
from a member (or anybody, where `posting` is `anyone`) whose key the station
has heard, filed and not aired. A room's moderators act as in section 10.10:
`r:<id> remove:message`, `revoke:<call> [until:]`, signed by them.

**A forum room** takes `t:blog` as well, under the same posting rule: with
`title:` it opens a topic (or replaces the author's earlier one of that
title, XPRS.md 18.1); without a title and with `r:` (and `root:` below the
first level) it is a comment on a topic (18.5); a long one arrives in parts,
signed on the last (9.1.1): each part but the last is answered `202` with
`held`, and the last `200` with the whole's `id`, which is what the station
files and serves. `t:message` to the room stays its conversation.
`GET /api/rooms?topics=<call>&session=<token>` is the room's index, the
newest 100 topics by last activity:

```json
{ "ok": true, "room": "X5F0RM", "topics": [
  { "id": "5f2c1a", "title": "balun-question", "from": "X1RD89",
    "ts": 1754668930, "replies": 2, "last": 1754671200, "edited": false } ] }
```

A topic's thread is `GET /api/xprs/history?room=<call>&root=<id>` (the
opening post in every edition, then the comments), and `kind=blog` on the
room lists the posts alone. Removal and sending away are the room's as above;
a moderator's `r:<id> remove:message` names an identifier, so it takes a
topic or a comment down as it takes a message.

**A collection room** (`gallery`, `music`, `library`) is a category of
photographs and films, of music, or of any files, created by the
administrator like any room. The three take the same packets under the same
rules; only the page shows them differently. The words below say a gallery's
event and picture; a music room's album and track, and a library's shelf and
file, are the same packets (a track or a file has no preview: its message
carries no `file:`, and its `t:file` names the file).

**A gallery room** is a category of photographs, created by the
administrator like any room. Inside it, only its moderators and the
administrator post; everyone who may read it may like. Nothing in it is a new
word:

- **An event** (a folder of pictures) is a `t:blog` with `title:` (the event's
  name) and an optional `m:` (what it was), as a forum topic opens. The room's
  index, `GET /api/rooms?topics=<call>`, lists the events.
- **A picture or a film** is a `t:message` to the room with `r:<event id>`, carrying the
  small preview in `file:`, and its companion `t:file r:<that message's id>`
  names the original with `size:` and `name:` (XPRS.md 7.7.7). Both files are
  posted to `/api/xprs/file/<ref>` first. `GET /api/xprs/history?room=<call>&root=<event id>`
  is the event's pictures.
- **A like** is `t:reaction r:<id> add:like` (XPRS.md 8), on a picture's
  message or on an event's post, from any visitor who may read the room and
  has proved their key; it is answered as a message is. Counting them is the
  page's (the room's history carries them).
- Removal is the room's as above: `r:<id> remove:message` by a moderator.

Any other packet in a collection room is refused with 403.

**The station's own key is its operator.** A session proved with the
station's own callsign (its key never leaves the station; whoever holds it
runs the station) counts as the administrator and as staff everywhere above,
beside the administrator who claimed it.

## The same API over a Reticulum link

A station answers its whole visitor API over Reticulum too, so a browser
anywhere reaches a station that has no address of its own on the internet
(portal/docs/plan-browser-reticulum.md). Nothing about the API differs but
the transport.

**The link.** The client opens a Reticulum link to the station's `xprs.wapp`
destination and sends requests (RNS `Link.request`: `msgpack([time,
path_hash, data])`, a Resource when it does not fit a packet; the response
`msgpack([request_id, data])` likewise).

**`/xprs/api`** carries one API call. Request data, a map: `m` method, `p`
path (`/api/...`), `q` query (a string map), `b` body (bytes or a string).
A request may carry `h`, its headers (a string map), when the HTTP call would
carry any that matter: `Range` on a file is the one a station must read.
Response data: `s` status, `t` content type, `b` body (bytes), `h` headers
(when the HTTP answer would carry any). A visitor over a link is never on the
station's own network: what only a local visitor may do (the admin claim, a
WiFi change while online) is refused to it as to any visitor from the
internet.

**What fits.** A station answers over a link from the memory it has. One
without the room for a whole listing sends the newest items that fit, fewer
than `limit` asked for, exactly as `limit` itself cuts a listing short: the
client asks again with `until` for what is older. An answer that cannot be
cut and does not fit is `413`. A station may also answer the calls of a link
one after another rather than at once.

**A file larger than one answer.** `GET /api/xprs/file/{ref}` with
`h: {"Range": "bytes=<first>-<last>"}` is answered `206` with that part and
`Content-Range: bytes <first>-<last>/<size>`, exactly as over HTTP, read from
the store without holding the rest; the audience rule is the whole file's. A
station sends at most 256 kB in one part (fewer when that is what fits) and
says in `Content-Range` what it sent: the client asks for the next part from
there, and from where it stopped when a link dropped. `416` past the end. A
file without `Range` that is larger than `file.max` stays `413`; a station
that does not cut answers a ranged ask the same way it answers a whole one,
so a client that gets `200` has the whole file and one that gets `413`
cannot have it over a link from that station.

**`/xprs/prove`** lets the client check it reached the station it asked for.
Request data: a nonce (8 to 64 characters of `A-Za-z0-9_-`). Response: `session`,
a `t:session` signed by the station whose `m:` is the link id in hex, a dot
and the nonce; and `identity`, the station's latest signed `t:identity` (its
`k:`). The client checks that the callsign derives from `k:`, that both
signatures verify with it, and that `m:` names its own link and nonce: only
the holder of the station's key can say that, so whatever carried the link
cannot stand in for the station.

### A gateway: Reticulum for browsers

A server station may be a gateway: at `/rns` on its web server (wss:// on its
HTTPS port) it upgrades to a WebSocket. A binary message is one Reticulum
packet each way, without HDLC framing; the browser is a client of the
server's Reticulum node that receives no announce flood, only its links'
packets and answers to its own path requests. A text message is a JSON
control frame:

- `{"op":"hello"}` answers `{"op":"gateway","station":"<callsign>"}`.
- `{"op":"resolve","call":"<callsign>"}` answers `{"op":"resolved","call",
  "rns","identity","beacon"}`: the station's Reticulum public key (64 bytes
  in hex) when the gateway has heard it on the `xprs.wapp` lane, and the
  latest signed `t:identity` and `lx:` beacon it holds of it (either may be
  null). For a station elsewhere the gateway asks for its path first and
  answers once it holds it (up to 12 s), so the client's own path request is
  then answered; for the gateway's own station it also sends the client a
  fresh announce of it.

What `resolve` says is a hint: the client trusts the station only after
`/xprs/prove`. A gateway limits each client (frames and bytes a minute,
clients at once).

### GET /api/log

The station's own log, machine readable, newest first.

- `limit` -- lines to return; default 50, cap 500.

```json
{
  "ok": true,
  "time": "synced",
  "lines": [
    { "t": 1755556270, "m": "W m5xprs: alive 61s heap=42628 ..." },
    { "t": "+61708",   "m": "I m5xprs: lan 192.168.178.102 146B t:..." }
  ]
}
```

`t` is epoch seconds when the line was written under a synchronised clock,
or `"+<milliseconds since boot>"` when it was not -- the two forms are
distinguishable by type and by the leading `+`. `m` is the line, plain text,
no colour escapes.

## Per-station extras

A station may add endpoints beyond this document. They stay out of the
shared names above and are listed in `/api/services` under `api` only when
they follow this document. Current extras:

- The web page's own files: `GET /` is the page. A station that serves the
  full page (with the map: the server, the application) also serves the
  map's libraries it loads, `GET /lib/<name>` (`leaflet.min.css`,
  `leaflet.min.js`, `pmtiles.js`, `protomaps-leaflet.js`, pinned in the
  portal's `page/lib/lib.json`), so the page needs no internet. A board
  serves the board page, which has no map and loads nothing beside itself.
  These are files, not JSON.
- T-Dongle: `GET /api/xprs/dir` (the XDIR1 directory of XPRS.md 36.9),
  `GET /api/xprs/key`.
- ESP32 config share: `GET /` (editor page), `GET/POST /config.ini`,
  `GET /log.txt` (the raw rotating log, newest first).
- The XPRS application: `POST /api/xprs/ask` (compose and air a signed `cmd:history` at
  another station), `POST /api/xprs/mailbox` (declare favourite archives),
  and its application-specific surface.
- A camera or doorbell (the `url:` target of XPRS.md section 11.7.2):
  `GET /door/snapshot.jpg` returns a current still as `image/jpeg`, and
  `GET /door/stream.mjpeg` returns the live view as `multipart/x-mixed-replace`
  motion-JPEG a browser can open. These are the resources a `q:snapshot` or
  `q:stream` answer names in its `url:`. A station that serves them lists
  `snapshot` and `stream` under `api` in `/api/services`. They return image
  bytes, not JSON, so the general JSON rule above does not apply to them; an
  error still answers with the JSON `{"ok":false,"error":...}` shape. The camera
  never puts its RTSP credentials in any URL it hands out.

## Compatibility today

| Endpoint | The application | xprs-firmware | Note |
|---|---|---|---|
| GET /api/status | yes (own shape) | yes | shared keys: app, callsign |
| GET /api/services | no | yes | the application should adopt |
| GET /api/xprs/history | yes | yes | ESP32 adds `call`, `dir` params; the application should adopt |
| GET /api/xprs/mail | no | yes | the application should adopt |
| POST /api/xprs/send | composes a packet | validates only | the application should also accept a raw `wire` |
| GET /api/log | yes (plain strings) | yes (typed `t`/`m`) | converge on typed lines |
| GET /api/session, POST /api/session | yes (core `WebChatApi`) | yes (`common/xprs_webchat`) | a signed nonce; the page proves its key to read its mail and to administer or moderate |
| POST /api/text | yes (core `StationText`) | no | a wapp of the station as a text screen, for a visitor with a session; the Games wapp of the application plays through it |
| GET/POST /api/admin | yes (share server and server edition, core `WebChatApi`) | yes (`common/xprs_webchat`, `xapi_wc.c`) | the page offers it where `page.admin` says so |
| GET/POST /api/xprs/file/{ref} | yes (core `WebChatApi`, both hosts) | yes (`xprs_api/xapi_wc.c`; 96 kB a file on the board's own flash, 2 MB with a card) | the page offers images where `file` says so, and shrinks a picture to `file.max` |
| GET/POST /api/rooms | yes (server edition; the share server once it hands the core its keys) | yes (`common/xprs_webchat`) | the page offers it where `page.rooms` says so, and the Gallery where `page.gallery` does; both engines implement `kind` (chat, forum, gallery) and `topics`; the board holds no split post (`n:`) and has no `mesh` kind; `share` and `mirror` are the server edition's |

**One page, several engines.** The web chat page is the same file on every
platform; a phone, a server or a board is an engine behind this API. Two
implementations exist because the platforms do, the Dart core's `WebChatApi`
and the ESP32's `xwc` (plain C), and what keeps them one API is the
conformance suite in the portal repo, `contract/conformance.py`: it drives
every endpoint above from outside with keys of its own, signing with the
page's crypto, and is run against each engine. A rule added to one engine is
added to the suite first, and the other engine fails until it has it.
