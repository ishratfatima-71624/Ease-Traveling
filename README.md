# Ease Travels - Intercity Bus & Car Booking Platform

API-first Django + React platform for bus tickets, car seat-sharing and full-car charters in Pakistan.
Passwordless checkout (Pakistani mobile OTP), live seat locks, counter POS, QR e-tickets, live GPS tracking,
multi-tenant operator dashboards and a full super-admin CRUD portal. English (LTR) and Urdu (RTL), light and dark themes.

```
backend/    Django 5 · DRF · Channels (Daphne) · Celery · drf-spectacular      (apps: accounts, companies, catalog, trips, bookings, tracking, content, realtime)
frontend/   React 18 · Vite · TypeScript · Tailwind · TanStack Query · Zustand · i18next · Leaflet
tools/      i18n extraction / Urdu merge scripts
```

## Quick start (zero external services)

Without `DATABASE_URL` / `REDIS_URL` the backend uses SQLite, an in-memory channel layer and eager Celery, so everything runs on a laptop.

```bash
# 1. backend
cd backend
python -m venv .venv && .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo_data                          # add --reset to rebuild
python manage.py runserver 8010                          # ASGI/Daphne dev server (HTTP + WebSockets)

# 2. frontend (new terminal)
cd frontend
npm install
npm run dev                                              # http://localhost:5183  (proxies /api and /ws to :8010)
```

Default ports are 8010 (API) and 5183 (site) so they don't clash with other local projects. To use others, run Django on any port and start Vite with `VITE_BACKEND_URL=http://127.0.0.1:<port> npm run dev`.

## Production-style setup (PostgreSQL + Redis + Celery)

```bash
docker compose up -d                                     # PostgreSQL 16 + Redis 7
cd backend && cp .env.example .env                       # DATABASE_URL / REDIS_URL are pre-filled for the compose services
python manage.py migrate && python manage.py seed_demo_data
daphne -b 0.0.0.0 -p 8010 config.asgi:application        # HTTP + WebSocket server
celery -A config worker -l info                          # background tasks
celery -A config beat -l info                            # seat-lock / unpaid-booking expiry every 30-60 s
```

PostgreSQL gives the `select_for_update()` row locks used for zero double-booking; the `(schedule, seat)` unique constraint
backs it up on any database. Without Celery beat, expired holds are still released lazily whenever a seat map is read.

## Live deployment (Vercel + Render + Neon)

| Part | Where | Address |
|---|---|---|
| Website (React) | Vercel, project `ease-travels` | https://ease-travels.vercel.app |
| API + WebSockets (Django / Daphne) | Render free web service `ease-travels-api` (Singapore), blueprint [`render.yaml`](render.yaml) | https://ease-travels-api-c2lc.onrender.com (health check: `/health/`, API docs: `/api/docs/`) |
| Database | Neon PostgreSQL, project `ease-travels` (id `lively-art-05136095`, region `aws-ap-southeast-1`, database `neondb`) | `postgresql://neondb_owner:<PASSWORD>@ep-delicate-rice-aoqvep6v.c-2.ap-southeast-1.aws.neon.tech/neondb?sslmode=require` |
| Code | GitHub (private) | https://github.com/Najeeb-Tareen/ease-travels |

The database password is **not stored in this repository**. Copy the full connection string from the Neon console
(project `ease-travels` -> **Connect**) and keep it in Render's environment variables (and a password manager).
If the password ever leaks, reset it in Neon and update `DATABASE_URL` in Render.

How the parts talk to each other: the browser only ever talks to Vercel. `frontend/vercel.json` forwards `/api/*` and
`/media/*` to the Render backend. Vercel cannot carry WebSockets, so live seat and bus-tracking connections go straight
from the browser to Render using the build variable `VITE_WS_HOST`. Uploaded pictures (vehicle photos, hero banners,
city and route pictures) are stored **inside the database** (`MEDIA_IN_DB=1`) because Render's free disk is erased on every restart.

### Step 1 - Database (Neon, free)

1. Create an account at https://neon.tech and a project (choose the region nearest the backend, here Singapore).
2. Copy the connection string (**Connect** button). It becomes `DATABASE_URL` below.
3. Create the tables and load the starting data from your own machine:

