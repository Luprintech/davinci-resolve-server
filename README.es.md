<div align="center">

# DaVinci Resolve Project Server — Docker


<br/>

[![DaVinci Resolve](https://img.shields.io/badge/DaVinci%20Resolve%2018–21-233A51?logo=blackmagicdesign&logoColor=white&style=for-the-badge)](https://www.blackmagicdesign.com/products/davinciresolve)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)](https://www.docker.com/)
[![PostgreSQL 13](https://img.shields.io/badge/PostgreSQL%2013-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

<img src="docs/server.png" alt="DaVinci Resolve funcionando contra un servidor PostgreSQL dockerizado" width="100%"/>

**Servidor PostgreSQL dockerizado para compartir proyectos de DaVinci Resolve entre múltiples equipos.**  
Funciona en Linux, macOS, Windows, Synology, QNAP, Unraid, Raspberry Pi — en cualquier sitio que tenga Docker.

<br/>

🇬🇧 [English version available here](README.md)

</div>

---

## ¿Por qué este repo?

> **El problema de Synology:** el PostgreSQL interno de DSM ocupa `127.0.0.1:5432`. Vincular un contenedor a `0.0.0.0:5432` falla. DaVinci Resolve no permite especificar un puerto personalizado en su interfaz, así que usar `5433` no es una solución. Este repo lo resuelve con un cambio de una línea — [ver más](#synology-conflicto-del-puerto-5432).

Si **no usas Synology**, sigue siendo la forma más sencilla de montar un servidor de proyectos Resolve en cualquier host con Docker.

## Características

- 🎬 **PostgreSQL 13** — versión recomendada por Blackmagic para Resolve 18–21
- 💾 **Backups automáticos** — copias diarias con rotación configurable (días, semanas, meses)
- 🐳 **Multiplataforma** — cualquier sistema con Docker
- 🔧 **Compatible con Synology** — resuelve el conflicto del puerto 5432 con el PostgreSQL interno de DSM
- 🌐 **Listo para VPN** — funciona en remoto con WireGuard, Tailscale, OpenVPN, etc.
- ⚡ **Healthcheck integrado** — los backups esperan a que Postgres esté listo antes de arrancar
- 🔐 **Credenciales en `.env`** — nunca hardcodeadas, nunca subidas a Git

## Requisitos

- Docker y Docker Compose instalados en el sistema servidor
- DaVinci Resolve 18, 19, 20 o 21 (Studio o Free)
- Los equipos deben estar en la misma red local o conectados por VPN

## Estructura del proyecto

```
davinci-resolve-server/
├── docker-compose.yml        # Servicios postgres + backup
├── .env                      # Tus credenciales (ignorado por Git)
├── .env.example              # Plantilla de credenciales
├── init/
│   └── init.sql              # Concede CREATEDB al usuario postgres
├── docs/
│   └── server.png            # Captura de pantalla
├── data/                     # Volumen de datos de PostgreSQL (auto, ignorado por Git)
├── backups/                  # Backups automáticos (auto, ignorado por Git)
└── README.md
```

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/davinci-resolve-server.git
cd davinci-resolve-server
```

### 2. Configurar las credenciales

```bash
cp .env.example .env
```

Edita `.env`:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=DaVinci
POSTGRES_DB=resolve
```

> `DaVinci` es la contraseña por defecto en la documentación de Blackmagic. Puedes cambiarla, pero tendrás que introducirla manualmente en cada equipo.

### 3. Crear las carpetas de datos

```bash
mkdir -p data backups
```

### 4. Levantar el servidor

```bash
docker compose up -d
```

Verifica que ambos contenedores están corriendo:

```bash
docker ps | grep davinci
```

Deberías ver `davinci-postgres` y `davinci-pgbackup`.

### 5. Conectar desde DaVinci Resolve

En cada equipo, abre DaVinci Resolve:

1. Pantalla inicial → **Agregar biblioteca de proyectos**
2. Selecciona **Crear** (primer equipo) o **Conectar** (el resto)
3. Rellena los campos:
   | Campo | Valor |
   |-------|-------|
   | Nombre | Lo que quieras (ej. `MiServidor`) |
   | Ubicación | IP del servidor (ej. `192.168.1.10`) |
   | Usuario | `postgres` |
   | Contraseña | `DaVinci` |
4. Pulsa **Crear**

> **El primer equipo usa Crear. El resto usa Conectar.**  
> DaVinci necesita crear la estructura de la base de datos una vez — las conexiones siguientes simplemente se unen a ella.

---

## Notas por plataforma

### Linux / macOS / Windows

Comprueba que el puerto 5432 está libre y arranca normalmente:

```bash
# Linux / macOS
sudo netstat -tlnp | grep 5432

# Windows (PowerShell)
netstat -an | findstr 5432

# Arrancar
docker compose up -d
```

### Synology NAS

¿Conflicto de puertos con DSM? Ver la [sección dedicada más abajo](#synology-conflicto-del-puerto-5432).

### QNAP NAS

1. Container Station → Crear → Crear Aplicación
2. Pega el contenido de `docker-compose.yml`
3. Configura las rutas de volúmenes
4. Valida el YAML y crea

### Unraid

1. Copia la carpeta del proyecto a tu Unraid
2. `docker compose up -d` desde la terminal
3. Ajusta las rutas de volúmenes según tu configuración de shares

---

## Synology: conflicto del puerto 5432

### El problema

DSM ejecuta su propio PostgreSQL (para Synology Photos, Drive, etc.) en el puerto `5432`. Vincular un contenedor a `0.0.0.0:5432` falla:

```
Error: listen tcp4 0.0.0.0:5432: bind: address already in use
```

DaVinci Resolve **no permite especificar un puerto personalizado** en su interfaz — así que `5433` no es una alternativa válida.

### La solución

El PostgreSQL de DSM escucha **solo en `127.0.0.1`** (localhost). Podemos vincular nuestro contenedor a la **IP de LAN** del NAS en lugar de a `0.0.0.0`, y ambos conviven en el mismo puerto sin tocarse.

Edita la línea `ports` del `docker-compose.yml`:

```yaml
ports:
  - "192.168.1.91:5432:5432"   # IP de LAN de tu Synology — no 0.0.0.0
```

> Sustituye `192.168.1.91` por la IP real de tu Synology (DSM → Panel de control → Red).

Resultado:

| Dirección | Quién la usa |
|-----------|-------------|
| `127.0.0.1:5432` | PostgreSQL de DSM — intacto |
| `192.168.1.91:5432` | Tu contenedor — servidor de DaVinci |

Sin colisiones. Sin parar servicios de DSM. Synology Photos y Drive siguen funcionando con normalidad.

### Cómo verificar si tu Synology tiene este conflicto

```bash
sudo netstat -tlnp | grep 5432
```

- `127.0.0.1:5432` → esta solución funciona para ti ✅
- `0.0.0.0:5432` → otro servicio ocupa el puerto, hay que investigar

### Ruta recomendada en Synology

```bash
mkdir -p /volume1/docker/davinci-resolve-server
cd /volume1/docker/davinci-resolve-server
```

---

## Compatibilidad de versiones PostgreSQL

| DaVinci Resolve | PostgreSQL recomendado |
|---|---|
| 12.5.4 – 17 | 9.5 (EOL) o 11 |
| **18 – 21** | **13** ← este repo |

Para Resolve 17 o anterior, cambia ambas imágenes en `docker-compose.yml`:

```yaml
# servicio postgres
image: postgres:11

# servicio pgbackups
image: prodrigestivill/postgres-backup-local:11
```

---

## Backups

Los backups se guardan automáticamente en `backups/` con esta rotación:

| Tipo | Retención por defecto |
|---|---|
| Diarios | 7 días |
| Semanales | 4 semanas |
| Mensuales | 6 meses |

Ajusta en `docker-compose.yml`:

```yaml
SCHEDULE: "@daily"       # "@hourly", "@daily", "@weekly", "@every 6h"
BACKUP_KEEP_DAYS: 7
BACKUP_KEEP_WEEKS: 4
BACKUP_KEEP_MONTHS: 6
```

Para restaurar: DaVinci Resolve → Project Manager → Importar proyecto.

---

## Acceso remoto

**Nunca expongas el puerto 5432 a internet.** Usa una VPN en su lugar:

| VPN | Notas |
|-----|-------|
| **Tailscale** | La más fácil — cliente para casi cualquier plataforma |
| **WireGuard** | La más ligera — integrada en la mayoría de NAS y routers modernos |
| **OpenVPN** | La clásica — disponible en la mayoría de NAS |

Con la VPN activa, tu equipo remoto ve la LAN como si estuviera en casa.

---

## Comandos útiles

```bash
# Ver las bases de datos creadas por DaVinci
docker exec -it davinci-postgres psql -U postgres -l

# Ver los contenedores corriendo
docker ps | grep davinci

# Logs del servidor
docker logs davinci-postgres

# Logs del servicio de backups
docker logs davinci-pgbackup

# Reiniciar
docker compose restart

# Parar
docker compose down

# Arrancar
docker compose up -d
```

---

## Solución de problemas

<details>
<summary><strong>"No es posible conectar a la biblioteca de proyectos en red"</strong></summary>

1. ¿El contenedor está corriendo? `docker ps | grep davinci`
2. ¿Hay errores? `docker logs davinci-postgres`
3. ¿El firewall permite el puerto 5432 desde tu red local?
4. La primera conexión debe usar **Crear**, no **Conectar**

</details>

<details>
<summary><strong>"could not translate host name"</strong></summary>

Estás poniendo el puerto en el campo Ubicación (ej. `192.168.1.91:5432`). DaVinci solo acepta una IP limpia en ese campo, sin puerto. Asegúrate de que el contenedor está mapeado al puerto 5432 y pon solo la IP.

</details>

<details>
<summary><strong>"address already in use" al arrancar</strong></summary>

El puerto 5432 está ocupado.

- **Synology** → usa el binding específico por IP descrito [arriba](#synology-conflicto-del-puerto-5432)
- **Otros sistemas** → identifica qué lo usa: `netstat -tlnp | grep 5432`, páralo si es seguro

</details>

<details>
<summary><strong>El contenedor arranca pero DaVinci no conecta</strong></summary>

Verifica que PostgreSQL acepta conexiones remotas:

```bash
docker exec -it davinci-postgres bash
grep listen_addresses /var/lib/postgresql/data/postgresql.conf
cat /var/lib/postgresql/data/pg_hba.conf | grep -v "^#" | grep -v "^$"
```

`listen_addresses` debe ser `'*'` y `pg_hba.conf` debe contener `host all all 0.0.0.0/0 md5`.  
Ambos valores vienen correctos por defecto con `postgres:13` en Docker.

</details>

---

## Créditos

- [elliotmatson/Docker-Davinci-Resolve-Project-Server](https://github.com/elliotmatson/Docker-Davinci-Resolve-Project-Server) — inspiración original
- [prodrigestivill/docker-postgres-backup-local](https://github.com/prodrigestivill/docker-postgres-backup-local) — imagen de backups
- [sethgoldin/davinci-resolve-postgresql-workflow-tools](https://github.com/sethgoldin/davinci-resolve-postgresql-workflow-tools) — documentación de referencia sobre PostgreSQL + Resolve

## Licencia

[MIT](LICENSE)
