# SkillTree

**Entdecke Fähigkeiten. Meistere Challenges. Entwickle dich weiter.**

SkillTree ist eine gamifizierte Lernplattform: Menschen bauen Fähigkeiten durch praktische Challenges auf, verfolgen ihren Fortschritt in Skill-Bäumen und sammeln XP.

## Aktueller Stand

Die erste Repository-Version ist ein interaktiver Frontend-Prototyp im lokalen Demo-Modus.

- Dashboard mit XP, Level, Fortschritt und Empfehlungen
- Challenge-Katalog mit Kategorien und Schwierigkeitsgraden
- Challenges abschließen und XP sammeln
- Skill-Bäume anlegen und Fortschritt visualisieren
- Erfolge und Statistiken
- Profil bearbeiten
- Free-, Plus- und Pro-Übersicht
- Lokale Speicherung über `localStorage`
- Responsive Layout für Desktop und Mobilgeräte

## Lokal starten

Einfach `index.html` im Browser öffnen oder das Repository mit einem statischen lokalen Server bereitstellen.

## Wichtige Hinweise

- Es gibt aktuell **keine Anmeldung, Cloud-Synchronisierung oder Zahlungsabwicklung**.
- Demo-Fortschritt wird ausschließlich lokal im Browser gespeichert und ist nicht geräteübergreifend.
- Plus/Pro sind Vorschau-Pläne. Es werden keine Zahlungen ausgelöst.
- XP-Vergabe und Challenge-Abschluss sind im Demo-Frontend nicht manipulationssicher. Vor einem öffentlichen Produkt müssen Belohnungen serverseitig validiert werden.
- Keine echten Nutzer- oder Zahlungsdaten in dieser Demo speichern.

## Geplante Architektur

- Frontend: HTML, CSS, JavaScript (PWA-fähig)
- Hosting: Cloudflare Pages
- API: Cloudflare Workers
- Authentifizierung: Firebase Authentication
- Datenbank: Firebase Realtime Database
- Keine kostenpflichtigen APIs als Voraussetzung

## Roadmap

1. Authentifizierung und Profile
2. Sichere Datenstruktur und Firebase Rules
3. Serverseitige Challenge-Abschlüsse und XP-Vergabe
4. Skill-Tree-Editor und Creator-Challenges
5. Community, Gruppen und Moderation
6. Export, Portfolio und Statistiken
7. Sichere Premium-Entitlements
8. Zahlungsanbieter erst nach rechtlicher und organisatorischer Klärung

## Lizenz

Noch nicht festgelegt.
