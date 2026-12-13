# Deployment

The app runs on [Render](https://render.com) from the included `Dockerfile`. Use an always-on plan, because a sleeping server drops the kitchen display.

## Render setup

1. Push the repository to GitHub. Do not commit `.env`.
2. In Render, choose **New → Web Service** and select the repository. Set the root directory to `restaurant-system`. (`render.yaml` describes the same setup as a Blueprint.)
3. Choose an always-on instance.
4. Set the environment variables:

| Variable | Value |
|---|---|
| `SECRET_KEY` | Output of `python -c "import secrets; print(secrets.token_hex(32))"` |
| `DATABASE_URL` | See below |
| `FLASK_ENV` | `production` |
| `WORKER_CLASS` | `eventlet` |
| `GUNICORN_WORKERS` | `1` |

5. Deploy.

**Keep one worker.** Socket.IO events only reach screens connected to the same process. More workers require a shared message queue such as Redis.

## Database options

| Option | Setup |
|---|---|
| SQLite on a Render persistent disk | Mount a 1 GB disk at `/data` and set `DATABASE_URL=sqlite:////data/restaurant.db` |
| Render Postgres | Add `psycopg2-binary` to `requirements.txt` and use the internal database URL |
| Existing MySQL server | `DATABASE_URL=mysql+pymysql://user:password@host:3306/database` |

Without a persistent disk, a SQLite database is lost on each redeploy. Check Render's site for current pricing.

## First-time data

Edit the menu and passwords in `scripts/seed_demo.py` before seeding a production database, and keep real passwords out of Git. Then run this in the Render shell:

```bash
python scripts/seed_demo.py
```

If demo accounts already exist on the live site, create replacements in the admin dashboard, sign in as the new admin, and remove the old accounts. Running the seed script again would recreate them.

## Moving from MySQL to SQLite

```bash
SOURCE_DATABASE_URL="mysql+pymysql://user:password@host:3306/database" \
TARGET_DATABASE_URL="sqlite:////data/restaurant.db" \
python scripts/migrate_mysql_to_sqlite.py
```

Rows whose primary key already exists in the target are skipped.

## Devices in the restaurant

- **Order taking:** open `/front` and sign in with a front account.
- **Kitchen:** open `/kitchen`, sign in with a kitchen account, turn off sleep and use full-screen mode.

## Other hosts

`docker-compose.yml`, `.env.example` and `deploy/gunicorn_conf.py` currently default to 2 workers. Set them to 1 before using them.
