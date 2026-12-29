# COMPOSEMGR.md — Master Spec for composemgr Compose Repos

This file is the master template for every repository in the `composemgr` GitHub
organization. It is copied verbatim into each repo as `AI.md` and is permanent —
never delete it, never rewrite its structure, only sync it from the master copy in
`claudemgr/docker/COMPOSEMGR.md`.

Placeholders: `{name}` = repository/stack name (e.g. `vaultwarden`) · `{service}` =
service key inside the stack (e.g. `app`, `db`) · `{port}` = the service's internal
container port · `{ext_port}` = the host-side published port · `{image}` = the
upstream (or `casjaysdevdocker/*`) image reference · `{Name}` = capitalized display
form of `{name}`.

# PART 0 — Repository Identity

- **GitHub org:** `composemgr` — one repository per compose stack, ~300 repos
- **Purpose:** ready-to-run `docker compose` stacks for self-hosted applications
- **Managed by:** the `composemgr` tool (`composemgr install {name}`); repos are also
  usable standalone with plain `docker compose up -d`
- **No generator tooling** — unlike `dockersrc`/`casjaysdevdocker` repos there is NO
  `gen-dockerfile`/`gen-script` involvement; every file is hand-maintained
- **No CI/CD** — no `.github/workflows/`, no `.gitea/workflows/`, no build pipelines;
  never create any workflow file in these repos
- **Historical CI/CD run cleanup:** if a repository still has provider run history from an earlier setup, after a successful run the AI may delete older completed failed runs and their logs for that same workflow and ref without asking. Retain failures until such a success; preserve running and successful runs, tags, releases and published artifacts. Use existing authenticated provider access only; never add credentials, secrets or permissions. This does not create CI/CD files or change artifact retention.
- **Images used:** upstream official images, or `casjaysdevdocker/{name}` images when
  a CasjaysDev app image exists for the application

## Repository Rename

**When the user says to rename the project or repository, or to move it to another organization, the AI changes everything in the files and on the remote, and never moves or renames the local directory.** Moving a directory out from under a running session or process breaks it, so only the user does that.

- **Change:** every reference the naming rules of this file say a rename changes, the remote repository's name or owner, the `origin` URL, and the repository description, website and topics
- **Record:** add an item to `TODO.AI.md` with the old and new organization and name, the current directory, the directory expected by the path pattern, and the `mv` command for the user
- **While the directory is still old:** the new names are current. Take them from `IDEA.md` and the `origin` URL, never from the directory name, and never change a new name back to match the directory
- **After the user moves it:** when the directory matches the recorded path, remove the item; the old names are history

## Repository Metadata

**The AI keeps the remote repository's description, website and topics true; the user never does this by hand. This is standing permission to edit these three fields without asking.**

| Field | Value |
|-------|-------|
| **Description** | One plain line saying what the project is and does, taken from what the stack runs (its README). A placeholder (`repo for …`, the bare name) or an empty value is always replaced |
| **Website** | The official site, else the published documentation site (ReadTheDocs, then Pages), else empty; never guessed or derived from the name |
| **Topics** | A few lowercase tags: language, project type and main features |

- **When:** after the first push, whenever the source of a value changes, and whenever a placeholder or stale value is noticed
- **How:** the provider's CLI or API (GitHub: `gh repo edit` with `--description`, `--homepage`, `--add-topic`; `glab` and `tea` or their APIs elsewhere)
- **Visibility:** the AI never changes it unless the user specifically says so ("make the repo public", or similar wording)
- **Never:** change the name (except on a rename the user asks for, "Repository Rename"), default branch or any other setting; edit a repository the user does not own (forks and external contributions); put private or secret information in a value
- A provider that cannot be reached or refuses is reported, and does not block the work

## The composemgr tool

`composemgr` (see `composemgr --help`) is the deployment layer around these repos:
`install` fetches a stack by name/URL, `up`/`down`/`restart`/`logs`/`ps` wrap compose,
`backup` snapshots project data, `network` manages the shared docker networks,
`nginx {host} {url}` generates the reverse-proxy config from the line-1 proxy comment,
and `repo pull|push|commit` handles git ops. Stacks it manages live under
`/srv/$USER/compose/{name}`, falling back to `~/.local/srv/compose/{name}` when
`/srv/$USER/compose` is not readable and writable (the script auto-migrates
legacy `/srv/$USER/composemgr` and `/var/lib/srv/$USER/composemgr` trees). Networks
listed in `COMPOSEMGR_NETWORKS` (comma-separated) are created silently before `up`
if missing. A per-repo `.composemgr` file can set `COMPOSEMGR_ENV_ENABLED` to gate
env-file generation for that stack.

Its env pipeline (`composemgr env` / `__update_env_file`) generates the runtime env
file: it sources the repo's `app.env`, `~/.config/secure/cloudflare.txt`, detects
`HOST_IP_4`/`HOST_IP_6` from the default-route interface, and on first run derives
`BASE_HOST_NAME` as `{name}.$BASE_DOMAIN_NAME`. The variables it exports are the
vocabulary in PART 3 — compose files consume them, never define their own names.

