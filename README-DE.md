# E-Commerce Demo API

[English](README.md) | [正體中文](README-zh.md) | [Deutsch](README-DE.md)

Eine E-Commerce-Backend-API als Demo/Boilerplate, entwickelt mit Node.js, Express.js, PostgreSQL, Drizzle ORM und Supabase. Das Projekt enthält Produkt- und Kategorieverwaltung, Benutzerauthentifizierung, Warenkorb, Bestellverwaltung, Datenbankmigrationen, Seed-Daten, Tests sowie einen noch unvollständigen mehrsprachigen serverseitig gerenderten Storefront-Bereich.

Dieses Repository ist als Lernprojekt und Boilerplate gedacht, nicht als produktionsreife Commerce-Plattform.

## 🚀 Funktionen

### Kern E-Commerce-Funktionalität
- **Produktverwaltung**: CRUD-Operationen, Kategorien, Lagerverfolgung
- **Benutzerauthentifizierung**: Registrierung, Anmeldung, Refresh-Token, Profilverwaltung
- **Warenkorb**: Artikel hinzufügen/entfernen, Mengenverwaltung
- **Bestellverwaltung**: Bestellungen aufgeben, Bestellhistorie, Statusverfolgung
- **Mock-Zahlungsstatus**: Simulierte Zahlungsstatus für Demo-Zwecke
- **Mehrsprachige Inhalte**: Übersetzungstabellen und Locale-Dateien für Englisch, Traditionelles Chinesisch und Deutsch

### Technische Funktionen
- **RESTful API-Design**: Versionierte Endpunkte unter `/api/v1`
- **Drizzle ORM**: Typbewusste Schema-Definitionen und Query Builder
- **Datenbank-Migrationen**: SQL-Migrationsdateien, verwaltet mit node-pg-migrate
- **Authentifizierung**: JWT-Authentifizierungs-Middleware; Schema-Design ist Supabase-kompatibel
- **Request-Validierung**: Eingabevalidierung und Bereinigung
- **Fehlerbehandlung**: Zentralisierte Fehlerbehandlungs-Middleware
- **Tests**: Umfassende Testsuite mit Jest und Supertest
- **Mock-Daten**: Eingebaute Testdaten für Demo-Zwecke

## 🛠️ Tech-Stack

- **Backend**: Node.js, Express.js
- **Datenbank**: PostgreSQL (lokal, selbst gehostet oder Supabase)
- **Authentifizierung**: JWT mit Supabase-kompatiblem Schema-Design
- **ORM**: Drizzle ORM (schema-orientiert)
- **Tests**: Jest, Supertest
- **Paketmanager**: pnpm
- **Containerisierung**: Docker & Docker Compose
- **Migration**: node-pg-migrate

## 📦 Schnellstart

### Voraussetzungen
- Node.js 16+ (Node.js 18 oder höher empfohlen)
- pnpm
- PostgreSQL mit Supabase-Auth-Schema für die mitgelieferten Migrationen

### Installation

1. **Repository klonen**
   ```bash
   git clone https://github.com/tboydar/nodejs-express-supabase-api-boilerplate.git
   cd nodejs-express-supabase-api-boilerplate
   ```

2. **Abhängigkeiten installieren**
   ```bash
   pnpm install
   ```

3. **Umgebung einrichten**
   ```bash
   [ -f .env ] || cp .env.example .env
   ```

   Setzen Sie `DATABASE_URL` in der lokalen Kopie der [Vorlage](.env.example) auf eine eigene Entwicklungsdatenbank. Erzeugen Sie jeweils einen eigenen Zufallswert für `JWT_SECRET` und `JWT_REFRESH_SECRET`. Bewahren Sie privilegierte Schlüssel außerhalb von Git und Client-Code auf.

4. **Datenbankschema prüfen**

   Die [erste Migration](migrations/001_initial_schema.sql) verweist auf `auth.users`. Diese Tabelle fehlt in der mitgelieferten Compose-Datenbank. Das [Benutzermodell](src/models/users.js) erwartet zusätzlich eine Tabelle namens `users`. Prüfen Sie diese Unterschiede vor dem Test der Anmeldung.

5. **Migrationen ausführen und Demo-Daten laden**
   ```bash
   pnpm migrate:up
   pnpm db:seed
   ```

6. **Entwicklungsserver starten**
   ```bash
   pnpm dev
   ```

Der Health-Check ist unter `http://localhost:3000/health` verfügbar; API-Routen liegen unter `http://localhost:3000/api/v1`.

### Vorhandene Drizzle-Snapshots

Drizzle ORM 0.45 verwendet hier Drizzle Kit 0.31. Falls lokal Snapshots von Kit 0.20 vorhanden sind, sichern Sie `drizzle/` und führen Sie vor `pnpm db:generate` einmal `pnpm exec drizzle-kit up` aus. Bei einem frischen Klon entfällt dieser Schritt.

