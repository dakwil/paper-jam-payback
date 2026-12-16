# Paper Jam Payback

A pixel-art stress-relief game for the tech team. Drag the broken machines out to the parking lot and wreck them: punches, kicks, a bat, a rubber chicken. Every 10th machine is a boss printer. Stick your worst ticket on the machine first and watch it get shredded. Your dog levels up from every wreck, boosts your damage, and wears whatever you buy it.

It's an installable PWA: it works offline after the first visit, and each person's progress saves in their own browser. Nothing is sent anywhere.

## What's in the game

- **5 machines + a boss:** printer, copier, fax, laptop, projector, and every 10th round a boss printer with 4× HP. A boss pays triple points and drops a free dog outfit.
- **Tools:** Fist, Rubber chicken (weak but crits a lot), Stapler, Keyboard, Bat, Extinguisher. Roughly 1 in 4 hits is a kick.
- **"What's bugging you?":** type a complaint. It goes on the machine as a sticky note and gets shredded when the machine breaks.
- **"I closed a ticket":** +40 points and a happy dog. Counts daily and all-time.
- **Dog:** pet it, feed it, name it. It needs food to earn XP. Each level adds 15% damage, and a happy dog lands lucky crits.
- **Wardrobe:** 11 outfits in three slots (hat, face, neck).
- **Trophies:** 22 achievements, each worth 50 points.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game (HTML, CSS, JS, pixel art drawn in code, sounds) |
| `manifest.json` | PWA name, colours, icons |
| `sw.js` | Service worker for offline play |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `paper-jam-payback`.
2. Upload all the files in this folder to the repository root ("Add file" → "Upload files").
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://<your-username>.github.io/paper-jam-payback/`.

To install it, open that link in Chrome or Edge and use the **Install** button in the game's header (or the install icon in the address bar). On iPhone or iPad, use Safari's Share → **Add to Home Screen**.

## Updating

When you change any file, bump the cache name at the top of `sw.js` (`jam-payback-v2` → `jam-payback-v3`). Players get the new version the next time they open the game twice. Saves carry over between versions.

## Tuning

Open `index.html` and look near the top of the script:

- `TOOLS`: damage and cost of each tool
- `ERR`, `HURT`, `BARKS`, `PETS`: the machines' error messages and the dog's lines. Add your team's real ones.
- `TYPES`: machine names
- `OUTFITS`: dog outfit prices
- `ACH` (further down): trophies and their goals
- Machine HP grows 1.3× per machine, ×4 for bosses (`setup()`)
