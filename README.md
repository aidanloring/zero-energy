# ZERO ENERGY — Strength Log

A mobile-first workout and nutrition log. Data stays in your browser (localStorage). Nothing is sent to a server, except optional barcode lookups on [Open Food Facts](https://world.openfoodfacts.org/).

The app starts empty. In Settings you can **Load sample data** (about 10 weeks of sample training and nutrition) or **Start fresh**.

## Features

- 4-day beginner upper/lower split (Tue Upper A, Thu Lower A, Sat Upper B, Sun Lower B)
- Set logging, estimated 1RM charts, and PRs
- Bodyweight tracking
- Nutrition: protein (190 g goal) and calories (default 2,900 kcal/day, editable in Settings)
- Barcode scan, custom entry, or one-tap Quick add (save foods you eat often; star a log to save it). Looked up on Open Food Facts (packaged foods only)
- Optional basketball game days with a suggested lift swap
- Physique log (System tab): front/side/back photos kept only in this browser's IndexedDB, ghost overlay of your last photo, side-by-side and slider compare, check-in every 4 weeks (+25 XP), zip/share export. Never uploaded. Clearing browser data erases them, so export now and then.
- Add to the iPhone home screen from Safari (Share → Add to Home Screen)

## Run it

This is static HTML, CSS, and JavaScript. Open it on GitHub Pages, or serve the folder locally over http/https (the service worker needs localhost or HTTPS).

Font: Bebas Neue (SIL OFL, `fonts/OFL.txt`).
