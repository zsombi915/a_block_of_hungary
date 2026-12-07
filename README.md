# A block of Hungary

An interactive 3D diorama concept that folds everyday Hungarian life into one floating block: a Budapest bérház, tram, metro, panel estate, ruin bar, village Kádár-kocka house, farm, Balaton, thermal bath, airport and a data centre. Click any of the 23 pink pins to open a card about a matching Telekom product or service.

Unofficial spec concept. Not an official Telekom site.

- `index.html`: the diorama (single file, Three.js 0.160 loaded from jsDelivr)
- `plan/`: the section plan with each hotspot and its product

## Run locally

Open `index.html` through any static server, for example `python3 -m http.server`, then visit http://localhost:8000.

## Edit card text

Product names and links are in `window.SPOTS`. English card text is in `window.STR.en`; add `window.STR.hu` with the same keys to enable a Hungarian toggle.
