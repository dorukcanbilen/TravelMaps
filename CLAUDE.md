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

### Not done yet

6. Deploy to GitHub Pages (free static hosting) for a public URL.
7. (Optional) Swap localStorage for a free Supabase backend for cross-device sync.

## Important gotcha already fixed — don't reintroduce it

Leaflet's vector layers (`circleMarker`, etc.) bubble mouse events to the map by default (`bubblingMouseEvents: true`), and buttons inside a popup can still cause the *map's* click handler to fire after the popup's own content is swapped out (e.g. clicking "Edit" was replacing the edit form with a blank "add place" form, because by the time the map's click handler ran, the button it was checking had already been removed from the DOM).

Fix in place: `bubblingMouseEvents: false` on the circleMarker options, plus `evt.stopPropagation()` as the *first* line in every popup button/form handler (Edit, Delete, both form submits), called before any content-swapping code runs. If you add new interactive elements inside popups, do the same: stop propagation first, mutate DOM second.

## Working style

Beginner-friendly: keep code commented, avoid adding a build step/framework/bundler unless there's a real reason, and keep changes scoped to one phase at a time — verify each phase actually works (in a real browser) before moving to the next.
