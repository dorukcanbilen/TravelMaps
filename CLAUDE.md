# My Places Map

A personal, single-file web app for pinning places on a map with my own notes (restaurants, shops, viewpoints, etc.) — a stripped-down alternative to Google Maps' saved places. Solo hobby project, zero budget (no paid domain/server/APIs).

## Files

- `index.html` — the entire app (HTML/CSS/JS in one file, no build step, no dependencies to install). Open it directly in a browser.
- `personal_places_map_plan.md` — the original roadmap: tech choices and the 7 build phases.

## Tech stack

- Leaflet.js + OpenStreetMap tiles (free, no API key) — loaded from the unpkg CDN, so an internet connection is required when the page opens.
- Vanilla JS, no framework, no npm/build step.
- Data persistence: browser `localStorage` (key: `myPlacesMapData`). This means data is per-browser/per-device only — it does not sync across devices. That's intentional for now (see Phase 7 below).

## Status: Phases 1-5 done

1. ✅ Static Leaflet map renders, centered via `DEFAULT_CENTER`/`DEFAULT_ZOOM` constants near the top of the script.
2. ✅ Click the map → popup form (name, category, status, notes) → adds a colored `circleMarker`.
3. ✅ Places persist to `localStorage` and reload on page open.
4. ✅ Click an existing marker → popup shows details with Edit/Delete buttons. Edit swaps in a pre-filled form; Delete confirms then removes the place.
5. ✅ Toolbar (top-left) has an address search box (Nominatim, free geocoding — recenters the map on the result) and Status/Category filter dropdowns that show/hide pins. The Category dropdown rebuilds itself from whatever categories are actually in use (`refreshCategoryFilterOptions()`); call it and `applyFilters()` after any add/edit/delete.
5b. ✅ Two separate kinds of saved data now: coordinate `places` (pins, as above) and `visitedAreas` (cities/towns/countries with a real boundary shape). Searching an address that resolves to an area (via Nominatim's `polygon_geojson=1`) previews its boundary in blue and shows a "Mark as visited" bar; confirming saves it permanently as a green-shaded shape, persisted separately under the `myVisitedAreasData` localStorage key. Plain point addresses/clicks still just zoom in or drop a pin as before.
5c. ✅ At zoom ≤ `AREA_AGGREGATION_ZOOM` (4), individual visited areas are hidden and replaced by one shaded shape per country that has any visited area in it — fetched lazily from Nominatim (`country=` structured query) and cached in memory (`countryLayers`, not persisted). Requires `addressdetails=1` on the search request so each area knows its `countryCode`/`country`. Toggled by `updateZoomBasedAreaDisplay()`, called on `zoomend` and after any area add/remove.
5d. ✅ `backfillMissingCountryInfo()` runs once at startup and reverse-geocodes (Nominatim `/reverse`) any saved visited area that predates 5c and is missing `countryCode`, using `getRepresentativePoint()` — a real vertex of the area's boundary, NOT the bounding-box center. The bbox center can fall outside the actual shape for irregular or multi-part geometries (islands, exclaves, anything non-convex), which silently broke backfill for exactly those countries. A boundary vertex is always on/inside the real shape. Requests are staggered ~1.1s apart to be polite to Nominatim; anything that still fails just retries next page load, since an area is only saved once backfill actually succeeds.
5e. ✅ `showCountryLayer()`'s Nominatim query now uses `countrycodes=<code>` (a hard ISO filter, per Nominatim's own docs) + `featureType=country` instead of the fuzzy structured `country=<name>` search, which only reliably resolved some countries (name/language mismatches like "Turkey" vs "Türkiye") and silently failed for others. `DEFAULT_ZOOM` is now 4, so the map opens directly in the aggregated country view. Note: this environment's sandbox can't reach nominatim.openstreetmap.org directly to test live, so this fix is based on Nominatim's documented parameter semantics rather than an empirical check against the real API — worth confirming against a few real countries after deploying.
5f. ✅ All Nominatim requests (address search, country boundary lookups, backfill reverse-geocoding) now go through a single shared `queuedFetch()` (defined right after the tile layer, near the top of the script) instead of firing independently. Country lookups previously fired in parallel with no pacing at all, which — combined with backfill's separate staggering — could burst several simultaneous requests to Nominatim on page load and get the browser rate-limited, breaking even a plain manual search shortly after. `queuedFetch()` strictly serializes every request app-wide with a ~1.1s gap between each. Any new feature that needs Nominatim should call `queuedFetch(url)` instead of `fetch(url)` directly.
5g. ✅ A region can now only be marked visited once. New visited areas capture Nominatim's `place_id` (a stable id for that exact real-world feature); `findExistingVisitedArea()` checks it (falling back to matching by `name` for older areas saved before `place_id` was tracked) before adding, and refuses with an alert if it's already marked — this is what was causing the same region's shaded shape to stack on itself and get darker each time. `removeDuplicateVisitedAreas()` also runs once at startup to clean up any duplicates already saved (keeps the oldest copy of each, per the same place_id/name matching, removes the rest from both the map and localStorage).

### Not done yet

6. Deploy to GitHub Pages (free static hosting) for a public URL.
7. (Optional) Swap localStorage for a free Supabase backend for cross-device sync.

## Moving data between browsers/devices

Since everything lives in `localStorage`, it's stuck in whichever single browser/origin you used (and note: `file://` pages have their own unreliable storage rules separate from `http(s)://` pages, so the local file and the deployed site never share data automatically). The toolbar's "Export data" / "Import data" buttons are the manual workaround: Export downloads a JSON file with your current `places` + `visitedAreas`; Import reads that file back in and merges it into whatever's already there, skipping anything that already exists (matched by id for places, by `placeId`/name for visited areas) — so it's safe to import the same file more than once.

## Important gotcha already fixed — don't reintroduce it

Leaflet's vector layers (`circleMarker`, etc.) bubble mouse events to the map by default (`bubblingMouseEvents: true`), and buttons inside a popup can still cause the *map's* click handler to fire after the popup's own content is swapped out (e.g. clicking "Edit" was replacing the edit form with a blank "add place" form, because by the time the map's click handler ran, the button it was checking had already been removed from the DOM).

Fix in place: `bubblingMouseEvents: false` on the circleMarker options, plus `evt.stopPropagation()` as the *first* line in every popup button/form handler (Edit, Delete, both form submits), called before any content-swapping code runs. If you add new interactive elements inside popups, do the same: stop propagation first, mutate DOM second.

## Working style

Beginner-friendly: keep code commented, avoid adding a build step/framework/bundler unless there's a real reason, and keep changes scoped to one phase at a time — verify each phase actually works (in a real browser) before moving to the next.
