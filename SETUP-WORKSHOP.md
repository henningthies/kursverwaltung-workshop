# Setup für den Workshop „Claude Code in der Praxis"

Ziel: die Demo-App **kursverwaltung** lokal per Docker starten und Claude Code im
Projektordner nutzen. Plant ~15 Minuten ein und macht das **vor** dem Workshop —
dann verlieren wir am Workshop-Tag keine Zeit mit Installieren.

## Voraussetzungen

- **Docker** (Docker Desktop auf Mac/Windows, oder Docker Engine auf Linux) — installiert und gestartet.
- **Claude Code** in eurem Editor/Terminal, einmal eingeloggt (API-Zugang klappt).
- **git** zum Klonen des Projekts.

> Ruby/Rails müsst ihr **nicht** installiert haben — alles läuft im Container.

## 1. Projekt holen & starten

```bash
git clone https://github.com/henningthies/kursverwaltung-workshop.git
cd kursverwaltung-workshop
docker compose up
```

Beim ersten Mal wird das Image gebaut (Gems installieren — ein paar Minuten). Wenn ihr
in den Logs etwa `Listening on http://0.0.0.0:3000` seht, läuft es.

## 2. App im Browser öffnen

→ **http://localhost:3000**

Ihr solltet den **Kurs-Katalog** sehen. Demo-Logins (Passwort `geheim123`):

- `admin@example.com` — Admin-Bereich
- `lena@example.com` — Lernende

## 3. Claude Code starten

Startet Claude Code **im Projektordner** `kursverwaltung-workshop` (auf eurem Rechner, *neben*
dem laufenden Container — nicht im Container). Eure Code-Änderungen sind über das
gemountete Volume **sofort** in der laufenden App sichtbar.

## ✅ Kurz zurückmelden

Wenn Katalog im Browser + Claude Code im Ordner laufen: **„Setup läuft"** in den Chat.
Klemmt etwas? **Vorher** melden — dann lösen wir es in Ruhe.

---

## Stolperfallen

- **Port 3000 belegt?** Startet mit einem anderen Host-Port:
  `HOST_PORT=3001 docker compose up` und öffnet dann http://localhost:3001.
- **App ohne Styling / „kahl"?** Der Tailwind-Watcher lädt beim ersten Start eine kleine
  Binärdatei nach (braucht kurz Internet). Die App funktioniert trotzdem — eine
  mitgelieferte CSS-Datei sorgt für das Grund-Styling.
- **Neu aufsetzen:** `docker compose down` (stoppt), dann `docker compose up --build`
  (baut neu). Die Datenbank liegt unter `storage/` im Projektordner.
- **Stripe-Keys?** Braucht ihr nicht — Zahlungen sind im Dev-Modus gestubbt.