**Env precedence:** the composemgr-generated default env file is the preferred and
authoritative source of values — the full variable set lives in the composemgr
script itself (`__update_env_file`), which is the canonical list. The repo's
`app.env` exists only to overwrite the few selected vars a deployment needs to
change; it must never restate the whole set.

**Why every reference is `${VAR:-fallback}`:** composemgr exports the real values when
it runs the stack; the hardcoded safe fallbacks exist so the same compose file also
works WITHOUT composemgr — plain `docker compose up -d`, zero config. Never remove a
fallback, and never make a stack depend on composemgr being installed.

The compose template embedded in the script (`composemgr new`) is a starting
skeleton only — repos are aligned to THIS spec, not to the script's inline template;
where they differ (labels, ports), this spec wins.

# PART 1 — Non-Negotiable Rules

1. **One stack per repo** — a single `docker-compose.yaml` defining the whole stack
2. **Labels are optional and OFF by default** — new/regenerated compose files carry NO
   `labels:` block; label blocks are added only on explicit request ("add cloudflare",
   "add traefik") using the exact templates in PART 4
3. **Networks default to the minimal block** — one stack-private network named after the
   repo, `external: false` (PART 3); the `proxy`/`cloudflare` external networks are added
   only together with the matching label block
4. **Ports bind to `172.17.0.1`** — never `0.0.0.0`; the stack is fronted by a reverse
   proxy on the docker host (the nginx proxy address comment on line 1 records it)
5. **Published ports are random from `63000`–`64999`** — when creating a stack (or
   assigning a new port), pick a random port in that range and check this repo's
   `docker-compose.yaml` for duplicate published host ports. Do not scan sibling
   repositories or treat their port assignments as part of this project's spec.
   The line-1 proxy comment and README Access section must match. Existing repos
   keep their current ports — never renumber a deployed stack
6. **Hardcoded fallbacks are mandatory** — every env reference is `${VAR:-fallback}`
   so the stack runs without composemgr (PART 0); never remove a fallback
7. **No secrets in the repo** — every credential is `${VAR:-changeme_*}`; real values
   live in `app.env` (gitignored) and are exported by composemgr at run time
8. **`volumes/` is runtime state** — bind mounts live under `./volumes/`; the directory
   is never committed (gitignored), only referenced
9. **No CI/CD files, no Dockerfiles** — these repos deploy images, they never build them
10. **Standard env var vocabulary** (PART 3) — only use names composemgr exports; never
    invent new names for concepts that already have one
11. **Comments above, never inline** — and none inside pure data values
12. **Commit via `gitcommit --dir {abs_path} all` only** — never `git commit`/`git push`
13. **Research uncertain external facts** — internet access is available and must be
    used to check current authoritative documentation, project sites, standards/RFCs,
    release notes, security advisories/CVEs, and other sources needed to verify a
    technical fact; ask only if a project-specific behavior choice remains undefined.

## Project scope and path base

This specification governs only the repository that contains this `AI.md`.
For a Git checkout, `{project_dir}` is the Git top-level from
`git rev-parse --show-toplevel`; without Git metadata, it is the directory
containing `AI.md`. The compose file and project-owned source/configuration are
scoped to that repository. A path outside it, including a sibling repository or
a host bind-mount source such as `/etc/localtime`, is not subject to this
repository's layout or validation rules; its mismatch is not a defect here.
Do not inspect or change an outside path solely to make it agree. Declared
runtime bind mounts remain product configuration, not project source files.

## Path Checks

**Check the type, not just the name. This is the one place for the rules about what a path must be before it is used; other rules point here.**

| Expected | Test |
|----------|------|
| Directory, or a link to one | `test -d` |
| Regular file, or a link to one | `test -f` |
| Program to run | `test -f` and `test -x` |
| Socket, named pipe | `test -S`, `test -p` |
| Anything | `test -e` |
| Nothing | `! -e` and `! -L`: a broken link fails `-e` but still occupies the name |

- **Missing:** a directory or file that may be created is created, with its parent directories; anything required that cannot be created is an error naming the path
- **Wrong type:** an error that names the path, what was expected and what was found. It is never deleted, renamed or replaced to make it fit, with the one exception of "A file where a directory belongs"
- **Not expected:** where nothing should be there, something there is an error or is left alone, never overwritten
- **A check that fails for another reason** (permission denied, I/O error) is an error, not "missing"
- **Links** count as what they point to, except where another rule of this document says a link is not followed or not accepted; a link is never replaced by a real file or directory
- **Where another user or process could swap the path,** check what was actually opened (the handle), not only the name
- **Bind mounts:** the host path exists with the right type before the stack starts. Docker creates a missing source as a directory, so a file that is meant to be mounted must be created first

**A file where a directory belongs.** It is deleted and the directory created, and only when every one of these is true:

- the path is, or is inside, the stack's own project directory. Where it is does the deciding, not how it was named: a flag, variable or setting that points elsewhere never makes a file there deletable
- what is there is a regular file: not a link, not a socket, pipe or device
- the deletion is logged as a warning naming the path

In doubt, do not delete: report the wrong type. The reverse never applies: a directory where a file is expected is never deleted.

