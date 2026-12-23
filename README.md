# DevFest Vizag 2026 - find your people

A single static page for networking at DevFest Vizag 2026 (Sat 26 Dec 2026, VMRDA Children's Arena, Siripuram).

- Venue map with people pinned by zone, filterable by track
- A "near you" list with Say hi, which only saves someone to your own list
- A personal card you fill in once: name, role, ask-me-about, track, zone
- A QR on that card; scanning it adds that person to the scanner's map

Everything runs in the browser. No server, no accounts, no analytics, no location permission.
Nothing is uploaded: a card travels only when someone scans its QR.

## Status: preview

- Zone names are placeholders until the real VMRDA Children's Arena layout is confirmed.
- The people on the map are sample cards, marked "demo", not real attendees.
- A static page cannot do live attendance, proximity or messaging.

## Editing

All event and venue details live in the `CONFIG` object at the top of the script in `index.html`:
event details, the zone list (label, sub-label, x/y/w/h in a 400x520 box), tracks, and the demo cards.
