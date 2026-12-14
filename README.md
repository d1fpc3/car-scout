# car-scout

Watches Craigslist cars around Baltimore, values every listing against comparable
listings, and pushes the underpriced private-seller ones to your phone.

## How it decides a car is a deal

1. **Comps.** Once a day it pulls every car listing within `compsRadius` miles (about 10k cars).
   Every 15 minutes it adds the newest ones. Listings stay in the pool for 30 days.
2. **Value.** For each make + model with 12+ comps it fits
   `log(price) = a + b·age + c·miles` and drops outliers (typos, $1 placeholders, salvage).
3. **Screen.** A private-seller car within `radius` miles, posted in the last 72 h, priced
   2k+ under the cautious value (fit minus half a standard deviation) and at 40–80% of value.
4. **Confirm.** It opens the listing: clean title only, real odometer, and nothing like
   salvage / needs transmission / not running / $500 down / escrow in the text.
   Softer words (as-is, check engine, rust) ride along in the alert.
5. **Alert.** Push via ntfy with the photo; tap opens the listing, **All deals** opens the
   board. Re-alerts only on a $400+ price drop.

## Run it

```
node scout.mjs --dry     # print deals, no alerts
node scout.mjs           # needs NTFY_TOPIC (or DISCORD_WEBHOOK)
node scout.mjs --full    # force the full comps refresh
npm test
```

## Settings you'd change

All in `config.json`. Edit it on GitHub and commit; the next run (within 15 min) uses it.

| Setting | Now | What it does |
|---|---|---|
| `postal` | `21201` | Zip code the search is centered on. |
| `radius` | `75` | How far (miles) you'd drive to buy. |
| `buy.minPrice`, `buy.maxPrice` | `1500`, `15000` | Asking-price range you care about. |
| `buy.minProfit` | `2000` | How far under value the asking price has to be before you hear about it. |
| `flipCost` | `1000` | What a flip costs you (tax, tags, inspection, cleanup). Taken off the profit shown in alerts and on the board; doesn't change which cars qualify. |

Leave the rest alone unless something looks off.

## Deals board

Every current deal, best profit first, with photo, miles, asking, value, profit, distance
and how long it's been listed: **https://d1fpc3.com/cars/deals/**

Each run encrypts the deals (AES-GCM) with the `BOARD_PASSPHRASE` secret and force-pushes
just the ciphertext as one commit to the `board-data` branch. The page (in d1fpc3-site) fetches
it and decrypts it in the browser. Nothing readable is ever public. You type the passphrase
once per device (the browser keeps a derived key, not the passphrase). The **All deals** button
on each alert carries the derived board key (never the passphrase) in the link's `#d=` fragment, so from the phone it opens
straight in once the page reads it (an older page just asks for the passphrase). The alert travels through ntfy.sh, so the ntfy
topic name stays secret: anyone who learns it can open the board. Changing the passphrase changes the key. To lock out every device,
change the passphrase.

One-time setup: add the `BOARD_PASSPHRASE` repo secret (a long random string). Without it,
the board is skipped.

## Phone

Install **ntfy** (iOS / Android), tap **+**, subscribe to the topic in the `NTFY_TOPIC`
repo secret (also in the local `.env`, which is not committed).

## Where it runs

GitHub Actions, every 15 minutes (`.github/workflows/scout.yml`). State lives in the
Actions cache, not in the repo, and CI logs print counts only.
GitHub's cron for this repo never fired on its own, so D1's PC also starts the scout whenever
nothing has run for 14 minutes (system-watch rider `car-scout-kick`). Either one counts.

## Car market (d1fpc3.com/cars)

`market.mjs` runs daily (`.github/workflows/market.yml`) and publishes to the orphan
`market-data` branch, which the dashboard reads:

- **Sold:** every finished Bring a Trailer auction for the makes in `market/makes.json`.
- **Generations:** `market/generations.json` splits models whose name spans decades
  (911 = 964 / 993 / 996 / 997 / 991 / 992, Corvette C1 to C8, M3 E30 to G80...). A chassis
  code in the title wins, otherwise the model year decides.
- **For sale now:** nationwide Craigslist asking prices for each make's main models
  (14 regional searches merged, reposts removed, only the model years that sell at auction).
  Listings that vanish between runs count as gone, which gives days to sell. Only hashed ids
  and aggregates are published.
- **Movers:** biggest 90-day changes, by generation where a model has them, 15+ sales each side.

`node market.mjs --no-forsale` skips the Craigslist pass for a quick local run.
