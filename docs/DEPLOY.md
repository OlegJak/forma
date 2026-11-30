# Deploying FORMA: Cloudflare Workers + D1 + Google

Architecture: browser → Cloudflare Worker (API and Google sign-in) → Cloudflare D1 database. Cloudflare serves the HTML, CSS, JS and fonts as static assets from its own network. The server never sleeps: a Worker starts in milliseconds on every request, so there is no slow first load after idle time.

The free Workers plan is enough for a portfolio: 100,000 requests per day; D1 gives 5 GB and 5 million rows read per day. Current limits: [Workers](https://developers.cloudflare.com/workers/platform/pricing/), [D1](https://developers.cloudflare.com/d1/platform/pricing/).

## 1. Account and database

You need Node.js 22+ and a free Cloudflare account.

```sh
npm install
npx wrangler login
npx wrangler d1 create forma
```

`d1 create` prints a `database_id`. Let wrangler add it to `wrangler.jsonc` or paste it into the `d1_databases` block yourself. Then create the tables and demo companies:

```sh
npm run db:migrate
```

Migrations live in `migrations/`. A schema change is a new `0003_...sql` file; existing files are never edited.

## 2. Deploy

```sh
npm run deploy
```

Wrangler prints an address like `https://forma.<your-subdomain>.workers.dev`. The catalog, booking and the demo dashboard work right away.

Deploying from GitHub: Cloudflare Dashboard → Workers & Pages → forma → Settings → Build → connect the repository. Build command: `npm ci`; deploy command: `npx wrangler d1 migrations apply forma --remote && npx wrangler deploy`.

The `<your-subdomain>` part is the account's workers.dev subdomain: Workers & Pages → Account details → Subdomain. Changing it moves every Worker in the account to the new address, the old one stops working at once, and the new one can take a few minutes to start answering.

Custom domain: Worker → Settings → Domains & Routes → Add custom domain.

## 3. Google sign-in

In Google Cloud / Google Auth Platform, create an OAuth client of type Web application (Branding: name FORMA and a support email; Audience: External). Authorized redirect URIs:

```text
http://localhost:8787/login/oauth2/code/google
https://forma.<your-subdomain>.workers.dev/login/oauth2/code/google
```

Keep the keys only in Cloudflare secrets:

```sh
npx wrangler secret put GOOGLE_CLIENT_ID
npx wrangler secret put GOOGLE_CLIENT_SECRET
```

`BASE_URL` is not needed: the address is taken from the request. Set it (`npx wrangler secret put BASE_URL`, no trailing slash) only if the site is reachable on several domains and only one is registered with Google.

Only `openid profile email` are requested. While the app is in Testing mode, add your accounts to Test users.

## 4. Run locally

```sh
npm install
npm run dev        # http://localhost:8787, local copy of D1 in .wrangler/
npm test           # API tests in the real Workers runtime
npm run typecheck
```

To test Google sign-in locally, copy `.dev.vars.example` to `.dev.vars` and fill in the keys.

## 5. Checks after deployment

1. Open the public address and the `/demo` dashboard.
2. Sign in with Google and create a company at `/dashboard`.
3. Add a service and a staff member; set opening hours and working days.
4. Open `/studio/<slug>` in another browser, make a booking and find it in the owner dashboard.
5. Send two requests for overlapping times with the same staff member: only one succeeds.
6. Another company's account cannot see your bookings.

## How it is protected

- A session is a random token in an HttpOnly cookie; D1 stores only its SHA-256. Sessions last 7 days, and "Sign out" deletes the session on the server.
- CSRF: the token from `/api/session` is checked against the cookie on every POST/PUT/DELETE, and requests with a foreign `Origin` are rejected.
- Google OIDC: `state` and `nonce` live in a short-lived cookie; the ID token's `iss`, `aud`, `exp` and `nonce` are checked.
- Double booking is impossible: the overlap, active staff and service, and opening-hours checks run in the same SQL statement as the insert, and D1 executes it atomically.
- Rate limit: 30 booking attempts per 10 minutes per IP (`CF-Connecting-IP`), counters in D1.
- CSP, `X-Frame-Options` and `Referrer-Policy` headers for static assets (`public/_headers`) and the API.
- A daily cron removes expired sessions and old rate-limit counters.

## Concept limitations

- This is a working portfolio prototype, not a production service for real customers.
- No SMS/email, payments, external calendar sync, separate shifts or breaks, or linking specific services to specific staff. Every active staff member of a company is available for every service.
- All companies use the Europe/Tallinn time zone; durations and slots are multiples of 30 minutes, and bookings can be made up to 60 days ahead.
- Changing opening hours affects new slots; existing bookings stay in the schedule.
- Deleting a service or staff member archives it; booking history is kept.
- Only the company owner can cancel. A customer sees their bookings only if they were signed in when booking.
- No self-service account deletion, defined retention periods or process for deletion requests. These must be defined and reflected in a privacy policy before a real launch.
