# Einleitung
Der Server basiert auf dem Image `mcr.microsoft.com/dotnet/aspnet:9.0` und stellt die REST‑API des Vereinsmanagers bereit. Die Anwendung läuft standardmäßig auf Port 8080 und benötigt eine funktionierende MySQL‑Datenbank. Persistente Daten wie Logs, Schlüsseldateien oder generierte Inhalte werden im Container unter `/app/data` abgelegt und sollten deshalb als Volume gemountet werden. Die Konfiguration erfolgt über eine .env‑Datei, in der insbesondere Datenbankzugang, OAuth‑Provider und JWT‑Einstellungen hinterlegt werden.

// Todo: ersetzen
// Todo: chmod....
## Beispiele
.env Datei:
```env
# General
FRONTEND_URL=http://localhost:4200

# Database
ConnectionStrings__MySqlConnection=Server=vm-db;Port=3306;Database=vereinsmanager;Uid=vmanager;Pwd=vmanager

# OAuth Provider 1
OAUTH__1__PROVIDERKEY=musikzug
OAUTH__1__DISPLAYNAME=Mein Musikzug
OAUTH__1__ISSUERURL=http://localhost:8080/realms/master
OAUTH__1__CLIENTID=vm-web

# Serilog
SERILOG__MINIMUMLEVEL=Information
SERILOG__WRITETO__1__NAME=Console
SERILOG__WRITETO__2__NAME=File
SERILOG__WRITETO__2__ARGS__PATH=data/logs/log.txt
SERILOG__WRITETO__2__ARGS__ROLLINGINTERVAL=Day

# JWT
JWT__ISSUER=Vereinsmanager.Server.Server
JWT__AUDIENCE=Vereinsmanager.Server.Client
```

In allen Beispielen wird davon ausgegangen das eine MySQL Datenbank vorliegt.

Via CLI:
```cli
docker run -d \
  --name vm-server \
  --restart unless-stopped \
  --env-file .env \
  -p 8002:8080 \
  -v rest_data:/app/data \
  ghcr.io/musikzugsn/vm-restfull:latest
```

Via Docker-Compose:
```yml
vm-server:
  image: ghcr.io/musikzugsn/vm-restfull:latest
  container_name: vm-server
  env_file:
    - .env
  ports:
    - "8002:8080"
  volumes:
    - rest_data:/app/data
  restart: unless-stopped
```