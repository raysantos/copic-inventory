# Copic Inventory

A small web app for keeping track of my Copic markers: which colors I own, which ones are dry, and which brush nibs are busted. It also builds a shopping list of ink refills and replacement nibs from that.

**Live:** https://raysantos.github.io/copic-inventory/

## Features
- 43 colors (45 markers) preloaded, grouped by color family
- Mark each marker's ink as good, low or dry, its brush nib as good, frayed or busted, and its other end as chisel, worn chisel or fine nib
- Track quantity, marker type (Sketch, Ciao or Classic) and notes
- A shopping list totals the Various Ink refills and Super Brush nib 3-packs I need, with Jerry's Artarama links
- Search, family filter and quick filters
- Export and import as JSON
- Light and dark mode

## Data
The inventory is saved in the browser's localStorage, so each device keeps its own copy. To move it between devices, use Export and then Import.

Swatch colors are close approximations of the Copic colors, not official values.

## Prices
Estimates use Jerry's Artarama prices as of Dec 2026: Various Ink 12 ml is $5.39 and a Super Brush 3-pack is about $5.83. You can change them in `PRICES` in `index.html`.
