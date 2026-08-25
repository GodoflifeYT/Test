# Risk: Gaming Lands (First Person)

A first-person take on Risk. Instead of a world map, the board is made of
24 famous gaming locations grouped into 6 "realms" (continents):

- **Nintendo Realm** — Hyrule Field, Mushroom Kingdom, Dream Land, Onett
- **Valve Sector** — City 17, de_dust2, Aperture Labs, Black Mesa
- **Bethesda Wastes** — Whiterun, Sanctuary Hills, Solitude, Megaton
- **Rockstar City** — Los Santos, Liberty City, Vice City, San Fierro
- **FromSoft Kingdom** — Lordran, Yharnam, Anor Londo, Limgrave
- **Retro Zone** — Green Hill Zone, Casino Night Zone, Pac-Land, Tetris Field

You walk around a 3D board in first person (WASD to move, drag mouse to
look), approach a territory's pedestal, and press **E** to place armies,
launch attacks, or fortify — all using classic Risk rules (dice combat,
continent bonuses, etc.) against 3 AI opponents.

Built with plain Node/Express (serving static files) + Three.js loaded from
a CDN — no build step, so it deploys as-is.

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000

## Controls

- **Drag mouse** — look around
- **W A S D** — move
- **E** — interact with the territory you're looking at (place army /
  select attacker / attack / select fortify source / fortify target)
- **End Phase** button — move from Attack to Fortify, or end your turn

## Project structure

```
.
├── server.js              # Express static server (Railway entry point)
├── package.json
├── railway.json            # Railway build/deploy config
├── public/
│   ├── index.html
│   ├── style.css
│   └── js/
│       ├── territories.js  # 24 locations, 6 realms, adjacency graph
│       ├── engine.js       # Risk rules engine (reinforce/attack/fortify/AI)
│       └── main.js         # Three.js first-person scene + UI wiring
```

## Push to GitHub

```bash
cd risk-fps
git init
git add .
git commit -m "Initial commit: Risk Gaming Lands"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Deploy to Railway

**Option A — Railway dashboard**
1. Go to https://railway.app and log in.
2. New Project → **Deploy from GitHub repo** → pick the repo you just pushed.
3. Railway auto-detects Node.js (via `railway.json` / Nixpacks) and runs
   `npm install` then `npm start`.
4. Once deployed, click the generated domain (or add one under
   Settings → Networking) to play.

**Option B — Railway CLI**
```bash
npm install -g @railway/cli
railway login
railway init
railway up
```

No environment variables or database are required — the server just needs
a `PORT`, which Railway sets automatically (`server.js` already reads
`process.env.PORT`).

## Notes / possible extensions

- Currently single-browser vs. 3 AI bots (no networking). Adding real
  multiplayer would mean introducing Socket.io and moving `state` from
  `engine.js` into the server.
- Initial territory/army distribution is randomized each game.
- Feel free to edit `public/js/territories.js` to swap in your own
  favorite gaming locations — just keep each continent's territory list
  the same length or update `LOCAL_OFFSETS` accordingly.
