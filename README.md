# MAHA MONGKOL

Browser-based Thai auspicious date finder prototype.

## Hosting
- Cloudflare Pages project: `maha-mongkol-web`
- GitHub repository: `sudcharee-max/maha-mongkol-web`
- Production branch: `main`
- Static site; no build command; output directory is repository root.

## API
- Worker: https://maha-mongkol-api.sudcharee.workers.dev
- `GET /health`: health status
- `GET /sources`: provider registry and configuration status
- `GET /maau/lunar-date?date=YYYY-MM-DD`
- `GET /maau/calendar?year_be=2570&month=1`
- `GET /maau/auspicious-days?event=wedding&year_be=2570&month=1`
- `GET /maau/planets?at=2027-01-01T09:00`
- `POST /astrom8/muhurta`: Thai Muhurta adapter; requires the Cloudflare Worker secret `ASTROM8_API_KEY`.

## Providers and trust policy
1. MAAU is connected and supplies public Thai calendar, lunar-date and general auspicious-day data.
2. astrom8 adapter is implemented but remains disabled until an API key is configured as a Cloudflare Worker secret. Never put the key in this repository or browser code.
3. Thai astrology books and academic references are curated references, not a live synchronized API. Each rule should retain its title, author/publisher, edition/page, URL (if available), effective date and review status.

Provider outputs must retain source identity and retrieval time. Conflicting results must be displayed separately and must not be silently averaged or merged. Do not score rules without a traceable source and reviewed calculation logic. Scores are comparative aids, not guarantees.

## astrom8 request schema
The Worker adapter uses `POST https://api.astrom8.com/api/v3/thai/muhurta` with a server-side Bearer secret and fields:
- `date` (YYYY-MM-DD)
- `activity` (wedding, business_opening, contract_signing, travel)
- `lat`, `lng`
- optional `birth_date`, `birth_day_of_week`

## Current limitations
- MAAU is live; astrom8 awaits the user's API key and plan/credit verification.
- Curated Thai astrology references are not yet automatically synchronized.
- Saved dates currently use browser local storage.
- Accounts, membership, payment, PDF export, audited admin rule management and personal analysis UI remain future work.
