# Prozessautomatisierung mit KI – drei Testszenarien

Drei Abläufe aus dem Alltag eines technischen Großhändlers, jeweils gebaut, gemessen und mit ihren Grenzen beschrieben. Durchgehend gilt: Die KI bereitet vor, ein Mensch entscheidet überall dort, wo ein Fehler nach außen wirkt oder Geld kostet.

Selbst gewählte Testszenarien, keine Kundenaufträge. Die Beispielfirma *Kaiserstuhl Technikhandel GmbH* ist erfunden. P1 und P2 arbeiten nur mit synthetischen Testdaten. P3 liest echte Firmen-Websites: gemessen an 50 Firmen, deren Namen hier nicht genannt werden; Grenzfälle wie versteckte Anweisungen an die KI prüfen synthetische Test-Websites.

**Meine Rolle:** Ich entscheide, Claude Code setzt um. Anforderungen, Prüfregeln, Vorgaben für die Testfälle, Messung und Abnahme kommen von mir; Code und Testfälle habe ich mit Claude Code umgesetzt.

**Wo anfangen?** Für den schnellen Überblick den Steckbrief des Projekts (eine Seite), für die Technik die README im Projektordner.

| Projekt | Was es tut | Gemessen |
|---|---|---|
| [P1 Posteingang](p1-posteingang/) | verteilt ein Sammelpostfach in Abteilungsordner und legt für Produktanfragen Antwortentwürfe aus dem eigenen Katalog an; senden kann nur ein Mensch | 98,8 % richtig eingeordnet (85 von 86 zurückgehaltenen Test-E-Mails) |
| [P2 Auftragserfassung](p2-auftragserfassung/) | liest Bestellungen aus E-Mail und PDF und legt einen Auftragsentwurf im ERP an; buchen kann nur ein Mensch | 23 von 31 Testbestellungen als fertiger Auftragsentwurf, 19 davon vollständig richtig; die 4 fehlerhaften hatte das System alle zur Prüfung markiert (Gemini und Claude) |
| [P3 Vorqualifizierung](p3-vorqualifizierung/) | stuft Firmen anhand ihrer Website ein, mit einem wörtlichen Zitat zu jeder Wertung; den Kontakt nimmt der Vertrieb auf | von 25 von Hand eingestuften Firmen 20 selbst eingestuft, alle 20 wie von Hand; die übrigen 5 zur Prüfung vorgelegt |

**In jedem Projektordner:** README (Ablauf, Datenschutz, Testvorgehen, Grenzen) · Messkarte · Steckbrief · Kurzanleitung · Code-Ausschnitte

## Video und Code

Zu jedem Projekt gibt es ein Video von zwei bis drei Minuten; es ist in meinen Bewerbungsunterlagen verlinkt. Der vollständige Code ist privat. Im persönlichen Gespräch zeige ich ihn gern am eigenen Laptop.

## Werkzeuge

- **P1:** n8n · Microsoft Graph · Python (FastAPI) · Docker · PostgreSQL mit pgvector · Presidio und GLiNER (Pseudonymisierung) · Gemini, OpenAI, Claude (austauschbar)
- **P2:** n8n · Microsoft Graph · Python (FastAPI) · Docker · PostgreSQL · ERPNext · HubSpot · Gemini, OpenAI, Claude, Ollama (austauschbar)
- **P3:** Python · OpenAI (strukturierte Ausgabe) · Pseudonymisierung lokal (GLiNER) · SQLite · HTML-Bericht

Stand: Dezember 2026
