# lunch-refresher

Daily list of lunch places open at 11:30 within a 15-minute walk of the U of T Medical Sciences Building, about $25-30 per person.
GitHub Actions runs `fetch.py` (Google Places API (New), standard library only) every morning except Monday at 11:30 UTC
(6:30 a.m. Toronto in winter, 7:30 a.m. in summer), commits `docs/data.json`, and deploys `docs/` to GitHub Pages.
The API key lives only in the Actions secret `GOOGLE_PLACES_API_KEY`.

Google budget: every run adds its real Places request count to `budget/api_usage.json`, the ledger shared with the laptop's
place-finder skill and other projects so the month stays inside Google's free 1,000 calls (working limit 950, lunch map first).
A second scheduled run on the same Toronto day skips the Places fetch; a manual run (workflow_dispatch) always fetches.
