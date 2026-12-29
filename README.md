# Diamond Run

An Android game where you collect diamonds, escape the police and bank the loot at the casino. It is live on Google Play.

**[Get it on Google Play](https://play.google.com/store/apps/details?id=com.devilyadavog.diamondrun)**

<img src="images/1-chase.jpg" width="230" alt="Police chase in the city"> <img src="images/3-cars.jpg" width="230" alt="Garage with cars to buy"> <img src="images/6-bank-jobs.jpg" width="230" alt="List of bank jobs">

*Store pictures from an earlier version. The city and roads look different now.*

## How it works

- **Game:** one JavaScript page that draws on an HTML canvas. A loop moves the cars, checks for crashes and redraws the screen many times a second.
- **Progress:** saved on the phone.
- **Leaderboard:** stored online in Firebase, with rules that control who can write what.
- **Android app:** Capacitor wraps the web game. Ads come from AdMob.

## Problems I found by playing it

| Problem | What changed |
|---|---|
| The roads were hard to see | Bigger city and clear grey roads |
| Police could trap you with no way out | Garages where you can hide |
| Messages covered the game | Moved so they no longer block the view |

## What the numbers taught me

I paid for a small ad campaign, and the app data showed that most new players left within seconds. The next job is a better first minute, not more ads.

## How it was built

I built this with Claude Code. I came up with the game, tested each version and decided what to change. Claude wrote most of the code. The code is not public because the game is live in the store.
