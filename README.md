# Three-Tier Architecture with Docker Compose

A classic three-tier setup where each tier runs in its own container, built from custom Dockerfiles and wired together with Docker Compose networks.

```
Browser ──► web (Nginx :80) ──► app (PHP-FPM :9000) ──► db (MySQL :3306)
            └──── webnet ────┘  └────── appnet ───────┘
```

| Tier | Folder | Image | Role |
|---|---|---|---|
| Web | `web/` | `nginx` + custom `default.conf` | Serves static HTML and forwards `*.php` requests to `app:9000` over FastCGI |
| App | `app/` | `php:8.2-fpm` | Runs PHP with `mysqli`, `pdo_mysql`, `pdo_pgsql` and `gd` extensions |
| DB | `db/` | `mysql` | Runs `init.sql` on first start to create the `insta` database and a `users` table |

## Network isolation

- `webnet`: web ↔ app
- `appnet`: app ↔ db

The web tier can't reach the database directly. Only the app tier sits on both networks.

## Run it

```bash
docker compose up -d --build
```

- http://localhost/: static page from Nginx
- http://localhost/index.php: `phpinfo()` served through PHP-FPM

Stop it with `docker compose down`. Add `-v` to also delete the database volume.

## Bonus: WordPress stack

`wordpress.yml` runs WordPress with MySQL on a shared bridge network:

```bash
docker compose -f wordpress.yml up -d
```

## What I practised

- Writing Dockerfiles for each tier
- Nginx → PHP-FPM FastCGI configuration
- Multiple Compose networks to isolate tiers
- Named volumes for database data
- Initializing MySQL via `/docker-entrypoint-initdb.d`
