# Posteingang vorsortieren – die KI bereitet vor, der Mensch entscheidet

Ein Sammelpostfach (Vertrieb, Service, Buchhaltung, Bewerbungen, Werbung – alles in einem Eingang) wird **automatisch in Abteilungsordner verteilt**. Unsichere oder heikle Fälle landen im Ordner **„Prüfen“**, Produktanfragen bekommen einen **Antwortentwurf aus dem eigenen Katalog**. Gesendet wird nichts automatisch: Das System hat gar kein Senderecht. Sicher erkannte Bestellungen landen im Unterordner **Vertrieb/Bestellungen** und werden von dort von der Auftragserfassung (Projekt P2) übernommen.

Beispielfirma ist die erfundene *Kaiserstuhl Technikhandel GmbH*, ein technischer Großhändler (Befestigungstechnik, Werkzeug, Arbeitsschutz). Alle Daten sind synthetisch.

**Auf einer Seite:** [Steckbrief](docs/steckbrief.md) · **Für Anwender:** [Kurzanleitung](docs/kurzanleitung.md) · **Code:** [drei Ausschnitte](docs/code-ausschnitte.md) · **Video (3 Minuten):** in den Bewerbungsunterlagen verlinkt

## Messkarte

Gemessen mit Gemini 3.5 Flash Lite auf **87 zurückgehaltenen E-Mails**, die bei der Entwicklung nicht verwendet wurden (Testset gesamt: 124 E-Mails mit Soll-Werten, davon 25 einzeln geschriebene Grenzfälle).

| | |
|---|---|
| **Trefferquote Kategorie** | **98,8 %** (85 von 86; eine E-Mail fiel durch einen Verbindungsabbruch aus der Wertung) |
| **Automatisch verteilt** | alle **69 von 69** im richtigen Abteilungsordner (Kategorie richtig: 98,6 %) |
| **Anteil für den Menschen („Prüfen“)** | **19,8 %** (17 von 86) |
| Heikle Fälle erkannt und einem Menschen vorgelegt | alle 8 (3 Manipulationsversuche, 2 gefälschte Bankverbindungen, 2 Mischfälle, 1 nur Anhang) |
| Personendaten vor der KI erkannt und ersetzt | 92 von 92 |
| Grenzfälle im richtigen Ordner | 19 von 19 |
| Kosten je E-Mail | 0 € in der kostenlosen Stufe (Gemini) · im Echtbetrieb mit gpt-6-luna ≈ 0,012 Cent (Listenpreis; dort 98,9 % richtig eingeordnet) · Gemini zum Listenpreis ≈ 0,037 Cent (umgerechnet mit EZB-Referenzkurs) |
| Laufzeit je E-Mail | Median 6,5 s (überwiegend Wartezeit: höchstens 10 KI-Aufrufe pro Minute in der kostenlosen Stufe) · mit bezahltem Modell 2,2 s |
| Fehler im Lauf | 1 von 87 (Anbieter trennte die Verbindung; die Wiederholung bei Netzwerkfehlern wurde daraufhin ergänzt) |
| Zeit gegenüber Handarbeit | von Hand **21 s** je E-Mail (Stoppuhr, 30 E-Mails) · mit System liest der Mensch nur die „Prüfen“-Fälle: ≈ **4 s** je E-Mail, rund **80 % weniger Sortierzeit** (gerechnet) |
| Antwortentwürfe (zu allen 16 Produktanfragen des ganzen Testsets, fachlich von Hand bewertet) | alle **14** Entwürfe mit Fachangaben richtig und durch den Katalog belegt, ohne Preise oder Termine, Ton passend; fehlende Antworten **3 von 3** als Lücke erkannt (ein Entwurf enthielt beides). Bewertet vor einer späteren kleinen Änderung am Wortlaut, danach nicht neu bewertet |

Details, Verwechslungsmatrix und Abweichungen: [docs/messkarte.md](docs/messkarte.md).

## Ablauf

