# Local development

Everything runs on your machine with throwaway credentials. No real email or SMS is ever sent,
and no production data is ever used locally (SO-07): test data is synthetic.

## Prerequisites

- Node 24 LTS (`nvm use` reads `.nvmrc`)
- pnpm (version pinned in `package.json`): `npm install -g pnpm`
- Docker Desktop, running

## From a clean clone

```sh
git clone https://github.com/themechanicalguy/heach.git && cd heach
nvm use
pnpm install
pnpm dev:up
```

`pnpm dev:up` does four things:

1. **`.env`**: creates it from `.env.example` (git-ignored). If it already exists, existing
   values are never changed; keys it is missing are appended with their placeholder values.
2. **Ports**: if another program (another project's database or container, a dev server)
   already uses one of HEACH's ports, that service moves to the next free port. `.env` and the
   matching URL (`DATABASE_URL`, `REDIS_URL`, `S3_ENDPOINT`) are updated, and each move is
   printed. Ports held by HEACH's own running containers are not treated as clashes.
3. **Services**: starts PostgreSQL, Redis, the S3 store and Mailpit, waits until each reports
   healthy, and creates the local bucket if it does not exist.
4. **Apps**: builds the shared packages, then starts the three apps with hot reload on the
   ports in `.env`.

It finishes by printing the URL of everything it started. Moved ports stay in `.env` until you
change them back.

Stop the apps with `Ctrl+C`, then stop the services with `pnpm dev:down`. Your local data is
kept in Docker volumes between runs.

## What runs where

Default ports are below; `pnpm dev:up` prints the actual ones.

| What | URL | Notes |
| --- | --- | --- |
| Web (patients, providers) | http://localhost:3000 | |
| Admin | http://localhost:5173 | |
| API | http://localhost:3001 | OpenAPI docs at `/docs` |
| API readiness | http://localhost:3001/readyz | `200` when PostgreSQL and Redis answer, `503` otherwise |
| Mailpit inbox | http://localhost:8025 | Every email, and every SMS in local mode |
| PostgreSQL | `localhost:5433` | Credentials in `.env` |
| Redis | `localhost:6379` | Password in `.env` |
| S3 store (SeaweedFS) | http://localhost:8333 | Bucket `heach-local`, keys in `.env` |

All service ports listen on `127.0.0.1` only. Local connections do not use TLS; staging and
production require it (EN-01).

## Email and SMS

Nothing leaves your machine. Email goes to Mailpit over SMTP (`localhost:1025`). With
`SMS_PROVIDER=local`, the SMS adapter (Step 2) delivers each message to Mailpit as an email, so
OTPs and notifications can be read in the inbox.

## Commands

| Command | What it does |
| --- | --- |
| `pnpm dev:up` | Setup, start and wait for services, then start the apps |
| `pnpm services:up` | Same port checks, start the services only (no apps) |
| `pnpm dev:down` | Stop the services (data kept) |
| `pnpm services:reset` | Stop the services and **delete all local data** |
| `docker compose ps` | Service status and health |
| `docker compose logs -f postgres` | Follow one service's logs |

## Git hooks

`pnpm install` points git at `.githooks/` (no extra tools). They run on every commit and push:

| Hook | Checks |
| --- | --- |
| `pre-commit` | No `.env` files staged (only `.env.example`); no secrets in staged changes (gitleaks, findings redacted); Prettier and ESLint on staged files only; typecheck of the packages those files belong to and the packages that depend on them (TypeScript cannot check single files) |
| `commit-msg` | [Conventional Commits](https://www.conventionalcommits.org): `<type>(<scope>): <summary>`, for example `fix(api): close Redis on shutdown` |
| `pre-push` | Blocks pushing to `main`; push a branch and open a pull request |

The secret scan uses gitleaks if it is installed, otherwise its pinned Docker image (Docker must
be running). CI scans the whole history again, so a skipped hook does not skip the check.
`pnpm secrets:scan` runs the full-history scan locally. Before opening a pull request, run
`pnpm check`: the same lint, typecheck, unit tests and build that CI runs.

ESLint fails on hard-coded user-facing text in JSX (`<p>Hello</p>`, `alt="…"`); use `t(key)`
instead (I18N-02.1).

If a hook blocks you, fix the cause. `--no-verify` skips hooks; never use it to commit a secret.
If a secret was ever committed, treat it as leaked: rotate it, even after removing it.

## Troubleshooting

- **`set POSTGRES_USER in .env`** (or any `set … in .env`): your `.env` predates a new
  variable. Run `pnpm setup`; it appends the missing keys.
- **A port moved**: expected when another program holds it. To go back to the default, stop
  that program and set the `*_PORT` value and its URL in `.env` back by hand.
- **`port is already allocated` from plain `docker compose up`**: only `pnpm dev:up` and
  `pnpm services:up` check ports; use those.
- **`pnpm dev` without `dev:up`**: only the API reads `.env` itself. The web app gets neither
  the ports nor `APP_ENV` and `FEATURE_FLAGS`, so it runs as `production` with every flag off:
  pages behind the `accounts` flag (sign-in, setup, account, vault) return 404. Stop it and run
  `pnpm dev:up`.
- **`Cannot connect to the Docker daemon`**: start Docker Desktop.
- **`/readyz` returns 503**: run `docker compose ps`; the check marked `down` names the service.
- **Start completely fresh**: `pnpm services:reset`, then `pnpm dev:up`.

## Android apps

`apps/mobile` builds the patient and provider Android apps around the web app
([ADR 0016](adr/0016-android-apps-with-capacitor.md)). Nothing else in the repository needs these
tools, and `pnpm check` does not build the apps.

One-time setup on macOS (about 7 GB):

```sh
brew install openjdk@21
brew install --cask android-commandlinetools
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"
sdkmanager --licenses     # read and accept Google's SDK licences
sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0" "emulator" \
  "system-images;android-36;google_apis;arm64-v8a"
avdmanager create avd -n heach-phone -k "system-images;android-36;google_apis;arm64-v8a" -d pixel_6a
```

Put the three `export` lines in `~/.zshrc`. Gradle does not run on the newest JDK, so `JAVA_HOME`
must point at JDK 21 even if another Java is installed.

Run both apps against your local stack:

```sh
pnpm dev:up                                  # the web app on http://localhost:3000
emulator -avd heach-phone &                  # start the phone
pnpm --filter @heach/mobile android:reverse  # the phone's localhost is now your laptop's
pnpm --filter @heach/mobile android:install  # build and install HEACH and HEACH Provider
```

- Debug builds load `http://localhost:3000` unless `HEACH_SERVER_URL` is set
  (`HEACH_SERVER_URL=https://… pnpm --filter @heach/mobile apk`). If `pnpm dev:up` moved the web
  app to another port, set `WEB_PORT` for `android:reverse` and build with
  `HEACH_SERVER_URL=http://localhost:<port>`. Run `android:reverse` again each time the
  emulator restarts. `localhost` matters: sign-in cookies and the service worker
  need a secure context, and the emulator's own address for the laptop (`10.0.2.2`) is not one.
- A release build fails unless `HEACH_SERVER_URL` is an `https://` address (MA-02).
- `HEACH_ALLOW_NAVIGATION=host1,host2` lists partner hosts (identity, payments) whose pages may
  open inside the app; every other outside address opens in the phone's browser (MA-03).
  Leave it empty unless a partner cannot work in the browser: a page from a listed host can
  reach the app's bridge like a HEACH page can (it cannot open files; `FilesPlugin` refuses).
- Each app sends `HeachApp/patient` or `HeachApp/provider`, then `HeachShell/<version code>`, in its user agent; the web app uses
  it to keep each app to its own side (MA-08). To see that in a browser, set the same user agent.
- Screenshots of the apps are blocked on purpose (MA-04), including `adb` screen capture.
- **Walkthrough of both apps.** With the stack up (`pnpm dev:up`), the emulator running, both
  apps installed and the API built (`pnpm --filter @heach/api build`, for the admin CLI):
  `E2E_ANDROID=1 E2E_API=1 E2E_BASE_URL=http://localhost:3000 pnpm --filter @heach/web exec playwright test --project=android`.
  It drives the two apps against each other (book and pay, accept and complete, camera to
  Records, the provider application) and sets up `adb reverse` itself. It sends many codes from
  one machine: raise `OTP_SENDS_PER_DEVICE_PER_HOUR` and the address caps in `.env` first. The
  apps block the phone's screenshots, so the suite captures pages through the debug build's
  web view.
- `apk` and `android:install` run `sync` first: it writes the offline page from the i18n
  catalogues and copies it into the Android project.

## iPhone apps

The same two apps for iPhone ([ADR 0016](adr/0016-android-apps-with-capacitor.md)) need a Mac
with Xcode (about 12 GB) and an iOS simulator runtime (about 8 GB). One-time setup:

```sh
# Install Xcode from the App Store, open it once, then:
sudo xcode-select -s /Applications/Xcode.app
sudo xcodebuild -license accept
xcodebuild -downloadPlatform iOS            # the iPhone simulator
```

Run both apps against your local stack:

```sh
pnpm dev:up                                 # the web app on http://localhost:3000
open -a Simulator                           # start an iPhone simulator
pnpm --filter @heach/mobile ios:install     # build and install HEACH and HEACH Provider
```

- The simulator shares the Mac's network, so debug builds load `http://localhost:3000` with no
  forwarding. Set `HEACH_SERVER_URL` (and `HEACH_ALLOW_NAVIGATION`) in the environment to change
  that; `ios:install` passes them to the build. A release build fails unless `HEACH_SERVER_URL`
  is an `https://` address (MA-02).
- One Xcode target builds either app: `HEACH_AUDIENCE=provider` on the `xcodebuild` command line
  picks the provider app; opening `ios/App/App.xcodeproj` in Xcode builds the patient app.
- `ios:sync` writes the offline page, each app's icon and colour, and the camera permission text
  in Odia, English and Hindi (from the i18n catalogues), then copies them into the Xcode project.
  Run it before building in Xcode itself.
- Only HEACH's own pages reach the app's native features on iPhone (`BridgeGate`), even pages
  from hosts in `HEACH_ALLOW_NAVIGATION`.
- iOS cannot block screenshots; the apps cover their screens in the app switcher and while the
  screen is recorded (MA-04). Simulator screenshots therefore work.
- In Safari on the Mac, Develop > Simulator lists the debug apps' pages for the web inspector.

## Database TLS, roles and migrations (Step 2)

- PostgreSQL and Redis accept TLS only (EN-01.1). `pnpm setup` creates a local CA and server
  certificate in `.certs/` (git-ignored) and writes `DATA_TLS_CA_FILE` to `.env`. Existing
  `.env` files are upgraded to `rediss://` and the API database role.
- `pnpm dev:up` runs `db:bootstrap` (roles, schemas, audit log, as the superuser) and
  `db:migrate` (as `heach_migrator`). Run them alone with `pnpm --filter @heach/api db:bootstrap`
  and `db:migrate`; add a migration as `apps/api/migrations/NNNN_name.sql`.
- Every column needs `COMMENT ON COLUMN … IS 'class=<class>'`; Restricted columns use the
  `app.encrypted_field` type. `pnpm --filter @heach/api db:check-classes` checks this (DC-01).
- After pulling Step 2, run `pnpm services:reset` only if PostgreSQL fails to start with the new
  TLS entrypoint; it wipes local data.

## Logs, traces and metrics (Step 2, LM-01 to LM-05)

- The API logs JSON lines through `@heach/logger`: every line carries `correlationId` and, when
  tracing is on, `traceId`. Names, mobile numbers and Restricted fields are masked at every
  depth (LM-02.1, [FU-27](follow-up-register.md#closes-step-2), closed 28 October 2026).
- `pnpm dev:up` starts the OpenTelemetry Collector and Jaeger. Open http://localhost:16686 and
  search service `heach-api`, or tag `heach.correlation_id=<id>` from a response's
  `x-correlation-id` header, to see the request with its PostgreSQL and Redis spans.
- The Collector exposes request metrics in Prometheus format on http://localhost:8889/metrics.
- Unset `OTEL_EXPORTER_OTLP_ENDPOINT` to turn telemetry off. The dev host runs without it
  (ADR 0010): there, logs are the record.

## Web app shell and the sample note (Step 2)

- Pages live under `/or`, `/en` and `/hi`; `/` redirects by browser language, Odia by default
  (with `accounts` on: to the language choice on a first visit, then to the language last used).
- The sample note and test sign-in are off by default: they prove the Step 2 exit criteria and
  are not part of the product. To reach them, add `sample-patient-note` to `FEATURE_FLAGS` in
  `.env` (a `.env` made before 29 October 2026 still has it on; remove it there to hide
  `/notes`). Then open http://localhost:3000/or/sign-in, choose a synthetic patient, and write a
  note at `/or/notes`. The note is encrypted before it reaches PostgreSQL and every read is in
  `audit.entry`. CI, the dev host and the restore check keep the flag on for their own checks.
- `pnpm --filter @heach/web test:e2e` runs the browser suites on mobile, tablet and desktop.
  Add `E2E_API=1` to include the full sample-note flow (needs the API running).
- Visual baselines (`apps/web/e2e/__screenshots__`) are Linux renders. To update them after an
  intended change, run the suite in the Playwright container against your local server:
  `docker run --rm --network host -v "$PWD:$PWD" -w "$PWD/apps/web" -e E2E_BASE_URL=http://host.docker.internal:3100 mcr.microsoft.com/playwright:v1.63.0-noble node node_modules/@playwright/test/cli.js test -g "TS-07.1|UX-03.1" --update-snapshots=all`.
- `pnpm --filter @heach/web lighthouse` runs Lighthouse CI on the shell (mobile, at least 90).
- Front-end errors go to GlitchTip only when `NEXT_PUBLIC_GLITCHTIP_DSN` (web) or
  `VITE_GLITCHTIP_DSN` (admin console) is set at build time. Both apps strip personal data the
  same way (`@heach/logger/browser`).
- `docker compose --profile observability up -d` adds GlitchTip, Prometheus and Grafana (the
  LM-05.1 dashboard) locally; see [the runbook](runbooks/error-tracking.md).

## Sign-in, account setup and admin sign-in (Step 3, flag `accounts`)

Everything here is behind the `accounts` flag (local, test and dev only); `.env.example` turns it
on. The work records are [login and account setup](login-and-account-setup.md) and
[account flows for every role](account-flows-all-roles.md).

- **OTP sign-in.** Open http://localhost:3000 (first visit: choose a language), then sign in with
  any synthetic 10-digit number starting 6 to 9. With `SMS_PROVIDER=local` the API delivers each
  SMS to Mailpit (`MAILPIT_API_URL`, the inbox at the `MAILPIT_UI_PORT` port): the code is in the
  newest message to `91<number>@sms.heach.local`. Nothing leaves the machine.
- **Caps.** OTP sends are capped per number, device cookie and address (`OTP_*` in
  `.env.example`). Counters live in Redis for an hour; to reset them locally:
  `REDISCLI_AUTH="$(grep '^REDIS_PASSWORD=' .env | cut -d= -f2-)" docker compose exec -T -e REDISCLI_AUTH redis sh -c 'redis-cli --tls --cacert /tls/ca.crt --scan --pattern "otp-cap:*" | xargs -r redis-cli --tls --cacert /tls/ca.crt del'`
  (the password goes through the environment, never the command line), or wait an hour.
- **Admins.** Create one with the CLI; the password is read from standard input (never an
  argument): `printf '%s' "<synthetic password, 12+ chars>" | pnpm --filter @heach/api admin:create --email you@heach.invalid --role super_admin`
  (build the API first). Then open http://localhost:5173: the first sign-in shows a TOTP key
  to add to an authenticator app (manual entry). Roles: `super_admin`, `verifier`, `support`,
  `finance`. The CLI is for the first super admin; after that a super admin adds admins in the
  Admins section, which shows a temporary password once (it expires after 24 hours and is
  replaced at the first sign-in).
- **Staff (clinic front desk, sample collector).** Sign up a lab (or, with `doctor-and-clinic`
  in `FEATURE_FLAGS`, a dentist or dermatologist, who names the clinic first), open Account, then Your team, and invite another synthetic number.
  No SMS is sent for an invitation: sign in with the invited number and choose the invitation on
  the role step.
- **Roles deferred beyond the MVP.** Doctor, dentist, dermatologist and clinic front desk are out
  of scope for the MVP ([ADR 0015](adr/0015-defer-online-consultation-and-clinic-appointments.md)): not offered, and refused by the API, by default. To work on
  their retained code locally, add `doctor-and-clinic` to `FEATURE_FLAGS` in `.env` and restart
  the API and the web app. Never set it for staging or production (the flag refuses to turn on
  there). Accounts that took one of these roles while the flag was on keep it; with the flag off
  they sign in in another role, or with none, and the account page explains it.
- **Linked patients, data and number change.** A patient or representative opens Account, then
  People I book for. Export, the deletion request and number change ask for a fresh code; the
  codes for a new number arrive in Mailpit like any other.
- **Purge job.** `pnpm --filter @heach/api job:purge-expired` (after a build) deletes expired OTP
  challenges, dead sessions and closed memberships, and logs counts only. Not scheduled anywhere.
- **Browser tests with the API.** Build the web app with `FEATURE_FLAGS=accounts`
  and `API_ORIGIN`, start it with `next start`, start the API with the address caps raised (one
  test machine sends many codes), then
  `E2E_API=1 E2E_BASE_URL=http://localhost:3000 E2E_MAILPIT_URL=http://localhost:<MAILPIT_UI_PORT> pnpm --filter @heach/web exec playwright test e2e/sign-in-setup.spec.ts e2e/account-flows.spec.ts`
  and `E2E_API=1 pnpm --filter @heach/admin test:e2e` (admin preview proxies `/api` to `API_ORIGIN`).
- **Test sign-in** still works for the four Step 2 synthetic accounts only; an account made by
  OTP can never be reached through it.
