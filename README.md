# Get Pumped 💪

A one-page dashboard tracking progress toward **15,000 push-ups in 2026** (30/day), with a year-over-year comparison against 2025.

## Run locally
Open `index.html` in a browser, or serve the folder:
```
node .claude/serve.js   # then visit http://localhost:4321
```

## Files
- `index.html` — the whole app (markup + logic + data baked in)
- `style.css` — styling
- `data.json` — data exported from the spreadsheet (reference; the same numbers are inlined in `index.html`)
- `vercel.json` — deploy config

## Deploy to Vercel
It's a static site — no build step.
1. `npm i -g vercel` (if needed)
2. From this folder, run `vercel` and follow the prompts.

Or drag the folder into the Vercel dashboard.

## Notes
- The **"I did my 30!"** button adds 30 push-ups and saves to your browser (`localStorage`) — persists on refresh, on this browser only.
- Baseline data (through mid-June 2026) and the 2025 monthly totals come from `10,000 Push-Up Challenge.xlsx`.
- To refresh the baseline from the spreadsheet later, re-run the extraction and update the `DATA` object in `index.html`.
