<div align="center">

# DaVinci Resolve Project Server — Docker



<br/>

[![DaVinci Resolve](https://img.shields.io/badge/DaVinci%20Resolve%2018–21-233A51?logo=blackmagicdesign&logoColor=white&style=for-the-badge)](https://www.blackmagicdesign.com/products/davinciresolve)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)](https://www.docker.com/)
[![PostgreSQL 13](https://img.shields.io/badge/PostgreSQL%2013-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

<img src="docs/server.png" alt="DaVinci Resolve running against a Dockerized PostgreSQL server" width="100%"/>

**A Dockerized PostgreSQL server for sharing DaVinci Resolve projects across multiple workstations.**  
Works on Linux, macOS, Windows, Synology, QNAP, Unraid, Raspberry Pi — anywhere Docker runs.

<br/>

🇪🇸 [Versión en español disponible aquí](README.es.md)

</div>

---

## Why this repo?

> **The Synology problem:** DSM's internal PostgreSQL occupies `127.0.0.1:5432`. Binding a container to `0.0.0.0:5432` fails. DaVinci Resolve doesn't allow custom ports in its UI, so `5433` is not an option. This repo solves that with a single-line fix — [read more](#synology-port-5432-conflict).

If you're **not on Synology**, this is still the simplest way to run a Resolve project server on any Docker host.

## Features

- 🎬 **PostgreSQL 13** — recommended by Blackmagic for Resolve 18–21
- 💾 **Automatic backups** — daily copies with configurable rotation (days, weeks, months)
- 🐳 **Cross-platform** — any system with Docker
- 🔧 **Synology-compatible** — resolves the port 5432 conflict with DSM's internal PostgreSQL
- 🌐 **VPN-ready** — works remotely over WireGuard, Tailscale, OpenVPN, etc.
- ⚡ **Healthcheck-aware** — backups wait for Postgres to be fully ready before starting
- 🔐 **Credentials via `.env`** — never hardcoded, never committed to Git

## Requirements

- Docker and Docker Compose installed on the host system
- DaVinci Resolve 18, 19, 20, or 21 (Studio or Free)
- Workstations on the same local network, or connected via VPN

## Project structure

```
davinci-resolve-server/
├── docker-compose.yml        # Postgres + backup services
├── .env                      # Your credentials (git-ignored)
├── .env.example              # Credentials template
├── init/
│   └── init.sql              # Grants CREATEDB to the postgres user
├── docs/
│   └── server.png            # Screenshot
├── data/                     # PostgreSQL data volume (auto-created, git-ignored)
├── backups/                  # Automatic backups (auto-created, git-ignored)
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USER/davinci-resolve-server.git
cd davinci-resolve-server
```

### 2. Configure credentials

```bash
cp .env.example .env
```

Edit `.env`:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=DaVinci
POSTGRES_DB=resolve
```

> `DaVinci` is the default password in Blackmagic's documentation. You can change it, but you'll need to re-enter it on each workstation.

### 3. Create data folders

```bash
mkdir -p data backups
```

### 4. Start the server

```bash
docker compose up -d
```

Verify both containers are running:

```bash
docker ps | grep davinci
```

You should see `davinci-postgres` and `davinci-pgbackup`.

### 5. Connect from DaVinci Resolve

On each workstation, open DaVinci Resolve:

1. Welcome screen → **Add Project Library**
2. Select **Create** (first workstation) or **Connect** (all others)
3. Fill in:
   | Field | Value |
   |-------|-------|
   | Name | Anything (e.g. `MyServer`) |
   | Location | Server IP (e.g. `192.168.1.10`) |
   | Username | `postgres` |
   | Password | `DaVinci` |
4. Click **Create**

> **First workstation uses Create. All others use Connect.**  
> DaVinci needs to create the database structure once — subsequent connections just join it.

---

## Platform-specific notes

### Linux / macOS / Windows

Check that port 5432 is free, then start normally:

```bash
# Linux / macOS
sudo netstat -tlnp | grep 5432

# Windows (PowerShell)
netstat -an | findstr 5432

# Start
docker compose up -d
```

### Synology NAS

Port conflict with DSM? See the [dedicated section below](#synology-port-5432-conflict).

### QNAP NAS

1. Container Station → Create → Create Application
2. Paste `docker-compose.yml` contents
3. Set volume paths to folders on your QNAP
4. Validate YAML and create

### Unraid

1. Copy the project folder to your Unraid
2. `docker compose up -d` from the terminal
3. Adjust volume paths to match your shares

---

## Synology: port 5432 conflict

### The problem

DSM runs its own PostgreSQL (for Synology Photos, Drive, etc.) on port `5432`. Binding a container to `0.0.0.0:5432` fails:

```
Error: listen tcp4 0.0.0.0:5432: bind: address already in use
```

DaVinci Resolve **does not allow specifying a custom port** in its connection UI — so `5433` is not a workaround.

### The solution

DSM's PostgreSQL listens **only on `127.0.0.1`** (localhost). We can bind our container to the **LAN IP** of the NAS instead, and both coexist on the same port without touching each other.

Edit the `ports` line in `docker-compose.yml`:

```yaml
ports:
  - "192.168.1.91:5432:5432"   # Your Synology's LAN IP — not 0.0.0.0
```

> Replace `192.168.1.91` with your actual Synology IP (check DSM → Control Panel → Network).

Result:

| Address | Who uses it |
|---------|-------------|
| `127.0.0.1:5432` | DSM's PostgreSQL — untouched |
| `192.168.1.91:5432` | DaVinci's container — your server |

No collisions. No stopped DSM services. Synology Photos and Drive keep working normally.

### Check if your Synology has this conflict

```bash
sudo netstat -tlnp | grep 5432
```

- `127.0.0.1:5432` → this fix works for you ✅
- `0.0.0.0:5432` → something else is using the port, investigate further

### Recommended folder on Synology

```bash
mkdir -p /volume1/docker/davinci-resolve-server
cd /volume1/docker/davinci-resolve-server
```

---

## PostgreSQL version compatibility

| DaVinci Resolve | Recommended PostgreSQL |
|---|---|
| 12.5.4 – 17 | 9.5 (EOL) or 11 |
| **18 – 21** | **13** ← this repo |

For Resolve 17 or earlier, change both images in `docker-compose.yml`:

```yaml
# postgres service
image: postgres:11

# pgbackups service
image: prodrigestivill/postgres-backup-local:11
```

---

## Backups

Backups are saved automatically in `backups/` with this rotation:

| Type | Default retention |
|---|---|
| Daily | 7 days |
| Weekly | 4 weeks |
| Monthly | 6 months |

Adjust in `docker-compose.yml`:

```yaml
SCHEDULE: "@daily"       # "@hourly", "@daily", "@weekly", "@every 6h"
BACKUP_KEEP_DAYS: 7
BACKUP_KEEP_WEEKS: 4
BACKUP_KEEP_MONTHS: 6
```

To restore: DaVinci Resolve → Project Manager → Import project.

---

## Remote access

**Never expose port 5432 to the internet.** Use a VPN instead:

| VPN | Notes |
|-----|-------|
| **Tailscale** | Easiest — client for almost every platform |
| **WireGuard** | Lightest — built into most modern NAS and routers |
| **OpenVPN** | Classic — available on most NAS devices |

With VPN active, your remote machine sees the LAN as if it were local.

---

## Useful commands

```bash
# List databases created by DaVinci
docker exec -it davinci-postgres psql -U postgres -l

# View running containers
docker ps | grep davinci

# Server logs
docker logs davinci-postgres

# Backup service logs
docker logs davinci-pgbackup

# Restart
docker compose restart

# Stop
docker compose down

# Start
docker compose up -d
```

---

## Troubleshooting

<details>
<summary><strong>"Cannot connect to the network project library"</strong></summary>

1. Container running? `docker ps | grep davinci`
2. Any errors? `docker logs davinci-postgres`
3. Firewall allows port 5432 from your LAN?
4. First connection must use **Create**, not **Connect**

</details>

<details>
<summary><strong>"could not translate host name"</strong></summary>

You're entering the port in the Location field (e.g. `192.168.1.91:5432`). DaVinci only accepts a bare IP there — no port. Make sure the container is mapped to port 5432 and enter only the IP.

</details>

<details>
<summary><strong>"address already in use" on startup</strong></summary>

Port 5432 is occupied.

- **Synology** → use the IP-specific binding described [above](#synology-port-5432-conflict)
- **Other systems** → find what's using it: `netstat -tlnp | grep 5432`, stop it if safe

</details>

<details>
<summary><strong>Container starts but DaVinci won't connect</strong></summary>

Verify PostgreSQL accepts remote connections:

```bash
docker exec -it davinci-postgres bash
grep listen_addresses /var/lib/postgresql/data/postgresql.conf
cat /var/lib/postgresql/data/pg_hba.conf | grep -v "^#" | grep -v "^$"
```

`listen_addresses` must be `'*'` and `pg_hba.conf` must contain `host all all 0.0.0.0/0 md5`.  
Both are correct by default with `postgres:13` in Docker.

</details>

---

## Credits

- [elliotmatson/Docker-Davinci-Resolve-Project-Server](https://github.com/elliotmatson/Docker-Davinci-Resolve-Project-Server) — original inspiration
- [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) — backup image
- [sethgoldin/davinci-resolve-postgresql-workflow-tools](https://github.com/sethgoldin/davinci-resolve-postgresql-workflow-tools) — PostgreSQL + Resolve reference

## License

[MIT](LICENSE)
