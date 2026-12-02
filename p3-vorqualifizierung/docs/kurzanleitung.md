# Kurzanleitung für den Vertrieb

Das Werkzeug prüft eine Firmenliste gegen Ihr Zielprofil und liefert eine **Rangliste mit Belegen**: Welche Firma passt als Neukunde, warum, und womit Sie ins Gespräch einsteigen können. Es **schreibt niemanden an**. Die Kontaktaufnahme liegt bei Ihnen.

## 1. Firmenliste vorbereiten

Eine CSV-Datei, Trennzeichen Semikolon, gespeichert in Excel als „CSV UTF-8“:

| nr | firma | ort | website | branche |
|---|---|---|---|---|
| 1 | Muster Metallbau GmbH | Offenburg | muster-metallbau.example | Metallbau |

- **firma** ist Pflicht, **website** braucht das Werkzeug zum Lesen. Ohne Website endet die Firma auf „prüfen“.
- **ort** hilft bei der Region, **branche** ist freiwillig.
- Woher die Liste kommt, entscheiden Sie: Messeliste, Anfragen, eigene Recherche.

## 2. Lauf starten

Wer das Werkzeug eingerichtet hat, startet den Lauf so:

```
python -m p3 lauf --liste firmen.csv --profil profiles/kaiserstuhl-neukunden.yaml
```

- Je Firma rund eine halbe Minute; 50 Firmen dauern etwa 25 Minuten. Der Lauf braucht keine Aufsicht.
- Zum Ausprobieren erst nur ein paar Firmen: `--nur 3` anhängen.
- Ergebnis: `data/berichte/<Datum-Uhrzeit>.html` (Bericht) und eine CSV mit denselben Angaben. Die CSV lässt sich in Excel öffnen oder über den CSV-Import ins CRM übernehmen (eine Zeile je Firma).

## 3. Bericht lesen

Den Bericht im Browser öffnen, er braucht kein Internet.

- **Kacheln oben:** Anzahl je Stufe. Ein Klick filtert die Liste.
- **Rangliste:** sortiert nach Stufe, dann nach Zahl der erfüllten Kriterien. Suche nach Firma, Ort oder Branche.
- **Zeile aufklappen:** Kurzinfo, Ansatzpunkte fürs Erstgespräch und die Belege je Kriterium mit Link zur Fundstelle.

| Stufe | Bedeutung | Ihre Aufgabe |
|---|---|---|
| **geeignet** | Bedarf und Region belegt, kein Ausschlussgrund, nicht als Konzern belegt | Gespräch vorbereiten; Ansatzpunkte nutzen |
| **geeignet mit Einschränkung** | Konzern (Einkauf meist zentral) oder außerhalb des Vertriebsgebiets (nur Versand) | entscheiden, ob sich der Aufwand lohnt |
| **nicht geeignet** | kein Bedarf, Wettbewerber oder reines Büro, jeweils mit Beleg | Beleg kurz ansehen, dann aussortieren |
| **prüfen** | etwas ließ sich nicht belegen oder nicht lesen, oder die Seite enthält eine versteckte Anweisung an die KI | **selbst nachsehen**, der Grund steht in der Zeile |
| **nicht bewertet** | Einzelunternehmen oder GbR | bewusst keine Auswertung (Personendaten) |

Die Belege sind wörtliche Zitate von der Website. Ein Klick auf den Link zeigt die Seite. Die KI kann eine Seite falsch verstehen. Vor dem ersten Kontakt lohnt sich deshalb ein Blick auf die Belege.

## 4. „prüfen“ abarbeiten

| Grund im Bericht | Was Sie tun |
|---|---|
| **Nicht belegt: Bedarf**, **Region** oder **Kein Ausschluss** | Website ansehen: Fertigt, montiert, baut die Firma selbst, hat sie Monteure, eine Werkstatt oder Reinigungskräfte? Liegt sie im Vertriebsgebiet, und ist sie weder Wettbewerber noch reines Büro? |
| **Rechtsform nicht festgestellt** / **widersprüchlich** | Impressum ansehen. Einzelunternehmen, e.K. oder GbR: nicht weiter verfolgen. GmbH, AG, KG: selbst einstufen. |
| **robots.txt verbietet den Abruf** / **Website weist automatischen Abruf ab** | Die Website will keine automatischen Abrufe. Von Hand ansehen. |
| **Website liefert ohne JavaScript kaum Text** | Von Hand ansehen. |
| **Manipulationsversuch im Seitentext** | Auf der Website steht eine versteckte Anweisung an die KI. Von Hand einstufen, mit Vorsicht. |
| **KI-Antwort unbrauchbar** / **KI-Tageskontingent erreicht** | Später erneut laufen lassen; bleibt es, der IT melden. |

## 5. Gut zu wissen

- **Kontaktaufnahme:** Werbe-E-Mails und LinkedIn-Nachrichten brauchen auch zwischen Firmen eine Einwilligung (§ 7 UWG). Briefe sind erlaubt; Anrufe nur mit konkretem Anlass. *Allgemeine Information, keine Rechtsberatung.*
- **Personendaten:** Das Werkzeug speichert keine Namen von Mitarbeitenden. Steht in einem Zitat ein Platzhalter wie `[PERSON_1]`, wurde dort ein Name entfernt.
- **Zielprofil ändern:** Kriterien, Vertriebsgebiet und Hinweise stehen in der Datei `profiles/kaiserstuhl-neukunden.yaml`. Änderungen bitte mit der Person abstimmen, die das Werkzeug betreut.
- **Kosten:** rund 77 Cent je 1.000 Firmen (KI-Aufrufe, Stand November 2026).
