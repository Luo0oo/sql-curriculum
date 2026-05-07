# Phase 0 - Setup notes

Completed 2026-05-07. ~2 hours. Tag: `phase-0-complete`.

## What's running

| Component | Version | Where |
|---|---|---|
| Postgres | 16.13 | Docker container `postgres-learning`, port 5432 |
| DuckDB CLI | 1.5.2 | `~/.local/bin/duckdb` (symlink) |
| Python | 3.12.3 | venv at `~/sql-curriculum/.venv` |
| dbt-core | 1.11.9 | inside venv |
| dbt-postgres | 1.10.0 | inside venv |
| GitHub CLI | apt-installed | for repo + auth |

## Connection identity

| Layer | Name | Notes |
|---|---|---|
| Postgres database | `learning` | Created by container env var `POSTGRES_DB` |
| dbt profile name | `learning_local` | In `~/.dbt/profiles.yml`, never shares a name with work |
| dbt dev schema | `dbt_luo` | Where `dbt run` materialises models |
| Postgres user | `luo` | Password `learning`, localhost-only |

Lock the mental model: profile name (dbt's side) and dbname (Postgres' side) are independent labels. Renaming the profile to `learning_local` does NOT rename the database.

## Daily activation ritual

Every new terminal session in this repo:

```bash
cd ~/sql-curriculum
source .venv/bin/activate
```

Prompt should show `(.venv)`. Without that, `dbt` commands will fail or hit the wrong Python.

## Verification commands

Future-you will want to confirm the stack still works after a WSL reboot or a long break:

```bash
# Container running?
docker ps | grep postgres-learning

# Postgres reachable?
docker exec -it postgres-learning psql -U luo -d learning -c "select version();"

# DuckDB on PATH?
duckdb --version

# dbt connecting?
cd ~/sql-curriculum/learning && dbt debug
```

If the container is stopped (e.g. after WSL restart): `docker start postgres-learning`. The `--restart unless-stopped` flag means it'll come back up on its own most of the time.

## Gotchas hit, with fixes

**1. `gh: command not found`** after the first `git push` attempt.
- Fix: `sudo apt install gh && gh auth login`
- Lesson: GitHub CLI is not bundled with git. Install once per machine.

**2. DuckDB installer placed binary correctly but PATH didn't pick it up.**
- Symptom: `duckdb --version` returned `command not found` even after the installer succeeded.
- Fix: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc`
- Lesson: Ubuntu's default `.profile` adds `~/.local/bin` to PATH only for login shells. WSL terminals are usually non-login shells that source `.bashrc` only. Adding the export to `.bashrc` covers both.

**3. Renamed `dbname` instead of profile name during the `learning_local` rename.**
- Symptom: `dbt debug` failed with `database "learning_local" does not exist`.
- Fix: In `~/.dbt/profiles.yml`, the top-level key is the profile name (rename to `learning_local`). The `dbname:` field inside is the actual Postgres database name (must stay `learning`). Same for `dbt_project.yml` - update `profile:` reference, not the database.
- Lesson: profile name and database name are different things even though dbt init defaults them to the same value.

## Repo layout

```
~/sql-curriculum/
├── .gitignore           # Python venv + dbt artefacts
├── .venv/               # gitignored
├── README.md
└── learning/            # dbt project
    ├── dbt_project.yml  # profile: learning_local
    ├── models/
    │   └── example/
    │       ├── hello.sql                    # the milestone model
    │       ├── my_first_dbt_model.sql       # boilerplate, ok to delete later
    │       └── my_second_dbt_model.sql      # boilerplate
    └── ...
```

`~/.dbt/profiles.yml` lives outside the repo. Never commit it (contains the password).

## Milestone artefact

Working stack reachable from VS Code, public repo with dbt skeleton.

Proof: `dbt run --select hello` materialised `dbt_luo.hello` in Postgres, queried back via `psql`. Tagged as `phase-0-complete`.

## Next phase entry conditions

Phase 1 starts with loading a real dataset. Default choice: Pagila (DVD rental schema, 16 tables). Decision deferred to the start of the Phase 1 session.
