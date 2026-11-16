# Native navigation, collections and embedded pages

These optional process-plugin features extend protocol 1. They do not change
manifest API 1 or the WASM ABI. These features are not present in host 0.1.2.
Negotiate them before advertising them.

The initialize request includes:

```json
{"features":{"source_navigation":1,"collection_pages":1,"web_pages":1}}
```

An absent feature means unsupported. Retain existing `pages`, navigation titles,
library listings and Home documents as the fallback. A native sidebar tree changes
presentation only; it does not add a source to global Home, search or library.

## Source navigation

When `features.source_navigation == 1`, initialize capabilities may include:

```json
{"source_navigation":[
  {"id":"library","title":"Collection","icon":"columns3","ref":"saved:all","layout":"collection",
   "children":[
     {"id":"all","title":"All","ref":"saved:all","layout":"collection"},
     {"id":"artists","title":"Artists","ref":"saved:artists","layout":"collection"}
   ]},
  {"id":"journal","title":"Journal","ref":"journal:home","layout":"web"}
]}
```

A root node replaces only the legacy view with the same stable ID; other views
remain. IDs contain ASCII letters, digits, underscore or hyphen, at most 64 bytes.
The tree has at most 32 nodes and two levels. Titles are at most 128 bytes, icons
64, and references 4096. References contain no whitespace, control character or
pipe. Invalid trees preserve legacy navigation. Missing layout uses existing
native-page rendering. A parent can open its own page and expand its children.

## Bounded mixed collections

When `features.collection_pages == 1`, `page.get` accepts optional `filters`,
`order` and `limit` alongside the opaque `ref` and host-owned `refresh` boolean.
Filters contain at most 32 fields: primitive values, strings of at most 1024 bytes,
or arrays of at most 64 strings, each at most 512 bytes. Limit is 1 through 100.
Order is a string of at most 64 bytes. The complete encoded request has at most
12 KiB of JSON before base64 encoding, including its reference and filters. The host never splits or rewrites provider
references to extract filters. Its own encoded navigation keys are private and
are not sent to the plugin as references.

```json
{"layout":"collection","title":"Collection","query_ref":"saved:all",
 "items":[
   {"kind":"album","ref":"album:42","title":"Record","image":"https://media.example.test/a.jpg"},
   {"kind":"track","ref":"track:8","title":"Song","favorite":true},
   {"kind":"artist","ref":"artist:3","title":"Artist"},
   {"kind":"topic","ref":"topic:4","title":"Topic"}
 ],
 "filters":{"membership":"all","hide_purchases":false},"order":"added",
 "filter_controls":[
   {"key":"text","type":"search","label":"Search"},
   {"key":"hide_purchases","type":"toggle","label":"Hide purchases"},
   {"key":"membership","type":"choice","label":"Collection","options":[
     {"value":"all","label":"All"},
     {"value":"purchases","label":"Purchases","excludes":["hide_purchases"]}
   ]}
 ],
 "order_options":[{"value":"added","label":"Recently added"},{"value":"title","label":"Title"}],
 "actions":{"favorite":true},"playlist_edit":false,
 "loading":false,"updating":false,"next":"opaque:next-page"}
```

`mixed` is an alias for `collection`. Rows retain wire order and unique stable
references. Known album, playlist, artist and label cards use the existing catalog;
track playback indexes only track rows. Unknown kinds remain navigable cards.
`available:false` disables playback. The `_host` field is reserved and rejected
in incoming items. Use `art_fit:"contain"` for artwork that needs letterboxing.

Each response has at most 100 items and 4 MiB of serialized JSON. Each item has a
reference of at most 4096 bytes and kind of at most 64 bytes. Controls are bounded
to 32 fields, 256 options per choice and 512 options in total, including sort
options. Keys are unique, nonempty and at most 64 bytes; labels at most 256 bytes.
Option values may be empty and are at most 512 bytes. The projected header, including
controls, filters, ordering and action flags, must fit in 128 KiB. Keep large
choice catalogs behind search rather than repeating them in every header. Control or option `excludes`
resets named boolean filters when the listener chooses it. Search submits on Enter
or clear. The host keeps filters and order per plugin page. `query_ref` names the
base page used to change a query and retain sidebar selection during pagination.