Verwenden Sie `pnpm migrate:up` für die SQL-Dateien in [migrations/](migrations/) einschließlich Zugriffsregeln und Funktionen. Der optionale Befehl `pnpm db:migrate` führt `drizzle-kit push` für die konfigurierte Datenbank aus. Prüfen Sie die vorgeschlagenen Änderungen zuerst in einer temporären Testdatenbank.

## 🔧 Verfügbare Skripte

```bash
# Entwicklung
pnpm dev                    # Entwicklungsserver starten
pnpm start                  # Produktionsserver starten

# Datenbank
pnpm migrate:up            # Datenbank-Migrationen ausführen
pnpm migrate:down          # Letzte Migration rückgängig machen
pnpm migrate:create        # Neue Migration erstellen
pnpm db:seed               # Datenbank mit Mock-Daten befüllen

# Drizzle ORM
pnpm db:generate           # Drizzle-Schema generieren
pnpm db:migrate            # Schema-Änderungen übertragen
pnpm db:studio             # Drizzle Studio öffnen

# Tests
pnpm test                   # Alle Tests ausführen
pnpm test:watch            # Tests im Watch-Modus ausführen
pnpm test:coverage         # Tests mit Coverage-Bericht ausführen

# Code-Qualität
pnpm lint                  # ESLint ausführen
pnpm lint:fix              # Linting-Probleme beheben
pnpm format                # Code mit Prettier formatieren

# Docker
docker-compose up          # API + Postgres starten
docker-compose down        # Container stoppen
```

## 📚 API-Dokumentation

### Basis-URL
```
http://localhost:3000/api/v1
```

### Authentifizierung
Die meisten Endpunkte erfordern Authentifizierung. Fügen Sie das JWT-Token im Authorization-Header hinzu:
```
Authorization: Bearer <ihr-jwt-token>
```

### Endpunkt-Übersicht

#### Produkte
- `GET /products` - Produkte auflisten (unterstützt Paginierung, Filterung)
- `GET /products/:id` - Produktdetails abrufen
- `POST /products` - Produkt erstellen (nur Admin)
- `PUT /products/:id` - Produkt aktualisieren (nur Admin)
- `DELETE /products/:id` - Produkt löschen (nur Admin)

#### Kategorien
- `GET /categories` - Alle Kategorien auflisten
- `GET /categories/:id/products` - Produkte nach Kategorie abrufen

#### Authentifizierung
- `POST /auth/register` - Benutzerregistrierung
- `POST /auth/login` - Benutzeranmeldung
- `GET /auth/profile` - Benutzerprofil abrufen
- `PUT /auth/profile` - Benutzerprofil aktualisieren

#### Warenkorb
- `GET /cart` - Warenkorb-Inhalt abrufen
- `POST /cart` - Artikel zum Warenkorb hinzufügen
- `PUT /cart/:itemId` - Artikelmenge im Warenkorb aktualisieren
- `DELETE /cart/:itemId` - Artikel aus Warenkorb entfernen

#### Bestellungen
- `POST /orders` - Neue Bestellung erstellen
- `GET /orders` - Benutzerbestellungen abrufen
- `GET /orders/:id` - Bestelldetails abrufen

## 🗄️ Datenbank-Schema

### Kern-Tabellen
- **products** - Produktinformationen, Preise, Lagerbestand
- **categories** - Produktkategorien
- **profiles** - Benutzerprofile (erweitert Supabase auth.users)
- **cart_items** - Warenkorb-Artikel
- **orders** - Bestellinformationen
- **order_items** - Bestellpositionen

### Drizzle ORM Vorteile
- **Schema-orientiert** - Zentrale Tabellendefinitionen für konsistente Datenzugriffe
- **Performance** - SQL-nahe Performance mit optimierten Abfragen
- **Entwicklererfahrung** - Ausgezeichnete Autovervollständigung und Drizzle Studio
- **Flexibilität** - Unterstützt komplexe Abfragen und native SQL

## 📁 Projektstruktur

```text
.
├── src/
│   ├── config/          # Umgebungs-, Datenbank-, Drizzle- und Supabase-Konfiguration
│   ├── controllers/     # Request-Handler für Auth, Produkte, Warenkorb und Bestellungen
│   ├── middleware/      # Authentifizierung, Validierung, i18n und Fehlerbehandlung
│   ├── models/          # Drizzle-Schema und Datenzugriffsmodelle
│   ├── routes/          # API- und serverseitig gerenderte Web-Routen
│   ├── utils/           # JWT-Hilfsfunktionen
│   ├── views/           # EJS-Layouts, -Seiten und -Partials
│   └── index.js         # Einstiegspunkt der Express-Anwendung
├── migrations/          # SQL-Datenbankmigrationen
├── seeds/               # Demo-Seed-Daten
├── tests/               # Jest-Modell- und Integrationstests
├── scripts/             # Setup- und Test-Hilfsskripte
├── locales/             # i18n-Locale-Dateien
├── docker-compose.yml   # Lokale PostgreSQL/API-Services
├── Dockerfile           # Container-Image-Definition
└── .env.example         # Umgebungsvariablen-Vorlage
```