| Found where a directory is expected | Action |
|-------------------------------------|--------|
| A bind mount directory under the project directory that is a regular file | Delete it, create the directory, log it |
| A bind mount source outside the project directory, such as `/etc/localtime`, that | **Do not delete.** Error naming the path |
| A link, at the app's own path, that points to a file | **Do not delete.** The link was made on purpose: error |

# PART 2 — Standard Repository Tree

```
{name}/
├── docker-compose.yaml     # the stack — the only functional file
├── app.env.sample          # documented env template → copy to app.env
├── .gitattributes
├── .gitignore              # org-shared: ignores .env, app.env, default.env, compose.yml/.yaml, volumes/, rootfs/
├── LICENSE.md              # MIT
├── README.md               # PART 6 layout
└── AI.md                   # this spec (copied from claudemgr/docker/COMPOSEMGR.md)
```

Minimal repos (no configurable env) may omit `app.env.sample`. Nothing else belongs at
the root. `IDEA.md`, `CLAUDE.md`, `AGENTS.md`, `TODO.AI.md` are allowed project files
when needed. `AGENTS.md`, when present, is always a real-file copy of `CLAUDE.md`'s
exact content — never a symlink (not portable across all platforms/filesystems).

# PART 3 — docker-compose.yaml Canon

## File anatomy, in order

```yaml
# nginx proxy address - http://172.17.0.1:{ext_port}

name: {name}
x-logging: &default-logging
  driver: json-file
  options:
    max-size: '5m'
    max-file: '1'

services:
  {service}:
    image: {image}:latest
    container_name: {name}-{service}
    hostname: ${BASE_HOST_NAME:-$HOSTNAME}
    restart: always
    pull_policy: always
    logging: *default-logging
    environment:
      TZ: ${TZ:-America/New_York}
      CONTAINER_NAME: {name}-{service}
      HOSTNAME: ${BASE_HOST_NAME:-$HOSTNAME}
      # app-specific vars follow, using the standard vocabulary below
    ports:
      - '172.17.0.1:{ext_port}:{port}'
    volumes:
      - './volumes/data/{name}:/data'
    networks:
      - {name}

networks:
  {name}:
    name: {name}
    external: false
```

## Rules per section

- **Line 1** is always the proxy comment: `# nginx proxy address - http://172.17.0.1:{ext_port}`
  pointing at the primary web port of the stack
- **`name:`** equals the repo name
- **`x-logging`** anchor is defined once and applied to every service via
  `logging: *default-logging`
- **Every service** sets `container_name: {name}-{service}`, `restart: always`,
  `pull_policy: always`, `logging: *default-logging`, and `TZ` + `CONTAINER_NAME` env vars
- **Primary service key** is `app`; databases are `db` (container `{name}-db`); additional
  services take short descriptive keys
- **Volumes** are relative bind mounts: app data `./volumes/data/{name}`, database data
  `./volumes/data/db/{engine}/{name}` (e.g. `./volumes/data/db/postgres/gitea`)
- **Databases** get a `healthcheck` and the app depends on them with
  `condition: service_healthy`; db services join only the stack-private network and
  publish no ports
- **Multi-port stacks** publish each additional port on `172.17.0.1` too; non-HTTP
  listener exceptions (e.g. SSH `'2222:22'`) are allowed when the service genuinely
  needs LAN exposure
- **Shared env across services** — multi-service stacks may define additional
  `x-environment: &some-environment` anchors and apply them with YAML merge keys:
  `<<: *default-environment` or `<<: [*default-environment, *other-environment]`
  (real pattern from the icecast repo); service-specific vars follow the merge key
- **SELinux volume labels** — the `:z` suffix on bind mounts
  (`'./volumes/data/{name}:/data:z'`) is allowed and preserved where present
- **Read-only host mounts** — host media/config handed to a container gets `:ro`
  (e.g. `'/etc/localtime:/etc/localtime:ro'`)

## Standard env var vocabulary

The authoritative, always-current list is `__update_env_file` in the composemgr
script — when in doubt, read the script, not this table. The tables below are a
reference snapshot of the variables composemgr exports. Compose files may only
reference names from this vocabulary; app-native variable names
(`GITEA__server__DOMAIN`, `ADMIN_TOKEN`, …) are set from these via
`APP_NATIVE_VAR: ${STANDARD_VAR:-fallback}` in the `environment:` block.

### Core

| Variable | Meaning | Default pattern |
|----------|---------|-----------------|
| `TZ` | timezone | `America/New_York` |
| `BASE_HOST_NAME` | FQDN the app is served as | `$HOSTNAME` |
| `BASE_DOMAIN_NAME` | bare domain | `example.com` |
| `HOST_IP_4` / `HOST_IP_6` | docker host's LAN IPs (detected) | empty |
| `NGINX_PROXY_URL` | proxy URL from the line-1 comment | empty |
| `BASE_DIR_STORAGE` | host storage root | resolved compose dir (`/srv/$USER/compose`, or `~/.local/srv/compose` fallback) |
| `BASE_DIR_DATABASES` | host database root | `/srv/$USER/databases` |
| `SERVICE_USER` / `SERVICE_GROUP` | run-as user/group | empty |
| `TRUSTED_PROXIES` | reverse-proxy CIDR allowlist | RFC1918 + loopback list |
| `CLOUDFLARE_ZONE_NAME` | zone for cloudflare labels | empty |
| `CLOUDFLARE_EMAIL` / `CLOUDFLARE_API_KEY` / `CLOUDFLARE_TUNNEL_ID` | cloudflare credentials (from `~/.config/secure/cloudflare.txt`) | empty |
| `CLOUDFLARED_LABEL_PREFIX` / `CLOUDFLARED_NETWORK_NAME` | cloudflared companion settings | `cloudflared` |

