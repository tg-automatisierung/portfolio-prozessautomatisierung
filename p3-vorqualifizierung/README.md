# Vorqualifizierung von Geschäftskunden – Rangliste mit Belegen

Der Vertrieb hat eine Liste mit Firmen und will wissen: **Welche davon passen als Neukunden, und womit steige ich ins Gespräch ein?** Das Werkzeug liest je Firma wenige Seiten der Website, die KI sammelt zu jeder Wertung einen **Beleg mit Zitat und Fundstelle**, und eine feste Regel im Code vergibt daraus die Stufe. Am Ende steht eine Rangliste als HTML-Bericht mit Kurzinfo und Ansatzpunkten fürs Erstgespräch. Was sich nicht belegen lässt, geht als **„prüfen“** an den Menschen. Das Werkzeug versendet nichts und hat keinen Senden-Knopf.

Beispielfirma ist die erfundene *Kaiserstuhl Technikhandel GmbH*, ein technischer Großhändler in Südbaden (Befestigungstechnik, Werkzeug, Arbeitsschutz), die auch in P1 und P2 vorkommt. Gelesen werden **echte Firmen-Websites**, gespeichert werden nur Firmendaten. Einzelunternehmen und GbR werden nicht bewertet, weil ihre Firmendaten Personendaten sind.

**Auf einer Seite:** [Steckbrief](docs/steckbrief.md) · **Für Anwender:** [Kurzanleitung](docs/kurzanleitung.md) · **Code:** [drei Ausschnitte](docs/code-ausschnitte.md) · **Video (2½ Minuten):** in den Bewerbungsunterlagen verlinkt

## Messkarte

Gemessen auf **50 echten Firmen aus Südbaden**, die bei der Entwicklung nicht verwendet wurden. **25 davon** wurden blind von Hand eingestuft, in der Rolle des Vertriebs und nach festem Schema: ohne Ergebnisse des Werkzeugs zu sehen, abgeschlossen während des ersten Laufs und festgeschrieben vor der Auswertung.

| | |
|---|---|
| **Trefferquote** (Firmen, die das Werkzeug selbst entschieden hat) | **100 %** (20 von 20) |
| **Ohne Menschen richtig** (alle 25 von Hand eingestuften) | **80 %** (20 von 25, die übrigen 5 auf „prüfen“) |
| **Anteil für den Menschen („prüfen“)** | **28 %** (14 von 50) |
| Stabilität (zwei Läufe, gleiche Stufe) | 94 % (47 von 50) |
| Kosten je Firma | ≈ 0,08 Cent, also **rund 77 Cent für 1.000 Firmen** (gpt-6-luna, Listenpreis, umgerechnet mit EZB-Referenzkurs) |
| Laufzeit je Firma | 31 s im Schnitt, 50 Firmen in 26 Minuten, läuft unbeaufsichtigt |
| Zeit gegenüber Handarbeit | von Hand **2,5 min** je Firma (Stoppuhr, 25 Firmen) · mit Werkzeug recherchiert der Mensch nur die „prüfen“-Fälle: ≈ **0,7 min** je Firma, rund **70 % weniger Recherchezeit** (gerechnet). Die Aufbereitung ist dabei schon enthalten: Kurzinfo, Belege und Ansatzpunkte liefert das Werkzeug mit, von Hand kämen sie noch dazu |
| Personendaten gespeichert | 0; vor den KI-Aufrufen 791 Stellen mit Namen, E-Mail-Adressen oder Telefonnummern ersetzt |

Gezählt wird: gleiche Stufe = 1, „geeignet“ gegenüber „geeignet mit Einschränkung“ = ½, sonst 0. Ein „prüfen“ des Werkzeugs zählt nicht als Fehler, sondern als Anteil für den Menschen. Details, Firma für Firma (Namen unkenntlich, die Art der Firma bleibt sichtbar): [docs/messung/messkarte.md](docs/messung/messkarte.md).

## Ablauf

