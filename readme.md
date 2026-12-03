# TaskNest

TaskNest is a collaboration app for students. You can post a task for others to
pick up, or create a workspace and invite teammates to work together.

[Open the live app](https://web.tasknest.tech/) · [API routes](backend/routes/routes.go) · [Deployment guide](DEPLOYMENT.md)

## Try it

Create an account, start a workspace, and add a task with milestones. Invite a
teammate by email or share a workspace join code. For a task posted in the
marketplace, you can assign a milestone and have the assignee submit it for review.

## Architecture

```mermaid
flowchart LR
    Browser["React + Vite"] -->|"HTTP API · session cookie"| API["Go + Gin"]
    API -->|"Queries and migrations"| DB["Supabase PostgreSQL"]
    API -->|"Validated file uploads"| Storage["Supabase Storage"]
```

The Go API owns authorization, database access, and upload validation. App data
lives in a dedicated PostgreSQL schema, with the browser calling the API for
application data. The backend checks database migrations and storage during
startup. This makes a misconfigured deployment fail at startup, while local
development needs a configured Supabase project before the API can run.

## Requirements

- Go 1.25 or newer.
- Node.js 20.19+ on the 20.x line, or 22.12+.
- A Supabase project with its database connection URL and a backend secret key.

## Configure Supabase

Create a Supabase project. From the repository root, copy the backend settings
template and fill in your project's values.

```sh
cp backend/.env.example backend/.env
```

Replace `JWT_SECRET` with a unique long random
secret (for example, generate one with `openssl rand -hex 32`).

```env
DATABASE_URL=postgresql://postgres.PROJECT_REF:YOUR_DATABASE_PASSWORD@YOUR_SESSION_POOLER_HOST:5432/postgres?sslmode=require
SUPABASE_SECRET_KEY=sb_secret_YOUR_BACKEND_SECRET_KEY
SUPABASE_URL=https://PROJECT_REF.supabase.co
JWT_SECRET=YOUR_UNIQUE_LONG_RANDOM_SECRET
```

1. In the project's **Connect** dialog, copy the PostgreSQL URI. For an IPv4
   backend use the **Session pooler** URI on port 5432; direct connections need
   IPv6 unless the project has the IPv4 add-on. Replace the database password
   and URI-encode special characters in it. Use the hostname shown by Supabase.
2. Under **Settings → API Keys**, copy a **secret** key (`sb_secret_...`). Keep
   it in the backend environment. A publishable key is not sufficient.
3. Set `SUPABASE_URL=https://PROJECT_REF.supabase.co` and choose a dedicated
   public asset bucket, such as `SUPABASE_STORAGE_BUCKET=tasknest-uploads`.

Never commit `.env` or put a secret key in a `VITE_*` variable. No frontend Supabase
client or publishable key is needed: all app data and uploads go through Go.

Reference: [database connections](https://supabase.com/docs/guides/database/connecting-to-postgres),
[API keys](https://supabase.com/docs/guides/getting-started/api-keys).

## Run the backend

From `backend`:

```sh
go mod download
go run main.go
```

The backend listens on port 8080 by default. Check it with
`curl -fsS http://localhost:8080/health` and expect `{"status":"ok"}`.

The backend checks the database migrations
and upload bucket before starting. Database failures stop startup instead of
leaving a partially initialized app. System environment variables take precedence
over `.env` values.

The first configured startup creates `tasknest-uploads` as a **public** bucket if
it is missing, allowing PNG, JPEG, GIF, WebP, AVIF, and PDF files up to 10 MB.
An existing private bucket is never automatically made public. Files receive
random names, and the backend detects their content rather than trusting the
client's extension. Existing profile/task upload API responses retain `{url}`.

Anyone with an uploaded file's URL can read it, matching the app's existing
permanent-link behavior. Use this bucket for public assets, not confidential
files. Restricted documents require a separate private bucket and authorization
flow. See [Supabase bucket access models](https://supabase.com/docs/guides/storage/buckets/fundamentals).

## Run the frontend

From `frontend`, run `npm ci` and create `.env`:

```env
VITE_API_URL=http://localhost:8080

# Optional Firebase Google sign-in configuration.
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Run `npm run dev` and open the displayed URL, normally `http://localhost:5173`.
Email/password login works without Firebase. Google sign-in additionally needs
`FIREBASE_SERVICE_ACCOUNT_JSON` configured on the backend.

## Optional integrations

Set `GROQ_API_KEY` to enable AI features such as milestone suggestions.
`GROQ_MODEL` defaults to `openai/gpt-oss-20b`.

## Accounts

- Signup creates an account immediately and directs the user to sign in.
- Password changes require the current password and a new password of 6–72 bytes.
- Account deletion requires the current password, or a fresh sign-in with the
  same Google account for Google profiles.
- Google sign-in does not silently merge with a password account using the same
  address. Use that account's existing login method.
- There are no verification codes, outbound email notifications, or email-based
  password recovery. Recovery would need a separate implementation.
- Email addresses remain account identifiers and targets for in-app invitations.

## Database layout and migrations

App tables live in the private **tasknest** schema. They are not exposed through
Supabase's default public Data API. The backend connects as the database owner,
sets its connection search path to `tasknest`, and performs authorization through
its existing routes. Do not add `tasknest` to exposed schemas or grant access to
`anon`/`authenticated` without implementing a corresponding authorization model.

`backend/config/migrations/*.sql` is embedded in the backend binary. Startup
applies pending files in one transaction, records their SHA-256 checksums in
`tasknest.schema_migrations`, and locks migration execution across replicas.
Add a new file for schema changes; do not edit an already applied migration.
The bootstrap accepts the original v1 checksum and can replay against its manually
pre-applied schema. Migration 002 rejects existing case-colliding email accounts;
resolve those identities manually before retrying startup.

A shared PostgreSQL sequence keeps IDs distinct across task types. Marketplace
and workspace milestones keep their existing `task_id` API but internally resolve
to proper foreign keys, including cascading cleanup on task deletion. Workspace
columns used by task creation and AI features are included in the initial schema.

The optional development seeder in `backend/tools/seeder` now targets `tasknest`.
Run it from that folder only after initializing the database; it adds demo data.

## Checks

Run from the repository root. Use a dedicated test database for the optional
PostgreSQL integration test.

```sh
cd backend
go test ./...
# Optional: run native PostgreSQL integration checks on an isolated test database.
TEST_DATABASE_URL='your-test-connection-uri' go test ./config -run TestPostgresMigrationAndSchemaIntegration -v
cd ../frontend
npm ci
npm run build
```

The rollback-only SQL smoke test is in
`backend/config/testdata/supabase_smoke.sql`. It checks both task types,
milestones, globally unique IDs, foreign keys, cascades, and private-schema access.
See [DEPLOYMENT.md](./DEPLOYMENT.md) for production settings.

Catalog seeds have internal `seed_key` values, so changing titles or labels does
not duplicate tasks on reruns. The first upgrade adopts legacy samples by their
original titles. If legacy titles were already edited, the script stops: map
those rows to the catalog keys in `backend/seeds/global_tasks.sql` before rerunning.