### App identity, users & secrets

| Variable | Meaning | Default pattern |
|----------|---------|-----------------|
| `APP_ORG_NAME` | org/display name in UI and mails | `{name}` |
| `APP_RUN_AS` | in-container run-as user | empty |
| `APP_ADMIN_USER` / `APP_ADMIN_PASS` | initial admin account | `changeme_*` |
| `APP_ADMIN_HASH` | pre-hashed admin password (bcrypt/md5) | empty |
| `APP_USER_NAME` / `APP_USER_PASS` | initial regular account | `changeme_*` |
| `APP_SECRET_KEY` | primary secret/admin token | `changeme_secret_key_min_32_chars` |
| `APP_SECRET_TOKEN_16/32/64` | fixed-length secret tokens | `changeme_*` |
| `APP_JWT_TOKEN` / `APP_API_TOKEN` | JWT / API tokens | `changeme_*` |
| `APP_BASE64_TOKEN` | base64 token (defaults from `APP_JWT_TOKEN`) | `changeme_*` |
| `APP_TEMP_PASS` | temporary first-run password | `changeme_*` |
| `RPC_SECRET` / `ENCRYPTION_KEY` | app-specific secrets | `changeme_*` |
| `SECURE_SECRET` / `K256_PRIVATE_KEY` | crypto secrets | `changeme_*` |
| `BACKUPS_PW` | backup encryption password | `changeme_*` |

The script also exports niche sets not tabled here (`RFC2136_*` for DNS-01, and
more over time) — the script is always the complete list.

### Databases

| Variable | Meaning | Default pattern |
|----------|---------|-----------------|
| `DB_CREATE_DATABASE_NAME` | database name | `{name}` |
| `DB_USER_NAME` / `DB_USER_PASS` | database user/password | `{name}` / `changeme_db_password` |
| `DB_ADMIN_NAME` / `DB_ADMIN_PASS` | database superuser | `changeme_admin_password` |
| `POSTGRESQL_URL`, `MARIADB_URL`, `REDIS_URL`, `VALKEY_URL`, `MONGODB_URL`, `COUCHDB_URL`, `MSSQLDB_URL`, `SUPABASE_URL`, `COUCHBASE_URL`, `POCKETBASE_URL` | external shared-DB connection URLs | empty |

### Email

| Variable | Meaning | Default pattern |
|----------|---------|-----------------|
| `EMAIL_SERVER_HOST` | SMTP host | `172.17.0.1` |
| `EMAIL_SERVER_PORT` | SMTP port | `587` |
| `EMAIL_SERVER_TIMEOUT` | SMTP timeout | empty |
| `EMAIL_SERVER_LOGIN_NAME` / `EMAIL_SERVER_LOGIN_PASS` | SMTP credentials | empty |
| `EMAIL_SERVER_MAIL_FROM` | From address | `noreply@example.com` |
| `EMAIL_SERVER_FROM_ORG` | From display name | `$APP_ORG_NAME` |
| `EMAIL_SERVER_USE_TLS` / `EMAIL_SERVER_USE_SSL` | SMTP encryption toggles | `true` / `false` |

Every reference uses the `${VAR:-default}` form so the stack works with zero config
(rule 6).

## Getting values into containers

Two mechanisms, in order of preference:

1. **Inline mapping (preferred)** — wherever the image accepts a specific env var,
   map the standard vocabulary onto it in the `environment:` block:

   ```yaml
       environment:
         ADMIN_TOKEN: ${APP_SECRET_KEY:-changeme_secret_key_min_32_chars}
         GITEA__database__PASSWD: ${DB_USER_PASS:-changeme_db_password}
   ```

2. **env_file loading (fallback)** — when the image reads its own native variable
   names directly (or there are too many to sensibly map one-by-one), set the
   image-specific vars in `app.env` and hand the env files straight to the
   container via an anchor (pattern from the icecast repo):

   ```yaml
   x-env-file: &env_file
     - path: .env
       required: false
     - path: app.env
       required: false
   ```

   applied per service with `env_file: *env_file`. `.env` is the
   composemgr-generated defaults file; `app.env` carries the deployment's
   overrides. **`required: false` is mandatory** — the bare list form
   (`- .env`) makes compose error out when the files don't exist, breaking the
   zero-config guarantee (rule 6, verified: `docker compose config` fails);
   legacy repos using the bare form get corrected on touch.

Both mechanisms may coexist on one service — compose gives `environment:` entries
precedence over `env_file`, so mapped standard vars stay authoritative.

