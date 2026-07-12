# "Map of an Industrial Nation" — App Specification
### Unit 1 Interactive App · The Gilded Age (1877–1898) · *Common Build Standards apply (Pattern B — Standalone Widget)* · US History Build Standards Addendum applies (Federal Navy palette, 7th grade reading level)

## 1. At a Glance
| **TEKS** | §113.41(d)(3)(B) — industrialization/railroads/big business; (12) geography of economic change; (13) immigration & nativism | **Type** | Clickable U.S. map widget — single HTML, GitHub Pages, Wix |
|---|---|---|---|
| **Interaction** | A U.S. map with 5 pulsing location markers. Click a marker → a card slides in with a short scene illustration, date range, and 3–5 real facts. A **"Tour the Nation"** button plays through all five in order with a short connecting line animation. |

**Pitch:** The Gilded Age didn't happen in one place — it happened all over the map at once. Click a city, a region, or an island and see how steel, strikes, stolen land, and new arrivals were reshaping the whole country at the same time.

## 2. Content Inventory (real facts — sourced from the Gilded Age study guide)

| Marker | Location | Facts on the card |
|---|---|---|
| **Pittsburgh** | Pennsylvania | Home of **Andrew Carnegie's** steel empire — by 1889, Carnegie Steel was the largest steel manufacturer in the world. Carnegie used **vertical integration**, owning the mines, railroads, and mills that made steel from start to finish. In **1892**, his Homestead plant became the site of the **Homestead Strike**: manager Henry Clay Frick locked out steelworkers and hired armed Pinkerton guards; a battle on the river left several dead on both sides before **8,500 state militia** broke the strike and crushed the union. |
| **Chicago** | Illinois | A hub where railroads met the nation's stockyards and meatpacking plants, and a center of the labor movement. In **May 1886**, a labor rally at **Haymarket Square** turned violent when someone threw a bomb into police ranks, killing an officer; police gunfire followed, leaving several workers dead. Eight anarchists were convicted largely on their speeches alone; four were executed. The **Haymarket Affair** badly damaged public trust in labor unions, especially the **Knights of Labor**. |
| **The Great Plains** | (Dakotas, Nebraska, Kansas, Oklahoma) | Home to Native nations whose land and way of life were under direct federal attack. The **Dawes Act (1887)** broke up shared tribal reservation land into small individual family plots and sold the rest — called "surplus" — to white settlers and railroads. Between 1887 and the act's repeal in 1934, tribal-held land fell from **138 million acres to just 48 million acres**. The policy, paired with forced boarding schools, was designed to erase Native culture — a federal policy that caused deep and lasting harm to Native nations. |
| **Ellis Island** | New York Harbor | Opened in 1892, the main gateway for the **"New Immigration"** — millions of newcomers from **Southern and Eastern Europe** (Italy, Greece, Poland, Russia), many Catholic or Jewish, arriving with little money and no English. They filled the hardest, lowest-paid industrial jobs and often settled in tight-knit city neighborhoods for support. Their arrival also sparked **nativism** — prejudice against "new" immigrants by native-born Americans who feared them as culturally different. |
| **San Francisco / West Coast** *(bonus 5th marker)* | California | Chinese immigrants had built much of the western transcontinental railroad, but during economic hard times they became scapegoats for unemployment. In **1882**, Congress passed the **Chinese Exclusion Act** — the first U.S. law to ban immigration by race and nationality. It stopped Chinese laborers from entering for ten years and barred Chinese immigrants already here from ever becoming citizens. It was renewed and made permanent in 1902 — a law rooted in racism that split families apart for a generation. |

Tour order (for "Tour the Nation"): Pittsburgh → Chicago → Great Plains → Ellis Island → San Francisco, framed as "steel and strikes → the fight for the eight-hour day → land taken in the West → new arrivals in the East → a door slammed shut in the West" — a full circuit of how industrialization touched every region differently.

## 3. Build Notes
**Data shape:**
```json
{
  "markers": [
    { "id", "name", "x", "y", "years", "image", "facts": ["..."] }
  ],
  "tourOrder": ["pittsburgh","chicago","great-plains","ellis-island","san-francisco"]
}
```
**Interaction detail:** SVG or absolutely-positioned U.S. base map with 5 pulsing marker pins (icon + label, not color alone — steel gear for Pittsburgh, raised fist for Chicago, a feather/land icon for the Great Plains, a ship for Ellis Island, a gate icon for San Francisco). Clicking a marker opens a right-side (or bottom-sheet on mobile) info card with a small illustration, a date badge, and a bulleted fact list; a close (×) returns to the map. "Tour the Nation" auto-advances through markers every ~6 seconds with a Skip/Pause control and a traveling dashed line between points so students see the geographic spread, not just a list.

**Palette — Federal Navy system (restate explicitly; do not use Texas brown/tan/parchment):**
`--paper #f6f7fb` (page + map background) · `--card #ffffff` (info card) · `--ink #20242b` · `--ink-soft #565f6e` · `--brand #1f3864` (header, marker pin fill, hero) · `--brand-deep #152947` (hover/gradient) · `--gold #b8860b` (active marker ring, date badges) · `--app #2f6f8f` (steel-teal — this app's accent, tour progress bar) · `--line #dde2ea` (state borders, card dividers). Hero gradient `linear-gradient(135deg,#152947,#1f3864 55%,#2c4a7c)`. System-UI font stack, 14px rounded cards, cool soft shadows, 16px+ body text, large tap targets on markers (min 44px), responsive to 360px. Footer: "Made for 11th Grade U.S. History · TEKS §113.41(d)(3)(B), (12), (13)."

**Higgsfield prompts** (append this art-direction line to each: *"Semi-realistic historical illustration, Gilded Age America, 1880s–1890s. Depict immigrants, Native peoples, Black Americans, and workers with dignity and specificity — real individuals, not stereotypes. No gore or graphic violence; convey conflict and hardship through distance, smoke, weather, and scale."*):
1. Base map: "A clean, muted navy-and-parchment stylized outline map of the continental United States, minimal detail, ready for pin markers, no text."
2. Pittsburgh card art: "Steel mill smokestacks against a dusk sky along a river, distant workers and rail cars, industrial scale without graphic violence."
3. Chicago card art: "A crowded outdoor labor rally at dusk with banners and lantern light, seen from a respectful distance, tension without depicting violence."
4. Great Plains card art: "A Native family and their homestead on the open plains, dignified and specific in dress and detail, a survey marker or fence line in the background hinting at encroachment, no violence shown."
5. Ellis Island card art: "A hopeful immigrant family with modest luggage looking toward a harbor skyline at sunrise, warm and dignified."
6. San Francisco card art: "A Chinese immigrant community street scene, shopfronts and lanterns, everyday life rendered with warmth and dignity, no depiction of the exclusion law's violence — convey the era through architecture and daily life."

**Model & effort workflow:** Fable writes all marker fact-card copy at a 7th grade level, naming the Dawes Act's harm and the Chinese Exclusion Act's racism plainly but calmly → Sonnet builds the marker/map component, the info-card panel, and the "Tour the Nation" auto-advance, wiring the navy palette → deploy to GitHub Pages → embed in Wix. **Raise to Opus only for** the tour-mode animated dashed-line-between-points logic if it proves fiddly — the marker-click-to-card pattern itself reuses the proven Texas Battle Map pattern and can stay on Sonnet.

*Everything else per the Common Build Standards and the US History Build Standards Addendum.*
