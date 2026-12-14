# Technischer Start – SkillTree

Diese Anleitung richtet die echte Anmeldung und die serverseitige XP-API ein. Bis alle Schritte erledigt sind, bleibt die Anwendung im lokalen Demo-Modus.

## 1. Firebase-Projekt

1. Lege ein Firebase-Projekt an.
2. Registriere eine Web-App und kopiere deren Web-Konfiguration.
3. Aktiviere unter Authentication → Sign-in method die E-Mail/Passwort-Anmeldung.
4. Aktiviere E-Mail-Verifizierung in den Authentication-Einstellungen.
5. Erstelle eine Realtime Database in der gewünschten Region.
6. Übertrage `firebase/database.rules.json` als Datenbankregeln.

**Wichtig:** Die Regeln sind absichtlich deny-by-default. Browser dürfen keine Benutzerprofile, XP, Abschlüsse oder Planrechte direkt schreiben. Alle vertrauenswürdigen Schreibvorgänge laufen über die Worker-API.

## 2. Firebase-Web-Konfiguration

Kopiere `firebase/config.example.js` nach `firebase/config.js` und setze die Web-App-Werte ein. `config.js` enthält nur öffentliche Firebase-Web-Konfigurationswerte, niemals private Schlüssel.

## 3. Service Account für die Worker-API

Erstelle in Google Cloud/Firebase einen dedizierten Service Account mit minimal notwendigen Berechtigungen für die Realtime Database. Lade einen privaten Schlüssel nur lokal herunter und setze ihn als Cloudflare Worker Secret. Teile ihn niemals im Chat, Repository oder Frontend.

Cloudflare Secrets:
- `FIREBASE_CLIENT_EMAIL`
- `FIREBASE_PRIVATE_KEY` (PEM; als Secret speichern)
- `FIREBASE_PROJECT_ID`

Setze `FIREBASE_PROJECT_ID` auch in `wrangler.toml`. Passe die RTDB-URL in `worker/index.js` an, falls deine Datenbank nicht auf dem Standardhost `PROJECT-default-rtdb.firebaseio.com` liegt.

## 4. Worker bereitstellen

1. Installiere Node.js und npm.
2. Führe `npm install` aus.
3. Führe `npx wrangler login` aus.
4. Setze Secrets mit `npx wrangler secret put FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` und `FIREBASE_PROJECT_ID`.
5. Passe `APP_ORIGIN` an.
6. Deploye mit `npm run deploy`.

Prüfe anschließend `/api/health`.

## 5. Sicherheitsmodell

- Firebase-ID-Tokens werden serverseitig mit Googles Secure-Token-JWKS geprüft.
- Der Worker prüft Projekt-Aussteller und Audience.
- XP-Belohnungen werden ausschließlich aus einer serverseitigen Challenge-Liste übernommen. Der Client darf keine XP-Zahl übergeben.
- Jeder Challenge-Abschluss wird pro Nutzer nur einmal angelegt. ETag/If-Match verhindert konkurrierende doppelte Einträge.
- XP und Level werden aus dem Abschluss-Ledger berechnet, nicht aus einem vom Client beschreibbaren Zähler.
- Datenbankregeln verweigern direkten Clientzugriff.
- E-Mail-Verifizierung wird vor Challenge-Belohnungen verlangt.

## 6. Noch nicht produktionsfertig

Vor einer öffentlichen Veröffentlichung sind mindestens erforderlich:
- vollständige Datenschutz-/Impressums-/Nutzungsbedingungen und Consent-Konzept
- Rate Limiting, Abuse-Schutz und Monitoring
- Datenbank-URL/Region verifizieren
- E-Mail-Verifikation und Passwort-Reset testen
- Challenge-Nachweise und Moderation entwickeln
- Account-Löschung und Datenexport implementieren
- Backup-/Recovery-Konzept testen
- Premium-Entitlements serverseitig integrieren
- Sicherheitsreview und Tests

Die API behandelt Selbstbestätigungen aktuell als `self_reported`; sie sind kein unabhängiger Kompetenznachweis. Noch keine echten Zahlungen aktivieren.
