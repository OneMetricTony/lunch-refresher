# lunch-refresher

Daily list of lunch places open at 11:30 within a 15-minute walk of the U of T Medical Sciences Building, about $25-30 per person.
GitHub Actions runs `fetch.py` (Google Places API (New), standard library only) every morning except Monday, commits
`docs/data.json`, and deploys `docs/` to GitHub Pages. Since 2026-12-23 the run is started at 7:00 a.m. Toronto by the Oracle
server's lunch job (`~/lunch/ot_daily.py`, `lunch-ot.timer`): it pushes `trigger/refresh.txt` with a commit message starting
"Trigger lunch refresh", then fetches the OpenTable slots once the day's data is published. GitHub's own schedule (11:30 UTC)
stays as a backup; it starts hours late, which left the page a day behind until about 1 p.m. and the OpenTable slots stale.
The API key lives only in the Actions secret `GOOGLE_PLACES_API_KEY`.

Google budget: every run adds its real Places request count to `budget/api_usage.json`, the ledger shared with the laptop's
place-finder skill and other projects so the month stays inside Google's free 1,000 calls (working limit 950, lunch map first).
A second scheduled or triggered run on the same Toronto day skips the Places fetch; a manual run (workflow_dispatch) always fetches.
