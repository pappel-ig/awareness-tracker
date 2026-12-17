# Benutzerhandbuch – Awareness Tracker

## Inhaltsverzeichnis

0. [Awareness Tracker](#0-awareness-tracker-system)
1. [Über dieses Handbuch](#1-über-dieses-handbuch)
2. [Systemüberblick](#2-systemüberblick)
3. [Voraussetzungen](#3-voraussetzungen)
4. [Installation und Inbetriebnahme](#4-installation-und-inbetriebnahme)
5. [Konfigurationsreferenz](#5-konfigurationsreferenz)
6. [Betrieb](#6-betrieb)
7. [Teilnehmende und Daten verwalten](#7-teilnehmende-und-daten-verwalten)
8. [Teilnahme an der Umfrage (Kurzanleitung)](#8-teilnahme-an-der-umfrage-kurzanleitung)
9. [Fehlerbehebung](#9-fehlerbehebung)
10. [Datenschutz und Datenlöschung](#10-datenschutz-und-datenlöschung)
11. [Anhang](#11-anhang)

---

## 0. Awareness Tracker System

## 0.1 Ausgangslage und Motivation
Organisationen sind ständig Angriffen ausgesetzt. Dabei suchen sich Angreifer stets das schwächste Glied. Deshalb ist es wichtig, nicht nur die IT-Systeme, sondern auch die Menschen gegen Angriffe zu sichern und zu sensibilisieren. Bei Social-Engineering-Angriffen werden Menschen getäuscht, wodurch Angreifern unbewusst direkter Zugang zu IT-Systemen ermöglicht wird. Typische Beispiele sind modifizierte USB-Sticks mit verlockenden Inhalten („Gehaltsrunde 2027”) oder Phishing-Angriffe, bei denen Personen ungelesene Teams-Nachrichten per E-Mail erhalten, die dann eine erneute Authentifizierung fordern. Dabei ist die „Security Awareness” innerhalb von Organisationen nicht homogen. Daher ist es wichtig, die Security Awareness regelmäßig zu messen und Schulungen durchzuführen. Klassische Schulungsmaßnahmen bleiben oft abstrakt und fern des Alltags. Das folgende System dient daher dazu, die Selbsteinschätzung innerhalb einer Organisation zu erheben und sie interaktiv den erfassten Daten gegenüberzustellen. So kann auch gesonderter Schulungsbedarf in bestimmten Bereichen aufgedeckt werden.

## 0.2 Ziele
Mithilfe des Umfragesystems können Organisationen eine Baseline der Security Awareness innerhalb der Organisation 
erfassen. Dabei werden auch Basismaßnahmen, wie beispielsweise die Verwendung von Passwortmanagern, sowie Risikogruppen,
wie die Wiederverwendung von Passwörtern, identifiziert. Die Umfrage soll mögliche Gefahren transparent, greifbar und 
interaktiv vermitteln und auf Basis der Antworten Empfehlungen aussprechen.

### Abgrenzung
Mitarbeiter mit niedriger Security Awareness sollten nicht als bloßes Sicherheitsrisiko betrachtet werden 
(Blame-Kultur), sondern aktiv dazu befähigt werden, an der Verteidigung der Organisation mitzuwirken. Dazu sollten 
potenzielle Angriffsvektoren (wie z. B. geleakte Passwörter) transparent gemacht werden, anstatt konkrete Maßnahmen wie 
"regelmäßigen Passwortwechsel" vorzuschlagen.

## 0.3 Konzept: Selbsteinschätzung, Konfrontation und Empfehlung
Die Umfrage ist dreiteilig aufgebaut: Im ersten Teil geben die Teilnehmenden Auskunft über ihre Security Awareness, 
außerdem werden gängige Maßnahmen bzw. Risiken abgefragt. Im nächsten Schritt werden sie dann mit gesammelten Daten 
(z. B. geleakte Passwörter) konfrontiert. Dabei wird erfasst, ob den Teilnehmenden bekannt ist, dass diese Informationen
 existieren, und ob sie sich deswegen beunruhigt fühlen. Im Anschluss werden alle erfassten Daten kombiniert, um 
persönliche Empfehlungen zu präsentieren.

## 0.4 Benutzte Datenspuren
Im Prozess der Umfrage werden abseits der eigentlichen Umfrage weitere Daten erfasst, um sie dem Teilnehmer konfrontativ
zu präsentieren. Dabei werden die IP-Adresse, der Fingerabdruck des Browsers, die HTTP-Verbindungsdetails des 
E-Mail-Clients sowie nach Einwilligung optional auch bekannte Datenlecks unter der E-Mail-Adresse gespeichert. Die 
HTTP-Verbindungsdetails des E-Mail-Clients hängen dabei stark vom benutzten Provider ab 
(Siehe [Bekannte Einschränkungen](#114-bekannte-einschränkungen)).

## 0.5 Erhobene Daten

| Erhobene Daten                                                                                                                                               | Grund                                                                                            |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Demografie und Selbsteinschätzung**: Altersgruppe, IT-Wissen (1–5), Security Awareness (1–5)                                                               | Gruppenvergleiche, Gegenüberstellung von Selbsteinschätzung und tatsächlichem Verhalten          |
| **Verhalten**: VPN, Passwort-Manager, Zwei-Faktor, Passkeys, Updates, öffentliches WLAN, Werbeblocker, Passwort-Wiederverwendung, externe Inhalte blockieren | Baseline der Security Awareness, Identifikation von Risikogruppen, Grundlage für Empfehlungen    |
| **Bekanntheit**: War bekannt, dass Datenlecks, IP-Informationen, Browser-Fingerabdruck und Tracking-Pixel existieren?                                        | Erfassung ob die Datenspuren bekannt waren                                                       |
| **Beunruhigung** (1–5): Wie stark beunruhigt die jeweilige Demonstration?                                                                                    | Vergleich, welche Demonstration am meisten wirkt                                                 |
| **Tracking-Ereignis**: Zeitpunkt, IP-Adresse und HTTP-Header beim Laden des Tracking-Pixels                                                                  | Objektives Verhalten als Gegenstück zur Selbstauskunft (z. B. blockiert der Mail-Client Bilder?) |
| **Datenlecks**: Datenklassen der Lecks zur E-Mail-Adresse (nur bei Einwilligung)                                                                             | Demonstration und Einordnung des persönlichen Risikos                                            |
| **IP-Informationen**: Ungefährer Standort und Provider                                                                                                       | Demonstration, was die IP-Adresse verrät                                                         |
| **Browser Fingerprint**: Fingerprint des Browsers                                                                                                            | Demonstration, wie auch ohne Cookies eine eindeutige Identifikation eines Browsers funktioniert  |

## 0.7 Ergebnis für die Teilnehmenden

Aufgrund der bereits erfolgten Antworten wird dem Teilnehmenden persönliche Empfehlungen zur Erhöhung des allgemeinen
Sicherheitslevel gegeben. Die Empfehlungen werden nach Dringlichkeit sortiert:

| Empfehlung                                    | Dringlichkeit | Vorbedingung (alle Punkte müssen zutreffen)                                                                                                       |
|-----------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Passwörter ändern                             | extrem        | Passwörter werden wiederverwendet **und** werden nicht regelmäßig geändert **und** in den Datenlecks der E-Mail-Adresse sind Passwörter enthalten |
| Passwort-Manager verwenden                    | niedrig       | Es wird kein Passwort-Manager verwendet                                                                                                           |
| Zwei-Faktor-Authentifizierung verwenden       | niedrig       | Es wird keine Zwei-Faktor-Authentifizierung verwendet                                                                                             |
| Passkeys ausprobieren                         | niedrig       | Es werden keine Passkeys verwendet                                                                                                                |
| Vorsicht in öffentlichen Netzwerken!          | niedrig       | Öffentliches WLAN wird genutzt                                                                                                                    |
| Updates regelmäßig durchführen                | niedrig       | Geräte werden nicht regelmäßig aktualisiert                                                                                                       |
| Externe Inhalte im E-Mail-Client deaktivieren | niedrig       | Der E-Mail-Client blockiert keine externen Inhalte                                                                                                |

Treffen keine Vorbedingungen zu, erscheint der Hinweis, dass keine speziellen Empfehlungen vorliegen.

---

## 1. Über dieses Handbuch
Das Handbuch richtet sich an zwei Gruppen:
| Gruppe                                       | Relevante Kapitel                 |
|----------------------------------------------|-----------------------------------|
| **Betreibende** (Setup, Betrieb, Auswertung) | 1 - 10                            |
| **Teilnehmende**                             | 1, 8 (und 10 für den Datenschutz) |

---

## 2. Systemüberblick

### 2.1 Komponenten

```
 Browser / Mail-Client
        │ HTTPS (443)
        ▼
┌───────────────────┐    /api/*     ┌──────────────────┐     ┌────────────┐
│ Frontend          │ ────────────► │ Backend          │ ──► │ PostgreSQL │
│ nginx + Nuxt      │  (Reverse     │ Rust (axum, TLS) │     └────────────┘
│ (statische Seiten)│   Proxy)      │                  │ ──► SMTP-Server
└───────────────────┘               │                  │ ──► HaveIBeenPwned (API)
                                    │                  │ ──► Cloudflare Turnstile (API)
                                    └──────────────────┘ ──► GeoIP-Datenbanken (lokal)
```

| Komponente                | Aufgabe                                                                                   | Technik                           | Domäne            |
|---------------------------|-------------------------------------------------------------------------------------------|-----------------------------------|-------------------|
| **Frontend**              | Umfrage-Oberfläche, liefert statische Seiten aus und leitet `/api/` an das Backend weiter | Nuxt (Vue), nginx                 | Awareness Tracker |
| **Backend**               | Anmeldung, Token-Prüfung, Mailversand, Tracking, Leak-Prüfung, Speichern der Antworten    | Rust (axum), Port 8080 mit TLS    | Awareness Tracker |
| **PostgreSQL**            | Speichert Teilnehmende, Tracking-Ereignisse und Antworten                                 | PostgreSQL 16                     | Awareness Tracker |
| **GeoIP-Datenbanken**     | Ermittelt Standort und Provider zu einer IP-Adresse                                       | MaxMind GeoLite2 (lokale Dateien) | Awareness Tracker |
| **HaveIBeenPwned (HIBP)** | Prüft optional, ob eine E-Mail-Adresse in Datenlecks auftaucht                            | externe API (kostenpflichtig!)    | extern            |
| **SMTP-Server**           | Versand der Einladungs-E-Mails                                                            | externer Dienst                   | extern            |
| **Cloudflare Turnstile**  | Spam-Schutz bei der Anmeldung                                                             | externer Dienst                   | extern            |

### 2.2 Ablauf einer Teilnahme

1. Die Person öffnet die Startseite (`/start`) und trägt seine E-Mail-Adresse ein, stimmt der Datenverarbeitung zu und
   löst die Turnstile-Prüfung. Optional wird die Leak-Prüfung mittels HIBP durchgeführt.
2. Das Backend legt einen Eintrag an und erzeugt einen zufälligen **Token**. In der Datenbank liegt nur der
   SHA-256-Hash des Tokens.
3. **Ohne Leak-Prüfung:** Die Einladungs-E-Mail wird sofort versendet. **Mit Leak-Prüfung:** Ein Hintergrundprozess
   fragt zuerst HIBP ab (maximal eine Abfrage zur selben Zeit, mit
   Wartezeit bei Rate-Limit). Im Anschluss wird die Einladungs-E-Mail versendet.
4. Die E-Mail enthält den persönlichen Link `https://example.org/survey?token=<token>` und einen unsichtbaren
   Tracking-Pixel (`https://example.org/api/mail/tracker?token=<token>`).
5. Beim Öffnen der Mail lädt der Mail-Client (falls erlaubt) den Pixel. Das Backend speichert IP und Header.
6. Beim Öffnen des Links prüft das Frontend den Token und zeigt die Umfrage an.
7. Nach dem Absenden werden die Antworten gespeichert und der Token als "verbraucht" markiert.
8. Zukünftige Zugriffe mit dem Token erlauben keine erneute Teilnahme.

### 2.3 Zugangsschutz

Der Zugang zur Umfrage erfolgt ausschließlich mithilfe des Tokens. Eine Oberfläche zum Zugriff der Umfragedaten
existiert
nicht. Der Zugriff zu den Umfragewerten erfolgt ausschließlich über SSH. Mehr dazu findest du im
[Kapitel 7.2](#72-umfragedaten-sammeln-und-datenbankabfragen)

---

## 3. Voraussetzungen für den Betrieb

### 3.1 Server

- Linux-Server
    - Öffentliche IP-Adresse
    - Offene Ports: 80/tcp & 443/tcp
    - Zugriff auf `haveibeenpwned.com` und `challenges.cloudflare.com`
- Domain
    - A oder AAAA Eintrag auf Linux Server
    - TLS-Zertifikat

### 3.2 Externe Dienste und Zugangsdaten

| Dienst               | Was du brauchst                                                                             | Wo beziehen                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| SMTP-Server          | Host, Port, Benutzer, Passwort, Absenderadresse. Der Server muss **STARTTLS** unterstützen. | eigener Mailserver oder Anbieter                                                            |
| Cloudflare Turnstile | **Site Key** (öffentlich) und **Secret Key** (geheim)                                       | Cloudflare-Dashboard -> Turnstile                                                           |
| HaveIBeenPwned       | **API-Key** (kostenpflichtig)                                                               | haveibeenpwned.com                                                                          |
| MaxMind GeoLite2     | Dateien `GeoLite2-City.mmdb` und `GeoLite2-ASN.mmdb`                                        | kostenloses MaxMind-Konto oder direkt über [Github](https://github.com/P3TERX/GeoLite.mmdb) |

### 3.3 Entwicklungswerkzeuge (nur zum Selbstbauen)

- Rust 1.90
- Node.js
- pnpm
- Docker oder Podman für externe Abhängigkeiten

---

## 4. Installation und Inbetriebnahme

### 4.1 Repository beziehen

```bash
git clone https://github.com/pappel-ig/awareness-tracker.git
cd awareness-tracker
```

### 4.2 Struktur des Repositories

| Datei/Ordner       | Beschreibung                                                                          |
|--------------------|---------------------------------------------------------------------------------------|
| .github/workflows  | CI/CD Konfiguration                                                                   |
| backend            | Beinhaltet den Backend Code                                                           |
| frontend           | Beinhaltet den Frontend Code                                                          |
| .env.example       | Template zur Konfiguration der Umgebungsparameter                                     |
| .gitignore         | .gitignore                                                                            |
| compose.local.yaml | Entwicklungs Compose, beinhaltet externe Abhängigkeiten zum Starten des Systems lokal |
| compose.prod.yaml  | Produktiv Compose, startet Frontend, Backend und Datenbank aus den Images             |

### 4.3 Lokale Entwicklungsumgebung

Zum Starten des Systems wird zwangsweise eine PostgresSQL und ein Mail Server gebraucht. Um das System lokal zu
Entwicklungszwecken starten zu können, wird ein Compose File mitgeliefert, welche die externen Dienste startet.

**1. Hilfsdienste starten**

```bash
docker compose up -d -f compose.local.yaml
```

Folgende Dienste sind dann erreichbar:

| Dienst                                        | Adresse                                                        |
|-----------------------------------------------|----------------------------------------------------------------|
| PostgreSQL                                    | `localhost:5432` (Benutzer, Passwort und Datenbank: `tracker`) |
| Mailpit SMTP                                  | `localhost:1025`                                               |
| Mailpit Oberfläche (empfangene Mails ansehen) | http://localhost:8025                                          |

**2. Konfiguration anlegen**

```bash
cp .env.example .env
```

Für die lokale Entwicklung sind die meisten Standardwerte bereits passend. Für die Bot-Protection mit Turnstile werden
[Test Keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/) verwendet. Für die HIBP API gibt es
keinen Mock, so wird auch zum Testen ein gültiger HIBP API Schlüssel benötigt. Pass hierfür in der `.env` folgende
Punkte an:

```
HIBP_API_KEY=...
DEBUG=TRUE
```

> **Hinweis:** Mit `DEBUG` gesetzt akzeptiert das Backend ungültige SMTP-Zertifikate (nötig für Mailpit mit
> selbstsigniertem Zertifikat). **Niemals in Produktion setzen.**

> **Tipp:** Für Turnstile
> stellt [Cloudflare Test-Keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/)
> bereit, die immer "bestanden" liefern. Damit kannst du lokal entwickeln, ohne ein echtes Konto zu verwenden.

**3. GeoIP-Dateien bereitstellen**

Lege `GeoLite2-City.mmdb` und `GeoLite2-ASN.mmdb` in das Verzeichnis, aus dem du das Backend startest, oder setze
`GEOIP_CITY_DB` und `GEOIP_ASN_DB` auf die Pfade. Aktuelle Datenbanken kannst du über das
[Github Repo](https://github.com/P3TERX/GeoLite.mmdb/releases) beziehen.

**4. Backend starten**

```bash
cd backend
cargo run
```

Das Backend lauscht standardmäßig auf `https://127.0.0.1:8080`. Ohne `TLS_CERT_PATH`/`TLS_KEY_PATH` erzeugt es beim
Start ein selbstsigniertes Zertifikat für `localhost`.

> **Wichtig:** Der Browser muss das selbstsignierte Zertifikat des Backends einmalig akzeptieren. Zum einmaligen Testen
> kann man im Browser auf `https://127.0.0.1:8080` navigieren und das Zertifikat temporär erlauben. Ohne diesen Schritt
> schlägt jeder Backend Aufruf fehl! Für eine permamentere Lösung kann man manuell ein TLS Zertifikat im Browser
> importieren und per `TLS_CERT_PATH`/`TLS_KEY_PATH` konfigurieren.

**5. Frontend starten**

```bash
cd frontend
pnpm install
pnpm dev
```

Das Frontend läuft unter http://localhost:3000. Alle versendeten Einladungen landen nun in mailpit
(`https://localhost:8025/)
Die Datenbank läuft standardmäßig auf Port 5432, so kannst du dich mit jeden Postgres Client verbinden. In IntelliJ
oder jeder anderen Jetbrains IDE kann man sich
unkompliziert [mit der Datenbank verbinden](https://www.jetbrains.com/pages/idea/databases/)

### 4.4 Produktivbetrieb mit Docker

Für den Betrieb gibt es zwei Container-Images, die per GitHub Actions gebaut und in die GitHub Container Registry
(`ghcr.io/pappel-ig/awareness-tracker/backend` und `ghcr.io/pappel-ig/awareness-tracker/backend`) hochgeladen werden.
Die Builds laufen automatisch durch Github Actions als CD-Pipeline. Nachfolgend die Anleitung um den produktiven Einsatz
zu konfigurieren:

**1. Clone Das Reposotiry**

```bash
git clone https://github.com/pappel-ig/awareness-tracker.git
cd awareness-tracker
```

**2. Konfiguration anlegen**
Lege die Konfiguration für das System an. Zudem müssen die leeren Platzhalter befüllt werden. Bedeutung der
Konfigurationsparameter findest du im [Kapitel 5](#5-konfigurationsreferenz)

```bash
cp .env.example .env
```

Desweiteren müssen im Root Verzeichnis des Repositories folgende Dateien angelegt werden:

| Dateiname          | Beschreibung                                                                   |
|--------------------|--------------------------------------------------------------------------------|
| fullchain.pem      | TLS-Zertifikat im PEM-Format                                                   |
| privkey.pem        | TLS-Keyfile für das Zertifikat                                                 |
| GeoLite2-ASN.mmdb  | Siehe [Externe Dienste und Zugangsdaten](#32-externe-dienste-und-zugangsdaten) |
| GeoLite2-City.mmdb | Siehe [Externe Dienste und Zugangsdaten](#32-externe-dienste-und-zugangsdaten) |

**3. Dienste starten**

```bash
podman compose up -d -f compose.prod.yaml
```

**4. Container Status überprüfen**

```bash
podman ps
```

Sollte 3 laufende Container ausgeben, die Datenbank, das Frontend und das Backend.

### 4.5 Erster Start

Beim ersten Start legt das Backend die Tabellen `participants`, `tracks` und `surveys` automatisch an. Eine
separate Migration ist nicht nötig. Beim Start mit `RECREATE_DB` werden die Tabellen neu erstellt. Dabei gehen alle
Daten verloren!

### 4.6 Funktionstest nach der Installation

1. Backend-Log prüfen: Es muss `Started Backend on...` erscheinen.
2. Startseite `https://<domain>/start` öffnen. Das Formular und das Turnstile-Widget werden angezeigt.
3. Mit einer eigenen Adresse **ohne** Leak-Prüfung anmelden. Die Einladung sollte innerhalb weniger Sekunden
   ankommen.
4. Link in der Mail öffnen und die Umfrage bis zum Ende durchlaufen.
5. Prüfen, dass in der Datenbank ein Eintrag in `surveys` entstanden ist und `participants.survey_sent` auf `true`
   steht (siehe 7.2).
6. Den Test mit Leak-Prüfung wiederholen. Die Einladung kommt hier erst nach der HIBP-Abfrage.
7. Prüfen, dass der Tracking-Pixel Einträge in `tracks` erzeugt (Bilder in der Mail zulassen).

---

## 5. Konfigurationsreferenz

### 5.1 Backend (Umgebungsvariablen)

Das Backend liest zusätzlich eine `.env`-Datei im Startverzeichnis.

| Variable               | Pflicht | Standard                                            | Bedeutung                                                                                         |
|------------------------|---------|-----------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `SMTP_SERVER`          | ja      | `localhost`                                         | SMTP-Host (STARTTLS)                                                                              |
| `SMTP_PORT`            | ja      | `1025`                                              | SMTP-Port                                                                                         |
| `SMTP_USERNAME`        | ja      | `mock_user`                                         | SMTP-Benutzer                                                                                     |
| `SMTP_PASSWORD`        | ja      | `mock_pass`                                         | SMTP-Passwort                                                                                     |
| `SMTP_NAME`            | ja      | `Example`                                           | Anzeigename des Absenders                                                                         |
| `SMTP_FROM`            | ja      | `test@example.org`                                  | Absenderadresse                                                                                   |
| `DATABASE_URL`         | ja      | `postgres://tracker:tracker@127.0.0.1:5432/tracker` | Verbindung zur Datenbank                                                                          |
| `HIBP_API_KEY`         | **ja**  | –                                                   | API-Key von HaveIBeenPwned                                                                        |
| `TURNSTILE_SECRET_KEY` | **ja**  | –                                                   | Secret Key von Cloudflare Turnstile                                                               |
| `BIND_ADDR`            | nein    | `127.0.0.1:8080`                                    | Adresse und Port des Backends. Im Container `0.0.0.0:8080`.                                       |
| `ORIGIN`               | nein    | `http://localhost:3000`                             | Öffentliche Adresse der Umfrage (für Links in der Einladung). Im Produktivbetrieb mit `https://`. |
| `CORS`                 | nein    | `http://localhost:3000`                             | Erlaubte Herkunft für Browser-Anfragen. Gleich wie `ORIGIN`.                                      |
| `TLS_CERT_PATH`        | nein    | –                                                   | Pfad zum TLS-Zertifikat (PEM)                                                                     |
| `TLS_KEY_PATH`         | nein    | –                                                   | Pfad zum privaten Schlüssel (PEM)                                                                 |
| `GEOIP_CITY_DB`        | nein    | `GeoLite2-City.mmdb`                                | Pfad zur GeoIP-City-Datenbank                                                                     |
| `GEOIP_ASN_DB`         | nein    | `GeoLite2-ASN.mmdb`                                 | Pfad zur GeoIP-ASN-Datenbank                                                                      |
| `DEBUG`                | nein    | –                                                   | Wenn gesetzt, werden ungültige SMTP-Zertifikate akzeptiert. **Nur Entwicklung.**                  |
| `RECREATE_DB`          | nein    | –                                                   | Wenn gesetzt, werden beim Start **alle Tabellen gelöscht** und neu angelegt.                      |

Das Backend spricht immer TLS. Sind `TLS_CERT_PATH` und `TLS_KEY_PATH` nicht beide gesetzt, erzeugt es beim Start ein
selbstsigniertes Zertifikat.

> **Achtung:** `RECREATE_DB` löscht alle Teilnehmenden, Tracking-Daten und Antworten unwiderruflich. Nie in
> Produktion setzen, auch nicht „nur kurz“.

> **Achtung:** Die Variablen `POSTGRES_USER`, `POSTGRES_PASSWORD` und `POSTGRES_DB` aus `.env.example` werden vom
> **Backend selbst nicht gelesen**. Es nutzt ausschließlich `DATABASE_URL`. Sie dienen dem PostgreSQL-Container.
> Die `compose.prod.yaml` baut `DATABASE_URL` aus diesen drei Werten zusammen, sodass sie automatisch passen.

> **Hinweis:** `TURNSTILE_SITE_KEY` steht ebenfalls in `.env.example`, wird aber vom **Frontend-Container**
> benötigt, nicht vom Backend.

### 5.2 Frontend (Umgebungsvariablen des Containers)

Diese Werte werden beim Containerstart in die Dateien `env.js` bzw. die nginx-Konfiguration eingesetzt. Ein neuer
Build ist dafür nicht nötig.

| Variable             | Bedeutung                                                                             |
|----------------------|---------------------------------------------------------------------------------------|
| `API_BASE`           | Basisadresse der API aus Sicht des Browsers. Standard im Build: `/api/` (über nginx). |
| `TURNSTILE_SITE_KEY` | Öffentlicher Site Key für das Turnstile-Widget                                        |
| `BACKEND_UPSTREAM`   | `host:port` des Backends für den nginx-Proxy. Im Produktivbetrieb `127.0.0.1:8080`.   |

Nginx im Frontend terminiert TLS selbst. Das Zertifikat liegt unter `/etc/nginx/certs/` (gleiche `fullchain.pem` und
`privkey.pem` wie beim Backend). Anfragen an `/api/` leitet nginx per HTTPS an das Backend weiter.

### 5.3 Einladungs-E-Mail anpassen

Die Vorlage liegt unter `backend/templates/invite.html` und wird **beim Kompilieren** ins Backend eingebettet.
Änderungen erfordern daher einen neuen Build des Backend-Images.

Folgende Platzhalter stehen zur Verfügung:

| Platzhalter   | Ersetzt durch               |
|---------------|-----------------------------|
| `{{survey}}`  | Persönlicher Umfrage-Link   |
| `{{tracker}}` | Adresse des Tracking-Pixels |

### 5.4 Fragen und Empfehlungen anpassen

Die Umfrage ist im Code definiert, nicht in der Datenbank oder in Konfigurationsdateien:

| Was                                             | Wo                                               |
|-------------------------------------------------|--------------------------------------------------|
| Reihenfolge der Seiten                          | `frontend/app/components/survey/SurveyGroup.vue` |
| Fragetexte einzelner Seiten                     | `frontend/app/components/survey/pages/*.vue`     |
| Empfehlungen am Ende                            | `frontend/app/pages/end.vue`                     |
| Datenmodell der Antworten (Backend-Validierung) | `backend/src/routes/survey.rs`                   |

> **Achtung:** Das Backend validiert die Antworten streng. Wird im Frontend eine Frage hinzugefügt, geändert oder
> entfernt, muss `SurveySubmitRequest` in `survey.rs` angepasst werden. Sonst lehnt das Backend das Absenden ab.

---

## 6. Betrieb

### 6.1 Updates einspielen

1. Änderungen nach `main` pushen. GitHub Actions baut und veröffentlicht die Images (Tags `latest` und
   `sha-<kurzer Hash>`). Frontend und Backend bauen nur neue Builds wenn sich im frontend/backend etwas ändert!
2. Auf dem Server:
   ```bash
   docker compose pull
   docker compose up -d
   ```

### 6.2 Logs

```bash
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f postgres
```

Typische Meldungen im Backend:

| Meldung                                                 | Bedeutung                                                                         |
|---------------------------------------------------------|-----------------------------------------------------------------------------------|
| `Started Backend on …`                                  | Start erfolgreich                                                                 |
| `turnstile verification request failed`                 | Cloudflare nicht erreichbar oder Secret Key falsch                                |
| `Failed to send invite mail`                            | SMTP-Problem (Zugangsdaten, Port, TLS)                                            |
| `leak check worker: rate limited by haveibeenpwned.com` | HIBP bremst. Das System wartet automatisch und versucht es erneut.                |
| `leak check worker: check failed …, backing off`        | Fehler bei HIBP (z. B. ungültiger API-Key). Wartezeit wächst bis max. 30 Minuten. |

### 6.3 Backup

Alle Daten liegen in PostgreSQL:

```bash
docker compose exec postgres pg_dump -U <benutzer> <datenbank> > backup.sql
```

### 6.4 Leak-Prüfung im Hintergrund

Ein Hintergrundprozess im Backend arbeitet Teilnehmende nacheinander ab (Abfrage alle 5 Sekunden, bei HIBP-Rate-Limit
entsprechend länger). Bei vielen gleichzeitigen Anmeldungen mit Leak-Prüfung kann es daher dauern, bis die
Einladungen versendet werden.

> **Achtung:** Die Leak-Prüfung läuft im selben Prozess wie das Backend. Wird das Backend neu gestartet, setzt der
> Prozess nach dem Start automatisch fort. Offene Prüfungen gehen nicht verloren.

---

## 7. Teilnehmende und Daten verwalten

Das System hat keine Verwaltungsoberfläche. Verwaltung und Auswertung erfolgen direkt in der Datenbank:

```bash
docker compose exec postgres psql -U <benutzer> <datenbank>
```

### 7.1 Datenmodell

**`participants`**

| Spalte          | Bedeutung                                                    |
|-----------------|--------------------------------------------------------------|
| `id`            | Eindeutige ID (UUID)                                         |
| `email`         | E-Mail-Adresse (Klartext, eindeutig)                         |
| `token_hash`    | SHA-256 des Tokens (der Token selbst wird nicht gespeichert) |
| `leak_check`    | Einwilligung zur Leak-Prüfung                                |
| `leak_breaches` | Ergebnis der HIBP-Abfrage (JSON)                             |
| `invite_sent`   | Einladung wurde versendet                                    |
| `registered_at` | Zeitpunkt der Anmeldung                                      |
| `survey_sent`   | Umfrage wurde abgeschlossen                                  |

**`tracks`** – ein Eintrag pro Zugriff über den Tracking-Pixel (`origin = 'mail'`). Der Wert `'browser'` ist im Backend
vorgesehen (Endpunkt `/browser/tracker`), wird vom Frontend aktuell aber nicht genutzt.

| Spalte             | Bedeutung                                 |
|--------------------|-------------------------------------------|
| `participant`      | ID des Teilnehmenden                      |
| `created_at`       | Zeitpunkt                                 |
| `method`, `origin` | HTTP-Methode, Quelle (`mail` / `browser`) |
| `remote_addr`      | IP-Adresse                                |
| `headers`          | Alle HTTP-Header der Anfrage (JSON)       |

**`surveys`** – ein Eintrag pro abgeschlossener Umfrage

| Spalte | Bedeutung             |
|--------|-----------------------|
| `id`   | Eigene UUID           |
| `data` | Alle Antworten (JSON) |

> **Hinweis:** `surveys` enthält **keine** Referenz auf `participants`. Antworten lassen sich daher nicht einer
> E-Mail-Adresse zuordnen. Die Antworten selbst enthalten aber IP-Informationen, Leak-Namen und Tracker-Daten
> im Feld `meta` (siehe 10).

### 7.2 Umfragedaten sammeln und Datenbankabfragen

**Überblick über den Fortschritt**

```sql
SELECT count(*) AS angemeldet,
       count(*)    FILTER (WHERE invite_sent)           AS eingeladen, count(*) FILTER (WHERE survey_sent)           AS abgeschlossen
FROM participants;
```

**Eingeladen, aber noch nicht abgeschlossen**

```sql
SELECT email, registered_at
FROM participants
WHERE invite_sent
  AND NOT survey_sent
ORDER BY registered_at;
```

**Wartet noch auf Leak-Prüfung bzw. Einladung**

```sql
SELECT email, registered_at
FROM participants
WHERE NOT invite_sent
ORDER BY registered_at;
```

**Wie viele haben die Mail geöffnet (Tracking-Pixel geladen)?**

```sql
SELECT count(DISTINCT participant)
FROM tracks
WHERE origin = 'mail';
```

**Alle Antworten als Tabelle (Beispiel)**

```sql
SELECT data ->>'age' AS alter, (data ->>'itKnowledge'):: int AS it_wissen, (data ->>'securityAwareness'):: int AS awareness, (data ->>'vpn')::bool AS vpn, (data ->>'passwordManager')::bool AS passwort_manager, (data ->>'twoFactor')::bool AS zwei_faktor
FROM surveys;
```

**Export als CSV**

```sql
\copy
(SELECT id, data FROM surveys) TO 'surveys.csv' CSV HEADER
```

### 7.3 Einladung erneut senden

Der Token wird nur gehasht gespeichert und lässt sich nicht wiederherstellen. Eine erneute Einladung ist daher
nicht möglich. Der Workaround:

1. Den Eintrag der Person löschen:
   ```sql
   DELETE FROM participants WHERE email = 'person@example.org';
   ```
2. Die Person meldet sich unter `/start` erneut an.

> **Achtung:** Meldet sich jemand mit einer bereits registrierten E-Mail-Adresse erneut an, zeigt die Seite
> trotzdem "erfolgreich registriert". Es wird aber keine erneute Einladung versendet. Dies hat den Hintergrund um
> Datenexposure zu vermeiden.

### 7.4 Zurücksetzen einer abgeschlossenen Teilnahme

```sql
UPDATE participants
SET survey_sent = false
WHERE email = 'person@example.org';
```

Der Link der Person funktioniert danach wieder. Die bereits gespeicherte Antwort in `surveys` bleibt bestehen und
lässt sich nicht automatisch zuordnen (siehe 7.1).

---

## 8. Teilnahme an der Umfrage (Kurzanleitung)

> **Wichtig:** Deine Umfragedaten bleiben bis zum Ende rein lokal gespeichert. Erst beim abschließenden "Absenden"
> landen deine Daten auf den Server. Schließe daher die Umfrage nicht wenn du diese noch nicht abgesendet hast.

### 8.1 Anmelden

1. Öffne die Startseite der Umfrage.
2. Trage deine **E-Mail-Adresse** ein.
3. Optional: Setze den Haken bei **"Auf Datenlecks prüfen"**. Deine Adresse wird dann einmalig an
   HaveIBeenPwned übermittelt. Du siehst später, in welchen bekannten Datenlecks sie auftaucht. Ohne diesen Haken
   kannst du die Prüfung später noch nachholen.
4. Setze den Haken bei **"Der Datenverarbeitung zustimmen"** (Pflicht).
5. Bestätige ggf. die Sicherheitsprüfung ("Ich bin kein Bot") und klicke auf **Anmelden**.

### 8.2 Einladung erhalten

Du erhältst eine E-Mail mit deinem **persönlichen Link**. Bei aktivierter Leak-Prüfung kann das einige Minuten
dauern. Schau gegebenenfalls im Spam-Ordner nach.

> **Wichtig:** Leite diese E-Mail **nicht weiter**. Wer den Link hat, kann ggf. deine Daten einsehen.

Du kannst über den Link jederzeit zur Umfrage zurückkehren, solange du sie nicht abgeschlossen hast.

### 8.3 Die Umfrage

Die Umfrage dauert etwa 5 bis 10 Minuten und besteht aus sieben Schritten. Mit **Zurück** und **Weiter** wechselst du
zwischen den Schritten. "Weiter" ist erst aktiv, wenn alle Fragen des Schritts beantwortet sind.

| Schritt           | Inhalt                                                                                                         |
|-------------------|----------------------------------------------------------------------------------------------------------------|
| 1. Start          | Kurze Einführung                                                                                               |
| 2. Verhalten      | Aussagen zu deinem Umgang mit Sicherheit, z. B. VPN, Passwort-Manager, Zwei-Faktor, Updates, öffentliches WLAN |
| 3. Demografie     | Alter, Einschätzung deines IT-Wissens und deiner Security Awareness                                            |
| 4. Datenlecks     | Zeigt, in welchen Datenlecks deine E-Mail-Adresse vorkommt                                                     |
| 5. IP-Adresse     | Zeigt, was deine IP-Adresse verrät (ungefährer Standort, Internetanbieter)                                     |
| 6. Fingerabdruck  | Zeigt deinen digitalen Browser-Fingerabdruck                                                                   |
| 7. Tracking-Pixel | Zeigt, wann du die Einladungs-E-Mail geöffnet hast                                                             |

In den Schritten 4 bis 7 wirst du zusätzlich gefragt, ob dir das bekannt war und wie sehr es dich beunruhigt (Skala 1
bis 5).

Auf **Absenden** im letzten Schritt werden deine Antworten gespeichert.

### 8.4 Auswertung

Nach dem Absenden bekommst du eine Auswertung mit persönlichen Empfehlungen, z. B. zu Passwort-Manager,
Zwei-Faktor-Authentifizierung, Updates oder zum Blockieren externer Inhalte in deinem E-Mail-Programm. Diese
Seite berechnet sich aus deinen Antworten im Browser und wird nicht gespeichert. Notiere dir die Empfehlungen daher
gleich. Lädst du die Seite neu, sind die Antworten weg.

Öffnest du den Link später erneut, erscheint nur noch: *"Du hast die Umfrage bereits ausgefüllt."*

---

## 9. Fehlerbehebung

### 9.1 Für Betreibende

| Problem                                                                       | Mögliche Ursache                                                       | Lösung                                                                                                              |
|-------------------------------------------------------------------------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Backend startet nicht: `TURNSTILE_SECRET_KEY environment variable is not set` | Variable fehlt                                                         | In `.env` bzw. Compose-Datei setzen                                                                                 |
| Backend startet nicht: `HIBP_API_KEY environment variable is not set`         | Variable fehlt                                                         | API-Key setzen. Er wird auch benötigt, wenn niemand die Leak-Prüfung nutzt.                                         |
| Backend startet nicht: `Unable to open GeoIP …`                               | GeoIP-Dateien nicht gefunden                                           | Dateien einbinden und `GEOIP_CITY_DB` / `GEOIP_ASN_DB` setzen                                                       |
| Backend startet nicht: `Zertifikat … nicht lesbar`                            | Falscher Pfad oder fehlende Leserechte                                 | Volume und Pfade prüfen                                                                                             |
| Backend startet nicht: Datenbankfehler                                        | `DATABASE_URL` falsch oder PostgreSQL noch nicht bereit                | Zugangsdaten prüfen. `depends_on` verwenden.                                                                        |
| Anmeldung liefert "als Spam erkannt" (403)                                    | Turnstile-Prüfung fehlgeschlagen                                       | Secret Key und Site Key müssen zum selben Turnstile-Widget gehören. Erlaubte Domain im Cloudflare-Dashboard prüfen. |
| Anmeldung liefert allgemeinen Fehler (502)                                    | Backend erreicht Cloudflare nicht                                      | Ausgehende Verbindung prüfen                                                                                        |
| Anmeldung liefert Fehler bei der Registrierung                                | Zertifikat des Backends nicht erlaubt/gültig                           | Zertifikate auf den Clients ausrollen                                                                               |
| Frontend zeigt Fehler beim Laden / Umfrage leitet immer auf `/start`          | Backend nicht erreichbar oder falscher `BACKEND_UPSTREAM`              | nginx-Log und `BACKEND_UPSTREAM` prüfen                                                                             |
| Browser meldet CORS-Fehler                                                    | `CORS` stimmt nicht mit der aufgerufenen Adresse überein               | `CORS` exakt auf die Adresse im Browser setzen (inkl. `https://`, ohne `/` am Ende)                                 |
| Keine Einladung kommt an                                                      | SMTP-Zugangsdaten falsch, Port gesperrt, Server ohne STARTTLS          | Backend-Log nach `Failed to send invite mail` durchsuchen                                                           |
| Einladung enthält Links mit `http://localhost:3000`                           | `ORIGIN` nicht gesetzt                                                 | `ORIGIN` auf die öffentliche Adresse setzen                                                                         |
| Bei Leak-Prüfung kommt die Einladung nie                                      | HIBP-Key ungültig oder Rate-Limit                                      | Log nach `leak check worker` durchsuchen                                                                            |
| IP-Adresse der Teilnehmenden ist immer dieselbe (z. B. Docker-intern)         | Weiterer Proxy davor überschreibt die Client-IP                        | Client-IP bis zu nginx durchreichen                                                                                 |
| Absenden der Umfrage schlägt fehl ("etwas schiefgelaufen")                    | Antwortformat passt nicht zum Backend (z. B. nach Änderung der Fragen) | Backend-Log prüfen. `survey.rs` an Frontend anpassen.                                                               |

### 9.2 Für Teilnehmende

| Problem                                                 | Lösung                                                                                                                                                   |
|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Keine E-Mail erhalten                                   | Spam-Ordner prüfen. Bei aktivierter Leak-Prüfung einige Minuten warten.                                                                                  |
| Link führt zur Startseite                               | Der Link ist unvollständig kopiert oder ungültig. Den vollständigen Link aus der E-Mail verwenden.                                                       |
| "Deine Anfrage wurde als Spam erkannt"                  | Seite neu laden und erneut versuchen. Browser-Erweiterungen, die Skripte blockieren, ggf. für diese Seite deaktivieren.                                  |
| Sicherheitsprüfung ("Ich bin kein Bot") erscheint nicht | Werbe- oder Tracking-Blocker für diese Seite deaktivieren                                                                                                |
| Tabelle im Schritt "Tracking-Pixel" ist leer            | Dein Mail-Programm hat das Nachladen externer Bilder blockiert. Das ist ein gutes Zeichen und kein Fehler.                                               |
| Bei "Datenlecks" erscheinen keine Einträge              | Entweder wurde nichts gefunden oder du hast der Prüfung bei der Anmeldung nicht zugestimmt. Dort lässt sie sich nachträglich über "Jetzt laden" starten. |

---

## 10. Datenschutz und Datenlöschung

### 10.1 Welche Daten werden gespeichert?

| Daten                                                                                      | Zweck                                           | Wo                        |
|--------------------------------------------------------------------------------------------|-------------------------------------------------|---------------------------|
| E-Mail-Adresse                                                                             | Versand der Einladung                           | `participants.email`      |
| Hash des Tokens                                                                            | Zugangsschutz                                   | `participants.token_hash` |
| Einwilligung zur Leak-Prüfung, Ergebnis der Prüfung                                        | Anzeige in der Umfrage                          | `participants.leak_*`     |
| IP-Adresse und alle HTTP-Header (z. B. User-Agent, Sprache) beim Laden des Tracking-Pixels | Anzeige der Tracking-Pixel-Seite und Auswertung | `tracks`                  |
| Antworten, inklusive IP-Informationen, Namen der Datenlecks und Tracker-Daten              | Auswertung                                      | `surveys.data`            |

Zusätzlich werden an externe Dienste übermittelt:

- **Cloudflare Turnstile:** Anmeldedaten für die Spam-Prüfung
- **HaveIBeenPwned:** E-Mail-Adresse, **nur** bei Einwilligung

### 10.2 Hinweise für die Studie

- Der Zweck der erhobenen Daten sowie Speicherdauer und Kontakt sollten in einer eigenen
  Datenschutzerklärung stehen. Das Frontend enthält bisher nur den Einwilligungstext bei der Anmeldung.
- `tracks` enthält vollständige Header und IP-Adressen. Sie gelten als personenbezogene Daten.
- Antworten in `surveys` sind nicht per ID mit `participants` verknüpft. In `data.meta` stehen aber IP-Adresse,
  Standort und ggf. Header. Bei Auswertung und Weitergabe der Rohdaten sollte `meta` entfernt oder
  pseudonymisiert werden.

### 10.3 Daten einer Person löschen

```sql
DELETE
FROM tracks
WHERE participant = (SELECT id FROM participants WHERE email = 'person@example.org');
DELETE
FROM participants
WHERE email = 'person@example.org';
```

Die Antwort der Person in `surveys` lässt sich nicht automatisch zuordnen (siehe 7.1) und bleibt bestehen.

### 10.4 Alle Daten nach Abschluss der Studie löschen

```sql
TRUNCATE tracks, participants, surveys;
```

Danach Backups ebenfalls löschen.

---

## 11. Anhang

### 11.1 Glossar

| Begriff                   | Bedeutung                                                                                                          |
|---------------------------|--------------------------------------------------------------------------------------------------------------------|
| **Token**                 | Zufälliger, geheimer Wert im persönlichen Link. Er ersetzt Benutzername und Passwort.                              |
| **Tracking-Pixel**        | Winziges, unsichtbares Bild in einer E-Mail. Beim Laden erfährt der Server, dass und wann die Mail geöffnet wurde. |
| **Browser-Fingerabdruck** | Aus Browser- und Hardware-Merkmalen berechnete Kennung, mit der ein Browser ohne Cookies wiedererkannt werden kann |
| **Datenleck (Leak)**      | Veröffentlichte Daten aus einem Einbruch bei einem Dienst, z. B. E-Mail-Adressen und Passwörter                    |
| **HIBP**                  | HaveIBeenPwned, Dienst zur Prüfung auf bekannte Datenlecks                                                         |
| **Turnstile**             | Spam-Schutz von Cloudflare, ersetzt das klassische CAPTCHA                                                         |
| **STARTTLS**              | Verfahren, eine SMTP-Verbindung nachträglich zu verschlüsseln                                                      |
| **GeoIP**                 | Zuordnung einer IP-Adresse zu ungefährem Standort und Provider                                                     |

### 11.2 API-Endpunkte

Alle Pfade liegen hinter `/api/`. Geschützte Endpunkte erwarten den Parameter `?token=…`.

| Methode | Pfad                  | Geschützt | Zweck                                                               |
|---------|-----------------------|-----------|---------------------------------------------------------------------|
| POST    | `/participants`       | nein      | Anmeldung (`email`, `leak_check`, `turnstile_token`)                |
| GET     | `/participants`       | ja        | Status des Teilnehmenden (`survey_sent`)                            |
| POST    | `/participants/leaks` | ja        | Leak-Prüfung nachträglich aktivieren                                |
| GET     | `/information/leaks`  | ja        | Ergebnis der Leak-Prüfung                                           |
| GET     | `/information/tracks` | ja        | Eigene Tracking-Einträge                                            |
| GET     | `/information/ip`     | ja        | IP-Informationen der aktuellen Anfrage                              |
| GET     | `/browser/tracker`    | ja        | Erfasst den Browser-Zugriff (vom Frontend aktuell nicht aufgerufen) |
| GET     | `/mail/tracker`       | ja        | Tracking-Pixel (liefert ein 1×1-GIF)                                |
| POST    | `/survey`             | ja        | Antworten absenden                                                  |

### 11.3 Felder der Antworten (`surveys.data`)

| Feld                                                                                                                       | Typ     | Frage                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------|---------|-----------------------------------------------------------------------------------------|
| `age`                                                                                                                      | Text    | Altersgruppe: `Keine Angabe`, `0-18`, `19-25`, `26-45`, `46- 55`, `55+`                 |
| `itKnowledge`, `securityAwareness`                                                                                         | 1–5     | Selbsteinschätzung                                                                      |
| `leakKnowledge`, `ipKnowledge`, `fingerprintKnowledge`, `trackingPixelKnowledge`                                           | Ja/Nein | "Wusstest du das?"                                                                      |
| `leakScareFactor`, `ipScareFactor`, `fingerprintScareFactor`, `trackingPixelScareFactor`                                   | 1–5     | Wie beunruhigend                                                                        |
| `vpn`, `passwordReuse`, `passwordChange`, `passwordManager`, `passkeys`, `twoFactor`, `updates`, `publicWifi`, `adBlocker` | Ja/Nein | Verhaltensaussagen                                                                      |
| `blockExternalData`                                                                                                        | Ja/Nein | Blockiert der Mail-Client externe Inhalte?                                              |
| `meta`                                                                                                                     | JSON    | `ip` (IP-Informationen), `leak` (Datenklassen der Lecks), `tracker` (Tracking-Einträge) |

### 11.4 Bekannte Einschränkungen

- Es gibt keine Admin-Oberfläche. Verwaltung und Auswertung erfolgen per SQL.
- Eine einmal versendete Einladung kann nicht erneut zugestellt werden (siehe 7.3).
- Die Auswertungsseite (`/end`) wird im Browser berechnet und ist später nicht mehr abrufbar. Sie ist selbst nicht
  token-geschützt, zeigt aber nur Inhalte aus dem Browser-Speicher.
- Der Endpunkt `/browser/tracker` ist im Backend implementiert, wird vom Frontend aber nicht aufgerufen.
- Das Backend benötigt immer einen HIBP-Key und Turnstile-Secret, auch wenn die Funktionen nicht genutzt werden.
- Antworten sind nicht mit Teilnehmenden verknüpft, daher keine Auswertung "pro Person" und kein Nachvollziehen
  einzelner Antworten.
- Abhängig vom E-Mail Provider und E-Mail Client sind die Verbindungsdetails des Tracking-Pixels nicht zuverlässig. So benutzen viele Anbieter eine Proxy um die Daten zu laden oder blockieren deren Inhalt sofort. 
