# Starburst Stage Sticker Book

A kid-friendly sticker collecting game in a single HTML file. Open animated packs, fill a 500-sticker book that opens and turns its pages, and sell spare stickers for coins.

## Play
Open `index.html` in any modern browser. Progress is saved in that browser.

## Features
- 500 original stickers in five rarities: Legendary 15, Epic 35, Rare 70, Uncommon 130, Common 250
- Two original idol groups: Starbloom (Luna, Peach, Juno) and Neon Tide (Kai, Theo, Milo)
- Animated pack opening with card flips, glow and confetti
- 3D sticker book with an opening cover and page flips
- Star Catch mini-game, daily gift with streaks, free pack every 20 minutes
- Page-complete and milestone coin bonuses

## Coins
| Way to earn | Amount |
|---|---|
| Starting gift | 500 |
| Daily gift | 150, +25 per day in a row (max 300) |
| Free Starter Pack | every 20 minutes |
| Star Catch | 1 per star, 5 gold, 10 rainbow heart |
| Sell spares | Common 5, Uncommon 12, Rare 30, Epic 75, Legendary 200 |
| Complete a page | +100 |
| Every 50 different stickers | +250 |

## Android and Fire tablet app
Every push to `main` builds an Android app with GitHub Actions (Capacitor wraps the game).

Direct download of the newest version:
https://github.com/saltyscruffy/starburst-stage-sticker-book/releases/latest/download/StarburstStickers.apk

Each build is signed with the same key (`android/app/starburst.keystore`), so a new version installs over the old one and keeps saved progress.

To build locally: `npm ci`, `npm run sync`, then open `android/` in Android Studio.
