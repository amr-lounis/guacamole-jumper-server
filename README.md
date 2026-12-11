# JUMPER Guacamole

Apache Guacamole (browser-based remote desktop gateway) deployed with Docker Compose: RDP/SSH/VNC access over HTTPS behind Nginx, with a custom theme.

## Components

| Service | Image | Port / Role |
|---|---|---|
| `recordings-init` | `busybox:1.36` | One-shot: sets owner/permissions of `./recordings`, then exits |
| `guacd` | `guacamole/guacd:1.6.0` | Protocol proxy (internal 4822), writes session recordings |
| `postgres` | `postgres:16-alpine` | Database `guacamole_db` (initialized from `./init/initdb.sql`) |
| `guacamole` | `guacamole/guacamole:1.6.0` | Web app (internal 8080, `WEBAPP_CONTEXT=/`) |
| `nginx` | `nginx:1.27-alpine` | Gateway: 80 redirects to 443, proxies to guacamole |

Key files:

```
docker-compose.yml          # Service definitions
.env                        # Secrets (never committed — copy from .env.example)
nginx/conf/nginx.conf       # Proxy + WebSocket + TLS settings
nginx/ssl/                  # Certificate and key (never committed)
init/initdb.sql             # DB schema + default guacadmin user
extensions/guacamole-theme/ # Theme source | the .jar is what actually loads
recordings/                 # Session recordings (written by guacd)
saml/                       # Place metadata.xml here when enabling SAML
```

## Quick Start

```powershell
# 1) Secrets
Copy-Item .env.example .env
# Edit .env and set a strong POSTGRES_PASSWORD

# 2) TLS certificate (dev only — use a real CA cert in production)
mkdir -p ./nginx/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 `
  -keyout ./nginx/ssl/cert.key `
  -out ./nginx/ssl/cert.crt `
  -subj "/CN=192.168.100.10" `
  -addext "subjectAltName=IP:192.168.100.10"

# 3) Recordings dir: ownership/permissions are set at startup by the
#    one-shot `recordings-init` service, nothing to do by hand
mkdir -p ./recordings

# 4) Start
docker compose up -d
docker compose logs -f
```

Open `https://<server-ip>/` and log in:

```
Username: guacadmin
Password: guacadmin
```

> ⚠️ Change the password immediately under Settings → Users, and set a real `POSTGRES_PASSWORD` before any production use.

## Configuration

### Variables (`.env`)

| Variable | Description |
|---|---|
| `POSTGRES_PASSWORD` | Database password (required) |
| `SAML_ENTITY_ID` | Only needed when enabling SAML |
| `SAML_CALLBACK_URL` | Callback URL, e.g. `https://your-domain/` |

### Database Schema (`init/initdb.sql`)

`init/initdb.sql` is the official, unmodified Guacamole PostgreSQL schema for the image version in use (1.6.0): `001-create-schema.sql` (tables, types, indexes) followed by `002-create-admin-user.sql` (default `guacadmin` user). The `guacamole/guacamole` image ships a script that produces it, so regenerate it rather than editing it by hand, e.g. after changing the image tag:

```powershell
docker run --rm guacamole/guacamole:1.6.0 /opt/guacamole/bin/initdb.sh --postgresql > init/initdb.sql
```

- Run it from the project folder (the one with `docker-compose.yml`): the shell opens `init/initdb.sql` before Docker starts, so from anywhere else it fails with `init/initdb.sql: No such file or directory`.
- Run it in PowerShell 7 or bash, not Windows PowerShell 5.1: its `>` writes UTF-16, which Postgres cannot read.
- Keep the tag in the command equal to the `guacamole` image tag in `docker-compose.yml`.
- Postgres runs this file **only once**, when the database is empty (first start, or after deleting the `postgres_data` volume). It does nothing for an existing database.
- Upgrading an existing database to a newer Guacamole version needs the `upgrade-pre-<VERSION>.sql` scripts instead (in the image under `/opt/guacamole/extensions/guacamole-auth-jdbc/postgresql/schema/upgrade/`), run by hand. Take a backup first (see Backup).

### Enabling SAML

1. Place the IdP file at `./saml/metadata.xml`.
2. In `docker-compose.yml`, uncomment the `SAML_*` env vars and the commented `metadata.xml` volume line.
3. Run `docker compose up -d` and try the single sign-on button on the login page.

### Custom Theme