```mermaid
flowchart TD
    A[Firmenliste<br/>CSV] --> B[Startseite lesen<br/>robots.txt zuerst]
    B --> C[Rechtsform aus dem Impressum<br/>ohne KI]
    C -->|Einzelunternehmen, GbR| N[nicht bewertet]
    C -->|GmbH, AG, KG …| F1[Namen ersetzen, lokal<br/>versteckte Anweisungen suchen]
    F1 --> D[KI wählt bis zu<br/>3 Unterseiten]
    D --> E[Code ruft ab<br/>gedrosselt]
    E --> F2[Namen ersetzen, lokal<br/>versteckte Anweisungen suchen]
    F2 --> G[KI sammelt Belege<br/>je Kriterium]
    G --> H[Code prüft Zitate<br/>und vergibt Stufe]
    B -->|gesperrt, nicht abrufbar| P[prüfen<br/>Mensch recherchiert]
    C -->|unklar, widersprüchlich| P
    F1 -->|versteckte Anweisung,<br/>kaum Text| P
    F2 -->|versteckte Anweisung| P
    H -->|Bedarf, Region oder<br/>„kein Ausschluss“ nicht belegt| P
    H -->|geeignet, mit Einschränkung,<br/>nicht geeignet| R[(SQLite<br/>ohne Rohtexte)]
    P --> R
    N --> R
    R --> S[HTML-Bericht<br/>und CSV]
```

1. **Abruf mit Rücksicht:** robots.txt wird für jede Seite geprüft. Je Firma werden nur Startseite, Impressum und bis zu drei Unterseiten abgerufen, mit Pause zwischen zwei Abrufen derselben Website (Standard 3 Sekunden). Bot-Schutz (429, 403) wird nicht umgangen, sondern endet in „prüfen“.
2. **Rechtsform ohne KI:** Das Programm liest das Impressum und erkennt die Rechtsform per Muster. Einzelunternehmen, e.K., GbR und Partnerschaft werden **nicht bewertet**: kein KI-Aufruf, keine weiteren Seiten. Die Impressumsseite geht nie an die KI; steht das Impressum auf der Startseite, wird der Text ab dort abgeschnitten (Ausnahme: siehe Grenzen).
3. **Seitenwahl:** Die KI wählt aus der Linkliste, die der Code auf der Startseite gefunden hat, bis zu drei aufschlussreiche Unterseiten (z. B. „Über uns“, „Leistungen“, „Fertigung“). Nur Links aus dieser Liste werden abgerufen.
4. **Namen entfernen:** Vor beiden KI-Aufrufen werden in Seitentexten und Linktexten lokal Personennamen (GLiNER) sowie E-Mail-Adressen und Telefonnummern (eigene Regeln) durch Platzhalter ersetzt. Danach sucht der Code nach versteckten Anweisungen an die KI. Wörter aus dem Firmennamen bleiben stehen.
5. **Belege sammeln:** Die KI beantwortet vier Kriterien aus dem Zielprofil mit `ja`, `nein` oder `offen`, jeweils mit wörtlichem Zitat und Seite: **Bedarf** (fertigt, montiert, baut oder hat eigenes gewerbliches Personal), **Region** (Vertriebsgebiet Südbaden), **Größe** (kein Konzern mit Zentraleinkauf), **kein Ausschluss** (kein Wettbewerber, kein reines Büro). Dazu Kurzinfo und Ansatzpunkte fürs Erstgespräch.
6. **Nachprüfen und einstufen:** Der Code prüft, ob jedes Zitat wirklich im Text der genannten Seite steht. Fehlt es, wird das Kriterium `offen`. Die Stufe vergibt eine feste Regel im Code, nicht die KI.

## Wo der Mensch entscheidet

| Stufe | Bedeutung | Mensch |
|---|---|---|
| geeignet | Bedarf und Region belegt, kein Ausschlussgrund, nicht als Konzern belegt | Gespräch vorbereiten mit Kurzinfo und Ansatzpunkten |
| geeignet mit Einschränkung | Konzern oder außerhalb des Vertriebsgebiets | entscheiden, ob sich der Aufwand lohnt |
| nicht geeignet | kein Bedarf oder Ausschluss, **mit Beleg** | Beleg kurz ansehen |
| **prüfen** | Bedarf, Region oder „kein Ausschluss“ nicht belegt, Website gesperrt, nicht abrufbar oder ohne lesbaren Text, Rechtsform unklar, versteckte Anweisung an die KI; auch bei unbrauchbarer KI-Antwort, erschöpftem Kontingent oder unerwartetem Fehler | **selbst recherchieren** (Grund steht im Bericht) |
| nicht bewertet | Einzelunternehmen oder GbR | bewusst keine Auswertung |