`next` is an opaque next-page reference. The host loads the next page as the
listener approaches the end of the discovered prefix. It exposes continuous
scrolling without a Next/Previous page control. The provider receives the opaque
next reference and `refresh`; the cursor must retain its query state. Return
filters and order on each page. Changing filters or order starts at `query_ref`
with the new query instead of interpreting or rewriting a cursor.

The visual model keeps a numeric discovered count and a bounded viewport window,
not an accumulated array of all items. It retains at most eight projected chunks,
100 rows per chunk, 512 KiB per complete projected response and 4 MiB in total.
A byte-limited chunk can contain fewer rows; continuation uses its absolute offset.
Provider references and unknown metadata remain outside the repeated display
payload. The host retains cursor checkpoints on disk and may request an evicted
page again. Return stable ordering and an optional `revision` identifying the
complete query snapshot. A changed revision or page fingerprint invalidates the
cursor chain; a stale cursor may fail with RPC error data
`{"stale_cursor":true,"restart_ref":"saved:all"}` so the host offers a restart.

Each action resolves an occurrence token against its original page and validates
its generation and content before adopting a bounded page into the catalog.
Playback and menus therefore keep their own page even after the viewport changes.
Scrolling does not ingest the entire collection into the catalog. Closing the
view retires queued work and its action lease; an already sent RPC finishes within
its transport deadline and its retired result is discarded. Cached projections
may remain available for offline return, with an explicit offline state.

An incomplete local synchronization may return `loading:true`, `updating:true`
and `refresh_after_ms`. The host clamps its polling interval to 250 through 60000 ms;
a longer provider cooldown still belongs to the plugin, which must avoid remote
requests before that cooldown expires. Keep an older readable snapshot while
building the next one. The host polls only the visible page and only after the
previous request completes; polling passes `refresh:false`. Explicit Refresh
passes `refresh:true`. Equal documents preserve row identities and scroll.
Closed pages stop polling and image requests. Avoid a permanent service timer.

## Embedded public pages

When `features.web_pages == 1`, initialize capabilities may advertise
`web_pages:1` and `web_origins:["https://www.example.test"]`. The HTTPS hostname
must also be covered by the manifest's network domains. Return:

```json
{"layout":"web","title":"Journal","web":{"url":"https://www.example.test/journal"}}
```

The host accepts at most eight exact HTTPS origins, default port 443, with no
userinfo. Navigation stays on the initial approved origin. File, data, JavaScript,
HTTP and off-origin links are blocked. No new window is created: an explicit
user click targeting a new window on the approved origin opens in the existing
view; unsolicited popup requests are ignored. This check governs document
navigation; it is not a filter for every web subresource. Process-plugin network
permissions already grant coarse network access. Do not describe origins as a
complete network sandbox.

The view uses a private off-the-record profile, an 8 MiB memory HTTP cache, no
persistent cookies or permissions, no downloads, no popups and no host WebChannel.
It receives no plugin credentials or playback session. Audio is muted and media
requires a gesture. The Qt web module loads only when an approved visible page
opens. Closing, hiding, disabling or taking the source offline destroys its view
and profile. The listener can open the current public page in the system browser.
Qt/Chromium process-wide runtime may remain resident after first use; the
8 MiB limit is the private profile HTTP cache, not total browser memory. Measure
repeated open/close cycles and report helper processes separately.
Packaging must include the Qt web module, helper process and its resources.

## Integration checks

Test the exact ZIP with both a feature-aware host and a host without features.
Exercise nested navigation, query changes, mixed track playback, unavailable
items, lazy scrolling and return to evicted windows, cursor invalidation, favorite completion, equal refresh,
network failure, offline, disable/reenable and replacement. Measure a clean Main
without opening the web page, then opening and closing it with child processes
reported separately. Test the same OS/architecture ZIP with native and Flatpak
hosts; storage paths always come from initialize.