The source lives in `extensions/guacamole-theme/` (CSS/images/`JUMPER` translation). After any change, **rebuild the JAR** so that `guac-manifest.json` ends up at the archive root (not inside a folder):

```powershell
Set-Location extensions\guacamole-theme
jar -cf ../guacamole-theme.jar *
```

PowerShell alternative without the Java `jar` tool (keeps `/` separators Java expects):

```powershell
Add-Type -AssemblyName System.IO.Compression
$src = "extensions\guacamole-theme"
$dst = "extensions\guacamole-theme.jar"
Remove-Item $dst -Force -ErrorAction SilentlyContinue
$fs = [System.IO.File]::Open($dst, [System.IO.FileMode]::Create)
$zip = New-Object System.IO.Compression.ZipArchive($fs, [System.IO.Compression.ZipArchiveMode]::Create)
Get-ChildItem -LiteralPath $src -Recurse -File | ForEach-Object {
  $rel = $_.FullName.Substring((Get-Item $src).FullName.Length + 1) -replace '\\','/'
  $entry = $zip.CreateEntry($rel, [System.IO.Compression.CompressionLevel]::Optimal)
  $in = [System.IO.File]::OpenRead($_.FullName)
  $out = $entry.Open()
  $in.CopyTo($out); $out.Close(); $in.Close()
}
$zip.Dispose(); $fs.Close()
```

Then `docker compose restart guacamole`.

### Recordings

What gets recorded is configured **per connection** in the Guacamole UI (Recording path/name). In-browser playback is enabled by `RECORDING_ENABLED: "true"` in `docker-compose.yml`. Suggested values from the original setup:

```
Recording path: ${HISTORY_PATH}/${HISTORY_UUID}
Recording name: ${GUAC_DATE}-${GUAC_TIME}
Include key events: true
Automatically create recording path: true
```

![Screen Recording settings](readme/Screen%20Recording.png)

`guacd` writes to `./recordings`; `guacamole` reads from it for playback.

Permissions (matters on a Linux host; Docker Desktop for Windows ignores them):

- `guacd` runs as UID/GID 1000 and creates each recording folder `0750` and each file `0640`, readable by its group only.
- At every start the one-shot `recordings-init` service runs `chown 1000:1000` + `chmod 2750` on `./recordings` (top folder only), so `guacd` can write there even if Docker created it as root.
- `guacamole` joins group `1000` (`group_add` in `docker-compose.yml`), so it can read the recordings for playback.

If the image UIDs ever change, check them and update `1000` in both places in `docker-compose.yml`:

```bash
docker compose exec guacd id
docker compose exec guacamole id
```

Recordings made before this setup may have the wrong owner; fix them once on the host:

```bash
sudo chown -R 1000:1000 recordings
```

## Backup

The dump is written inside the container and then copied out. Do not redirect it with `>`: Windows PowerShell 5.1 would save it as UTF-16 and break the restore.

```powershell
docker compose exec postgres pg_dump -U guacamole_user --clean --if-exists -f /tmp/backup.sql guacamole_db
docker compose cp postgres:/tmp/backup.sql ./backup.sql

# Session recordings are plain files, not part of the database
Compress-Archive -Path .\recordings -DestinationPath .\recordings-backup.zip -Force
```

Restore (replaces the current database content):

```powershell
docker compose stop guacamole
docker compose cp ./backup.sql postgres:/tmp/backup.sql
docker compose exec postgres psql -U guacamole_user -d guacamole_db -v ON_ERROR_STOP=1 --single-transaction -f /tmp/backup.sql
docker compose start guacamole

Expand-Archive -Path .\recordings-backup.zip -DestinationPath . -Force
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `502` right after start | Normal — nginx is up before guacamole; wait a few seconds and refresh |
| `POSTGRES_PASSWORD must be set` | Missing `.env` — copy it from `.env.example` |
| Theme does not appear | JAR must contain `guac-manifest.json` at its root |
| Mount error for `saml/metadata.xml` | File missing while SAML is still disabled — keep the line commented |
| No recordings | Make sure Recording is configured per connection, and that `recordings-init` exited with code 0 (`docker compose ps -a recordings-init`) |
| Recording listed but playback fails | `guacamole` cannot read the files: check the GIDs (see Recordings → Permissions) and fix old files with `chown -R` |

## Security Notes

- Never commit `.env` or `nginx/ssl/*.key` (covered by `.gitignore`).
- The current certificate is self-signed for development only.
- Change the default `guacadmin` account and use strong passwords.
