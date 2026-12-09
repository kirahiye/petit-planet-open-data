# Petit Planet Open Data (v1.0.0 Global + Season of Snowfall S1)

Open, structured, community-verified JSON & CSV datasets for HoYoverse's cozy galactic life-simulation game **Petit Planet** (*星布谷地* / *プチプラネット*).

Maintained by **[Petit Planet DB](https://petitplanetdb.wiki/)** — an independent, free, ad-light fan almanac and interactive calculator hub.

---

## Interactive Web Tools (Live)

- **Full Almanac & Search:** [https://petitplanetdb.wiki/](https://petitplanetdb.wiki/)
- **Daily Checklist & 06:00 Server Reset Timer:** [https://petitplanetdb.wiki/daily-checklist](https://petitplanetdb.wiki/daily-checklist)
- **Active Launch Codes (13 Verified):** [https://petitplanetdb.wiki/codes](https://petitplanetdb.wiki/codes)
- **155 Cooking Recipes & Lv. 1–4 (+20% Max) Profit Calculator:** [https://petitplanetdb.wiki/recipes](https://petitplanetdb.wiki/recipes)
- **Neighbors, Birthdays, Bond Talents & Daily Gift Tracker:** [https://petitplanetdb.wiki/neighbors](https://petitplanetdb.wiki/neighbors)
- **317-Species Omni-Gallery Hub (Fish / Bugs / Shore-Dwellers):** [https://petitplanetdb.wiki/omni-gallery](https://petitplanetdb.wiki/omni-gallery) ([Fish](https://petitplanetdb.wiki/fish) · [Bugs](https://petitplanetdb.wiki/bugs) · [Shore-Dwellers](https://petitplanetdb.wiki/shore-dwellers))
- **Flower Breeding Reverse Solver (13 Species · 48 Hybrids):** [https://petitplanetdb.wiki/flower-breeding](https://petitplanetdb.wiki/flower-breeding)
- **Crop Mutations & 90-Plot Planner (17 Crops · 68 Radiant Crowns):** [https://petitplanetdb.wiki/crop-mutations](https://petitplanetdb.wiki/crop-mutations)
- **Season of Snowfall (Dec 11 S1) Prep Guide:** [https://petitplanetdb.wiki/season-of-snowfall](https://petitplanetdb.wiki/season-of-snowfall)
- **Verified EN & JP Voice Actors (Seiyuu) Cast:** [https://petitplanetdb.wiki/voice-actors](https://petitplanetdb.wiki/voice-actors)

---

## Datasets Included (`data/`)

| File (JSON & CSV) | Records | Description |
| :--- | :---: | :--- |
| `data/critters.json` / `.csv` | **317** | Full v1.0.0 Omni-Gallery wildlife database: **139 Fish**, **96 Bugs**, and **82 Shore-Dwellers** with regions, 24h catch windows, rarity, 1★/2★/3★ sell prices & exhibits |
| `data/recipes.json` / `.csv` | **155** | Verified v1.0.0 Cooking Pot, Oven, Blender, Secret & Miracle Feast dishes (+ official **Lv. 1–4 `+0% / +10% / +15% / +20%`** proficiency tiers & base floor Dough) |
| `data/flower-breeding.json` / `.csv` | **48** | Complete **13-species / 48-hybrid** breeding matrix (87 total variants, all 4 Black Velvet species, Starlace = Rose Pink + Sky Blue, and 8-neighbor / 4-orthogonal empty-tile rule) |
| `data/crop-mutations.json` / `.csv` | **17** | All **17 live v1.0.0 mutating crops** & **68 Radiant Crowns** (153 total harvest variants), exact Red/Yellow/Blue/Purple/Green-Cyan decor triggers, 1-round vs 3-round prices (up to 1,080D at 2× Greenmarket) & Blueberry Dec 11 Snowfall note |
| `data/neighbors.json` / `.csv` | **18** | Confirmed Launch Wave, Dec 11 Season of Snowfall (Heyu, Medowlyn, Rebella), and Core Planet NPCs (including Trixie & Elsasani/Esassani spelling notes) with Birthdays, Bond Talents & Loved gifts |
| `data/voice-actors.json` / `.csv` | **15** | Verified Japanese (JP / Seiyuu) & English (EN) voice cast credits (including Trixie, Esassani, Isaki, Dorjelang, Harpeno), clearly separating confirmed roles from TBA |
| `data/codes.json` / `.csv` | **13** | Verified Global v1.0.0 launch & creator redemption codes, reward payloads, and expiration timestamps (UTC+8) |

All files are UTF-8 encoded (CSVs include UTF-8 BOM for direct Excel / Google Sheets import) and verified as of **December 9, 2026**.

---

## Quick Usage (JavaScript / Python)

```js
const res = await fetch("https://raw.githubusercontent.com/kirahiye/petit-planet-open-data/main/data/flower-breeding.json");
const { items } = await res.json();
console.log("Black Velvet species:", items.filter(f => f.target_hybrid === "Black Velvet").map(f => f.species));
```

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/kirahiye/petit-planet-open-data/main/data/crop-mutations.json"
data = json.loads(urllib.request.urlopen(url).read())
top540 = [c["crop"] for c in data["items"] if c["top_crown_dough"] == 540]
print("540D (1,080D at 2x) Crops:", top540)
```

---

## Attribution & License

This dataset is released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE)**.

You are free to use these JSON/CSV files in Discord bots, spreadsheets, calculators, trackers, wikis, and videos—simply credit:

> Data sourced from **Petit Planet DB** ([https://petitplanetdb.wiki/](https://petitplanetdb.wiki/))

*Disclaimer: Independent fan-maintained open data for Petit Planet. Not affiliated with, endorsed by, or sponsored by HoYoverse, COGNOSPHERE PTE. LTD., or miHoYo.*
