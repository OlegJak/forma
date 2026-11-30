# FORMA

An online booking platform for small businesses that don't have their own booking service. A portfolio concept: a public catalog, a page for each company, Google sign-in and an owner dashboard.

[Open the live platform](https://forma.forma-booking.workers.dev) · [Demo dashboard](https://forma.forma-booking.workers.dev/demo)

> **Two versions.** The live platform runs on Cloudflare Workers + D1 (TypeScript); its code is in the [`cloudflare` branch](https://github.com/OlegJak/forma/tree/cloudflare). This `main` branch keeps the earlier Java / Spring Boot version described below, which was hosted on Render and is no longer deployed.

## What works

- Company catalog with search, categories and a city filter.
- A `/studio/<slug>` page with services, team, calendar and free slots.
- Booking without registration; after Google sign-in, a list of your own bookings.
- The owner creates companies, adds and archives services and staff, sets opening hours and working days, sees and cancels bookings.
- Checks that a service and a staff member belong to the company; data is isolated per owner.
- Double-booking protection: a transactional lock on the company plus an interval-overlap check in the database.
- CSRF protection for forms, HttpOnly/SameSite session cookie, Secure cookie in production, CSP and basic rate limiting of booking attempts.
- A `/demo` dashboard without sign-in: made-up data only, no rights to change companies.
- H2 locally; PostgreSQL/Supabase for hosting.

## Stack

Java 21 · Spring Boot 3.5 · Spring Security OAuth2/OIDC · JDBC · PostgreSQL/H2 · HTML/CSS/JavaScript. No frontend framework and no npm build.

## Run locally

Requires JDK 21 and Maven 3.9+:

```sh
mvn test
mvn spring-boot:run
```

On the development machine JDK and Maven live in the ignored `.runtime` folder, and `./run.sh` starts the app. Open [localhost:8080](http://localhost:8080).

Without OAuth keys, the catalog, demo booking and demo dashboard work. Real sign-in and company management become available after setting `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `BASE_URL` and restarting. There is no hidden admin login and no fake Google registration.

## Hosting

[Step-by-step setup of Render, Supabase and Google](docs/DEPLOY.md). The repository includes a Dockerfile, a `render.yaml` Blueprint, an `.env.example` without secrets, and GitHub Actions that run the tests.

## Data

Local database: `data/forma.mv.db`; the folder is excluded from Git and from the Docker context. On first start, old bookings from `data/bookings.tsv` are moved into the FORMA company; the source file is kept. A backup of the first version, `backups/forma-before-platform.tar.gz`, is not published.

The demo companies and staff are made up. Use a test name and phone number. Before taking real customers, first resolve the limitations listed in [DEPLOY.md](docs/DEPLOY.md#concept-limitations).
