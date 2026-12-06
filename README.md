# Petit Planet Open Data (v1.0.0 Global + Season of Snowfall S1)

Open, structured, community-verified JSON & CSV datasets for HoYoverse's cozy galactic life-simulation game **Petit Planet** (*星布谷地* / *プチプラネット*).

Maintained by **[Petit Planet DB](https://petitplanetdb.wiki/)** — an independent, free, ad-light fan almanac and interactive calculator hub.

---

## Interactive Web Tools (Live)

- **Full Almanac & Search:** [https://petitplanetdb.wiki/](https://petitplanetdb.wiki/)
- **Cooking Recipes & Lv. 1–6 Proficiency Profit Calculator:** [https://petitplanetdb.wiki/recipes](https://petitplanetdb.wiki/recipes)
- **Neighbors, Loved Gifts & Galaxy Finder:** [https://petitplanetdb.wiki/neighbors](https://petitplanetdb.wiki/neighbors)
- **Season of Snowfall (Dec 11 S1) Prep Guide:** [https://petitplanetdb.wiki/season-of-snowfall](https://petitplanetdb.wiki/season-of-snowfall)
- **Verified EN & JP Voice Actors (Seiyuu) Cast:** [https://petitplanetdb.wiki/voice-actors](https://petitplanetdb.wiki/voice-actors)
- **Hexia vs. Taffeh & Starsea Voyages:** [https://petitplanetdb.wiki/planets-and-starsea](https://petitplanetdb.wiki/planets-and-starsea)
- **Mors's Omni-Gallery & Omni-Vouchers (35-Species Upgrade):** [https://petitplanetdb.wiki/omni-gallery](https://petitplanetdb.wiki/omni-gallery)

---

## Datasets Included (`data/`)

| File (JSON & CSV) | Records | Description |
| :--- | :---: | :--- |
| `data/recipes.json` / `.csv` | **35** | Verified Cooking Pot, Oven & Blender dishes, ingredients, Strength/buff utility, and Lv. 1 baseline Dough templates |
| `data/neighbors.json` / `.csv` | **17** | Confirmed Launch Wave (12), Dec 11 Season of Snowfall (3: Heyu, Medowlyn, Rebella), and Post-Launch (2) Neighbors with galaxies, species, roles, and gift clues |
| `data/voice-actors.json` / `.csv` | **14** | Verified Japanese (JP / Seiyuu) & English (EN) voice cast credits, clearly separating confirmed roles from TBA |
| `data/codes.json` / `.csv` | **11** | Verified Global v1.0.0 launch & collab redemption codes, reward payloads, and expiration timestamps (UTC+8) |

All files are UTF-8 encoded (CSVs include UTF-8 BOM for direct Excel / Google Sheets import) and verified as of **December 6, 2026**.

---

## Quick Usage (JavaScript / Python)

```js
const res = await fetch("https://raw.githubusercontent.com/kirahiye/petit-planet-open-data/main/data/recipes.json");
const { items } = await res.json();
console.log(items.filter(r => r.tags.includes("pot")));
```

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/kirahiye/petit-planet-open-data/main/data/neighbors.json"
data = json.loads(urllib.request.urlopen(url).read())
snowfall = [n["name"] for n in data["items"] if "snowfall" in n["tags"]]
print("Dec 11 Snowfall Neighbors:", snowfall)
```

---

## Attribution & License

This dataset is released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE)**.

You are free to use these JSON/CSV files in Discord bots, spreadsheets, calculators, trackers, wikis, and videos—simply credit:

> Data sourced from **Petit Planet DB** ([https://petitplanetdb.wiki/](https://petitplanetdb.wiki/))

*Disclaimer: Independent fan-maintained open data for Petit Planet. Not affiliated with, endorsed by, or sponsored by HoYoverse, COGNOSPHERE PTE. LTD., or miHoYo.*
