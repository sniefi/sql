# Plan: Online-Lagerverwaltung (Inventory Management Web App)

## Context

Neues Projekt von Grund auf. Ein kleines Unternehmen benötigt ein webbasiertes Lagerverwaltungstool mit MySQL-Datenbank, gehostet auf einem Hetzner VPS. Es gibt ein Hauptlager und beliebige Mitarbeiterlager. Alle Bewegungen werden als unveränderliche Buchungssätze gespeichert; der Lagerstand wird daraus berechnet.

**Besondere Anforderungen:**
- Buchungsmasken (Ein-/Auslagerung, Umlagerung) müssen am Mobiltelefon komfortabel bedienbar sein
- Einfacher Passwortschutz/Login; pro Gerät nur einmalige Anmeldung nötig (persistente Session via "Remember me")

---

## Tech Stack

| Schicht | Technologie | Begründung |
|---|---|---|
| Backend | Python 3.12 + Flask | Einfach, kein Build-Step, gut wartbar |
| Templating | Jinja2 (in Flask enthalten) | Server-seitiges HTML, kein JS-Framework nötig |
| Interaktivität | HTMX via CDN | Autocomplete + bedingte Felder ohne eigenes JS |
| CSS | Bootstrap 5 via CDN | Professionelles UI, mobiloptimiert, kein Build-Pipeline |
| Auth | Flask-Login + "Remember me" | Einfache Session, 30 Tage Cookie pro Gerät |
| Datenbank | MySQL 8.0 (Docker) | Vom User vorgegeben |
| Deployment | Coolify (auf Hetzner) | Bereits installiert, GitHub-Integration, TLS automatisch |
| Datenbank | MySQL bereits vorhanden | Eigener Docker-Container auf dem Server |

---

## Datenbankschema

**`article`** – Stammdaten Artikel
- `id` INT PK AUTO_INCREMENT
- `article_id` VARCHAR(64) UNIQUE – benutzerdefinierter Artikelcode
- `name` VARCHAR(255)
- `unit` VARCHAR(32) DEFAULT 'Liter'
- `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP

**`warehouse`** – Lager (Haupt- und Mitarbeiterlager)
- `id` INT PK AUTO_INCREMENT
- `name` VARCHAR(255) UNIQUE
- `type` ENUM('main', 'employee')
- `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP
- Seed: `INSERT INTO warehouse (name, type) VALUES ('Hauptlager', 'main')`

**`booking`** – alle Lagerbewegungen (eine Tabelle für alle Buchungsarten)
- `id` INT PK AUTO_INCREMENT
- `booking_type` ENUM('Einkauf', 'Abgang', 'Umlagerung')
- `article_id` INT FK → article
- `quantity` DECIMAL(12,4)
- `purchase_price` DECIMAL(10,4) NULL – nur bei Einkauf
- `source_warehouse_id` INT FK → warehouse NULL
- `target_warehouse_id` INT FK → warehouse NULL
- `abgang_destination` ENUM('Eigenbedarf', 'Kunde') NULL
- `customer_name` VARCHAR(255) NULL – Freitext bei Abgang→Kunde
- `is_billed` TINYINT(1) DEFAULT 0 – Verrechnet-Flag für Eigenbedarf
- `billed_at` DATETIME NULL
- `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP
- CHECK: Abgang muss `abgang_destination` haben; Kunde muss `customer_name` haben

**`v_stock` View** – Lagerstand live aus Buchungen berechnet (kein eigener Snapshot):
```sql
SUM(CASE WHEN target_warehouse_id = w.id THEN quantity
         WHEN source_warehouse_id = w.id THEN -quantity END)
```

---

## Projektstruktur

```
/
├── Dockerfile                 ← Coolify baut und deployed daraus
├── .env.example               ← Vorlage; echte Werte werden in Coolify-UI eingetragen
├── mysql/
│   └── init.sql              ← Schema + Seed-Daten (einmalig auf bestehendem MySQL ausführen)
└── app/
    ├── requirements.txt       ← flask, flask-sqlalchemy, flask-migrate, flask-login, pymysql, gunicorn, bcrypt
    ├── wsgi.py
    └── app/
        ├── __init__.py        ← create_app() Factory
        ├── config.py
        ├── extensions.py      ← db, migrate
        ├── models/
        │   ├── article.py
        │   ├── warehouse.py
        │   └── booking.py     ← Kernmodell mit Business-Logik
        ├── routes/
        │   ├── auth.py         ← Login/Logout
        │   ├── articles.py
        │   ├── warehouses.py
        │   ├── bookings.py    ← komplexeste Route
        │   └── reports.py
        ├── templates/
        │   ├── base.html         ← Bootstrap Navbar (responsiv, Hamburger-Menü)
        │   ├── login.html        ← Login-Formular mit "Angemeldet bleiben"
        │   ├── articles/
        │   ├── warehouses/
        │   ├── bookings/
        │   │   ├── incoming.html   ← Einkauf-Formular
        │   │   └── outgoing.html   ← Abgang/Umlagerung (HTMX-bedingte Felder)
        │   └── reports/
        │       ├── stock_overview.html
        │       ├── employee_detail.html  ← Eigenbedarf + Verrechnet-Checkbox
        │       └── outgoing_report.html  ← Filter-Liste
        └── helpers/
            └── autocomplete.py
