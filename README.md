# Vitely

Vitely is a Django booking app for a wellness business. It covers service listings, staff schedules, availability checks, appointment management, and the owner/staff admin flow in one place.

**Live demo:** [vitely.coreapp.name.ng](https://vitely.coreapp.name.ng)  

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Django 6, Python 3.12 |
| Database | PostgreSQL (Supabase) |
| Cache and sessions | Redis (Upstash) |
| Frontend | Django Templates, HTMX, Tailwind CSS CDN |
| Email | Resend HTTP API |
| Rate limiting | Cache-backed atomic counter |
| Hosting | Render |

## How the app is structured

The app follows a simple flow: request, view, schema, service, model, database.

- Views stay thin and only read the request, call a service, and return a response.
- Schema objects validate and type-check data before it reaches the service layer.
- Services hold the business logic and avoid direct access to `request` objects.
- Decorators enforce the owner or staff permission checks before a view runs.
- Context processors add the active business profile to templates.

## Features

### Public booking flow

- Browse services with duration, price, and description
- See available dates in a calendar
- Pick a time slot without a full page reload using HTMX
- Submit a booking with customer details and notes
- Hold a slot for 30 minutes through email verification
- Let customers look up bookings with a magic link
- Allow cancellation from a unique link while respecting the notice window

### Owner and staff dashboard

- Daily appointments and weekly or monthly stats on the home page
- Calendar view with FullCalendar in month, week, and list modes
- Filterable, searchable, paginated appointments list
- Full booking details and status updates
- Create confirmed bookings for customers from the admin panel
- Manage services, activation states, and pricing
- Configure weekly availability and blocked time windows
- Invite staff by email and manage pending invites

### Authentication and access

- One-time business setup at `/accounts/setup/`
- Rate-limited login attempts
- Password reset using Django's built-in flow with branded emails
- Staff invite flow using a UUID token with a 48-hour expiry
- Password change while signed in

## Project structure

```text
vitely/
├── core/                    # Rate limiting, email helpers, middleware
├── accounts/                # Setup, login, password reset, staff invite flows
├── bookings/                # Public booking flow, slot logic, caching
├── dashboard/               # Admin tools for services, availability, and staff
├── templates/               # HTML templates
├── static/                  # CSS and favicon
└── vitely/
    └── settings/
        ├── base.py          # Shared settings
        ├── dev.py           # Local development settings
        └── prod.py          # Production settings for Render
```

## Run locally

```bash
git clone https://github.com/israel-omotayo/vitely.git
cd vitely
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```ini
SECRET_KEY=any-random-string-for-dev
DB_NAME=vitely_dev
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_HOST=localhost
DB_PORT=5432

# Leave empty in development so emails print to the terminal
RESEND_API_KEY=
RESEND_FROM_EMAIL=
CRON_SECRET=
```

Then run:

```bash
python manage.py migrate --settings=vitely.settings.dev
python manage.py runserver --settings=vitely.settings.dev
```

Open `http://127.0.0.1:8000/accounts/setup/` to create the owner account and business profile.

## Deploy to Render

### Prerequisites

| Service | Purpose |
| --- | --- |
| [Supabase](https://supabase.com) | PostgreSQL database |
| [Upstash](https://upstash.com) | Redis for cache, sessions, and rate limiting, optional |
| [Resend](https://resend.com) | Transactional email |

### 1. Database on Supabase

1. Create a project at [supabase.com](https://supabase.com).
2. Open **Settings → Database → Connection string**.
3. Select **Session Pooler**. The transaction pooler is not suitable for Django's prepared statements.
4. Note the values:
   - `DB_HOST`: `aws-0-<region>.pooler.supabase.com`
   - `DB_USER`: `postgres.<project-ref>`
   - `DB_PASSWORD`: your database password
   - `DB_PORT`: `5432`

### 2. Redis on Upstash

1. Create an account at [upstash.com](https://upstash.com).
2. Create a Redis database in the region closest to your Render service.
3. Copy the Redis URL, which starts with `rediss://`.

If you do not add Redis, Vitely falls back to the in-process local memory cache, which is fine for low traffic.

### 3. Email with Resend

1. Create an account at [resend.com](https://resend.com).
2. Add and verify a sending domain under **Domains**.
3. Create an API key under **API Keys**. A send-only key is enough.

> Render blocks outbound SMTP on ports 587 and 465. Vitely calls the Resend HTTP API directly from `core/utils.py`, which avoids that limitation.

### 4. Deploy the web service

1. In Render, choose **New Web Service** and connect your GitHub repo.
2. Set the runtime to **Python**.
3. Use this build command:

```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate && python manage.py create_superuser_from_env
```

4. Use this start command:

```bash
gunicorn vitely.wsgi:application --workers 1 --timeout 120 --bind 0.0.0.0:$PORT
```

> Keep worker count at 1 on the free tier. More workers can exceed the memory limit and crash the instance.

5. Add the environment variables in the next section.

### 5. Environment variables

| Variable | Value |
| --- | --- |
| `DJANGO_SETTINGS_MODULE` | `vitely.settings.prod` |
| `SECRET_KEY` | Strong random string |
| `ALLOWED_HOSTS` | `yourapp.onrender.com` or your custom domain |
| `RENDER_EXTERNAL_HOSTNAME` | `yourapp.onrender.com` |
| `BASE_FRONTEND_URL` | `yourapp.onrender.com` or custom domain without `https://` |
| `DB_HOST` | Supabase Session Pooler host |
| `DB_PORT` | `5432` |
| `DB_NAME` | `postgres` |
| `DB_USER` | Supabase Session Pooler user |
| `DB_PASSWORD` | Your Supabase database password |
| `REDIS_URL` | Upstash Redis URL, starts with `rediss://` and is optional |
| `RESEND_API_KEY` | Your Resend API key |
| `RESEND_FROM_EMAIL` | Example: `noreply@yourdomain.com` |
| `CRON_SECRET` | Long random string |

### 6. First-time setup

After the first deployment, visit:

```text
https://yourapp.onrender.com/accounts/setup/
```

This screen is only available once. Fill in the business name and create the owner account. After setup, it is permanently closed, so no one else can access it again.

### 7. Scheduled jobs with cron-job.org

Vitely uses [cron-job.org](https://cron-job.org) to trigger scheduled tasks over HTTP, so there is no separate worker process to maintain.

Create an account and add two jobs. For each one, set:

- Method: `POST`
- Header: `X-Cron-Secret: <your CRON_SECRET value>`

| Job | URL | Schedule |
| --- | --- | --- |
| Expire unverified bookings | `https://yourapp.onrender.com/cron/expire/` | `*/15 * * * *` |
| Send appointment reminders | `https://yourapp.onrender.com/cron/reminders/` | `0 8 * * *` |

All times are in UTC.

## Performance notes

- Slot availability is cached per service and date for 60 seconds, and per service and month for five minutes.
- The date lookup path preloads availability, appointments, and blocked times for the month in three queries instead of up to 93 separate queries.
- Sessions can live in Redis to keep authenticated page loads off the database when `REDIS_URL` is configured.
- `CONN_MAX_AGE=60` keeps database connections warm and avoids repeated setup cost.
- WhiteNoise and `CompressedManifestStaticFilesStorage` serve static files directly from Gunicorn with gzip and cache-busting hashes.
- `CONN_HEALTH_CHECKS=True` replaces stale database connections before they trigger 500 errors.
- `@transaction.atomic` on booking creation rechecks slot availability during the transaction to prevent double-booking under concurrency.