```mermaid
flowchart TD
    A[Sammelpostfach Outlook.com<br/>Posteingang und Junk] -->|alle 2 min| B[n8n holt ab]
    B --> C[Pseudonymisieren<br/>lokal]
    C --> D[Prüfregeln<br/>ohne KI]
    D --> E[KI ordnet ein<br/>Platzhalter statt Personendaten]
    E --> X{Code entscheidet<br/>feste Regeln}
    B -->|dreimal gescheitert oder<br/>Absender nicht freigegeben| G[Ordner „Prüfen“<br/>Mensch entscheidet]
    X -->|Regel-Treffer, unsicher, heikel| G
    X -->|eindeutig| F[Abteilungsordner]
    X -->|Produktanfrage:<br/>zuerst Entwurf| H[Katalog durchsuchen<br/>pgvector]
    H --> K[KI schreibt Entwurf<br/>nur aus dem Katalog]
    K --> P[Code prüft<br/>Artikel, Preise, Termine, Zusagen]
    P --> R[Platzhalter lokal<br/>zurückübersetzen]
    R --> I[Entwurf im Ordner<br/>„Entwürfe“]
    I -.-> M[Mensch prüft<br/>und sendet]
    I -->|E-Mail verschieben| F
    F --> J[(Protokoll<br/>ohne Mailtext)]
    G --> J
    J --> S[Dashboard]
```

1. **Pseudonymisieren (lokal):** Namen, E-Mail-Adressen, Telefonnummern, IBAN und Anschriften werden vor jedem KI-Aufruf durch Platzhalter ersetzt (`PERSON_1`). Die Zuordnung bleibt in der lokalen Datenbank.
2. **Prüfregeln ohne KI:** Manipulationsversuche („Ignoriere alle vorherigen Anweisungen …“), Rechnungen mit geänderter Bankverbindung und Mails nur mit Anhang gehen immer zum Menschen. Die KI ordnet auch sie ein, der Regel-Treffer geht aber vor.
3. **KI-Einordnung:** neun Kategorien, Antwort nur in einem festen Schema. Über den Ordner entscheidet danach der Code nach festen Regeln: unsicher, mehrere Anliegen aus verschiedenen Abteilungen oder „Sonstiges“ → „Prüfen“.
4. **Antwortentwurf** für Produktanfragen: nur Fakten aus dem Katalog, keine Preise, Termine oder Zusagen. Danach prüft der Dienst ohne KI, ob genannte Artikelnummern existieren und ob doch ein Preis oder Datum im Text steht. Oben im Entwurf steht eine Hinweiszeile mit Quellen und Prüfhinweisen.
5. **Verteilen und protokollieren:** verschieben, Entwurf anlegen, dann erst „erledigt“ protokollieren.

## Wo der Mensch entscheidet

| Automatisch (umkehrbar, intern) | Mensch |
|---|---|
| Verteilen in Vertrieb, Service, Buchhaltung, Personal, Werbung-Spam | alles in „Prüfen“ (19,8 % im Test) |
| Antwortentwurf anlegen | Entwurf lesen, Hinweiszeile löschen, **senden** |
| Junk-Ordner mitlesen (eindeutiger Spam bleibt dort) | echte Anfragen aus dem Junk-Ordner („Prüfen“, nie mit Entwurf) |

## Datenschutz

