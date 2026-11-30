# FORMA

[Open the live platform](https://forma.forma-booking.workers.dev) · [Demo dashboard](https://forma.forma-booking.workers.dev/demo)

An online booking platform for small businesses that don't have their own booking service. A portfolio concept: a public catalog, a page for each company, Google sign-in and an owner dashboard.

## What works

- Company catalog with search, categories and a city filter.
- A `/studio/<slug>` page with services, team, calendar and free slots.
- Booking without registration; after Google sign-in, a list of your own bookings.
- The owner creates companies, adds and archives services and staff, sets opening hours and working days, sees and cancels bookings.
- Checks that a service and a staff member belong to the company; data is isolated per owner.
- Double-booking protection: the overlap check and the insert run as one atomic SQL statement.
- CSRF protection, HttpOnly/SameSite cookies, CSP and rate limiting of booking attempts.
- A `/demo` dashboard without sign-in: made-up data only, no rights to change companies.
- The server never sleeps: Cloudflare Workers responds right away, with no cold start.

## Stack

Cloudflare Workers · TypeScript · Cloudflare D1 (SQLite) · Google OpenID Connect · HTML/CSS/JavaScript with no framework and no build step. The Inter font (SIL OFL) is served from the same domain.

## Run locally

Requires Node.js 22+:

```sh
npm install
npm test
npm run dev
```

Open [localhost:8787](http://localhost:8787). Without Google keys, the catalog, booking and the demo dashboard work. For Google sign-in, copy `.dev.vars.example` to `.dev.vars` and fill in the keys.

## Hosting

[Step-by-step setup of Cloudflare and Google](docs/DEPLOY.md). The database schema and demo data are in `migrations/`, API tests in `test/`; GitHub Actions runs the type check and the tests.

The demo companies and staff are made up. Use a test name and phone number. Before taking real customers, first resolve the limitations listed in [DEPLOY.md](docs/DEPLOY.md#concept-limitations).
