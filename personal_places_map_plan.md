# Your Personal Places Map — Project Plan

## 1. Product direction

Google Maps' "saved places" is buried, cluttered with ads and recommendations, and the notes field is tiny. Your product's edge is being *yours*: fast to add a pin, real notes (not a one-liner), and a view that only shows what you actually care about.

Suggested identity for v1: a single map, pins colored by category, click a pin to see your notes, a simple "add place" flow (search or click on map, type name + notes + tags + status).

Good default fields per place:
- Name, category (restaurant, shop, viewpoint, etc. — freeform tags work better than fixed dropdowns)
- Your notes (free text — "the ramen here, not the curry")
- Status: want to go / been there / favorite
- Optional: rating (1-5), date visited, a photo
- Lat/lng (captured automatically when you click the map or search an address)

Resist adding social features, sharing, or multi-user support for v1. This is a personal tool — every feature you skip is time saved.

## 2. Tech stack (all free, beginner-friendly)

| Piece | Choice | Why |
|---|---|---|
| Map | **Leaflet.js + OpenStreetMap tiles** | Free, no API key, no billing account required. Google Maps' JS API needs a credit card on file even for the free tier — avoid it for this. |
| Frontend | Plain HTML + CSS + JavaScript | No build tools, no framework overhead — you can open the file and see it work. |
| Geocoding (turning an address into lat/lng) | **Nominatim** (OpenStreetMap's free search API) | No key needed, generous enough for personal use. |
| Data storage v1 | **Browser localStorage** | Zero setup, completely free, keeps your pins saved between visits on the same browser/device. Limitation: doesn't sync across devices. |
| Data storage v2 (optional, later) | **Supabase free tier** | Free Postgres database + simple JS client. Lets you access your saved places from your phone and laptop. Add this only once v1 works and you want cross-device sync. |
| Hosting | **GitHub Pages** | Free, gives you a public URL like `yourusername.github.io/places-map`, no server to maintain. |
| Version control | **GitHub** (free account) | Needed for GitHub Pages anyway; also gives you backups and history for free. |

Total cost: $0. No domain, no server, no paid API.

## 3. How to challenge/break down the build

Don't try to build the whole thing in one prompt. Split it into phases, get each one actually working before moving to the next:

**Phase 1 — Static map**
Get a Leaflet map rendering in a plain HTML file, centered on your city. Milestone: you can open the file in a browser and pan/zoom a real map.

**Phase 2 — Add a pin manually**
Click anywhere on the map, a small form pops up (name, notes, category, status), pin gets added to the map with a colored marker. Store it in a JS array in memory only — don't worry about saving yet. Milestone: click map, fill form, see marker appear.

**Phase 3 — Persistence with localStorage**
Save that array to localStorage on every add/edit, load it back when the page opens. Milestone: refresh the page, your pins are still there.

**Phase 4 — View and edit**
Click an existing pin to see a popup with its notes, add an edit/delete button. Milestone: full add/view/edit/delete loop works.

**Phase 5 — Search/filter**
Add address search (via Nominatim) so you can jump to a location instead of scrolling to find it. Add filter by category/status/tag. Milestone: you can search "Kadıköy" and jump there, and filter to just "restaurants."

**Phase 6 — Deploy**
Push the code to a GitHub repo, enable GitHub Pages, get your public URL. Milestone: you can open the site from your phone.

**Phase 7 (optional, later) — Cross-device sync**
Swap localStorage for Supabase so the same data shows up on any device you log in from.

Each phase is small enough to verify in a few minutes — that's the point. A working ugly map beats a half-built pretty one.

## 4. Working with Claude effectively

- Use **Claude Code** (or claude.ai with the "create file" flow) rather than just pasting code snippets into chat — it can create, edit, and run the actual files, and you can ask it to open the result in a browser to check it.
- Give Claude one phase at a time from the list above, not the whole spec at once. E.g.: "Build me Phase 1: a single HTML file with a Leaflet map centered on Istanbul." Confirm it works, then say "Now add Phase 2."
- When something breaks, paste the exact error message or describe exactly what you clicked and what happened — "it doesn't work" is much harder for Claude to debug than "I clicked the map and no form appeared, console shows X."
- Ask Claude to add comments explaining what each part of the code does, since you're a beginner — it costs nothing and makes it easier for you to tweak things yourself later.
- Every so often, ask Claude to just explain (not change) a piece of the code back to you in plain language — a good way to build up your own understanding as you go.

## 5. Data model reference

```js
{
  id: "unique-id",
  name: "Karaköy Güllüoğlu",
  lat: 41.0245,
  lng: 28.9764,
  category: "restaurant",      // or shop, viewpoint, cafe, etc — freeform
  status: "favorite",          // want-to-go | been | favorite
  notes: "Best baklava in the city, go before 6pm or it sells out",
  tags: ["dessert", "quick-visit"],
  rating: 5,
  dateAdded: "2026-07-21"
}
```

## 6. Verification checklist before calling a phase "done"

- Refresh the page — does your data survive?
- Open on your phone browser (once deployed) — does it still work on a small screen / touch input?
- Add a pin with a very long note — does the layout break?
- Delete a pin — does it actually disappear and stay gone after refresh?
