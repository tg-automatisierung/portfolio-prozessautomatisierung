# Bestellungen aus E-Mail und PDF ins ERP – die KI erfasst, der Mensch bucht

Bestellungen kommen per E-Mail, oft mit PDF im Anhang, jedes in einem anderen Layout. Das System liest sie aus, **gleicht Kunde und Artikel über drei Systeme hinweg ab** (Postfach, CRM HubSpot, ERP ERPNext) und legt einen **Auftragsentwurf** im ERP an. Eine Ampel sagt dem Innendienst, wie viel Prüfung nötig ist: **grün** – Entwurf vollständig, ohne Abweichung, **gelb** – Entwurf mit markierten Hinweisen, **rot** – kein Entwurf, Aufgabe zur Erfassung von Hand. **Gebucht wird nur vom Menschen:** Das System hat im ERP technisch kein Recht zu buchen. Nach dem Buchen erscheint eine Notiz an der Firma im CRM, und was der Mensch am Entwurf geändert hat, fließt in eine Statistik.

Die Bestellungen kommen aus dem Ordner **Vertrieb/Bestellungen**, den das Projekt P1 (Posteingang vorsortieren) füllt. Beispielfirma ist die erfundene *Kaiserstuhl Technikhandel GmbH*, ein technischer Großhändler (Befestigungstechnik, Werkzeug, Arbeitsschutz). Alle Daten sind synthetisch.

**Auf einer Seite:** [Steckbrief](docs/steckbrief.md) · **Für Anwender:** [Kurzanleitung](docs/kurzanleitung.md) · **Code:** [drei Ausschnitte](docs/code-ausschnitte.md) · **Video (2½ Minuten):** in den Bewerbungsunterlagen verlinkt

## Messkarte

Gemessen auf **31 Messfällen**, die bei der Entwicklung nicht verwendet wurden (Soll: 10 grün, 13 gelb, 8 rot; dazu 15 Übungsfälle zum Entwickeln), mit dem Standardmodell Gemini 3.5 Flash Lite über den vollständigen Weg (n8n, CRM-Abfrage, Dienst):

| | |
|---|---|
| **Auftragsentwürfe** | **23 von 31** Bestellungen lagen als fertiger Entwurf vor, **19 davon vollständig richtig; die 4 fehlerhaften waren alle zur Prüfung markiert** (Claude ebenso, OpenAI 18 und 5). Die übrigen 8, etwa Scans und unbekannte Absender, gingen alle richtig an die Erfassung von Hand |
| **Grüne Aufträge richtig** (Kunde, Bestellnummer, Termin, Adresse und jede Position) | **100 %** bei allen drei Cloud-Modellen: Gemini 7 von 7, OpenAI und Claude je 6 von 6 |
| **Ampel wie im Soll** | **83,9 %** (26 von 31) |
| **Feldgenauigkeit** | Kopf (Bestellnummer, Wunschtermin, Lieferadresse) **98,6 %** · Positionen (Artikel und Menge) **95,4 %** |
| **Mit Hinweis oder zur Erfassung von Hand** (gelb und rot) | **77,4 %** (24 von 31), zwei Drittel davon (16) als fertiger Entwurf. Das Testset prüft absichtlich viele Grenzfälle: Schon fehlerfrei wären es 67,7 % |
| Kosten je Bestellung | 0 € in der kostenlosen Stufe · zum Listenpreis ≈ 0,1 Cent (Gemini) bzw. 0,03 Cent (OpenAI gpt-6-luna) |
| Laufzeit je Bestellung | Median 4,9 s (Gemini) · 1,9 s (Claude Haiku 5.5) · 3,3 s (OpenAI) |
| Zeit gegenüber Handarbeit | von Hand **3:06 min** je Bestellung, dabei 4 von 24 Positionen und eine Lieferadresse vergessen · fertigen Entwurf prüfen und korrigieren **1:42 min**, danach alles richtig (Stoppuhr, je 5 Bestellungen; 2:23 min, wenn eine neue Lieferadresse anzulegen ist) – rund **25 bis 45 % weniger Zeit** (eine Person, also eine Größenordnung) |
| Technische Fehler | 0 von 31 |

