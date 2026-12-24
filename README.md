# DevFest Vizag 2026 - find your people

A single static page for networking at DevFest Vizag 2026 (Sat 26 Dec 2026, VMRDA Children's Arena, Siripuram).

- Venue map with people pinned by zone, filterable by track
- Live GPS: your own position as a dot with an accuracy ring, updating as you move
- A "nearest to you" list sorted by real distance, with the distance shown
- A personal card you fill in once: name, role, ask-me-about, track, zone
- A QR on that card; scanning it adds that person to the scanner's map

Everything runs in the browser. No server, no accounts, no analytics. Location is read only
when someone taps the button, it never leaves the phone, and the rest of the page works
without it. Nothing is uploaded: a card travels only when someone scans its QR.

## Venue coordinates

The map box (400 x 520 units) is drawn on top of real ground centred on
VMRDA Children's Arena (the old VUDA Children Theatre), Siripuram Junction Road,
Siripuram, Visakhapatnam 530001:

- Wikipedia: 17.720527, 83.319318
- OpenStreetMap node 1134100272: 17.720553, 83.319205
- The page uses the midpoint, 17.720540, 83.319250

`CONFIG.venue.geo.metersW / metersH` say how much ground the box covers (120 x 156 m, so
0.30 m per unit). Zone boxes stay in the same 400 x 520 space, so the GPS dot and the zones
line up. Change the anchor or the span there and everything follows: map, dot, distances.

## Status: preview

- Zone names are placeholders until the real VMRDA Children's Arena layout is confirmed.
- The people on the map are sample cards, marked "demo", not real attendees.
- Distance is measured to the centre of the zone each person picked, so it is a rough guide.

## What a static page cannot do

With no backend, each phone can only know its own position. Other attendees' pins cannot
appear on your map unless there is a shared store that every phone writes to. The cheapest
working option is Firebase Realtime Database on the free Spark plan (no card, never pauses):
each phone writes one small record (a random session id, zone, lat/lon rounded to ~3 decimals,
last-seen time) and reads the rest; entries expire after ~10 minutes. See the task notes for
the full write-up.

## Editing

All event and venue details live in the `CONFIG` object at the top of the script in `index.html`:
event details, the venue anchor and span, the zone list (label, sub-label, x/y/w/h in a
400 x 520 box), tracks, and the demo cards.