## 🐳 Docker-Hinweise

Der PostgreSQL-Service kann allein für Experimente gestartet werden – oder für die Entwicklung, nachdem die unten beschriebene Schema-Diskrepanz behoben wurde:

```bash
docker compose up -d postgres
docker compose down
```

Das Repository verwendet pnpm und enthält `pnpm-lock.yaml`; einige Docker- bzw. Helper-Skripte nutzen jedoch noch npm. Bis diese Paketmanager-Diskrepanz behoben ist, sollte der vollständige `docker-compose up`-Workflow für die API als experimentell gelten.

## ⚠️ Aktuell bekannte Implementierungslücken

Dieses Repository ist ein brauchbarer Ausgangspunkt, sollte aber erst nach Auflösung der folgenden Inkonsistenzen als durchgehend lauffähige Anwendung betrachtet werden:

- Die SQL-Migrationen verwenden ein Supabase-kompatibles `profiles`/`auth.users`-Design, während `src/models/users.js` eine separate `users`-Tabelle mit Passwort- und E-Mail-Verifizierungsspalten erwartet.
- Mehrere serverseitig gerenderte Routen verweisen auf noch nicht vorhandene EJS-Templates.
- Der vollständige Docker-/Helper-Script-Workflow mischt pnpm und npm, obwohl das Repository `pnpm-lock.yaml` als Lockfile enthält.
- Das Layout verweist auf `/js/app.js`, aber es ist derzeit kein entsprechendes öffentliches JavaScript-Asset enthalten.
- Die Jest-Konfiguration ist sowohl in `jest.config.js` als auch im `jest`-Schlüssel in `package.json` doppelt vorhanden; Jest beendet sich daher bereits vor der Testausführung, bis eine Quelle ausgewählt oder entfernt wird.
- ESLint meldet derzeit fehlende Imports in `src/models/categories.js` und `src/models/profiles.js` sowie weitere Unused-Variable-Fehler.

## 🧪 Tests

Die Tests verwenden eine reale PostgreSQL-Datenbank über Drizzle. Erstellen Sie vor dem Ausführen eine Testdatenbank und konfigurieren Sie eine Test-`DATABASE_URL`.

Vollständige Testsuite ausführen:
```bash
pnpm test
```

Tests im Watch-Modus während der Entwicklung ausführen:
```bash
pnpm test:watch
```

Test-Coverage-Bericht generieren:
```bash
pnpm test:coverage
```

## 🚀 Deployment

### Umgebungsvariablen
```bash
# Datenbank
DATABASE_URL=postgresql://benutzername:passwort@localhost:5432/datenbank

# Supabase
SUPABASE_URL=https://ihr-projekt.supabase.co
SUPABASE_ANON_KEY=ihr-anon-key
SUPABASE_SERVICE_ROLE_KEY=ihr-service-role-key

# JWT
JWT_SECRET=
JWT_REFRESH_SECRET=

# App
PORT=3000
NODE_ENV=production
```

### Produktions-Deployment
1. Ihr Supabase-Projekt einrichten
2. Umgebungsvariablen konfigurieren
3. Datenbank-Migrationen ausführen
4. Mit Ihrer bevorzugten Plattform deployen (Vercel, Railway, etc.)

## 🛍️ E-Commerce-Features

### Produktsystem
- CRUD-Operationen für Produkte
- Kategorieverwaltung
- Lagerverfolgung und Warenwirtschaft
- Produktbilder und Galerie-Unterstützung
- SKU-Verwaltung

### Benutzerverwaltung
- Sichere Registrierung und Anmeldung
- Profilmanagement
- Rollenbasierte Zugriffskontrolle (Kunde, Admin)
- Adressverwaltung

### Warenkorb-System
- Artikel hinzufügen/entfernen
- Mengenverwaltung
- Persistente Warenkörbe
- Bestandsprüfung

### Bestellverwaltung
- Bestellerstellung aus Warenkorb
- Bestellstatus-Verfolgung
- Bestellhistorie
- Rechnungs- und Versandadressen

## 🤝 Beitragen

1. Repository forken
2. Feature-Branch erstellen (`git checkout -b feature/tolles-feature`)
3. Änderungen committen (`git commit -m 'Tolles Feature hinzufügen'`)
4. Branch pushen (`git push origin feature/tolles-feature`)
5. Pull Request öffnen

## 📝 Lizenz

Dieses Projekt deklariert die MIT-Lizenz in `package.json`; eine separate `LICENSE`-Datei ist derzeit nicht im Repository enthalten.

## 📧 Support

Für Support und Fragen öffnen Sie bitte ein Issue im GitHub-Repository.

---

**Hinweis**: Dies ist eine Demo-Anwendung mit Mock-Daten zu Demonstrationszwecken. Für den Produktionseinsatz implementieren Sie bitte ordnungsgemäße Zahlungsabwicklung, Sicherheitsmaßnahmen und Datenvalidierung.