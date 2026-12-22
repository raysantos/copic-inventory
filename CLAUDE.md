# Swatch Drawer: project context

Ray's art inventory: a small web app for his markers and paints. It tracks which colors he owns, marks ones that are low, dry, missing or have busted nibs, and builds a shopping list.

**Rebrand (Dec 2026):** this was "Copic Inventory" until Ray started collecting other paints and asked for more of an art inventory. The name is Swatch Drawer, with "Art inventory" as the tagline. Every brand is an equal collection, so don't use Copic as the name for the whole app. The repo, the web address, the `copic-inventory-v1*` storage keys and the Supabase table keep their old names on purpose: renaming them would break links or lose saved data.

- **Live:** https://raysantos.github.io/copic-inventory/
- **Repo:** raysantos/copic-inventory (public). GitHub Pages deploys from `main` / root.
- **Deploy:** push to `main`. Pages rebuilds in about 1–2 minutes; hard-refresh (Cmd+Shift+R) to see the change.

## Stack
- The whole app is one file, `index.html`: HTML, CSS and vanilla JS, with no build step and no dependencies. Keep it that way unless there's a real reason not to.
- **Cloud sync (Dec 2026):** the cloud button next to the theme toggle signs in with Ray's rss-reader Supabase account (project `wanmrygwqwolrjexymps`, email + password, plain `fetch`, no SDK). Data lives in one row per user in `public.copic_inventory` (`user_id`, `markers` jsonb, `acrea` jsonb, `vallejo` jsonb, `updated_at`), with owner-only RLS and no anon grants. On open and whenever the tab comes back to the front, the cloud copy replaces the local one. Every `save()`/`saveAcrea()` pushes after 500 ms (last write wins). The session is kept in `copic-inventory-v1-auth`. localStorage is still the offline cache.
- Data is stored in `localStorage` under the key `copic-inventory-v1`. The theme goes in `copic-inventory-v1-theme`, and a seed migration flag in `copic-inventory-v1-seed`.
- Export and Import use JSON (`{ app, version, exported, markers: [...] }`).