**Danach: eine Regel geändert und blind nachgemessen.** Vier Soll-grüne Fälle waren bei allen Modellen gelb – wegen zweier zu strenger Regeln des Dienstes, nicht wegen der KI. Die Regeln wurden geändert und mit **12 neuen Messfällen** geprüft, die ein separater KI-Agent ohne Kenntnis der Änderung geschrieben hatte und die vor der Änderung eingefroren wurden. **Ergebnis: Die Änderung hilft nur bei den bekannten Mustern.** Von den 36 neuen Ergebnissen (12 Fälle, drei Cloud-Modelle) wurde **eines** grün, 18 hätten es sein sollen; die übrigen 35 legte das System vorsichtig zur Prüfung vor (Gelb), darunter alle 18 mit echtem Widerspruch. Richtig gelesen waren 34, 34 und 35 von 36 Kopfdaten (Gemini, OpenAI, Claude) und **83,8 %** der Positionsangaben (62 von 74 je Modell), weniger als in der Schlussmessung. Wie verlässlich Grün ist, lässt sich mit einem einzigen grünen Ergebnis nicht belegen. Der Wert dieser Messung liegt woanders: Mit den alten Fällen allein hätte die Änderung wie ein Erfolg ausgesehen. Die nächsten Schritte stehen unter „Grenzen“.

Alle Zahlen in der Tabelle oben und im Anbietervergleich stammen aus der Schlussmessung **vor** dieser Änderung. Im Kontrolllauf danach (bekannte Fälle) war die Ampel bei 29, 28 und 27 von 31 wie im Soll (Gemini, OpenAI, Claude). Der bewusst unveränderte Maßstab zählt dort bei Gemini und OpenAI je einen grünen Auftrag als falsch, obwohl Ampel und Adresse stimmen – erklärt in der Messdoku.

## Ablauf

```mermaid
flowchart TD
    A[Ordner Vertrieb/Bestellungen<br/>Outlook.com] -->|n8n| B[Kunde suchen<br/>HubSpot]
    B --> C[Python-Dienst]
    C --> D[PDF-Text, Scan-Erkennung,<br/>Prüfregeln ohne KI]
    D --> E[KI liest aus<br/>festes Schema]
    E --> F[Abgleich mit ERPNext<br/>Kunde, Artikel, Bestand, Preis]
    F --> G{Ampel}
    G -->|grün / gelb| H[Auftragsentwurf<br/>mit Prüfhinweisen und PDF]
    G -->|rot| I[Aufgabe für den<br/>Innendienst]
    H --> J[Mensch prüft und bucht]
    J -->|Webhook| K[Korrekturen erfassen,<br/>Notiz in HubSpot]
    C --> L[(Ledger)]
    L --> M[Statistikseite]
```

1. **Kunde:** n8n sucht den Absender in HubSpot (Kontakt → Firma → ERP-Kundennummer). Unbekannte Absender, Firmen ohne Kundennummer oder gesperrte Kunden gehen auf rot.
2. **Prüfregeln ohne KI:** Scans, Fotos und andere Formate erkennt der Dienst selbst und schickt sie ohne KI-Aufruf auf rot. Eingeschleuste Anweisungen („Ignoriere alle vorherigen Anweisungen …“) fängt eine Regel ab, die KI meldet Verdachtsfälle zusätzlich.
3. **KI-Auslese:** Betreff, Mailtext und PDF-Text (mit Dateiname) gehen an das Modell, die Antwort muss einem festen Schema entsprechen (Bestellnummer, Wunschtermin, Lieferadresse, Positionen, Hinweise). Es gibt keine Vorlage je Layout; gemessen ist das mit PDFs wechselnder Layouts aus einem eigenen Generator.
4. **Abgleich mit dem ERP:** Jede Position wird einem Artikel zugeordnet (über Artikelnummer mit Gegenprüfung des Textes, sonst über den Text), Menge und Einheit umgerechnet, Bestand, Preis, Lieferadresse und Lieferfrist geprüft.
5. **Ampel nach festen Regeln im Code**, nicht nach der Meinung der KI. Jeder gelbe oder rote Grund steht als Satz im Entwurf, etwa „Pos. 2: Artikel unsicher zugeordnet – Kunde schrieb „…“ → 4732-V“.
6. **Anlegen:** n8n legt den Entwurf mit Kommentar und PDF an bzw. die Aufgabe – vorher wird jedes Mal gesucht, damit bei einer Wiederholung nichts doppelt entsteht.
7. **Rückmeldung:** Bucht der Mensch, meldet ERPNext das per signiertem Webhook. Der Dienst vergleicht Entwurf und gebuchten Auftrag (Korrekturen) und n8n legt eine Notiz an der Firma in HubSpot an (ohne Personendaten).

