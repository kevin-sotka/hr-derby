# HR Derby — Setup Guide

Everything you need to run your own fantasy Home Run Derby league, from first setup through archiving a completed season.

## Prerequisites

- A Google account (for Google Sheets)
- A place to host static HTML files (GitHub Pages is free and works great)
- Friends who like baseball (or at least like competition)

---

## Part 1: Initial Setup (One-Time)

### 1. Host Your Files

**Option A: GitHub Pages (Recommended)**
1. Fork this repository (or download and create your own)
2. Go to your repo's **Settings > Pages**
3. Set source to "Deploy from a branch" and select `main`
4. Your site will be live at `https://yourusername.github.io/hr-derby/`

**Option B: Any Static Hosting**
Upload `index.html`, `draft-board.html`, and the asset files (favicons, manifest.json) to any web host. No server-side code is needed.

### 2. Set Up the Google Sheet

1. Download `hr-derby-template.xlsx` from this repo
2. Go to [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet
3. Go to **File > Import > Upload** and select the template file
4. Choose "Replace spreadsheet" when prompted
5. Rename it to something like "HR Derby 2026"

The template has six tabs pre-configured:
- **League Setup** — where your draft data and HR totals live
- **Leaderboard** — auto-calculates rankings from League Setup (formulas are already in place)
- **Magic Number** — tracks the magic number bonus race
- **PreviousDayHR** — used by the daily script to detect changes
- **DailyChanges** — yesterday's home runs
- **Apps Scripts** — reference copy of the automation scripts

### 3. Add the Apps Scripts

1. In your Google Sheet, go to **Extensions > Apps Script**
2. Delete any default code in the editor
3. Copy the two scripts from the "Apps Scripts" tab in your sheet (or from below) and paste them in
4. Click **Save**

The two scripts:
- `updateHRForLeague()` — fetches current HR totals from the MLB API and updates the sheet
- `updateDailyHomeRunChanges()` — compares today vs. yesterday and writes the daily changes

**Important**: In `updateHRForLeague()`, change `season=YYYY` to the current MLB season year (e.g., `season=2026`).

### 4. Get a Google Sheets API Key

This lets your standings page read data from the published sheet.

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (name it anything — "HR Derby" works)
3. Go to **APIs & Services > Library**
4. Search for "Google Sheets API" and click **Enable**
5. Go to **APIs & Services > Credentials**
6. Click **Create Credentials > API Key**
7. Copy the key

Optional but recommended: click "Restrict Key" and limit it to only the Google Sheets API.

### 5. Publish Your Sheet

1. In Google Sheets, go to **File > Share > Publish to web**
2. Select "Entire Document" and click **Publish**
3. This makes your sheet readable by the API (no one can edit it)

### 6. Configure the Standings Page

Open `index.html` in a text editor and find these lines near the top of the `<script>` section:

```javascript
const API_KEY = "YOUR_GOOGLE_SHEETS_API_KEY";
const SPREADSHEET_ID = "YOUR_SPREADSHEET_ID";
```

Replace the placeholders:
- **API_KEY**: Paste the key from step 4
- **SPREADSHEET_ID**: Open your Google Sheet — the ID is the long string in the URL between `/d/` and `/edit`

Also update the team names array to match your league:

```javascript
const TEAM_DRAFT_ORDER = ["Team 1", "Team 2", ...];
```

---

## Part 2: Draft Night

### 1. Open the Draft Board

Go to your hosted `draft-board.html` (or open it locally in Chrome — the MLB API fetch works from any origin).

### 2. Configure the Draft

The setup modal lets you set:
- **Number of teams** (2-20)
- **Number of rounds** (7-15, default 11)
- **Team names and draft order** — enter names in the order they'll draft

### 3. Run the Draft

Share your screen on Zoom (or cast to a TV if you're in person). The board shows:
- Who's on the clock (pulsing yellow banner)
- The full snake draft grid with directional arrows
- Pick history, building rosters, and available players sorted by HR totals

Type a player name to search — the board pulls from the MLB API so every active hitter is available with their team and HR stats. Click to draft. The "custom entry" option at the bottom of search results lets you draft anyone not in the API data.

### 4. Export and Lock

Once the draft is complete:
1. Click **EXPORT CSV** — this downloads the full draft with MLB Player IDs (critical for the sheet)
2. Click **LOCK DRAFT** — this makes the board read-only so no one accidentally resets it
3. The unlock code is `derby` (you can change this in the HTML)

### 5. Draw the Magic Number

Pick a random number 1-11 (roll a die, draw from a hat, whatever). This is the draft round slot for the magic number bonus. Write it down.

---

## Part 3: After the Draft

### 1. Import the CSV

1. Open your Google Sheet
2. Go to the **League Setup** tab
3. Go to **File > Import > Upload** and select the CSV file
4. Choose "Append to current sheet" (or manually paste the data starting at row 2)
5. Make sure the columns line up: Draft Pick #, Player Name (B), Player ID (C), HR Total (D), Team Name (E)

**The Player ID column is critical** — this is what the Apps Script uses to fetch HR data from the MLB API.

### 2. Set Up the Magic Number

1. Go to the **Magic Number** tab
2. Enter the drawn number in the yellow cell (G1)
3. For each team, fill in which player was drafted in that round slot
4. You can look this up from the League Setup tab — filter by Draft Round

### 3. Set Up Daily Automation

1. In your Google Sheet, go to **Extensions > Apps Script**
2. Click the clock icon (Triggers) in the left sidebar
3. Click **Add Trigger**:
   - Function: `updateHRForLeague`
   - Event source: Time-driven
   - Type: Day timer
   - Time: Pick a time (e.g., 6-7 AM — after west coast games finish)
4. Add a second trigger:
   - Function: `updateDailyHomeRunChanges`
   - Event source: Time-driven
   - Type: Day timer
   - Time: 15-30 minutes after the first one

The first script fetches current HR totals. The second compares today vs. yesterday and logs the daily changes.

### 4. Test It

1. Run `updateHRForLeague` manually (click the play button in Apps Script)
2. Check the League Setup tab — HR Total column should populate
3. Run `updateDailyHomeRunChanges` manually
4. Check DailyChanges tab
5. Open your standings page — it should show real data

---

## Part 4: During the Season

Your standings page auto-updates whenever someone loads it (it reads from the published Google Sheet). The daily scripts keep the sheet current.

**Things to check occasionally:**
- Scripts are still running (check Apps Script execution log)
- No player ID mismatches (trades, call-ups, etc.)
- The standings page loads correctly on mobile (most of your league will check on their phones)

---

## Part 5: End of Season — Archiving and History

When the regular season ends and you're ready to archive:

### 1. Save the Final Standings Page

1. Open your standings page in Chrome
2. Right-click > **Save As** > save as `[YEAR]standings.html` (e.g., `2025standings.html`)
3. This creates a static snapshot of the final standings
4. Add this file to your hosted site

### 2. Update the History Dropdown

Open `index.html` and find the history dropdown section. Replace the "No league history yet" placeholder:

```html
<div class="history-menu" id="history-menu">
  <a href="2025standings.html">2025 Season</a>
</div>
```

Add more lines for each completed season:

```html
<div class="history-menu" id="history-menu">
  <a href="2026standings.html">2026 Season</a>
  <a href="2025standings.html">2025 Season</a>
</div>
```

### 3. Set Up for Next Season

1. Download a fresh copy of `hr-derby-template.xlsx` and upload to a new Google Sheet
2. Update `index.html` with the new spreadsheet ID
3. Update the Apps Script `season=` parameter to the new year
4. Update the page title/heading with the new year
5. Run the draft, import, and you're off

---

## Customization

**Team count**: The draft board supports 2-20 teams. The sheet template is set for 9 — adjust the Leaderboard formulas if you change this.

**Rounds**: Default is 11 (top 10 count). You can change this in the draft board setup and update the Leaderboard formulas to match.

**Styling**: The whole thing uses a retro green/yellow pixel art theme. All styles are inline in the HTML files — change colors, fonts, whatever you want.

**Unlock code**: The draft lock code is set to `derby` in `draft-board.html`. Search for it and change it to whatever you want.

---

## Troubleshooting

**Standings page shows "Loading Data..." forever**
- Check that your Google Sheet is published to web
- Verify the API key and spreadsheet ID in `index.html`
- Open browser dev tools (F12) and check the Console for errors

**Apps Script says "No HR data for [player]"**
- The player may not have appeared in a game yet (common early in the season)
- Check the Player ID is correct in the League Setup tab

**Draft board says "API UNAVAILABLE - USING CACHED DATA"**
- The MLB API may be temporarily down
- The draft will still work with the cached player list (~50 top HR hitters)
- Once hosted on a real domain (not `file://`), the API fetch is more reliable

**Daily changes show "No players hit HRs since the last update"**
- This is normal on off-days
- If it persists on game days, check that `updateHRForLeague` ran successfully before `updateDailyHomeRunChanges`