```

---

## Routen

### Stammdaten
| Route | Beschreibung |
|---|---|
| GET/POST `/articles/new` | Artikel anlegen |
| GET `/articles` | Artikelliste |
| GET/POST `/warehouses/new` | Mitarbeiterlager anlegen |

### Buchungsmasken
| Route | Beschreibung |
|---|---|
| GET/POST `/bookings/incoming` | Einlagerung (Einkauf → Hauptlager) |
| GET/POST `/bookings/outgoing` | Abgang / Umlagerung (HTMX-bedingte Felder) |

### HTMX-Endpunkte (HTML-Fragmente)
| Route | Beschreibung |
|---|---|
| GET `/api/articles/search?q=` | Datalist-Optionen für Artikel-Autocomplete |
| GET `/api/customers/search?q=` | Datalist-Optionen für Kunden-Autocomplete |

### Auswertungen
| Route | Beschreibung |
|---|---|
| GET `/reports/stock` | Lagerstand je Lager und Artikel |
| GET `/reports/employee/<id>` | Mitarbeiterlager-Detail: Eigenbedarf-Abgänge + Verrechnet |
| POST `/reports/employee/<id>/bill/<booking_id>` | Verrechnet-Flag togglen (HTMX) |
| GET `/reports/outgoing` | Abgangsliste mit Filtern (Jahr, Lager, Buchungsart, Kunde) |

---

## Login & Passwortschutz

- **Flask-Login** für Session-Management
- Passwort wird als Umgebungsvariable (`APP_PASSWORD`) in Coolify hinterlegt – kein eigenes User-Management nötig
- Login-Formular mit "Angemeldet bleiben"-Checkbox → setzt Cookie mit 30 Tagen Laufzeit
- Alle Routen außer `/login` sind geschützt (`@login_required`)
- Passwort-Hash in der `.env` (bcrypt), kein Klartext

**Route:**
| Route | Beschreibung |
|---|---|
| GET/POST `/login` | Login-Formular |
| GET `/logout` | Session beenden |

---

## Mobile-Optimierung

**Buchungsmasken** (das Wichtigste am Handy) werden speziell behandelt:
- Bootstrap 5 ist von Haus aus responsive – alle Formularfelder fullwidth auf kleinen Screens
- Große Touch-Targets: `form-control-lg` für alle Inputs und Buttons
- Zahlen-Inputs für Menge und Preis: `inputmode="decimal"` → öffnet Ziffernblock am Handy
- Artikel-Auswahl: `<datalist>` funktioniert nativ auf iOS/Android
- Buchungsmasken als eigene, schlanke Seiten – keine Seitenleiste, kein Overhead auf dem Handy
- Navigation: Bootstrap Navbar mit Hamburger-Menü auf kleinen Screens
- Auswertungen (Reports) sind Sekundär – lesbar, aber nicht primary mobile use case

---

## Kernlogik

**Lagerstandberechnung:** Immer aus `v_stock`-View berechnet, kein separater Snapshot. Verhindert Synchronisierungsfehler.

**Buchungslogik:**
- Einkauf: `source=NULL`, `target=Hauptlager`
- Abgang: `source=Ausgangslager`, `target=NULL`, `abgang_destination` Pflicht
- Umlagerung: `source=Hauptlager`, `target=Mitarbeiterlager`

**Verrechnet-Workflow:** Eigenbedarf-Abgänge auf Mitarbeiterlager erscheinen in `employee_detail.html` mit Checkbox. HTMX-POST setzt `is_billed=1` und versteckt die Zeile sofort (HTMX tauscht `<tr>` gegen leeren String).

**Autocomplete:** HTML `<datalist>` + HTMX `hx-trigger="input changed delay:300ms"` → kein eigenes JavaScript nötig.

---

## Repository-Setup (Voraussetzung)

1. Neues GitHub-Repo anlegen unter `sniefi/lagerverwaltung` auf github.com
2. Claude Code neu verbinden mit diesem Repo (git connection)
3. Dann: Code-Implementierung und Pushes in dieses neue Repo

---

## Deployment auf Hetzner via Coolify

Coolify ist bereits installiert – kein manuelles Docker-Setup nötig.

1. In Coolify: neue App anlegen → GitHub-Repo `sniefi/lagerverwaltung` verbinden
2. Build-Methode: Dockerfile (liegt im Repo-Root)
3. Umgebungsvariablen in Coolify-UI eintragen:
   - `DATABASE_URL` → Verbindung zum bestehenden MySQL-Docker
   - `SECRET_KEY` → zufälliger langer String
4. Schema einmalig ausführen: `mysql/init.sql` auf dem bestehenden MySQL-Container via SSH
5. Coolify deployt automatisch bei jedem Push auf `main`
6. TLS/HTTPS: Coolify erledigt das automatisch (Let's Encrypt integriert)
7. Updates: einfach `git push` → Coolify baut und deployt automatisch

---

## Verifikation / Test

1. `docker compose up -d` → App startet ohne Fehler
2. Artikel anlegen → erscheint in Artikelliste
3. Mitarbeiterlager anlegen → erscheint in Lagerauswahl
4. Einkauf buchen → Lagerstand `/reports/stock` zeigt Menge auf Hauptlager
5. Umlagerung buchen → Menge verschiebt sich auf Mitarbeiterlager
6. Abgang (Eigenbedarf) vom Mitarbeiterlager → erscheint in Employee-Detail
7. Verrechnet-Checkbox klicken → Zeile verschwindet
8. Abgang (Kunde) → erscheint in `/reports/outgoing` mit Kundenname
9. Filter in `/reports/outgoing` testen (Jahr, Buchungsart, Kunde)

---

## Kritische Dateien (Implementierungsreihenfolge)

1. `mysql/init.sql` – Schema-Grundlage
2. `docker-compose.yml` + `app/Dockerfile` – Umgebung
3. `app/app/models/booking.py` – Kernmodell
4. `app/app/routes/bookings.py` – komplexeste Logik
5. `app/app/templates/bookings/outgoing.html` – HTMX-Formular
6. `app/app/routes/reports.py` + Templates – Auswertungen