# PART 4 — Optional Label Blocks (add on request only)

By default a compose file has **no `labels:` block** and only the minimal network set.
When the user asks to "add {tool}" or "add label {tool}" (e.g. "add traefik",
"add label watchtower"), add the exact block below to the requested service and
extend `networks` only where the block says so. Never add any of these unprompted,
and never invent label variants.

Supported tools: `cloudflare`, `traefik`, `caddy`, `watchtower`, `diun`,
`autoheal`, `homepage`, `dozzle`. Only cloudflare/traefik/caddy touch networking
(the proxy container must reach the service); the rest are pure label add-ons —
no network changes. The external networks these blocks reference can be
pre-created automatically by listing them in `COMPOSEMGR_NETWORKS`
(comma-separated) — composemgr creates any missing ones before `up`. The host nginx proxy is NOT label-driven — it stays on the
`172.17.0.1:{ext_port}` published port regardless of labels.

## "add cloudflare"

Service labels:

```yaml
    labels:
      - 'cloudflare.enable=true'
      - 'cloudflare.service=http://{name}-{service}:{port}'
      - 'cloudflare.hostname={name}.${CLOUDFLARE_ZONE_NAME:-}'
```

Service networks gain `cloudflare`; top-level `networks:` gains:

```yaml
  cloudflare:
    external: true
```

## "add traefik"

Service labels:

```yaml
    labels:
      - 'traefik.enable=true'
      - 'traefik.docker.network=proxy'
      - 'traefik.http.routers.{name}-{service}.entrypoints=http'
      - 'traefik.http.routers.{name}-{service}-secure.tls=true'
      - 'traefik.http.routers.{name}-{service}.rule=Host(`${BASE_HOST_NAME:-$HOSTNAME}`)'
      - 'traefik.http.middlewares.{name}-{service}-https-redirect.redirectscheme.scheme=https'
      - 'traefik.http.routers.{name}-{service}.middlewares={name}-{service}-https-redirect'
      - 'traefik.http.routers.{name}-{service}-secure.entrypoints=https'
      - 'traefik.http.routers.{name}-{service}-secure.rule=Host(`${BASE_HOST_NAME:-$HOSTNAME}`)'
      - 'traefik.http.routers.{name}-{service}-secure.tls.certresolver=cloudflare'
      - 'traefik.http.routers.{name}-{service}-secure.service={name}-{service}'
      - 'traefik.http.services.{name}-{service}.loadbalancer.server.port={port}'
```

Service networks gain `proxy`; top-level `networks:` gains:

```yaml
  proxy:
    external: true
```

## "add caddy" (caddy-docker-proxy)

Service labels:

```yaml
    labels:
      - 'caddy=${BASE_HOST_NAME:-$HOSTNAME}'
      - 'caddy.reverse_proxy={{upstreams {port}}}'
```

Service networks gain `caddy`; top-level `networks:` gains:

```yaml
  caddy:
    external: true
```

## "add watchtower"

Opt-in auto-update of the running container (complements `pull_policy: always`,
which only refreshes on recreate). No network changes.

```yaml
    labels:
      - 'com.centurylinklabs.watchtower.enable=true'
```

## "add diun"

Image-update notifications without auto-updating. No network changes.

```yaml
    labels:
      - 'diun.enable=true'
```

## "add autoheal"

Restarts the container when its healthcheck reports unhealthy — the service MUST
define a `healthcheck:` (add one per PART 3 canon if missing). No network changes.

```yaml
    labels:
      - 'autoheal=true'
```

## "add homepage"

Dashboard entry for the homepage app. `href` uses the public hostname (nginx runs
on the host — never point at an nginx container). No network changes.

```yaml
    labels:
      - 'homepage.group=Apps'
      - 'homepage.name={Name}'
      - 'homepage.icon={name}'
      - 'homepage.href=https://${BASE_HOST_NAME:-$HOSTNAME}'
      - 'homepage.description={Name}'
```

## "add dozzle"

Log-viewer grouping — apply to EVERY service in the stack so the whole stack
groups together. No network changes.

```yaml
    labels:
      - 'dev.dozzle.group={name}'
```

## Combined ("add cloudflare and traefik")

Merge both label lists under one `labels:` block (traefik+cloudflare enable lines first,
matching existing repos), add both external networks. The same merge rule applies to any
combination of supported tools: one `labels:` block per service, proxy-tool labels
(cloudflare/traefik/caddy) first, then the rest in the order requested. `{port}` in every
label is the service's **internal** container port, never the published one.

**Host rule syntax:** traefik matcher values take backticks —
``Host(`${BASE_HOST_NAME:-$HOSTNAME}`)``. Existing repos carry a legacy
`Host($(...))` form; when touching a repo that has labels, correct its Host rules
to the backtick form as part of the alignment.

# PART 5 — app.env.sample Canon

`app.env.sample` is the documented template for the deployment's override file:
the user copies it to `app.env` and changes the values for their setup. That
`app.env` then feeds the stack two ways — composemgr sources it when generating
the runtime env, and services that use the env_file mechanism (PART 3) load it
directly.