```bash
cd backend
export DATABASE_URL="postgresql://neondb_owner:<PASSWORD>@<host>/neondb?sslmode=require"
python manage.py migrate
python manage.py seed_demo_data          # demo companies, routes, trips, users (new database)
# ...or copy your current local data instead of seeding:
#   python manage.py dumpdata --natural-foreign --natural-primary --exclude contenttypes --exclude auth.permission \
#          --exclude admin.logentry --exclude sessions --exclude common.storedfile -o data.json   (set PYTHONUTF8=1 on Windows)
#   python manage.py loaddata data.json   (slow over the internet: thousands of rows are sent one by one)
```

### Step 2 - Backend (Render, free)

1. Push the code to GitHub (the repo must contain `render.yaml` at its root).
2. In https://dashboard.render.com choose **New -> Blueprint**, connect the repository and press **Apply**
   (direct link: `https://dashboard.render.com/blueprint/new?repo=https://github.com/Najeeb-Tareen/ease-travels`).
3. Fill the two values Render asks for:
   - `DATABASE_URL` = the Neon connection string from Step 1.
   - `FRONTEND_URL` = the Vercel address (`https://ease-travels.vercel.app`, no trailing slash). It is used for CORS / CSRF.
4. Render builds (`pip install`, `collectstatic`, `migrate`) and starts `daphne -b 0.0.0.0 -p $PORT --proxy-headers config.asgi:application`.
   The service address is shown on its page; check `<address>/health/` returns `{"status": "ok"}`.
5. Every `git push` to `main` redeploys automatically. Other settings (already in `render.yaml`): `DJANGO_DEBUG=0`,
   `DJANGO_SECRET_KEY` (generated), `MEDIA_IN_DB=1`, `PYTHON_VERSION=3.12.8`. Optional: `EXTRA_FRONTEND_URLS` (more allowed
   website addresses, comma separated), `OTP_MODE`, payment and WhatsApp keys (see `backend/.env.example`).

Free plan notes: the service sleeps after ~15 minutes without traffic and needs ~30 seconds to wake; open the site once
before a demo. A Render service name that is already taken gets a random suffix (ours is `ease-travels-api-c2lc`).
Keep Render and Neon in the same region, otherwise every request is slow.

### Step 3 - Frontend (Vercel, free)

1. Open `frontend/vercel.json` and make sure both `dest` addresses point at your Render address
   (`https://<your-service>.onrender.com/api/$1` and `/media/$1`).
2. Deploy from the `frontend` folder:

```bash
cd frontend
npx vercel login                                   # once
npx vercel link --yes --project ease-travels       # once - creates the Vercel project
npx vercel env add VITE_WS_HOST production         # value: <your-service>.onrender.com  (no https://, no slash)
npx vercel deploy --prod --yes                     # build + publish; prints the production address
```

   To change the variable later use `npx vercel env update VITE_WS_HOST --environment production --value <host> --yes`
   and deploy again (the value is baked in at build time).
3. Alternative without the command line: import the GitHub repo in the Vercel dashboard, set **Root Directory** to
   `frontend`, add the environment variable `VITE_WS_HOST`, and deploy. Vercel then redeploys on every push.
4. Put the Vercel address into Render's `FRONTEND_URL` (Step 2) so the browser is allowed to call the API.

### Checking a deployment

```bash
curl https://ease-travels-api-c2lc.onrender.com/health/            # backend alive
curl https://ease-travels.vercel.app/api/v1/cities/                 # frontend -> backend -> database works
```
Then open the site, sign in at `/staff/login`, and upload a vehicle photo (proves the database picture storage works).

### Updating after the first deployment

- Code change: `git push` -> Render rebuilds the backend; run `npx vercel deploy --prod --yes` in `frontend/` for the website.
- New database tables: nothing to do, Render runs `migrate` on every build.
- Back up the database from the Neon console (branches / restore) or with `pg_dump "$DATABASE_URL" > backup.sql`.

## Demo accounts (created by `seed_demo_data`)

The table below is for a **freshly seeded** database. The live database's passwords were changed after the handover review,
so use the credentials you were given for the live site.