Das Werkzeug **schreibt niemanden an**. Kontaktaufnahme ist Sache des Vertriebs, unter Beachtung von § 7 UWG: Werbe-E-Mails brauchen auch zwischen Firmen eine Einwilligung.

## Warum kein frei klickender Agent?

Die KI entscheidet, **welche** Seiten gelesen werden. Der Code entscheidet, **ob** sie abgerufen werden. Die KI kann nur Links wählen, die der Code selbst gefunden hat; robots.txt, Drosselung und Sperrliste (Impressum, Datenschutz, Kontakt, Team …) prüft der Code. Ein frei klickender Agent wäre näher am Schlagwort, aber dann bestimmt der Text einer fremden Website mit, was das Programm als Nächstes tut. Nach versteckten Anweisungen an die KI sucht der Code im Seitentext, und die KI meldet sie zusätzlich; erkannte führen zu „prüfen“.

Ebenso bewusst: **Die KI vergibt keine Stufe.** Sie liefert Belege je Kriterium, die Stufe folgt aus einer Regeltabelle. So entscheidet eine einzige Stelle, alle 81 Kombinationen sind automatisch getestet, und jede Abweichung lässt sich einem Kriterium zuordnen.

## Datenschutz und faire Abrufe

- **Nur Firmendaten.** Personennamen, E-Mail-Adressen und Telefonnummern werden in Seiten- und Linktexten lokal ersetzt, bevor sie an die KI gehen (Seitenadressen: siehe Grenzen). Die gespeicherten Texte (Kurzinfo, Zitate, Ansatzpunkte) prüft der Code vor dem Speichern noch einmal.
- **Rohtexte werden nie gespeichert**, nur im Arbeitsspeicher verarbeitet. Gespeichert werden Stufe, Belege (kurze Zitate, höchstens 200 Zeichen), abgerufene Adressen mit Status und Zeitpunkt, Kosten und Laufzeit.
- **Einzelunternehmen und GbR:** keine Bewertung, kein KI-Aufruf.
- **Websites schonen:** robots.txt nach RFC 9309, Programmname ohne persönliche Angaben, Firmen nacheinander, Pausen zwischen Abrufen, keine Umgehung von Sperren.
- **KI-Anbieter:** OpenAI über die API; laut Anbieter werden API-Daten standardmäßig nicht zum Training genutzt. Für den Echtbetrieb: Auftragsverarbeitungsvertrag (AVV), möglichst Verarbeitung in der EU. Der Anbieter sitzt hinter einer Schnittstelle; eingebaut und gemessen ist nur OpenAI.

## Fehlerbehandlung – nichts scheitert still

- Jede Firma endet mit einer Stufe oder mit „prüfen“ und einem Grund: robots.txt nicht erreichbar, Website weist automatischen Abruf ab, Zeitüberschreitung (eine Wiederholung), zu wenig Text ohne JavaScript, Rechtsform nicht festgestellt, KI-Antwort unbrauchbar.
- Jede Firma wird sofort gespeichert; ein Abbruch verliert nichts.
- Jeder Abruf und jeder KI-Aufruf wird protokolliert, ohne Seiteninhalt.
- KI-Aufrufe mit Kontingent-Sperre (Obergrenze je Minute und je Tag); fehlt der Schlüssel oder ist das Konto gesperrt, bricht der Lauf sofort ab.

## Der Bericht

Eine einzige HTML-Datei, öffnet ohne Server und ohne Internet: Kacheln je Stufe (Klick filtert), Verteilung, sortier- und durchsuchbare Rangliste. Jede Zeile klappt auf mit Kurzinfo, Ansatzpunkten und den Belegen je Kriterium samt Link zur Fundstelle.

**Übernahme ins CRM:** Dieselben Daten liegen als CSV vor, eine Zeile je Firma (Stufe, Belege mit Quelle, Kurzinfo, Ansatzpunkte, Abrufdatum). Gängige CRM-Systeme übernehmen sie über ihren CSV-Import. Für das Portfolio zeigt der HTML-Bericht die Ergebnisse übersichtlicher; eine automatische CRM-Schnittstelle ist nicht gebaut.