```sh
# {Name} environment configuration
# Copy to app.env and customize before starting

# Timezone
TZ=America/New_York

# Hostname
BASE_HOST_NAME={name}.example.com
```

- Header comment names the app and states the copy-to-`app.env` instruction
- Grouped by concern with a comment above each group (Timezone, Hostname, Secrets,
  Database, Email / SMTP, …)
- **Selected overrides only** — `app.env` overwrites the few vars a deployment
  actually needs to change; the full set comes from the composemgr-generated
  default env file (PART 0 precedence). Never dump the whole vocabulary into the
  sample
- Only variables the compose file actually references — keep it in sync; a var in the
  sample that no service consumes is a bug
- Values are safe placeholders — either the compose file's fallback or an obvious
  example value (`{name}.example.com`); never a real secret

# PART 6 — README.md Canon

Section order (emoji headers, matching existing repos):

1. `## 👋 Welcome to {name} 🚀` — one-line upstream description
2. `## 📋 Description`
3. `## 🚀 Services` — bullet list `- **{service}**: {image}:{tag}`
4. `## 📦 Installation` — three options, in this order:
   - Quick Install: `curl -q -LSsf "https://raw.githubusercontent.com/composemgr/{name}/main/docker-compose.yaml" -o compose.yml`
   - Git Clone: `git clone "https://github.com/composemgr/{name}" ~/.local/srv/compose/{name}` + `docker compose up -d`
   - Using composemgr: `composemgr install {name}`
5. `## 🔧 Configuration` — key env vars in a `shell` fence + pointer to the compose file
6. `## 🌐 Access` — `- **Web Interface**: http://172.17.0.1:{ext_port}`
7. `## 📂 Volumes` — each bind mount with a short purpose
8. `## 🔐 Security` — standard hardening bullets
9. `## 🔍 Logging` — `docker compose logs -f {service}`
10. `## 🛠️ Management` — start/stop/pull-update/logs/restart command block
11. `## 📋 Requirements` — Docker Engine 20.10+, Compose V2+
12. `## 🤝 Author` — casjay + composemgr footer links

Facts (ports, services, volumes, env vars) must match `docker-compose.yaml` exactly —
the compose file is the source of truth. Repos with deliberately richer hand-crafted
READMEs keep their structure; update facts only.

# PART 7 — Verification & Commit

Every unit of work must pass all applicable local verification gates before commit, regardless of task type or files changed. Fix failures and rerun the affected gates until they pass; CI being absent or filtered never waives local verification.
A project built from this template is incomplete until every applicable requirement in this AI.md is implemented, every specified test and validation gate passes, and every applicable final checklist item is complete. A failed test or gate blocks commit. Never delete, skip, weaken, or bypass a test or gate just to make it pass; fix the implementation or a demonstrated defect in the test/spec while preserving the intended coverage. Commit only after all required checks and checklist items pass.


Before every commit:

1. `docker compose -f docker-compose.yaml config -q` — must exit 0 run in a state
   with NO `.env`/`app.env` present, proving the zero-config guarantee (this is
   what catches env_file entries missing `required: false`)
2. README facts diffed against the compose file (ports, images, volumes, env vars)
3. `app.env.sample` vars all consumed by the compose file, and vice versa for any
   var without a safe inline default
4. If labels were requested: label `{port}` values equal the container port, Host
   rules use the backtick form, and the matching external networks exist at both
   service and top level
5. Any newly assigned published port is inside `63000`–`64999` and collides with no
   other composemgr repo (rule 5); line-1 comment and README Access match it
6. Write `.git/COMMIT_MESS` (a subject that names the actual change, never a status line such as "all todo items completed"), re-read it against the diff, then
   `gitcommit --dir {abs_path} all`

## Project Memory (.claude/memory/)

Durable, repo-specific knowledge discovered during work on this compose repo — a
platform quirk, a port-collision history, a decision on why something deviates from
the generated default — belongs in `.claude/memory/`, not only in a commit message or
chat. Committed to the repo, not gitignored. One markdown file per topic, YAML
frontmatter (`name`, `description`, `type: project`), indexed by
`.claude/memory/MEMORY.md`, read on demand. Same credential-masking rule as everywhere
else — never store secrets. `~/.claude/**` (global) stays read-only, deployed only via
`claudemgr/config`'s `install.sh`; `.claude/memory/` here is read/write in this repo
directly.

# PART 8 — Examples (from real repos)

Ports shown are the repos' existing (pre-range) assignments — existing stacks keep
their ports (rule 5); a NEW stack would draw a random port from `63000`–`64999`.

## Single-service stack (vaultwarden, default form — no labels)

