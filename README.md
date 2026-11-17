# IntelliFarm (FarmSight)

*Early signals. Better decisions.*

IntelliFarm, internally named **FarmSight** (`package.json` name `farmsight`), is a farm-management web app for farmers. It is designed to combine weather, satellite (NDVI) and soil data with ML models to give crop recommendations, plant-disease detection from photos, automated alerts, activity logging and market-price insights, with English, Hindi and Telugu support and an installable PWA.

> **Important: this repository does not contain the application source code.**
> It was created with a single GitHub web upload ("Add files via upload") that included only the top-level files. The `app/`, `backend/`, `frontend/`, `scripts/` and `types/` directories that `package.json`, `tsconfig.json` and the docs refer to are missing, as are `tsconfig.scripts.json`, the migrations and the trained models. As it stands, the project cannot be installed and run from this repo. See [Status and known issues](#status-and-known-issues).

## What is in the repository

| Path | What it is |
|------|------------|
| `package.json`, `package-lock.json` | Next.js 14 app manifest and scripts |
| `next.config.js` | Next.js config wrapped with `next-pwa` (NetworkFirst runtime caching, disabled in development; symlink resolution on) |
| `middleware.ts` | Clerk middleware: every route except `/`, `/sign-in`, `/sign-up` and `/api/webhooks` requires sign-in |
| `tsconfig.json` | Path aliases pointing at `backend/`, `frontend/` and `types/` (`@/components/*` → `frontend/components/*`, and so on) |
| `tailwind.config.ts`, `postcss.config.js`, `.eslintrc.json` | Styling and lint config |
| `docker-compose.yml` | Local PostgreSQL 15 (`postgres:15-alpine`) on port 5432, database `farmsight` |
| `.env.local.example` | Template for environment variables |
| `requirements-ml.txt` | Python ML dependencies: `pandas`, `numpy`, `scikit-learn` |
| `farmer_advisor_dataset.csv` | 10,000 rows: soil pH, moisture, temperature, rainfall, crop type, fertilizer/pesticide use, yield, sustainability score (training data for the crop model) |
| `market_researcher_dataset.csv` | 10,000 rows: product, market price, demand/supply indices, competitor price, seasonal factor |
| `Crop Recommendation using Soil Properties and Weather Prediction.csv` | ~3,900 rows: soil colour, pH, N/P/K/Zn/S, seasonal weather variables (NASA POWER parameter names such as `T2M_MAX`, `PRECTOTCORR`), crop label |
| `csv.csv` | ~2,200 rows of Indian mandi prices (state, district, market, commodity, min/max/modal price) |
| `pexels-timmossholder-974314.jpg` | Hero image (Pexels, Tim Mossholder) |
| `SETUP_DATABASE.ps1` | Windows helper: checks/installs PostgreSQL 16 via winget, creates a default `.env.local`, tests the connection |
| `fix-chunk-error.ps1` | Windows helper: frees port 3000 and clears `.next` and `node_modules/.cache` |
| `sync-files.sh` | Copies `frontend/app/*` and `backend/app/api` into `app/` (needs the missing directories) |
| `create-github-repo.ps1` | One-off script that created the GitHub repo via the API (not needed to run the app) |
| `locales` | Meant to be a symlink to `frontend/locales`; committed as a plain text file containing that path |
| `DATABASE_SETUP.md`, `DEPLOYMENT.md`, `DEPLOYMENT_CHECKLIST.md`, `DEPLOYMENT_SUMMARY.md`, `FILE_STRUCTURE.md`, `PWA_SETUP.md`, `ALERT_CRON_SETUP.md` | Design and deployment notes written for the full codebase |

## Tech stack

Taken from `package.json`, the config files and `requirements-ml.txt`:

- **Framework**: Next.js 14 (App Router), React 18, TypeScript 5
- **UI**: Tailwind CSS, Radix UI / shadcn-style components, lucide-react, Recharts
- **Maps**: Leaflet, react-leaflet, leaflet-fullscreen
- **State and validation**: Zustand, Zod
- **i18n and language detection**: next-intl, franc
- **PWA**: next-pwa
- **Auth**: Clerk (`@clerk/nextjs`), plus `jsonwebtoken` and `bcryptjs`
- **Database**: PostgreSQL via `pg`, `node-pg-migrate`
- **External services**: Tavily search (`@tavily/core`). The docs also mention OpenWeatherMap, Google Earth Engine, SoilGrids, AgroMonitoring, OpenAI and Twilio.
- **ML**: Python with pandas, NumPy and scikit-learn (crop recommendation). The docs also describe a YOLO disease-detection model whose code and weights are not in the repo.

## Features (as designed)

These come from the previous README and the docs. None of them can be checked here because the code is missing:

- Phone-number sign-up with OTP, then onboarding to add farms on a map
- Farm dashboard with health score, weather, NDVI trend and analytics
- Photo upload with ML disease analysis (YOLO model, 30 classes trained on a `PlantDiseases100x100` dataset)
- Crop recommendations from a Random Forest model trained on `farmer_advisor_dataset.csv`
- Rule-based alerts (heatwave, frost, heavy rain, drought, NDVI decline, water stress, pests, nutrients), including a scheduled endpoint `GET /api/alerts/scheduled` protected by `ALERT_CRON_SECRET`
- Activity logging, irrigation and inspection scheduling, alerts centre with bulk actions
- Market prices, a Tavily-backed chat assistant and text-to-speech
- Resources section, settings (language, notifications, accessibility), PWA install and offline caching
- English, Hindi and Telugu translations

## Getting started (once the source is restored)

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL 12+ (or Docker for `docker-compose.yml`)
- Python 3.8+ for the ML scripts

### Install and configure

```bash
npm install
cp .env.local.example .env.local   # then fill in the values
docker compose up -d               # optional: local PostgreSQL 15
```

Variables in `.env.local.example`:

| Variable | Description |
|----------|-------------|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL connection (defaults: `localhost`, `5432`, `farmsight`, `postgres`) |
| `DB_SSL` | `true` for hosted databases such as Render, `false` locally |
| `JWT_SECRET` | Secret for signing auth tokens; use a long random value |
| `UPLOAD_DIR` | Where uploaded photos are stored (default `./public/uploads`) |
| `MAX_FILE_SIZE` | Upload size limit in bytes (default 10 MB) |
| `WEATHER_API_KEY`, `SATELLITE_API_KEY` | Optional weather / satellite provider keys |
| `OPENAI_API_KEY` | Optional OpenAI key |
| `TAVILY_API_KEY` | Tavily web search key (chat assistant, market prices) |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` | Twilio credentials for sending OTP SMS |

Also referenced by `middleware.ts` or the docs, but missing from the example file:

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk keys; `middleware.ts` cannot run without them |
| `OPENWEATHERMAP_API_KEY` | OpenWeatherMap key (docs) |
| `GOOGLE_EARTH_ENGINE_SERVICE_ACCOUNT_KEY`, `GOOGLE_CLOUD_PROJECT_ID` | Earth Engine service-account JSON path and GCP project (docs) |
| `AGROMONITORING_API_KEY` | Optional soil data fallback (docs) |
| `ALERT_CRON_SECRET` | Protects `/api/alerts/scheduled` (docs) |
| `NEXT_PUBLIC_API_URL` | Backend URL when frontend and backend are deployed separately (docs) |

### npm scripts

| Command | What it does | Needs |
|---------|--------------|-------|
| `npm run dev` | Next.js dev server on http://localhost:3000 | `app/` directory |
| `npm run build` / `npm start` | Production build and serve | `app/` directory |
| `npm run lint` | `next lint` | |
| `npm run create:db` | Creates the database | `scripts/create-database.ts`, `tsconfig.scripts.json` |
| `npm run migrate` | Runs migrations | `backend/migrations/run-migration.ts`, `tsconfig.scripts.json` |
| `npm run setup:db` | `create:db` then `migrate` | as above |
| `npm run train:model` | `python scripts/train_crop_model.py` | `scripts/`, `pip install -r requirements-ml.txt` |
| `npm run generate:icons` | Generates PWA icons | `scripts/generate-icons.js` |

On Windows, `SETUP_DATABASE.ps1` can install and check PostgreSQL, and `fix-chunk-error.ps1` clears the Next.js cache after a `ChunkLoadError`.

## Status and known issues

- **Application source is missing.** Commit the `app/`, `backend/`, `frontend/`, `scripts/` and `types/` directories plus `tsconfig.scripts.json` (pushing with `git` rather than the web uploader keeps folders and symlinks).
- **`.gitignore` ignores every `*.json` file** except `package.json`, `package-lock.json` and `tsconfig.json`. That would also drop the translation files, `tsconfig.scripts.json`, the PWA `manifest.json`, `components.json` and the `crop-recommendation-model.json` model. Narrow the rule to the credential files (for example `backend/credentials/*.json`).
- **`locales` is a broken symlink**: it was uploaded as a plain file containing `frontend/locales`.
- **Two auth systems**: `middleware.ts` uses Clerk, while the docs describe phone/OTP with JWT. Clerk keys are not in `.env.local.example`.
- **OTP in API responses**: the previous docs say the OTP is returned in API responses in development mode. Remove this before any real deployment.
- `docker-compose.yml` uses the default `postgres`/`postgres` credentials. That is fine locally but should not be reused anywhere else.

## Credits

- Hero photo by Tim Mossholder on [Pexels](https://www.pexels.com/)
- Maps by [OpenStreetMap](https://www.openstreetmap.org/) contributors via Leaflet