![Bericht](docs/img/bericht.png)

*Bild: Bericht einer Vorführung mit erfundenen Firmen, eine Firma aufgeklappt. Die echten Messfirmen bleiben ungenannt; ihre Ergebnisse stehen ohne Namen in der [Messkarte](docs/messung/messkarte.md).*

## Testvorgehen

- **Firmenliste:** 65 echte Firmen aus Südbaden, per Websuche zusammengestellt, ohne Verzeichnis-Abrufe. Bewusst gemischt: Handwerk und Industrie, Konzerne, Gebäudereinigung, Gastronomie, IT, Büro, zwei Wettbewerber, Einzelunternehmen.
- **Aufteilung per Zufall mit festem Startwert:** 15 Übungsfirmen für die Entwicklung, 50 Messfirmen. Die Messfirmen wurden bis zur Messung weder angesehen noch mit dem Werkzeug bewertet.
- **Blind eingestuft:** 25 der 50 Messfirmen wurden von Hand nach einem festen Schema mit fünf Fragen eingestuft, ohne Ergebnisse des Werkzeugs zu sehen. Die Einstufung wurde im Git festgeschrieben, während der erste Lauf noch lief und bevor ausgewertet wurde.
- **Werkzeugstand eingefroren** (Git-Tag) vor dem Messlauf; danach wurde an Bewertung und Einstufung nichts mehr geändert. Behoben wurde nur ein Anzeigefehler (siehe Grenzen, Namensentfernung).
- **Synthetische Grenzfälle** als lokale Test-Websites (16 Seiten): versteckte Anweisung an die KI, Seite nur mit Bildern, 429/403, robots.txt verbietet alles oder antwortet mit Fehler, Zeitüberschreitung, Weiterleitungen, erfundener Link, erfundenes Zitat, Personennamen im Text, Impressum mit Inhaber, GmbH nur im Webdesign-Abschnitt, Widerspruch.
- **752 automatische Tests** ohne Netz und ohne KI, darunter alle 81 Kombinationen der Stufenregel und ein Zufallstest mit 40.000 Fällen für das Kürzen langer Zitate.

## Grenzen