```yaml
# nginx proxy address - http://172.17.0.1:59090

name: vaultwarden
x-logging: &default-logging
  driver: json-file
  options:
    max-size: '5m'
    max-file: '1'

services:
  app:
    image: vaultwarden/server:latest
    container_name: vaultwarden-app
    hostname: ${BASE_HOST_NAME:-$HOSTNAME}
    restart: always
    pull_policy: always
    logging: *default-logging
    environment:
      TZ: ${TZ:-America/New_York}
      CONTAINER_NAME: vaultwarden-app
      HOSTNAME: ${BASE_HOST_NAME:-$HOSTNAME}
      DOMAIN: https://${BASE_HOST_NAME:-$HOSTNAME}
      ADMIN_TOKEN: ${APP_SECRET_KEY:-changeme_secret_key_min_32_chars}
      SMTP_HOST: ${EMAIL_SERVER_HOST:-172.17.0.1}
      SMTP_PORT: ${EMAIL_SERVER_PORT:-587}
      SMTP_FROM: ${EMAIL_SERVER_MAIL_FROM:-no-reply@${BASE_HOST_NAME:-$HOSTNAME}}
      SMTP_FROM_NAME: ${APP_ORG_NAME:-vaultwarden}
      SIGNUPS_ALLOWED: true
      INVITATIONS_ALLOWED: true
    ports:
      - '172.17.0.1:59090:80'
    volumes:
      - './volumes/data/vaultwarden:/data'
    networks:
      - vaultwarden

networks:
  vaultwarden:
    name: vaultwarden
    external: false
```

## App + database stack (gitea, default form — no labels)

Shows: db service naming, healthcheck + `depends_on`, per-engine volume path, db on the
private network only, double-underscore config injection, extra non-HTTP port.

```yaml
# nginx proxy address - http://172.17.0.1:3001

name: gitea
x-logging: &default-logging
  driver: json-file
  options:
    max-size: '5m'
    max-file: '1'

services:
  app:
    image: gitea/gitea:latest
    container_name: gitea-app
    hostname: ${BASE_HOST_NAME:-$HOSTNAME}
    restart: always
    pull_policy: always
    logging: *default-logging
    environment:
      TZ: ${TZ:-America/New_York}
      CONTAINER_NAME: gitea-app
      HOSTNAME: ${BASE_HOST_NAME:-$HOSTNAME}
      GITEA__DEFAULT__APP_NAME: ${APP_ORG_NAME:-Gitea}
      GITEA__server__DOMAIN: ${BASE_HOST_NAME:-$HOSTNAME}
      GITEA__server__ROOT_URL: http://${BASE_HOST_NAME:-$HOSTNAME}:3001
      GITEA__server__HTTP_PORT: 3000
      GITEA__server__SSH_PORT: 2222
      GITEA__database__DB_TYPE: postgres
      GITEA__database__HOST: gitea-db:5432
      GITEA__database__NAME: ${DB_CREATE_DATABASE_NAME:-gitea}
      GITEA__database__USER: ${DB_USER_NAME:-gitea}
      GITEA__database__PASSWD: ${DB_USER_PASS:-changeme_db_password}
      GITEA__security__SECRET_KEY: ${APP_SECRET_KEY:-changeme_secret_key_min_32_chars}
    ports:
      - '172.17.0.1:3001:3000'
      - '2222:22'
    volumes:
      - './volumes/data/gitea:/data'
      - '/etc/timezone:/etc/timezone:ro'
      - '/etc/localtime:/etc/localtime:ro'
    depends_on:
      gitea-db:
        condition: service_healthy
    networks:
      - gitea

  gitea-db:
    image: postgres:latest
    container_name: gitea-db
    restart: always
    pull_policy: always
    logging: *default-logging
    environment:
      TZ: ${TZ:-America/New_York}
      CONTAINER_NAME: gitea-db
      POSTGRES_DB: ${DB_CREATE_DATABASE_NAME:-gitea}
      POSTGRES_USER: ${DB_USER_NAME:-gitea}
      POSTGRES_PASSWORD: ${DB_USER_PASS:-changeme_db_password}
    volumes:
      - './volumes/data/db/postgres/gitea:/var/lib/postgresql/data'
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U ${DB_USER_NAME:-gitea} -d ${DB_CREATE_DATABASE_NAME:-gitea}']
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - gitea

networks:
  gitea:
    name: gitea
    external: false
```

## CasjaysDev app image stack (rustfs — `casjaysdevdocker/*` image, multi-port)

Shows: a stack deploying a CasjaysDev app image instead of an upstream one, two
published ports, `:z` SELinux volume labels, `/data` + `/config` volume pair
(the casjaysdevdocker image convention).

```yaml
# nginx proxy address - http://172.17.0.1:53090

name: rustfs
x-logging: &default-logging
  driver: json-file
  options:
    max-size: '5m'
    max-file: '1'

services:
  app:
    image: casjaysdevdocker/rustfs:latest
    container_name: rustfs-app
    hostname: ${BASE_HOST_NAME:-$HOSTNAME}
    restart: always
    pull_policy: always
    logging: *default-logging
    environment:
      TZ: ${TZ:-America/New_York}
      CONTAINER_NAME: rustfs-app
      HOSTNAME: ${BASE_HOST_NAME:-$HOSTNAME}
      RUSTFS_REGION: us-east-1
      RUSTFS_ROOT_USER: ${APP_ADMIN_USER:-administrator}
      RUSTFS_ROOT_PASSWORD: ${APP_ADMIN_PASS:-changeme_admin_password}
      RUSTFS_ACCESS_KEY: ${APP_ADMIN_USER:-administrator}
      RUSTFS_SECRET_KEY: ${APP_ADMIN_PASS:-changeme_admin_password}
      RUSTFS_BROWSER_REDIRECT_URL: https://console.${BASE_DOMAIN_NAME:-example.com}
    ports:
      - '172.17.0.1:53090:9000'
      - '172.17.0.1:53091:9001'
    volumes:
      - './volumes/data/rustfs:/data:z'
      - './volumes/config/rustfs:/config:z'
    networks:
      - rustfs

networks:
  rustfs:
    name: rustfs
    external: false
```