## Wo der Mensch entscheidet

| Automatisch (umkehrbar, intern) | Mensch |
|---|---|
| Entwurf oder Aufgabe im ERP anlegen | **jeden Auftrag buchen** – auch grüne |
| Prüfhinweise und PDF an den Entwurf hängen | gelbe Hinweise prüfen und korrigieren |
| Mail im Postfach mit einer Kategorie markieren | rote Fälle von Hand erfassen |
| Notiz in HubSpot nach dem Buchen | Entwurf verwerfen (löschen) |

Die Integration darf im ERP Aufträge anlegen und ändern, aber nicht buchen. Das ist über die Rollen in ERPNext erzwungen, nicht nur über den Ablauf.

## Anbietervergleich und lokales Modell

Dieselben 31 Messfälle, derselbe Code, Prompt und dasselbe Schema, am selben Tag; nur das Modell getauscht:

| Modell | Grüne Aufträge richtig | Ampel wie Soll | Kopf | Positionen | Kosten je Bestellung | Laufzeit (Median) |
|---|---|---|---|---|---|---|
| Gemini 3.5 Flash Lite (Standard, kostenlos) | **7 von 7** | 83,9 % | 98,6 % | 95,4 % | 0 € (Liste ≈ 0,1 Cent) | 4,9 s |
| OpenAI gpt-6-luna | **6 von 6** | 80,6 % | 98,6 % | 94,1 % | ≈ 0,03 Cent | 3,3 s |
| Claude Haiku 5.5 | **6 von 6** | 80,6 % | 98,6 % | 95,4 % | ≈ 0,05 Cent | 1,9 s |
| qwen3.5 4B (lokal) | 3 von 7 | 83,9 % | 79,7 % | 95,3 % | 0 € (Strom nicht gerechnet) | 10,4 s |
| nemotron-3-nano 4B (lokal) | 4 von 5 | 73,3 % | 93,9 % | 96,5 % | 0 € | 8,2 s |
| ministral-3 8B (lokal) | 4 von 7 | 83,9 % | 76,8 % | 96,7 % | 0 € | 59,3 s |

Kosten: Listenpreise der Anbieter in US-Dollar, umgerechnet mit dem EZB-Referenzkurs vom 20.11.2026. Lokal auf einer GTX 1660 Ti (6 GB) mit Ollama in Docker.

**Ergebnis:** Die drei Cloud-Modelle sind gleichauf; der Anbieter lässt sich je nach Preis, Geschwindigkeit oder Datenschutz austauschen, ohne Änderung am Ablauf. Standard ist Gemini, weil die Vorführungen in der kostenlosen Stufe nichts kosten. **Die gemessenen lokalen Modelle reichen für eine grüne Ampel ohne Menschen nicht:** Am häufigsten tragen sie die Firmenanschrift aus dem Briefkopf als Lieferadresse ein, und eines meldete eine eingeschleuste Anweisung grün. Wer lokal zuverlässigere Ergebnisse will, braucht deutlich größere Modelle und damit mehr Grafikspeicher – und sollte sie vorher mit denselben Messfällen messen. Größer allein ist keine Garantie: Das 8B-Modell war nicht besser als die beiden 4B-Modelle.

