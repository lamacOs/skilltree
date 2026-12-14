# SkillTree

**Entdecke Fähigkeiten. Meistere Challenges. Entwickle dich weiter.**

SkillTree ist eine Challenge-basierte Lernplattform. Fähigkeiten werden in Skill-Bäumen strukturiert, durch praktische Aufgaben trainiert und mit nachvollziehbarem Fortschritt sichtbar gemacht.

## Aktueller Stand

### Frontend
- Responsive Dashboard, Challenge-Katalog, Skill-Bäume, Erfolge und Statistiken
- Free-/Plus-/Pro-Produktübersicht (Premium noch ohne Zahlung)
- Firebase-E-Mail-Registrierung und Anmeldung
- E-Mail-Verifizierung und Passwort-Reset
- Abmeldung
- Dashboard lädt XP und Challenge-Abschlüsse über die API

### Backend
- Cloudflare Worker mit API-Routen
- Prüfung von Firebase-ID-Tokens
- Firebase Realtime Database REST-Anbindung über Service Account
- Serverseitige Challenge-Liste und XP-Belohnungen
- Einmalige Challenge-Abschlüsse mit ETag/If-Match
- XP und Level werden aus dem Abschluss-Ledger berechnet
- Firebase-Regeln sind standardmäßig geschlossen

## Setup

Folge vollständig der Anleitung in [docs/SETUP.md](docs/SETUP.md).

1. Firebase-Projekt, Authentication und Realtime Database einrichten.
2. `firebase/config.example.js` nach `firebase/config.js` kopieren und die Web-App-Werte eintragen.
3. Firebase-Datenbankregeln aus `firebase/database.rules.json` veröffentlichen.
4. Cloudflare Worker-Secrets für den dedizierten Firebase-Service-Account setzen.
5. `FIREBASE_PROJECT_ID`, `FIREBASE_DATABASE_URL` und `APP_ORIGIN` in `wrangler.toml` konfigurieren.
6. Mit `npm install`, `npx wrangler login` und `npm run deploy` bereitstellen.

## Sicherheitsgrenzen

- Niemals Service-Account-Schlüssel oder private Schlüssel committen oder im Browser verwenden.
- Firebase-Web-Konfigurationswerte sind keine Service-Account-Geheimnisse.
- Der Worker muss mit einem dedizierten Service Account mit minimal notwendigen DB-Rechten laufen.
- Challenge-Abschlüsse sind derzeit Selbstbestätigungen (`self_reported`), keine unabhängigen Kompetenznachweise.
- Die API braucht vor öffentlichem Einsatz Rate-Limits, Monitoring, Abuse-Schutz und Tests.
- Das Projekt ist noch nicht vollständig produktionsreif; insbesondere Datenschutz, Kontolöschung, Moderation, Backups und rechtliche Dokumente müssen vor öffentlichem Start ergänzt werden.

## Geplante Module

Community, Gruppen, Creator-Challenges, Portfolio, Export, differenzierte Verifikation, Premium-Entitlements und Moderation.