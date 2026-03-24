# HR Derby — Fantasy Home Run League

A free, open-source fantasy baseball Home Run Derby game. Draft MLB hitters with your friends, track home runs all season, and crown a champion.

No apps to install. No accounts to create. No fees. Just a Google Sheet, a couple HTML pages, and the MLB Stats API.

## What Is This?

HR Derby is a season-long fantasy game where players snake-draft MLB hitters and compete based on total home runs over the regular season. Each team drafts 11 players, but only the top 10 HR hitters count toward your total — the 11th is injury insurance. There's also a "Magic Number" bonus: a random draft slot is drawn, and whoever's player in that slot hits the most HRs wins a bonus prize.

This started as a friends-and-family league built with Google Sheets and static HTML. The tools worked so well that we packaged it up for anyone to run their own.

## What's Included

| File | What It Does |
|------|-------------|
| `index.html` | Standings page — overall rankings, daily homers, team breakdowns, magic number tracker |
| `draft-board.html` | Live draft board — snake draft with real-time grid, search/autocomplete from MLB API, CSV export |
| `hr-derby-template.xlsx` | Google Sheet template — upload to Google Sheets, paste your draft CSV, and the formulas + scripts handle the rest |
| `SETUP.md` | Step-by-step setup guide — everything from draft night to daily automation to archiving a completed season |

## How It Works

**Draft Night** — Open `draft-board.html`, enter your team names, and run a live snake draft. The board pulls every MLB hitter from the MLB Stats API with their previous season's HR totals for reference. Search, autocomplete, click to pick. Export the results as a CSV when you're done.

**During the Season** — The Google Sheet runs two Apps Scripts on daily triggers: one fetches current HR totals from the MLB Stats API, the other tracks daily changes. The standings page (`index.html`) reads from your published Google Sheet and displays everything — rankings, yesterday's homers, team breakdowns, and the magic number race.

**End of Season** — Lock in final standings, save the page as your season archive, and set up a fresh sheet for next year. The history dropdown lets you link back to past seasons.

## Tech Stack

- **Frontend**: Static HTML + vanilla JavaScript (no frameworks, no build step)
- **Data**: Google Sheets as the database, published to web for read access
- **Player Data**: MLB Stats API (free, no key required for player stats)
- **Hosting**: GitHub Pages (free) or any static hosting
- **Automation**: Google Apps Script for daily HR updates

## Quick Start

1. Fork this repo and enable GitHub Pages (or download and host anywhere)
2. Upload `hr-derby-template.xlsx` to Google Sheets
3. Run your draft using `draft-board.html`
4. Import the CSV into your Google Sheet
5. Set up the Apps Scripts and daily triggers
6. Share your standings page URL with the league

See **[SETUP.md](SETUP.md)** for the full walkthrough.

## Game Rules

- **Draft**: Snake draft, 11 rounds
- **Scoring**: Top 10 of 11 players count (lowest HR hitter is dropped)
- **Season**: Full MLB regular season (Opening Day through end of regular season)
- **Magic Number**: A random draft slot (1-11) is drawn after the draft. Whoever's player in that slot hits the most HRs across all teams wins a bonus prize.
- **League Size**: Works with 2-20 teams (default is 9)

## Add to Home Screen (Phone App)

Your league members can add the standings page to their phone's home screen for quick access — it opens like a native app with no browser bar.

**iPhone (Safari):**
1. Open your standings page URL in Safari
2. Tap the Share button (square with arrow at the bottom of the screen)
3. Scroll down and tap **Add to Home Screen**
4. Name it whatever you want (default is "HR Derby") and tap **Add**

**Android (Chrome):**
1. Open your standings page URL in Chrome
2. Tap the three-dot menu (top right)
3. Tap **Add to Home screen** (or **Install app**)
4. Name it and tap **Add**

The icon will appear on the home screen and open the standings page in a clean, full-screen view.

## License

MIT — do whatever you want with it. Run a league, modify the code, charge your friends a buy-in, go nuts.

---

Built with Google Sheets, the MLB Stats API, and a love of dingers.