## Data model
Each marker is an object:
```js
{ id, code, name, hex, qty, type: "Sketch"|"Ciao"|"Classic",
  ink: "ok"|"low"|"dry",
  brush: "ok"|"worn"|"broken",
  chisel: "chisel"|"worn"|"fine",
  own: "have"|"missing",   // missing = lost: faded dashed cap with no icon, listed on the shopping list, no refill or nib needs
  notes }
```
- Markers in good standing show **no** status icons. Ray asked for the green check to be removed, so only problems get an icon.
- `100` Black (Bold Primaries) is in the seed as `own: "missing"`. The v5 migration adds it to saved data. Numeric codes are their own family groups ("0" Blender, "100" Black).
- `SEED` holds Ray's 45 markers, all Sketch with no duplicates. Every hex is the average color of the center of the official copic.jp swatch image. `COPIC_DATA` holds the name and hex for all 358 Sketch colors.
- If you change the seed, add a migration step in `load()` and bump the `-seed` flag. Otherwise browsers that already have saved data won't pick up the change.
- Names come from `COPIC`, the official Copic Sketch list (358 colors, scraped from copic.jp/en/color/sketch in Dec 2026; gray codes like `N-0` are stored as `N0`). Code, name and color are all read-only in the app. When adding a marker, Ray picks a code and the name fills in. Unknown codes are rejected.
- All 45 markers came from 8 Copic Sketch sets, listed in `SETS` and matched against copic.jp: Blending Basics, Sketching Grays, Bold Primaries, Floral Favorites 1, Perfect Primaries, Portrait, Sea & Sky and Secondary Tones. There are no overlaps between sets. Bold Primaries also contains 100 Black, which Ray lost. It's tracked as missing. The "All sets" filter finds each marker's set from its code, and markers that aren't in any set fall under "Other".
- **Copic acrea** (paint markers): Ray owns all 48 colors. They live in a separate list, `ACREA_DATA` / `ACREA_SEED`, saved under `copic-inventory-v1-acrea`, and are shown on their own **Acrea** tab as **round** caps (like the real acrea caps), not ovals. Each one is `{ id: "acrea:<name-slug>", name, hex, metallic, own: "have"|"missing", ink: "ok"|"low"|"dry", notes }`. They have no codes, just names from copic.jp/en/color/acrea, and the 8 metallics get a sheen. Hex is the median of the paint stroke on the white half of each official swatch. Acrea can't be refilled, so missing, low ("Drying") or dry ones go to "Replace acrea markers" on the shopping list. Because acrea uses its own key, the Sketch `-seed` migrations don't apply to it. Export/Import include an `acrea` array.
- **Vallejo paints** (dropper bottles, not Copic): the bottles Ray owns, read from his photos in Dec 2026 (55 colors: 27 Game Color, 24 Model Color, 4 mediums; two bottles of 72.028, one of everything else). They live in `VALLEJO_DATA`, saved under `copic-inventory-v1-vallejo`, on their own **Vallejo** tab with a range dropdown. Each one is `{ id: "vallejo:<code>", code, name, range, hex, metallic, qty, own: "have"|"missing", ink: "ok"|"low"|"dry", notes }` ("dry" is labeled "Empty"). They are **real 3D dropper bottles** (Ray asked, Dec 2026), drawn by the `B3` module in the script with plain WebGL2 and no library. One hidden GL canvas renders each bottle and copies it to a 2D canvas per bottle, so there's only one GL context and a bottle is redrawn only while it turns. The body, neck and ring use the outline of his `bottle-body.3mf`; the black cap is modeled. In the grid, dragging spins a bottle and it swings back to face front. Tapping one uses the same focus view as the Copic markers (screen darkens, the bottle lifts out and grows, no card, changes save as they're made); there it spins freely and stays where it's left. **The label ends at the sides** (about 92° either way), so the back is bare bottle with no empty label (Ray, Dec 2026). Without WebGL a flat bottle is drawn instead. The ring is red for Game Color and white for the rest. Paint levels are a hard line at a height in mm; above it the bottle is **see-through clear plastic** (Ray asked, Dec 2026), with the paint's surface visible inside. **Labels follow the style of the real ones** (Ray asked, Dec 2026): `LABEL_SRC` holds four flat images (game, metallic, model, medium) that wrap the full way round, front in the middle, and `flatLabel()` draws the code and name on top. The Vallejo logo uses the two files Ray supplied (white lettering on the black labels, black lettering on the white medium labels), under a 10px black band that wraps every label; the black runs the full width of the label with no fake small print (Ray, Dec 2026). The figure artwork is an original stand-in. Low and empty bottles open a strip on the right of the label so the level shows. Hex values are the approximate ones on scalemates.com; 70.950, 72.051, 72.054 and the mediums are estimates. **To add a bottle, just add a row to `VALLEJO_DATA`**: `mergeVallejo()` adds new rows to saved data and always takes code, name and color from the seed, so no migration is needed. Low, empty or missing ones go to "Replace Vallejo paints" on the shopping list, with Amazon search links. Export/Import include a `vallejo` array.
- **Vallejo sync** uses a nullable `vallejo` jsonb column on `public.copic_inventory` (added Dec 2026). The app checks for it on each pull (`cloudVallejo`): without it, paint status stays on the device and marker sync works as before; once it exists, the first device to pull uploads its copy.
- Seed flag is now `6`. The v6 migration resets saved colors to the official swatch hex. The v3 migration rewrites saved names from `COPIC`, and v4 renames the misread `Y16` to `Y19` Napoli Yellow (#FEAF03, sampled from the official swatch).

## UI conventions (Ray's preferences)
- **Copic caps are 3D and there's no card** (Ray asked, Dec 2026, replacing his earlier flat caps). The `M3` module draws everything with plain WebGL2: each cap in the grid is the real marker model seen head-on, copied to its own small canvas. Tapping one darkens and blurs the screen, and that marker lifts out of its place, turns and grows into full view; closing (X, Escape or a tap on the dark area) sends it back into its cap. Drag turns it, and a tap on it takes the caps off. The nibs follow the settings: frayed, busted, worn chisel or fine nib, and the caps come off by themselves when there's a nib problem.
- **No blue box on tap** (Ray, Dec 2026): the tap highlight is off, and caps and the 3D views show a focus ring only while the keyboard is in use (`html.keys`).
- The marker's controls float under it: ink, collection, brush and other end, with quantity, type, notes and delete behind "More". **There's no Save button**: `keep()` saves each change as it's made. Adding a marker uses the same view with a code box and an Add button.
- Marker proportions are measured from Ray's reference pictures; the print on the body is vector (`PRINT`), with the logo, the sketch/ciao/classic wordmarks and .Too taken from the Copic catalog PDF he supplied (Dec 2026). The wordmark follows the marker's Type. There's no barcode, because each color has its own number; the color name is there instead. The name is centered top to bottom on the body, and the marker rests with its print facing you so it looks centered too (Ray, Dec 2026). Ciao and Classic use the same Sketch model. Without WebGL the flat caps are used.
- Acrea caps are still **flat**: no 3D shading or drop shadow, just a 1px hairline. Acrea still opens a card. The marker and bottle focus views share the `dialog.focus` CSS.
- Each swatch is an **oval like a Copic cap**, with the code and name printed on it. There are no card containers.
- **Ink level shows on the cap itself, like a tank**: full is solid color; low fills the bottom half and dry a bottom sliver (~10%), with a hard ink line and a pale tint of the color above it. No gradients and no drop icons (Ray, Dec 2026). Acrea "Drying"/"Dry" use the same levels.
- Nib problems show as small **badges** (solid color with a white icon, tucked into and overlapping the top-right of each cap; the legend uses the same solid style) (absolutely positioned, so they never change row or column spacing), but only for problems: a brush, chisel or fine-nib icon. A marker in good standing shows nothing, and missing markers have no icon either. Don't use text chips like "Good". A legend sits above the grid.
- The title is in **Syne Bold** (Google Fonts), sentence case. It replaced the Copic-style Eurostile in the rebrand. Don't use Syne for numbers, because its digits don't line up. Light mode uses a neutral grey background (`#f2f2f2`).
- The top row is **drawers**: one per collection (`collections` in `render()`), each with a strip of the real colors owned, its count and how many are missing, plus "To restock", which opens the shopping list. Tapping one opens its tab. A new paint line needs a row there and a tab. The "Need attention / ink / brush nib" filters are chips on the Sketch tab, shown only when something needs them. Export and Import sit in the footer because they cover everything.
- Light/dark mode uses an **icon-only sun/moon toggle** with no label. This is Ray's standard across all his projects.
- A **sticky top bar** (`#topbar`) holds the tabs, search, family and set filters; the title and drawers scroll away. On phones (≤600px) it is two compact rows (full-width tabs, then search + "Family"/"Set" dropdowns), with 16px inputs so iOS doesn't zoom. Filters hide on the Shopping list tab.
- The grid is **one continuous grid with no family headings**. Use the family and set dropdowns to narrow it.
- The grid is in **color-wheel order** (`wheelCmp`): red → orange/earth → yellow → green → blue → violet → pink, in 15° hue slices running light to dark. Near-neutrals (blender, grays, black) come last. The shopping list and the tie-break use code order (`cmp`): families alphabetical, then by number, where leading zeros mean lighter (0000 → 000 → 00 → 0 → 01…).

## Shopping list logic
- Ink refills: every marker with `ink` set to low or dry gets one bottle of Copic Various Ink, 12 ml.
- Brush nibs: markers with `brush` set to worn or broken, excluding Classic markers, are counted and rounded up to Super Brush 3-packs.
- "Other nibs" section: markers with `chisel` worn get a Medium Broad 10-pack row (no price, not in total); markers set to fine get a Sketch fine-nib 3-pack row (not in total).
- Prices live in `PRICES`. They're Jerry's Artarama prices as of Dec 2026: ink $5.39, Super Brush 3-pack $5.83, fine 3-pack $5.95.
- "Buy ↗" links go to Jerry's product pages from `SHOP`: one Various Ink page per seed code (slugs have Jerry's IDs, so they can't be guessed), the nib packs, and 100 Black. Codes not in `SHOP.ink` fall back to a Jerry's search. When adding a marker outside the seed, add its ink slug to `SHOP.ink`.

## Ideas not built yet
- A sort toggle: by code (current), light to dark within each family, or by hue (one rainbow strip, useful for picking blending groups).
- Marking colors he wants to buy (a wishlist) separately from colors he owns.
- Blending-group suggestions (for example, same family with nearby numbers).

## Working with Ray
- He prefers terminal and command-line work on his Mac; don't take over his screen.
- Commit with clear messages and push to `main` when a change is done.
