# Einleitung
Das Web‑Image basiert auf lscr.io/linuxserver/nginx:1.28.2 und stellt die gebaute Angular‑Anwendung über Port 80 bereit. Für zusätzliche Dateien wie Logos oder Banner sollte das Volume /usr/share/nginx/html/static gemountet werden, weil diese Inhalte nicht Teil des Angular‑Builds sind, sondern im laufenden Betrieb abgelegt oder ausgetauscht werden können. Die Anwendung lädt diese Dateien über die Pfade aus der config.json, die bei Bedarf angepasst werden muss:

```json
{
  "backedApiUrl": "http://localhost:5000",
  "images": {
    "logo": "/assets/logo.png",
    "loginBanner": "/assets/loginBanner.png"
  }
}
```

Damit die referenzierten Dateien erreichbar sind, müssen sie im gemounteten /static‑Ordner liegen und unter /assets/... bereitgestellt werden.