## Datenschutz

- Betreff, Mailtext, PDF-Text und der Dateiname des PDFs gehen an das gewählte KI-Modell. Es gibt in P2 **keine Pseudonymisierung**; der Datenschutz-Baustein ist das umschaltbare **lokale Modell** (siehe oben, mit den gemessenen Grenzen).
- Im Testbetrieb gehen nur freigegebene Testabsender an die KI, und nur synthetische Daten.
- **Für echte Kundendaten:** bezahlter Tarif ohne Training mit Kundendaten, Auftragsverarbeitungsvertrag (AVV), möglichst Verarbeitung in der EU. Kostenlose Stufen sind für Kundendaten in der Regel ungeeignet.
- n8n bewahrt erfolgreiche Läufe nicht auf (sonst lägen Mailtexte in der n8n-Datenbank): Es markiert sie am Ende als gelöscht und entfernt sie in einem Hintergrundlauf (Voreinstellung: alle 15 Minuten). **Fehlerläufe** bleiben zur Fehlersuche und können Teile von Mail und Anhang enthalten; n8n löscht sie nach seiner Voreinstellung nach 14 Tagen. SQLite überschreibt gelöschte Inhalte nicht sofort, für den Echtbetrieb gehört deshalb ein regelmäßiges `VACUUM` dazu.
- Die HubSpot-Notiz enthält nur Auftrag, Datum, Zahl der Positionen und Summe.

## Fehlerbehandlung – nichts scheitert still

- Jede Bestellung hat einen Vorgang im Ledger (Postgres) mit Zustand, Gründen, Kosten und Laufzeit. Vor jedem Anlegen wird gesucht: Eine Wiederholung legt nichts doppelt an und kostet keinen zweiten KI-Aufruf.
- Scheitert eine Bestellung dreimal, entsteht im ERP eine Aufgabe „technischer Fehler“ für den Innendienst; die Mail wird markiert.
- Ein Fehler-Workflow in n8n protokolliert jeden Fehler und legt höchstens eine Aufgabe je Workflow und Tag an. Sperre gegen überlappende Läufe.
- Webhooks aus dem ERP sind signiert (HMAC); eine falsche Signatur wird abgewiesen und gemeldet.

## Statistikseite

Aus dem Ledger: Aufträge nach Ampelfarbe im Verlauf, **warum Aufträge an den Menschen gehen** (Gründe der gelben und roten Aufträge nach Häufigkeit), was korrigiert wurde, Kosten und Laufzeit je Auftrag, offene Entwürfe, Fehler – und die **Korrekturquote grün**: der Anteil gebuchter grüner Entwürfe, an denen der Mensch vor dem Buchen etwas ändern musste. So zeigt der laufende Betrieb, wie verlässlich Grün ist.

Drei Ansichten: **Live-Betrieb**, **Übungsläufe** (Testset) und **Beispiel (Messung)** – die echten Ergebnisse der Schlussmessung (31 Testbestellungen, Gemini), nur die Eingangstage über vier Wochen verteilt; grüne und gelbe gelten als gebucht, als Korrektur zählt die Abweichung vom Soll (Korrekturquote grün dort 0 %). Die Seite kennzeichnet die Beispielansicht sichtbar. Sie zeigt im Video, wie die Seite im Betrieb gefüllt aussieht, ohne Zahlen zu erfinden.

## Testvorgehen