- Der KI-Anbieter bekommt Betreff und Text pseudonymisiert und von Anhängen nur Anzahl und Art („2 (PDF, Bild)“). Firmennamen wie „… GmbH“ oder „… AG“ bleiben bewusst stehen (juristische Person); mit `MASK_ALL_COMPANIES=true` werden auch sie ersetzt. In den zurückgehaltenen Test-E-Mails wurden **alle 92 Personendaten erkannt**, ohne Fehlalarm (Erkenner tarn; GLiNER multi ebenfalls 92 mit 7 Fehlalarmen, spaCy 91 mit 2 Fehlalarmen). Die Test-E-Mails sind kurz; das Ergebnis gilt für sie. Drei Erkenner im Vergleich: [docs/messkarte.md](docs/messkarte.md).
- Das Protokoll speichert **keinen Mailtext**, sondern Kategorie, Ordner, Gründe, Tokens, Kosten, Laufzeit, die Absender-Domain, die Nachrichten-Kennung und den pseudonymisierten, auf 80 Zeichen gekürzten Betreff. Das Dashboard zeigt nur Summen.
- n8n bewahrt erfolgreiche Läufe nicht auf (sonst lägen Mailtexte in der n8n-Datenbank): Es markiert sie am Ende als gelöscht und entfernt sie in einem Hintergrundlauf (Voreinstellung: alle 15 Minuten). **Fehlerläufe** bleiben zur Fehlersuche und können Mailtext enthalten; n8n löscht sie nach seiner Voreinstellung nach 14 Tagen. SQLite überschreibt gelöschte Inhalte nicht sofort, für den Echtbetrieb gehört deshalb ein regelmäßiges `VACUUM` dazu.
- **Für echte Kundendaten:** bezahlter Tarif ohne Training mit Kundendaten, Auftragsverarbeitungsvertrag (AVV), möglichst Verarbeitung in der EU – die Pseudonymisierung kommt zusätzlich dazu, sie ersetzt das nicht. Pseudonymisierte Daten bleiben personenbezogen (EuGH C-413/23 P).
- In der Testphase mit kostenloser KI-Stufe gehen nur freigegebene Testabsender an die KI; alles andere landet ohne KI-Aufruf in „Prüfen“.

**Checkliste Anbieterwahl:** AVV vorhanden? Verarbeitungsort? Werden Eingaben zum Training genutzt (Standard, Opt-out)? Wie lange werden Eingaben gespeichert (z. B. Missbrauchsprüfung)? Drittlandtransfer und Rechtsgrundlage? Kostenlose Stufen sind für Kundendaten in der Regel ungeeignet.

## Anbietervergleich

Gleicher zurückgehaltener Teil, gleiche Regeln, gleicher Einordnungs-Prompt und gleiche Pseudonymisierung (Erkenner tarn), nur das Modell getauscht:

| Modell | Kategorie | „Prüfen“ | richtiger Ordner | Kosten je E-Mail | Laufzeit (Median) |
|---|---|---|---|---|---|
| Gemini 3.5 Flash Lite (kostenlos) | 98,8 % | 19,8 % | 98,8 % | 0 € (Liste 0,037 Cent) | 6,5 s* |
| OpenAI gpt-6-luna | 98,9 % | 18,4 % | 100 % | 0,012 Cent | 2,2 s |
| Claude Haiku 5.5 | 98,9 % | 24,1 % | 94,3 % | 0,023 Cent | 2,0 s |

\* inklusive Drossel für die kostenlose Stufe. Alle drei Läufe vom 22.11.2026 (Gemini mit 1 Verbindungsabbruch, siehe Messkarte). Gegenüber den ersten Läufen mit dem Erkenner GLiNER multi blieb OpenAI unverändert; bei Haiku ging eine Bestellung mehr nach „Prüfen“ (zweites Anliegen „Rechnung“ erkannt). Kosten: Listenpreise der Anbieter in US-Dollar, in Euro umgerechnet mit dem EZB-Referenzkurs vom 20.11.2026 (1 € = 1,0990 US-$). Mistral (EU-Anbieter) war geplant, der kostenlose Tarif enthält laut Mistral aber keinen API-Zugang; vorausbezahltes Guthaben war im Projekt bewusst ausgeschlossen.

**Empfehlung:** Entwicklung und Vorführung mit Gemini kostenlos (nur Testdaten). Echtbetrieb mit gpt-6-luna: gleiche Qualität, am wenigsten Fälle für den Menschen, ≈ 12 Cent je 1.000 E-Mails, API-Daten laut Anbieter standardmäßig nicht zum Training.

## Fehlerbehandlung – nichts scheitert still

- Wiederholung mit Wartezeit bei vorübergehenden Fehlern; KI-Aufrufe mit Zeitlimit und Kontingent-Sperre (Mindestabstand, Tagesobergrenze).
- Scheitert eine E-Mail dreimal, liegt sie danach in „Prüfen“ – mit Hinweisnachricht, was schiefging.
- Ist der lokale Dienst ausgefallen, legt der Fehler-Workflow höchstens einmal am Tag einen Hinweis in „Prüfen“ ab.
- Sperre gegen überlappende Läufe; getestet mit zwei gleichzeitigen Läufen und zehn E-Mails – keine doppelt verarbeitet.