| Role | Login | Password |
|---|---|---|
| Super Admin | admin@easetravels.pk | Admin@12345 |
| Company Admin | admin@skyline.pk (also royal, karakoram, indus, swiftride, hiacelink) | Company@123 |
| Counter Agent | agent@skyline.pk | Agent@123 |
| Driver | driver1@skyline.pk | Driver@123 |
| Passenger | +92 300 1234567 - OTP is shown on screen in sandbox mode (or use `000000`) | none |

Staff sign in at `/staff/login`. Passengers never need a password: they verify a mobile OTP at checkout or in **My Bookings**.
Set `OTP_MODE=live` and implement `SMSProvider.send` / WhatsApp credentials in `.env` for real delivery.

## Where things are

| Need | URL |
|---|---|
| Public site | http://localhost:5183 |
| Super Admin (full CRUD) | /admin - companies, invites, users, cities, amenities, vehicles, seat layouts, routes, terminals, schedules, bookings, transactions, refunds, discount and refund rules, reviews, FAQs, features, messages, settings, activity |
| Company dashboard (tenant-isolated) | /company - overview, Counter POS, schedules + manifest, bookings, charters, fleet, seat-layout builder, routes, terminals, discounts, refund policy, reports, reviews, staff, live fleet map, GPS simulator |
| Driver console | /driver - assigned trips, GPS sharing, QR scan, passenger list |
| OpenAPI / Swagger | http://localhost:8010/api/docs/  (schema at /api/schema/) |
| Django admin | http://localhost:8010/django-admin/ |
| WhatsApp webhook | POST/GET /api/v1/webhooks/whatsapp/ (Meta verify token in `.env`) |

## Feature map (SPEC.md)

- **Transport modes** - buses (2x2, 2x1, sleeper decks, ladies-only rows, driver cabin, doors), car seat-sharing, full-car charter (one-way, round trip, multi-day, per-km/per-day pricing).
- **Live seats** - 5-minute locks with countdown, WebSocket fan-out to website and counters, atomic counter sales, expiry via Celery or lazy sweep.
- **Search and compare** - availability engine, Cheapest / Fastest / Best Value badges, filters, side-by-side comparison, round trip with return-leg discount.
- **Discounts and refunds** - multi-seat tiers, round-trip, early-bird, promo codes; time-slab refund engine with partial (single seat) cancellation.
- **Tickets and safety** - QR PDF/PNG e-tickets, boarding PIN, driver QR scan, safety check-in, SOS to the operator, shareable read-only live-trip link.
- **GPS** - `POST /api/v1/tracking/update-location/` (driver app), WebSocket broadcast, Leaflet map, ETA, driver telemetry simulator.
- **Payments** - modular gateway interface: Test Gateway (default, success / insufficient / timeout / failed), JazzCash, Easypaisa (add merchant credentials in `.env`).
- **Engagement** - WhatsApp assistant (ROUTES, SEARCH, STATUS, TICKET, OTP), partner applications + tokenised invitations, ratings and reviews, FAQ, roadmap, social links.
- **Mobile-ready** - every screen uses the same versioned REST + WebSocket API, JWT auth, OpenAPI schema.

## Customising content

- Photos: the hero and 12 city cards are real photographs from Wikimedia Commons (CC BY-SA / free licences) stored in `frontend/public/images/`, credited at `/credits`. Refresh them with `python tools/fetch_images.py`. Replace any photo from **Admin -> System settings** (`hero_image_url`) or **Admin -> Cities -> Photo URL**.
- Hero text, contact details, social links, booking limits and maintenance banner: **Admin -> System settings** (`contact`, `social`, `booking`, `maintenance`). Popular-route cards: **Admin -> Routes -> "Show on home page"**.
- Add UI text with `t("area.key", "English text")` in the React code, then:

```bash
python tools/extract_i18n.py        # regenerates frontend/src/i18n/en.json, reports missing Urdu keys
# add Urdu to tools/ur/partN.json
python tools/build_ur.py            # merges into frontend/src/i18n/ur.json
```

## Tests

```bash
cd backend && python manage.py test apps.bookings      # 27 API tests: seat locks, OTP, payments, refunds, POS, RBAC, tenant isolation, tracking, WhatsApp
cd frontend && npm run build                           # type-check + production bundle
```

## For new developers

Every source file and every function is documented in plain language. Start with [docs/CODE_MAP.md](docs/CODE_MAP.md) (one line per file), then open a file: the header explains the file and the block above each function explains what it does, how, and where it is used.
