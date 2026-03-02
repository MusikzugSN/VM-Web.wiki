# Einleitung
Das Webinterface basiert auf `lscr.io/linuxserver/nginx:1.28.2` und stellt die gebaute Angular‑Anwendung (Client-Side-Rendering) über Port 80 bereit. Für zusätzliche Dateien wie Logos oder Banner sollte `/usr/share/nginx/html/static` gemountet werden, sondern im laufenden Betrieb abgelegt oder ausgetauscht werden können. Die Anwendung lädt diese Dateien über die Pfade aus der config.json, die bei Bedarf angepasst werden muss:

```json
{
  "backedApiUrl": "http://localhost:5000",
  "images": {
    "logo": "/assets/logo.png",
    "loginBanner": "/assets/loginBanner.png"
  }
}
```
Wichtig ist, dass das Feld `backedApiUrl` auf die Installation angepasst wird. Für ein System welches öffentlich zur Verfügung steht nutzen Sie umbedingt, `https` da die Verbindung sonst unverschlüsselt erfolgt. 