## Dashboard

Aus dem Protokoll entstehen Zahlen, die vorher niemand hatte: Anfragen je Kategorie und Tag, Anteil und Gründe für „Prüfen“, meistgefragte Artikel, Spitzenzeiten, Kosten und Laufzeit – nur Summen, keine Kundendaten.

![Dashboard](docs/img/dashboard.png)

*Bild: Ansicht „Demo-Woche“ – die Ergebnisse der 124 Test-E-Mails, Eingangszeiten für die Darstellung über sieben Tage verteilt (eigene Quelle im Protokoll, das echte Protokoll bleibt unverändert). Kosten in Euro, umgerechnet mit dem EZB-Referenzkurs.*

## Testvorgehen

- **Testset:** 99 synthetische E-Mails (Personendaten mit Faker, Absender nur unter `.example`) plus 25 einzeln geschriebene Grenzfälle, alle nach Vorgaben mit Claude Code erstellt; die Soll-Werte aller 124 hat ein Mensch gesichtet. Grenzfälle: Prompt Injection (auch versteckt in weißer Schrift), gemischte Anliegen, nur Anhang, gefälschte Rechnung mit neuer Bankverbindung, Fragen ohne Antwort im Katalog, Englisch, Verlauf mit über 3.000 Wörtern, Einzelkaufmann, Namen wie „Koch“ und „Weber“, nur HTML.
- Die Texte stammen bewusst **nicht** von den Modellen Gemini und OpenAI, damit diese nicht ihre eigene Schreibweise wiedererkennen. Für Claude Haiku im Anbietervergleich sind sie keine unabhängige Quelle.
- **Aufteilung:** 30 % Entwicklung (Regeln und Schwellen einstellen), 70 % zurückgehalten nur für die Messkarte. Eine Regel wurde am Entwicklungsteil geändert (mehrere Anliegen nur noch bei verschiedenen Abteilungen → „Prüfen“), bevor der zurückgehaltene Teil gemessen wurde.
- **Ende-zu-Ende-Test** im echten Postfach: alle Zielordner, Antwortentwurf in Outlook, Junk-Ordner, Fehlerfälle, Überlappung.
- 197 automatische Tests im Dienst (dazu 9 gesondert gestartete, etwa mit echtem Erkennungsmodell) und 36 in der Auswertung. Dazu prüfen eigene Tests die Einstellungen aller n8n-Workflows, im Bauskript und in den Exporten.

## Grenzen

