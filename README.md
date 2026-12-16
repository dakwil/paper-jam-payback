# Paper Jam Payback

A pixel-art stress-relief game for the tech team. Drag the broken machines out to the parking lot and wreck them with whatever's lying around the office. Every 10th machine is a boss printer. Stick your worst ticket on the machine first and watch it get shredded. Your dog levels up from every wreck, boosts your damage, and wears the gear that drops from wrecked machines.

It's an installable PWA: it works offline after the first visit, and each person's progress saves in their own browser. Nothing is sent anywhere.

## What's in the game

- **5 machines + a boss:** printer, copier, fax, laptop, projector, and every 10th round a boss printer with 3× HP. A boss pays double the wreck bonus and always drops 2 pieces of gear, Rare or better.
- **17 office tools,** from Fist (2 damage) and Rubber chicken (crits a lot) through Stapler, Coffee mug, Hole punch, Binder, Keyboard, Tape dispenser, Desk phone, Old CRT monitor, Paper cutter, Office chair, Water cooler jug, Extinguisher, Company softball bat and Filing cabinet drawer, up to the Golden stapler (300). Roughly 1 in 4 hits is a kick.
- **Dog gear:** 34 items in 7 slots: head, face, neck, back, paws, collar and ring. Everything you equip shows on the dog.
  - Rarities: Common, Uncommon, Rare, Epic, Legendary. Higher rarity means more and bigger stats and a different colour.
  - Stats: damage, crit chance, crit damage, points, combo, dog XP, loot luck.
  - Gear drops from wrecked machines, or buy a supply crate. Drop odds improve as you wreck more machines.
  - Combine 3 items of the same rarity and slot into 1 of the next rarity. The bag holds 40 items; scrap what you don't need for points.
- **"What's bugging you?":** type a complaint. It goes on the machine as a sticky note and gets shredded when the machine breaks.
- **"I closed a ticket":** +40 points and a happy dog. Counts daily and all-time.
- **Dog:** pet it, feed it, name it. It needs food to earn XP. Each level adds 10% damage, and a happy, fed dog lands lucky crits. Treats cost a bit more every 2 levels.
- **Skill tree:** 3 paths of 6 skills. The dog earns a skill point every 5 levels; only 2 paths can be finished. Reorg (respec) costs 100, then 200, 400, 600...
- **Trophies:** 31 achievements, each worth 50 points. One is hidden.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game (HTML, CSS, JS, pixel art drawn in code, sounds) |
| `manifest.json` | PWA name, colours, icons |
| `sw.js` | Service worker for offline play and updates |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `paper-jam-payback`.
2. Upload all the files in this folder to the repository root ("Add file" → "Upload files"). When updating, upload them again and replace the old ones.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://<your-username>.github.io/paper-jam-payback/`.

To install it, open that link in Chrome or Edge and use the **Install** button in the game's header (or the install icon in the address bar). On iPhone or iPad, use Safari's Share → **Add to Home Screen**.

## Updating and saves

Progress is stored in each player's browser for the site address, under a fixed key, so it carries over when you publish a new version.

1. Change the files.
2. Bump the cache name at the top of `sw.js` (`jam-payback-v9` → `jam-payback-v10`), and the version number players see, `GAME_VER` near the top of the script in `index.html`.
3. Upload to GitHub.

The game checks for updates when it opens, every 30 minutes, and when a player switches back to its tab; players can also press **Check for updates** at the top of the page. When a new version is found they see an **Update ready** button in the header. Clicking it saves and reloads into the new version with their progress intact. Otherwise they get it the next time they open the game.

Older saves are upgraded automatically: outfits from the previous version become gear, and the current machine keeps its damage. Players can also copy a **backup save code** from "Save and backup" at the bottom of the page and load it on another device or browser.

Keep the save key (`KEY` in `index.html`) the same, or everyone starts over. If you change the save format, raise `SAVE_VER` and add a step in `load()`.

## Tuning

Open `index.html` and look near the top of the script:

- `TOOLS`: damage, cost and crit bonus of each tool
- `baseHp` / `hpFor`: machine HP (40 + 3 × round^1.3, ×3 for bosses)
- `hitPts`: points per hit (2, plus 1 every 20 machines); `wreck()`: points per wreck (10 + round ÷ 4)
- `need`, `dogBonus`, `feedCost`: dog XP per level, damage per level, treat price
- `GB`: gear items and their slots
- `RAR`: rarity drop weights and stat multipliers; `tierBoost`: how fast better rarities become likely
- `STATS`: what each stat does and how big it rolls
- `ERR`, `HURT`, `BARKS`, `PETS`: the machines' error messages and the dog's lines. Add your team's real ones.
- `TYPES`: machine names
- `BR`: the skill tree (names and descriptions); search for `has('h',` and similar to find each skill's effect
- `ACH` (further down): trophies and their goals
