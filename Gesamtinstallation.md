# Einleitung
Die Gesamtinstallation umfasst Webinterface, REST‑Server und Datenbank. Die folgenden Schritte beschreiben den vollständigen Ablauf, ohne auf die zuvor erklärten Details der Einzelkomponenten einzugehen. Ziel ist eine funktionierende, sichere und klar strukturierte Installation, die sich leicht warten und erweitern lässt.

Eine Installationsanleitung für Docker finden Sie hier: [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)

## Sicherheitsgrundlagen
Bevor Dienste produktiv betrieben werden, sollte der Server gehärtet werden. Ein gängiges Hardening‑Guideline umfasst:

* Firewall aktivieren und nur benötigte Ports freigeben (Achtung: Docker umgeht manche Firewalls, bitte achte unbedingt auf die Dokumentation von Docker).
* SSH‑Zugang absichern (Key‑Login, kein Root‑Login, Fail2Ban, nur via VPN).
* Regelmäßige Updates und automatische Sicherheitsupdates aktivieren.
* Docker‑Dienste in getrennten Netzwerken betreiben.
* TLS/HTTPS über einen Reverse‑Proxy erzwingen. (Eine Docker-Compose für Trafik folgt bald)

Diese Maßnahmen reduzieren Angriffsflächen und sorgen dafür, dass Webinterface und REST‑API sicher erreichbar sind.

## Docker-Compose Konfguration
Die folgende Compose‑Datei stellt MySQL, den REST‑Server und das Webinterface bereit. Die Dienste sind in interne und öffentliche Netzwerke getrennt, damit nur notwendige Komponenten von außen erreichbar sind. 

Achtung: Es werden hier wird davon ausgegangen, dass das Nerzwerk `proxy` bereits existiert und nur über einen Reverse Proxy erreichbar ist. Die Weiterleitungen (`80` => `Web`, `8080` => `Server`) wurden bereits konfiguriert.

Wichtig: Stelle sicher das der Benutzer auf die Ordner `/opt/Vereinsmanager/` zugreifen kann.

```yml
services:
  db:
    image: mysql:8.0.32
    container_name: vm-db
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 10
    environment:
      MYSQL_ROOT_PASSWORD: "RootPassword"
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - internal
    restart: unless-stopped

  vm-server:
    image: ghcr.io/musikzugsn/vm-restfull:v0.0.7
    container_name: vm-server
    env_file:
      - .env
    volumes:
      - rest_data:/app/data
    networks:
      - proxy
      - internal
    ports:
     - "8001:8080"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  vm-web:
    image: ghcr.io/musikzugsn/vm-web:v0.0.6-beta
    container_name: vm-web
    volumes:
      - web_static:/config/www/static
    networks:
      - proxy
    ports:
     - "8002:80"
    restart: unless-stopped

volumes:
  mysql_data:
    driver: local
    driver_opts:
      type: none
      device: /opt/Vereinsmanager/mysql
      o: bind
  rest_data:
    driver: local
    driver_opts:
      type: none
      device: /opt/Vereinsmanager/backend_data
      o: bind
  web_static:
    driver: local
    driver_opts:
      type: none
      device: /opt/Vereinsmanager/web_static
      o: bind

networks:
  proxy:
    external: true
  internal:
```
Nutze die `.env` Datei von [[ Server-Installation ]].

## Datenbank vorbereiten
Starte erstmal den Stack.
```sh
docker compose up -d
```

Nach dem Start der Container muss die MySQL‑Datenbank eingerichtet werden. 
Als erstes holen wir das root Passwort aus den docker logs:
```sh
docker logs vm-db | grep generated
```
Anschließend führen wir im Datenbankcontainer eine Anmeldung auf die Datenbank aus.
```sh
docker exec -it vm-db mysql -u root -p
```
Dort erstellen wir nun eine neue Datenbank, mit einem neuen Benutzer. Bitte führe die Zeilen einzeln aus.
```sql
CREATE DATABASE vereinsmanager;
CREATE USER 'vmanager'@'vm-server' IDENTIFIED BY 'vmanager'; # vm-server ist der Containername, so wird sichergestellt das nur der eine Container an der DB arbeiten kann.
GRANT ALL PRIVILEGES ON vereinsmanager.* TO 'vmanager'@'vm-server';
FLUSH PRIVILEGES;
```

Stoppe nun den Stack wieder.
```sh
docker compose down
```

## Webinterface vorbereiten
Navigiere in deinen Mountpoint oder Dockervolume und füge in `assets/` das Logo (`64x64`) und Banner (`400x150`) deines Vereins ein. Bearbeite anschließend die `config.json` und passe die Werte an.

## Server vorbereiten
Passe nun die `.env` Datei auf deinen Use-Case an. Lege einen Benutzernamen (`vmanager`), Passwort und Namen(`vereinsmanager`) für die Verbindung fest. Die Werte brauchen wir gleich. Beachte das der Key eines OAuth-Providers nicht mehr geändert werden sollte. Wenn dies benötigt wird, passe auch die Datenbankeinträge in der `Users`-Tabelle an.

Führe nun die `gennerateKeys.sh` im gemounteten Verzeichnis aus. Diese sollte - im `keys/` - eine `public_key.pem` und eine `private_key.pem` erstellt haben.

Nun können wir den Stack starten.
```sh
docker compose up -d
```
Der erste Benutzer ist `install` mit dem Passwort `install`. Dieser ist nur vorhanden, solange kein Adminbenutzer erstelt ist. Mache dies als erstes.