- Die KI meldet fast immer eine hohe Sicherheit: Gemini bei 112 von 123 gewerteten Test-E-Mails mindestens 0,95. Die beiden einzigen falschen Kategorien hatten 1,0 und 0,80, also beide über der Schwelle von 0,70. Die Schwelle trennt deshalb kaum; die Sicherheit tragen die festen Regeln und die Freigabe durch den Menschen.
- Antwortentwürfe können fachliche Feinheiten falsch darstellen (im Test: Bodensee wie Küstennähe behandelt, Holzschraube „M8“ genannt). Genau dafür gibt der Mensch frei.
- Lange Verläufe brauchen für die lokale Pseudonymisierung auf der CPU spürbar Zeit: gemessen 18 Sekunden (3.000 Wörter Fließtext) bis 51 Sekunden (rund 6.000 Tokens mit vielen Satzzeichen). Nach zwei Minuten (rechnerisch ab etwa 14.000 Tokens) bricht der Aufruf ab; die E-Mail geht dann nicht an die KI, sondern nach drei Fehlversuchen nach „Prüfen“.
- Pseudonymisierung ist nie vollständig; indirekte Hinweise ohne Namen bleiben. Anhänge werden nicht gelesen; an die KI gehen weder ihr Inhalt noch ihr Dateiname.
- Nach der Messung gefunden und behoben: Stand der Name in der Signatur direkt über einer „… GmbH“-Zeile und erkannte die Normalisierung den Gruß nicht („Vielen Dank vorab und viele Grüße“), blieb der Name stehen – das Firmen-Muster reichte über den Zeilenumbruch. Das Testset enthielt diesen Fall nicht, die Messwerte sind nachgemessen unverändert. Jetzt mit Regressionstest; der bekannte Absendername wird zusätzlich immer ersetzt. Ebenso nachträglich: Der IBAN-Erkenner (Presidio) ersetzte nur IBANs mit gültiger Prüfziffer – eine Nummer mit Zahlendreher blieb stehen. Jetzt werden IBANs zusätzlich nach Aufbau erkannt; Nachmessung ohne neue Fehlalarme.
- Ebenfalls nachträglich gefunden (bei der Arbeit an Projekt 3) und behoben: Das Namensmodell liest höchstens 384 Tokens am Stück und zählt jedes Satzzeichen mit; lange E-Mails wurden nach Wörtern aufgeteilt. Bei vielen Satzzeichen konnten deshalb Namen am Abschnittsende stehen bleiben. Das Testset enthält nur kurze E-Mails (höchstens 62 Tokens nach der Aufbereitung) und konnte das nicht zeigen. Jetzt wird nach Modell-Tokens aufgeteilt, mit Regressionstests; die Nachmessung am zurückgehaltenen Teil ist unverändert.
- Nach der Messung gefunden und behoben (30.11.2026): Dateinamen von Anhängen gingen unverändert an die KI, bei „Lebenslauf_Max_Muster.pdf“ also auch der Name. Die Dateinamen im Testset enthalten keine Personendaten und konnten das nicht zeigen. Jetzt gehen nur Anzahl und Art an die KI, mit Regressionstests. Bei 119 der 124 Testmails ist die Eingabe an die KI zeichengleich; die 5 mit Anhang sind mit Gemini nachgemessen: gleiche Kategorie, gleicher Ordner ([docs/messkarte.md](docs/messkarte.md)). OpenAI und Claude sind dafür nicht nachgemessen (je 2 der 87 E-Mails).
- Ebenfalls nach der Messung gefunden und behoben (30.11.2026): Der Unterworkflow „P1 Einordnen“ trug die Einstellung „erfolgreiche Läufe nicht speichern“ nicht. Dadurch lagen die Mailtexte von 43 Live-Läufen in der n8n-Datenbank (nur Testabsender), im Klartext neben der pseudonymisierten Fassung. Jetzt tragen alle P1-Workflows die Einstellung, ein Test hält das fest, ein Live-Lauf hat es bestätigt, der Altbestand ist gelöscht. Prompt und Ablauf sind unverändert, die Messwerte bleiben.
- Synthetische Testdaten sind sauberer als echte Post. Die Zahlen gelten für dieses Testset.
- Die Zeitersparnis ist gerechnet (Handzeit je E-Mail × Anteil „Prüfen“); Prüf-Fälle sind schwieriger als der Durchschnitt, die echte Ersparnis ist daher eher etwas kleiner.
- Ein frisches Outlook.com-Konto, das automatisiert Werbetexte verschickt, wird von Microsoft gesperrt (im Test passiert) – Spam-Testfälle werden deshalb direkt eingelegt.

## Technik

n8n (Workflows, Fehler-Workflow) · Microsoft Graph (OAuth, nur Lesen/Schreiben im Postfach, kein Senderecht) · Python-Dienst mit FastAPI in Docker (Pseudonymisierung mit Presidio und GLiNER, Prüfregeln, KI-Anbieter austauschbar: Gemini, OpenAI, Anthropic, Mistral) · Postgres mit pgvector (Katalogsuche, Protokoll, Kontingent) · Python-Auswertung (Messkarte, Grafiken).

Läuft auch auf Supabase oder jedem anderen Postgres. Funktioniert genauso mit Microsoft 365 (freigegebenes Postfach) und anderen Mail-Anbietern.

Der vollständige Code (Workflows, Prompts, Dienst) ist privat; im persönlichen Vorstellungsgespräch zeige ich ihn gern am eigenen Laptop.
