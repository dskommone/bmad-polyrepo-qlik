<!-- bmad:context -->
<!-- Verified 2026-12-06 against 2f68564. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## bmad-polyrepo-qlik

Qlik-Sense-App (Client-Managed, on premise), die Daten aus `statistik` anzeigt (Spring-Boot-Anwendung, schreibt Statistik-Events aus RabbitMQ nach PostgreSQL). Noch kein Inhalt im Repo. Dieses Repo ist ein Submodul von `bmad-polyrepo`; Planung liegt im Workspace unter `../_bmad-output/`. Das Schwesterrepo liegt unter `../statistik/`.

## Policy

- Kein Zugriff auf den Qlik-Server: Änderungen nur als Dateien im Repo, Laden und Prüfen in Qlik macht ein Mensch.
- Zugangsdaten (Datenbank, Qlik) nie committen.

## Running and verifying

- TODO nach dem ersten Inhalt: Befehle zum Laden und Prüfen der App eintragen. Keine Befehle raten.

## Conventions that differ from defaults

- Die App liest direkt aus der PostgreSQL-Datenbank von `statistik`, nicht über eine Schnittstelle. Tabellen und Spalten dort nachlesen statt raten: das Schema gehört `statistik`, und eine Änderung dort bricht diese App.

<!-- /bmad:context -->