- **Testset:** 15 Übungsfälle (Entwicklung) und 31 Messfälle (nur Messung), synthetisch, nach Vorgaben mit Claude Code erstellt, mit Soll für Ampel, Gründe, Kopf und Positionen. Dazu 12 blinde Messfälle für die Nachmessung nach der Regeländerung. 30 erfundene Kunden, 51 Artikel. Layouts: Tabelle, Brief, Formular, zweiseitig, nur Mailtext, Scan, Scan mit Texterkennung, Foto.
- **Einzeln geschriebene Grenzfälle:** eingeschleuste Anweisung ohne bekanntes Muster, Widerspruch zwischen Mail und PDF, zwei Fassungen derselben Bestellung, AGB als zweites PDF, Doppelbestellung, unbekannter Absender, Firma ohne Kundennummer, Preisabweichung, knapper Bestand, Einheiten umrechnen, Lieferadresse nicht hinterlegt, Kundenhinweis („neue Rechnungsadresse“).
- **Messregeln:** Kein Modell hatte die Messfälle vorher gesehen; Prompt, Schwellen und Regeln wurden nicht an ihnen ausgerichtet. Je Modell ein Lauf, Code-, Prompt- und Schema-Stand per Prüfsumme in jeder Ergebnisdatei festgehalten, ein Vergleichsskript warnt bei Abweichungen.
- **Ende-zu-Ende-Test** im echten Postfach und ERP: Entwurf, Aufgabe, Buchen mit und ohne Korrektur, Verwerfen, HubSpot-Notiz, Dienst-Ausfall, Wiederholung ohne Doppel.
- Über 1.200 automatische Tests (Dienst 1.112, Einrichtung 56, Skripte und n8n-Code-Knoten 58, gegen ERPNext/HubSpot/n8n 13).

## Grenzen

- **Scans, Faxe und Fotos** werden erkannt und gehen auf rot (Erfassung von Hand); sie werden nicht ausgelesen. Eine Texterkennung wäre ein Ausbau.
- **Alle PDFs stammen aus einem eigenen Generator.** Gelesen wird ohne Layout-Vorlagen, aber PDFs fremder Erzeuger sind nicht gemessen.
- **31 Messfälle:** Unterschiede von einem Fall sind nicht belastbar. Je Modell ein Lauf; die Streuung ist nicht gemessen.
- **Viel Gelb:** Der Abgleich ist bewusst vorsichtig. Die blinde Nachmessung zeigte, was als Nächstes zu tun wäre: Lieferadressen erkennen, die im Stamm mit einer Bezeichnung vor der Straße stehen („Lagerplatz …“), und weitere Maßschreibweisen verstehen („4,0/40“, „Ø 8 mm, Länge 160 mm“, Angaben in cm). Jede solche Lockerung braucht danach wieder neue blinde Fälle.
- **Lokale Modelle** in der gemessenen Größe: nur mit Prüfung jedes Falls durch den Menschen. Die Anweisung, die Briefkopf-Anschrift nicht als Lieferadresse zu nehmen, steht bereits ausdrücklich im Prompt – die kleinen Modelle befolgen sie nicht. Ausbau ohne Abhängigkeit vom Modell: eine feste Plausibilitätsprüfung im Code (ausgelesene Lieferadresse gleich Absenderanschrift und kein „Liefer…/Versand…“ im Text → verwerfen bzw. gelb); danach mit neuen, blinden Fällen nachmessen.
- Synthetische Bestellungen sind sauberer als echte Post. Die Zahlen gelten für dieses Testset.

## Technik

n8n (Workflows, Fehler-Workflow, Webhooks) · Microsoft Graph (Postfach lesen, nur Kategorien setzen, kein Senderecht) · Python-Dienst mit FastAPI in Docker (PDF-Text mit pdfplumber, Scan-Erkennung, Regeln, KI-Auslese mit festem Schema, Artikelabgleich) · ERPNext (Aufträge, Rollen mit Buchungssperre für die Integration, signierte Webhooks) · HubSpot (Kunde, Notiz) · Postgres (Ledger, Kontingent, Sperre) · KI austauschbar: Gemini, OpenAI, Claude, lokal über Ollama.

Der vollständige Code (Workflows, Prompts, Dienst) ist privat; im persönlichen Vorstellungsgespräch zeige ich ihn gern am eigenen Laptop.
