# Environment Preflight — Java + Spring

A tiny app on the **same stack** you'll use for the assessment — Java 21 + Spring Boot + Postgres
backend with Flyway migrations, React + TypeScript + Vite frontend, all orchestrated with Docker
Compose. It does nothing interesting on purpose: its only job is to confirm your machine can
**build and run the stack** *before* your timer starts, so you don't lose any of your window to
setup.

Run this ahead of time. If it comes up green, you're ready.

## Run it

```bash
docker compose up
```

First run pulls the base images, downloads the Maven dependencies, installs the frontend
packages, and builds the session-log extractor's image — that's the slow part, and running it
now means it's all cached when the real app (and the real export) arrives. The backend's
dependency set deliberately matches the assessment's, so your `~/.m2` comes out of this warm
rather than half-full. Subsequent runs are fast.

Then open:

- **Frontend:** <http://localhost:5173> — should show **✅ Stack is up** with `database: ok`.
- **API health:** <http://localhost:8080/api/v1/utils/health-check/> → `true`
- **API docs:** <http://localhost:8080/v3/api-docs>

Seeing the green check on the frontend means the whole chain works: the frontend built and
served, reached the backend through the same Vite proxy the real app uses, and the backend
migrated and queried Postgres.

Once the green check shows, the page also gives you your pre-flight key,
`WOVEN-PREFLIGHT-GREEN`, and a **Return to Woven to unlock your assessment** button, which opens
<https://scenarios.woventeams.com/preflight/passed?key=WOVEN-PREFLIGHT-GREEN>. If the link doesn't
unlock your assessment, paste the key into your Woven Getting Started page. The key and the
button only appear on a green check.

## Using podman

Podman works in place of Docker for this preflight and the session-log exports, with nothing
Docker-branded installed. Set it up once:

```sh
brew install podman podman-compose            # Linux: your package manager's podman and podman-compose
podman machine init --cpus 4 --memory 8192    # macOS/Windows; the 2 GB default is too small
podman machine start
```

Run `podman machine start` again after every reboot. Then run the preflight with
`podman-compose` in place of `docker compose`:

```sh
podman-compose up --build
```

Everything else above holds: the same URLs and green check, `API_PORT`, `FRONTEND_PORT` and
`DB_PORT` to move the ports, and `podman-compose down` to tear down. The session-log exports
below use Docker when its engine answers and podman otherwise.

## If it doesn't come up

- **Docker not running** — start Docker Desktop (or `podman machine start`) and retry.
- **Port already in use** (5173, 8080, 5432) — stop whatever's using it, or set `FRONTEND_PORT`,
  `API_PORT` or `DB_PORT`:

  ```bash
  API_PORT=8081 FRONTEND_PORT=5174 DB_PORT=5433 docker compose up
  ```

- **Slow first build** — expected. Maven resolving Spring Boot for the first time is the long
  pole; let it finish once.
- **The API restarts before the frontend is ready** — the frontend waits on the API's health
  check, which waits on Postgres, so bring the whole thing up together rather than starting
  services individually.

- **Windows: a script fails with `bad interpreter`, `$'\r': command not found`, or `no such file
  or directory`.** Your copy was cloned before we fixed line endings, and `git pull` doesn't
  rewrite files you already have. Delete the folder and clone again, or run this from the repo
  root (it discards any local changes):

  ```bash
  git rm -r --cached -q .
  git reset --hard
  ```

Tear down with `docker compose down` (add `-v` to also drop the database volume and the
dependency caches — which you probably don't want, since caching them is the point).

## What's inside

Almost nothing, deliberately.

- `backend/` — one Spring Boot app with a single `ping` table, one Flyway migration, and two
  endpoints: `health-check` (the API is answering) and `db-check` (it round-trips to Postgres).
  Hibernate is set to `validate`, so a schema that doesn't match the entity fails loudly here
  rather than in the assessment.
- `frontend/` — one page that calls `db-check` and renders the result.

The dependency lists are the interesting part, not the code: they mirror the assessment's so the
caches this primes are the ones you'll actually use.

## Session log extraction

Manual exports run in a container under Docker or podman; no host Python installation is
needed. The extractor image installs the pinned `session-log-extractors` v0.1.3 release.
Docker or podman must be running, and the first image build needs network access to install
the library; `docker compose up` above already warms that build for you.

For a manual export, invoke the Claude command or Codex/Copilot skill from this checkout's
root. They run `scripts/export_session_logs.sh`, which builds `scripts/Dockerfile`, mounts only
the relevant harness session data read-only, and writes exports into the checkout. The
extractors produce JSON only, with images inline; upload only the JSON files to Qualified.
Markdown exports and image-description steps are no longer used.

Manual exports are scoped to sessions belonging to the current repository. Use `--strict`
to restrict selection to sessions started in the checkout root. `--help` lists the
supported options, including `--output`, explicit session selection, and
`--tool-result-bytes`. The wrappers retain the repository's 4,096-byte result cap even
though the library default is larger.
