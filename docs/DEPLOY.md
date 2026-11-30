# Deploying FORMA: Render + Supabase + Google

Architecture: browser → Java/Spring Boot on Render → PostgreSQL in Supabase. Sign-in is Google OpenID Connect via Spring Security. Supabase Auth is not used in this architecture.

## 1. Supabase

Create a free project. For the app, use a separate `forma` schema that is not included in the Data API's Exposed schemas. Do not put customer tables in the open `public` schema.

The migration for the private schema, without credentials, is in `deploy/supabase/001_private_schema.sql`. In the connected project RLS is enabled on all five tables: the `backend_only` policy allows access only to the server role `forma_app`. Company ownership is additionally checked in Java. The public roles `anon` and `authenticated` get no rights on the schema.

For a new deployment, create a separate user and schema in the SQL Editor (choose your own password and do not store it in Git):

```sql
CREATE ROLE forma_app LOGIN PASSWORD 'REPLACE_WITH_A_STRONG_UNIQUE_PASSWORD';
CREATE SCHEMA forma AUTHORIZATION forma_app;
GRANT USAGE ON SCHEMA forma TO forma_app;
```

In Connect → Session pooler, copy the host and port 5432. Connection:

```text
DATABASE_URL=jdbc:postgresql://POOLER_HOST:5432/postgres?sslmode=require&currentSchema=forma
DATABASE_USER=forma_app.PROJECT_REF
DATABASE_PASSWORD=<password above>
```

Take the host and project reference from your own project. For a first manual deployment, create the tables from the migration beforehand. In the already connected FORMA project, the server role only gets USAGE on the schema and SELECT/INSERT/UPDATE/DELETE on the tables, without owning the schema and without DDL rights. The app does not use the Supabase anon or service-role API keys, and the browser never receives the database password. Do not add `forma` to the API's exposed schemas. Company-owner rules are enforced by the Java server. For a real production setup, separate the migration user from the runtime role and add RLS as an extra layer of protection.

Documentation: [Supabase connections](https://supabase.com/docs/guides/database/connecting-to-postgres), [pooler](https://supabase.com/docs/guides/troubleshooting/supavisor-and-connection-terminology-explained-9pr_ZO).

## 2. Render

Connect the GitHub repository and create Web Service → Docker → Free, or a Blueprint from `render.yaml`. These are the project's existing configurations; the frontend is built together with the server. Enter secrets only in the Render Environment.

```text
SPRING_PROFILES_ACTIVE=prod
BASE_URL=https://YOUR-SERVICE.onrender.com
DATABASE_URL=<JDBC URL from step 1>
DATABASE_USER=<user from step 1>
DATABASE_PASSWORD=<password from step 1>
GOOGLE_CLIENT_ID=<from step 3>
GOOGLE_CLIENT_SECRET=<from step 3>
```

`BASE_URL` has no trailing slash. On Render you can leave it unset: the app uses `RENDER_EXTERNAL_URL`. Render sets PORT. Health check: `/api/companies`. The H2 database is for local use only: Render's file system is ephemeral. The production profile requires an external database; the tables must exist beforehand, because SQL initialization by the server is disabled in production.

If Google is not configured yet, leave both GOOGLE variables empty: the catalog, booking and the read-only demo dashboard work, and sign-in is clearly shown as unavailable.

Render's free plan stops inactive web services after 15 minutes; the first request after idle time can be slow. Check the current quotas before publishing: [Render Free](https://render.com/docs/free).

## 3. Google OAuth

In Google Cloud / Google Auth Platform, create a project and set up Branding (name FORMA, support email), Audience (External) and an OAuth client of type Web application. The owner completes the consent screen and accepts the Terms when creating the accounts.

Authorized redirect URIs:

```text
http://localhost:8080/login/oauth2/code/google
https://YOUR-SERVICE.onrender.com/login/oauth2/code/google
```

Put the Client ID and Client secret into server environment variables. Never publish the Client secret or put it into JS. Only `openid profile email` are requested; no access to Gmail, contacts or calendar is needed. While the app is in Google Testing mode, add your accounts to Test users; for public access, configure the audience and publishing according to Google's requirements.

[Google OpenID Connect docs](https://developers.google.com/identity/openid-connect/openid-connect), [Spring Security OAuth2](https://spring.io/guides/tutorials/spring-boot-oauth2/).

## 4. Checks after deployment

1. Open the public address and the `/demo` dashboard.
2. Sign in with Google and create a company at `/dashboard`.
3. Add at least one service and one staff member; set opening hours and working days.
4. Open `/studio/<slug>` in a separate browser, create a test booking and check it in the owner dashboard.
5. Send two requests for overlapping times with the same staff member: only one must succeed.
6. Another company's account must not have access to your bookings.
7. Restart the service: the booking must still be in Supabase. Having to sign in again after a restart is expected: HTTP sessions are kept in the memory of a single server.

## Concept limitations

- This is a working portfolio prototype, not a production service for real customers.
- No SMS/email, payments, external calendar sync, separate shifts or breaks, or linking specific services to specific staff. Every active staff member of a company is available for every service.
- All companies use the Europe/Tallinn time zone; durations and slots are multiples of 30 minutes, and bookings can be made up to 60 days ahead.
- Changing opening hours affects new slots; existing bookings stay in the schedule.
- Deleting a service or staff member archives it; booking history is kept.
- Only the company owner can cancel. A customer sees their bookings only if they were signed in when booking; guest bookings are not attached to an account automatically.
- Basic limit: 30 booking attempts per 10 minutes per connection address; behind a shared proxy the limit can be shared between users. Real traffic needs a limiter at a trusted edge or proxy and spam protection.
- Designed for a single Java replica: sessions are in memory and rate limits are local to the process. Scaling needs shared sessions and distributed limits.
- No self-service account deletion, defined retention periods, operator contacts or process for deletion requests. These must be defined and reflected in a privacy policy before a real launch.
- Tests cover the Google redirect/state/nonce and rejection of a forged callback. A full Google login needs real keys and a manual check on the published domain.
