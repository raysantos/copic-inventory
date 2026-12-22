# Swatch Drawer

My art inventory: a small web app that tracks the markers and paints I own, which ones are low, dry or missing, and which marker nibs are busted. It builds a shopping list from that. It started as a Copic marker inventory, which is why the repo and address still say so.

**Live:** https://raysantos.github.io/copic-inventory/

## Features
- Three collections: Copic Sketch markers, Copic acrea paint markers and Vallejo paints, each shown as a drawer with a strip of its colors
- Mark each Sketch marker's ink as good, low or dry, its brush nib as good, frayed or busted, and its other end as chisel, worn chisel or fine nib
- Mark acrea markers and Vallejo bottles as low, empty or missing
- Track quantity, marker type (Sketch, Ciao or Classic) and notes
- A shopping list covers every collection and totals the Various Ink refills and Super Brush nib 3-packs I need, with Jerry's Artarama links
- Search, family filter and quick filters
- Export and import as JSON
- Light and dark mode

## Data
The inventory is saved in the browser's localStorage, and syncs between devices when signed in with the cloud button. Export and Import move everything as one JSON file.

Swatch colors are close approximations of the real colors, not official values.

## Prices
Estimates use Jerry's Artarama prices as of Dec 2026: Various Ink 12 ml is $5.39 and a Super Brush 3-pack is about $5.83. You can change them in `PRICES` in `index.html`.
