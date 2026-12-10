# 🍉 Fruit Merge

A Suika-style fruit merge game. Drop fruits, and when two of the same fruit touch they merge into the next bigger one.
Grape → Strawberry → Orange → Lemon → Kiwi → Tomato → Peach → Pineapple → Coconut → Melon slice → Watermelon.
Merging two watermelons gives a +500 bonus. If a fruit stays above the dashed line for too long, the game is over.

**Play:** https://YOUR-USERNAME.github.io/fruit-merge/

## Features
- Pure HTML/JS, no dependencies or build step
- Made for iPhone: add it to your home screen and it runs full screen like an app, offline too
- Auto-saves your game, so you can close the app and continue later
- Best score, sound effects (🔊 to mute), progress strip showing which fruits you've reached

## Publish on GitHub Pages
1. Create a new public repo named `fruit-merge` on GitHub.
2. Upload every file in this folder (keep the `icons` folder) to the repo root.
3. Repo **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** → Save.
4. After a minute the game is live at `https://YOUR-USERNAME.github.io/fruit-merge/`.

## Install on iPhone
Open the link in **Safari** → tap **Share** → **Add to Home Screen** → **Add**.

## Updating
After you change files, bump `CACHE` in `sw.js` (e.g. `fruit-merge-v2`) so phones get the new version.
