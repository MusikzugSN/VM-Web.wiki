# Einleitung
Der Server basiert auf dem Image `mcr.microsoft.com/dotnet/aspnet:9.0` und stellt die REST‑API des Vereinsmanagers bereit. Die Anwendung läuft standardmäßig auf Port 8080 und benötigt eine funktionierende MySQL‑Datenbank. Persistente Daten wie Logs, Schlüsseldateien oder generierte Inhalte werden im Container unter `/app/data` abgelegt und sollten deshalb als Volume gemountet werden. Die Konfiguration erfolgt über eine .env‑Datei, in der insbesondere Datenbankzugang, OAuth‑Provider und JWT‑Einstellungen hinterlegt werden.

## Beispiele
.env Datei:
```env

# General
FRONTEND_URL=https://noten.mein-verein.local

# Database
DATABASE__SERVER=vm-db
DATABASE__PASSWORD=password_from_vereinsmanager_user
DATABASE__DATABASE=vereinsmanager

DATABASE__PROVIDER=MySql
DATABASE__PORT=3306
DATABASE__USER=vmanager

OAuthProviders
# OAuth
OAUTHPROVIDERS__0__PROVIDERKEY=keycloack
OAUTHPROVIDERS__0__DISPLAYNAME=Mein Keycloack
OAUTHPROVIDERS__0__ISSUERURL=https://auth.mein-verein.local/realms/verein
OAUTHPROVIDERS__0__CLIENTID=vm-web

# Serilog
SERILOG__MINIMUMLEVEL=Information
SERILOG__WRITETO__1__NAME=Console # Aktuell stehen nur File und Console zur Verfügung.
SERILOG__WRITETO__2__NAME=File # Wenn weitere Elemente gebraucht werden, können diese ergänzt werden.
SERILOG__WRITETO__2__ARGS__PATH=data/logs/log.txt
SERILOG__WRITETO__2__ARGS__ROLLINGINTERVAL=Day

#JWT
JWT__ISSUER=Vereinsmanager.Server.MeinVerein
JWT__AUDIENCE=Vereinsmanager.Client.MeinVerein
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