- **Rechtsform ist der größte Engpass:** 8 der 14 „prüfen“-Fälle enden vor dem KI-Aufruf, weil die Rechtsform nicht feststeht. Ursachen: robots.txt sperrt das Impressum (2), der Impressum-Link steht nicht im HTML (2), das Impressum ist lesbar, aber die Rechtsform wird nicht erkannt (3), widersprüchliche Angaben (1). Die strenge Regel ist gewollt: lieber an den Menschen, als eine Einzelperson zu bewerten.
- **Kleine Messung:** Die Trefferquote beruht auf 20 entschiedenen Firmen; ein einziger Fehler wären 95 %. Eingestuft hat ein Mensch, zügig nach Schema (2,5 statt der vorgesehenen 3–5 Minuten). Zwei seiner Einstufungen wurden nach Rückfrage zum Schema korrigiert, bevor ausgewertet wurde (Region falsch zugeordnet; Vertriebspartner als Konzern gewertet). Mit den ursprünglichen Werten läge die Trefferquote bei 95 %.
- **Stabilität:** Zwei Läufe stimmen bei 47 von 50 Firmen überein. Alle drei Wechsel liegen zwischen einer Stufe und „prüfen“, nie zwischen „geeignet“ und „nicht geeignet“. Der feste Startwert für die KI wirkt laut OpenAI nur „nach bestem Bemühen“.
- **Seiten, die nur mit JavaScript Inhalt zeigen,** werden nicht gerendert; PDFs werden nicht gelesen.
- **Namensentfernung** ist nie vollständig. Wie viele Namen unerkannt bleiben, ist hier nicht gemessen (gemessen nur in P1, dort zusammen mit Presidio: 92 von 92 in kurzen Test-E-Mails erkannt). Umgekehrt ersetzte die zweite Prüfung vor dem Speichern im Messlauf bei 5 Firmen auch Wörter, die keine Personen sind. Nach der Messung behoben: Der Ort aus der eigenen Firmenliste bleibt als Region-Beleg lesbar (betraf 2 Firmen; jetzt mit Regressionstest). Die Stufen und alle Messwerte ändert das nicht, die Ersetzung lief erst nach der Einstufung. Bewusst geblieben: Ein Firmenname, der aus Vor- und Nachname besteht (z. B. ein Weingut), wird in der Kurzinfo als Person behandelt.
- **Seitenadressen werden nicht bereinigt:** Die KI wählt die Unterseiten nach Pfad und Linktext; ersetzt werden Namen nur im Linktext. Stünde ein Name im Pfad (`/ueber-uns/max-muster`), ginge er an die KI, und die Adresse einer abgerufenen Seite wird gespeichert. Seiten wie Team, Mitarbeiter, Ansprechpartner und Kontakt sind vorher herausgefiltert. Nachgeprüft am 30.11.2026 mit Namenserkenner und Vornamensliste: In den 227 gespeicherten Adressen der beiden Messläufe und in den gespeicherten Texten wurde kein Personenname gefunden (ein Treffer, ein Ortsname). Die nicht gewählten Pfade werden nicht gespeichert und lassen sich nicht nachprüfen. Nicht geändert, weil die KI nach dem Pfad wählt und die Messung sonst nicht mehr gälte.
- **Impressum auf der Startseite:** Abgeschnitten wird ab einer typischen Überschrift („Angaben gemäß § 5 …“). Fehlt sie, bleibt der Text stehen; dann schützt nur die Namensentfernung.
- **Größe** ist bei kleinen Betrieben oft nicht belegt; dann bleibt die Firma „geeignet“, weil Kleinbetriebe ihre Mitarbeiterzahl selten nennen.
- Die Zeitersparnis ist gerechnet (Handzeit × Anteil „prüfen“). „prüfen“-Fälle sind schwieriger als der Durchschnitt; die echte Ersparnis ist eher etwas kleiner. Dafür liefert der Bericht mehr als die Handeinstufung: Kurzinfo, Belege und Ansatzpunkte. Gemessen wurde nur die Einstufung von Hand; die Zeit, diese Angaben von Hand aufzubereiten, ist in den 2,5 Minuten nicht enthalten.
- Die Zahlen gelten für diese 50 Firmen und dieses Zielprofil.

## Mögliche Erweiterungen (nicht gebaut)

**Rechtsform aus dem Firmennamen als Rückfall:** Ist das Impressum nicht lesbar, steht die Rechtsform oft schon im Namen der Firmenliste („… GmbH“, „… AG“). Grob geschätzt würde das 4–5 der 8 Rechtsform-Fälle lösen, ergänzt um die Suche nach dem Impressum auf Unterseiten und Sprachversionen. Nicht gebaut und nicht gemessen: Die Messfirmen sind inzwischen bekannt, eine daran ausgerichtete Verbesserung müsste auf neuen Firmen gemessen werden.

**Weitere Zielprofile:** Das Zielprofil ist eine YAML-Datei (Anbieter, Kriterien, Vertriebsgebiet, Hinweise). Ein anderer Vertrieb oder eine andere Fragestellung braucht ein neues Profil, keinen neuen Code.

**Übergabe ans CRM:** Geeignete Firmen nach Freigabe durch den Vertrieb direkt ins CRM schreiben, ohne Personendaten. Heute geht das über die CSV und den CSV-Import.

**Hinweise zum Kontaktweg:** Je Firma zeigen, welche Wege der Ansprache nach § 7 UWG in Frage kommen. Die Entscheidung und die Ansprache bleiben beim Vertrieb; vor dem Einsatz wäre eine rechtliche Prüfung nötig.

## Technik

Python 3.14 · httpx mit Windows-Zertifikatsspeicher (truststore) · BeautifulSoup · GLiNER mit deutschem Personendaten-Modell (lokal) · OpenAI gpt-6-luna mit strukturierter Ausgabe (JSON-Schema, strict) · SQLite · HTML-Bericht ohne Server · pytest.

Bedienung über die Kommandozeile: `python -m p3 lauf --liste firmen.csv --profil profiles/kaiserstuhl-neukunden.yaml`.

Der vollständige Code (Prompts, Regeln, Tests) ist privat; im persönlichen Vorstellungsgespräch zeige ich ihn gern am eigenen Laptop.
