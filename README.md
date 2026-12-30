# 2027 Personal Tracker
A minimal dark-mode, iPad-friendly personal tracker with a monochrome interface, blue accents, Snoopy-inspired warmth kept subtle, activity categories, daily quick logging, contribution grids, category statistics, calendar, custom trackers, and local data backup.

## Run it
1. Unzip the package.
2. Host the folder on a static HTTPS host (GitHub Pages, Netlify, or similar), or run locally with a small web server.
3. Open the hosted URL in Safari on iPad.
4. Share → Add to Home Screen.

A PWA service worker requires HTTPS or localhost. Local tracker data is stored in browser localStorage. Use Settings → Export backup regularly. No account or cloud sync is included.

## Current implementation
- Dashboard, category cards, quick log, activity intensity, yearly heatmap, category-specific grids, recent activity, category totals, monthly overview, calendar, custom trackers, JSON export/restore, delete data.
- Logs new entries against today's date; past-date cells are view-only.
- No calorie or weight tracking; no journaling page.
- The app shell is responsive for iPad and mobile.

## Next production improvements
- Use IndexedDB or a cloud backend for more robust storage and multi-device sync.
- Add per-category metric schemas (e.g. water volume, study duration, spending amounts), editable tracker definitions, reminders through platform-supported notifications, interactive graph visualizations, true streak logic and year-boundary handling.
- Create native PNG icon sizes for store / iPadOS packaging if desired.