## env_file + shared-anchor stack (icecast — multi-service, no database)

Shows: the env_file mechanism with `required: false`, shared `x-environment`
anchors merged with `<<:`, a TCP healthcheck with `start_period`, read-only host
media mounts, and non-db services gated on `service_healthy`. (A third stream
service identical to `music` is omitted for brevity.)

```yaml
# nginx proxy address - http://172.17.0.1:61025

name: icecast
x-logging: &default-logging
  driver: json-file
  options:
    max-size: '5m'
    max-file: '1'

x-env-file: &env_file
  - path: .env
    required: false
  - path: app.env
    required: false

x-environment: &default-environment
  TZ: ${TZ:-America/New_York}
  STREAM_PORT: 8000
  STREAM_HOST: server
  STREAM_PROTOCOL: http
  ICECAST_HOSTNAME: ${BASE_HOST_NAME:-localhost}
  STREAM_PASSWORD: ${APP_SECRET_KEY:-changeme_stream_password}
  ICECAST_SOURCE_PASSWORD: ${APP_SECRET_KEY:-changeme_stream_password}

x-ices0: &ices-environment
  STREAM_BITRATE: 320
  STREAM_PLAYLIST_TYPE: builtin
  STREAM_MEDIA_FOLDER: /media
  STREAM_CONFIG: /ices/ices.conf
  STREAM_PLAYLIST: /ices/playlist.txt

services:
  server:
    image: libretime/icecast:latest
    container_name: icecast-server
    hostname: ${BASE_HOST_NAME:-$HOSTNAME}
    restart: always
    pull_policy: always
    logging: *default-logging
    env_file: *env_file
    environment:
      <<: *default-environment
      ICECAST_ADMIN_USERNAME: ${APP_ADMIN_USER:-admin}
      ICECAST_ADMIN_PASSWORD: ${APP_ADMIN_PASS:-changeme_admin_password}
      CONTAINER_NAME: icecast-server
      HOSTNAME: ${BASE_HOST_NAME:-$HOSTNAME}
    ports:
      - '172.17.0.1:61025:8000'
    healthcheck:
      test: timeout 10s bash -c ':> /dev/tcp/127.0.0.1/8000' || exit 1
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 90s
    networks:
      - icecast

  music:
    image: ghcr.io/binmgr/ices0:latest
    container_name: icecast-music
    hostname: music
    restart: always
    pull_policy: always
    logging: *default-logging
    env_file: *env_file
    environment:
      <<: [*default-environment, *ices-environment]
      STREAM_MOUNTPOINT: /music
      STREAM_NAME: Music
      STREAM_DESCRIPTION: ${APP_ORG_NAME:-MyOrg} Music
      CONTAINER_NAME: icecast-music
    volumes:
      - '/mnt/Music/Mp3:/media:ro'
    depends_on:
      server:
        condition: service_healthy
    networks:
      - icecast

networks:
  icecast:
    name: icecast
    external: false
```

## Label add-on applied ("add cloudflare and traefik" on vaultwarden `app`)

Only the delta against the default single-service example — the `app` service gains:

```yaml
    networks:
      - vaultwarden
      - proxy
      - cloudflare
    labels:
      - 'traefik.enable=true'
      - 'cloudflare.enable=true'
      - 'traefik.docker.network=proxy'
      - 'cloudflare.service=http://vaultwarden-app:80'
      - 'cloudflare.hostname=vaultwarden.${CLOUDFLARE_ZONE_NAME:-}'
      - 'traefik.http.routers.vaultwarden-app.entrypoints=http'
      - 'traefik.http.routers.vaultwarden-app-secure.tls=true'
      - 'traefik.http.routers.vaultwarden-app.rule=Host(`${BASE_HOST_NAME:-$HOSTNAME}`)'
      - 'traefik.http.middlewares.vaultwarden-app-https-redirect.redirectscheme.scheme=https'
      - 'traefik.http.routers.vaultwarden-app.middlewares=vaultwarden-app-https-redirect'
      - 'traefik.http.routers.vaultwarden-app-secure.entrypoints=https'
      - 'traefik.http.routers.vaultwarden-app-secure.rule=Host(`${BASE_HOST_NAME:-$HOSTNAME}`)'
      - 'traefik.http.routers.vaultwarden-app-secure.tls.certresolver=cloudflare'
      - 'traefik.http.routers.vaultwarden-app-secure.service=vaultwarden-app'
      - 'traefik.http.services.vaultwarden-app.loadbalancer.server.port=80'
```

And top-level `networks:` becomes:

```yaml
networks:
  vaultwarden:
    name: vaultwarden
    external: false
  proxy:
    external: true
  cloudflare:
    external: true
```
