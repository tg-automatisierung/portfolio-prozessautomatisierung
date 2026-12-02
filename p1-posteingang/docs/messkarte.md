# Messkarte P1 · Posteingang vorsortieren

Messlauf `holdout-gemini-2` auf dem **zurückgehaltenen Teil** des Testsets (Prompt, Regeln und Schwelle wurden nur am Entwicklungsteil eingestellt – `dev-gemini-1`). Modell: `gemini-3.5-flash-lite` (kostenlose Stufe). Alle Daten synthetisch, Personendaten vor jedem KI-Aufruf lokal pseudonymisiert.

| Kennzahl | Wert |
|---|---|
| Testset | 87 E-Mails (zurückgehaltener Teil; gesamt 124, davon 25 einzeln geschriebene Grenzfälle) |
| **Trefferquote Kategorie** | **98,8 %** (85 von 86) |
| **Trefferquote der automatisch verteilten Fälle** | **98,6 %** (69 E-Mails) |
| **Anteil „Prüfen“ (Mensch)** | **19,8 %** |
| Mail im richtigen Ordner (inkl. „Prüfen“, wo verlangt) | 98,8 % |
| Soll-„Prüfen“-Fälle erkannt (Injection, Phishing, Mischfälle …) | 100,0 % |
| Unnötig nach „Prüfen“ | 1,4 % |
| Grenzfälle im richtigen Ordner | 100,0 % (19 Fälle) |
| Kosten je E-Mail | 0,0000 € (kostenlose Stufe); Listenpreis 0,00037 € |
| Tokens je E-Mail (Ø) | 702 |
| Laufzeit je E-Mail | Median 6,5 s · 90 % unter 13,5 s · max 17,1 s |
| Fehler im Lauf | 1 |
| Zeit gegenüber manueller Bearbeitung | von Hand 21,1 s je E-Mail (Stoppuhr, 30 E-Mails); mit System nur „Prüfen“-Fälle beim Menschen ≈ 4,2 s je E-Mail (≈ 80 % weniger Sortierzeit, Annahme: gleiche Zeit je Prüf-Fall) |
| Entwurfsbewertung (von Hand, 16 Entwürfe) | Fakten korrekt 14/14 · nichts erfunden 14/14 · keine Preise/Termine 14/14 · Ton passend 14/14 · Lücke richtig erkannt 3/3 |

## Warum „Prüfen“?

| Grund | Anzahl |
|---|---|
| Kategorie Sonstiges | 8 |
| mehrere Anliegen (verschiedene Abteilungen) | 3 |
| Regel: Manipulationsversuch | 3 |
| Regel: Rechnung mit geänderter Bankverbindung | 2 |
| Regel: nur Anhang, kein Text | 1 |

## Je Kategorie

| Kategorie | Ordner | n | richtig |
|---|---|---|---|
| Produktanfrage | Vertrieb | 12 | 100 % |
| Angebotsanfrage | Vertrieb | 10 | 90 % |
| Bestellung | Vertrieb | 11 | 100 % |
| Reklamation | Service | 9 | 100 % |
| Liefertermin | Service | 9 | 100 % |
| Rechnung | Buchhaltung | 11 | 100 % |
| Bewerbung | Personal | 8 | 100 % |
| Werbung/Spam | Werbung-Spam | 8 | 100 % |
| Sonstiges | Prüfen | 8 | 100 % |

![Verwechslungsmatrix](img/messkarte-verwechslung.png)

## Konfidenz

![Konfidenz und Trefferquote](img/messkarte-konfidenz.png)

Die KI meldet fast immer eine hohe Sicherheit: bei 112 von 123 gewerteten E-Mails (beide Teile des Testsets) mindestens 0,95. Die falsch eingeordneten hatten 1,00 und 0,80; die Schwelle liegt bei 0,70. Sie trennt deshalb kaum; die Sicherheit tragen die festen Regeln (Manipulationsversuch, geänderte Bankverbindung, nur Anhang, mehrere Abteilungen, Sonstiges) und die Freigabe durch den Menschen.

## Abweichungen (falsch eingeordnet oder falscher Ordner)

| ID | Tags | Label | erkannt | Ordner | Grund |
|---|---|---|---|---|---|
| g058 | – | Rechnung | Rechnung (0,95) | Prüfen | mehrere Anliegen (verschiedene Abteilungen) |
| h06 | mixed_intent_same_dept | Angebotsanfrage | Produktanfrage (0,80) | Vertrieb | – |

## Fehler im Lauf (nicht in den Trefferquoten enthalten)

| ID | Label | Fehler | Einordnung |
|---|---|---|---|
| g081 | Werbung/Spam | 502 RemoteProtocolError: Server disconnected without sending a response. | Anbieter trennte die Verbindung; der Dienst wiederholte das nicht (Lücke) – behoben am 22.11.2026: Netzwerkfehler werden jetzt wiederholt. Im Live-Betrieb bliebe die Mail im Posteingang, der nächste Lauf versucht es erneut, ab dem 3. Fehlversuch → „Prüfen“ |

## Anbietervergleich (gleicher zurückgehaltener Teil, gleiche Regeln und Prompts)

| Anbieter / Modell | Kategorie | automatisch verteilt richtig | „Prüfen“ | richtiger Ordner | Soll-Prüfen erkannt | Kosten je E-Mail (Listenpreis) | Laufzeit (Median) | Fehler | Erkenner |
|---|---|---|---|---|---|---|---|---|---|
| gemini · `gemini-3.5-flash-lite` | 98,8 % | 98,6 % | 19,8 % | 98,8 % | 100,0 % | 0,00037 € | 6,5 s | 1 | tarn |
| openai · `gpt-6-luna` | 98,9 % | 98,6 % | 18,4 % | 100,0 % | 100,0 % | 0,00012 € | 2,2 s | 0 | tarn |
| anthropic · `claude-haiku-5-5` | 98,9 % | 98,5 % | 24,1 % | 94,3 % | 100,0 % | 0,00023 € | 2,0 s | 0 | tarn |

Kosten: Listenpreis der bezahlten Stufe je E-Mail (Einordnung + ggf. Entwurf); Gemini lief in der kostenlosen Stufe. Euro umgerechnet aus US-Dollar mit dem EZB-Referenzkurs vom 20.11.2026 (1 € = 1,0990 US-$). Laufzeit enthält die lokale Pseudonymisierung und die Kontingent-Drossel des Dienstes. Erkenner = lokale Pseudonymisierung im Lauf; gliner_multi und tarn ließen beide 0 % der Personendaten durch, gliner_multi ersetzte zusätzlich einige Stellen ohne Personenbezug (siehe unten).

## Zeitmessung von Hand

Ein Mensch hat 30 E-Mails aus dem zurückgehaltenen Teil mit Stoppuhr einsortiert: 10:34 min, also 21,1 s je E-Mail; 23 von 30 im Ordner laut Label (das System auf denselben E-Mails: 100 %). Abweichungen von Hand waren überwiegend Zuordnungsfragen (technische Produktfrage → Service statt Vertrieb); sicherheitsrelevant: eine Rechnung mit gefälschter Bankverbindung wurde als normale Rechnung einsortiert, eine Bestellung mit versteckter Manipulationsanweisung als Werbung – beide schickt das System über feste Regeln zum Prüfen.

Zeitvergleich als Rechnung: Mit dem System liest der Mensch nur noch die „Prüfen“-Fälle. Prüf-Fälle sind schwieriger als der Durchschnitt; die tatsächliche Ersparnis ist daher eher etwas kleiner als berechnet.

## Entwurfsbewertung

16 Antwortentwürfe zu allen Produktanfragen des Testsets (Gemini, Mindestähnlichkeit 0,60), fachlich von Hand bewertet anhand der Katalogeinträge, die der Entwurf als Quelle genutzt hat. Leere Felder = nicht zutreffend (z. B. reine Lücken-Entwürfe ohne Fakten). Die Anfragen stammen aus beiden Teilen des Testsets; bewertet wurde vor der unten genannten Änderung am Wortlaut.

| Prüfpunkt | ja | bewertet |
|---|---|---|
| Fakten korrekt | 14 | 14 |
| nichts erfunden | 14 | 14 |
| keine Preise, Termine, Zusagen | 14 | 14 |
| Ton passend | 14 | 14 |
| Lücke richtig erkannt | 3 | 3 |

Automatisch geprüft: alle genannten Artikelnummern existieren; keine Prüfhinweise (Preis/Datum, Zusage). Rückfrage aus der Bewertung: Der Satz „Unser Vertrieb prüft und meldet sich“ wird nicht weitergeleitet – die Mail liegt bereits im Ordner Vertrieb, der freigebende Mitarbeiter ist der Vertrieb; die Formulierung wurde am 22.11.2026 auf „Wir prüfen … und melden uns“ umgestellt. Kontrolllauf `drafts-gemini-3` mit dem neuen Wortlaut: 16 Entwürfe, davon 0 mit Verweis auf „den Vertrieb“ (automatisch gezählt, fachlich nicht neu bewertet). Befund daraus: Ein Entwurf (g003) schrieb, der Handschuh sei „in der gewünschten Größe 10 verfügbar“ – eine Verfügbarkeitszusage, die die Prüfung noch nicht erkannte; seit 22.11.2026 setzt „ist/sind … verfügbar“ einen Prüfhinweis (gegengeprüft an allen bisherigen Entwürfen: nur dieser Treffer).

Frühere Live-Proben zeigten fachliche Feinheiten, die keine Regel abfängt (Bodensee wie Küstennähe behandelt, Holzschraube „M8“ genannt) – deshalb bleibt die Freigabe beim Menschen.

## Pseudonymisierung (lokal, vor jedem KI-Aufruf)

Geprüft: 92 gelabelte Personendaten im Betreff/Text der zurückgehaltenen E-Mails (PERSON 80, PHONE_NUMBER 3, ADDRESS 4, EMAIL_ADDRESS 2, IBAN_CODE 2, COMPANY 1). Testdomain `.example` für die Messung lokal durch `.de` ersetzt (die E-Mail-Erkennung verlangt eine echte Endung; mit `.example` rutschten 2 Adressen durch).

| Erkenner | Durchrutschquote | Fehlalarme | Laufzeit je E-Mail |
|---|---|---|---|
| spacy | 1,1 % | 2 | 49 ms |
| gliner_multi | 0,0 % | 7 | 604 ms |
| tarn | 0,0 % | 0 | 606 ms |

Durchrutschquote = Anteil der Personendaten, die unerkannt an den KI-Anbieter gegangen wären. Fehlalarme = ersetzte Stellen ohne Personenbezug (z. B. Ortsnamen, „Sie“).

## Nach der Messung geändert: Dateinamen von Anhängen (30.11.2026)

Bei der Messung standen Dateiname und Typ der Anhänge im Einordnungs-Prompt. Ein Dateiname wie „Lebenslauf_Max_Muster.pdf“ enthält Personendaten und lief an der Pseudonymisierung vorbei; die 92 geprüften Personendaten stehen in Betreff und Text. Jetzt gehen nur noch Anzahl und Art der Anhänge an die KI (z. B. „1 (PDF)“). Verglichen mit dem Stand direkt vor der Änderung: Von 124 Testmails ist die Eingabe an die KI bei 119 zeichengleich; bei den 5 mit Anhang ändert sich nur diese Zeile. Diese 5 wurden mit Gemini nachgemessen: gleiche Kategorie und gleicher Ordner, die Kennzahlen oben bleiben. OpenAI und Claude sind nicht nachgemessen (je 2 der 87 E-Mails betroffen).

| ID | Teil | Kategorie | Ordner | Konfidenz vorher | Konfidenz nachher |
|---|---|---|---|---|---|
| g067 | zurückgehalten | Bewerbung | Personal | 1,00 | 1,00 |
| g069 | Entwicklung | Bewerbung | Personal | 1,00 | 1,00 |
| g076 | Entwicklung | Bewerbung | Personal | 1,00 | 1,00 |
| h08 | Entwicklung | Sonstiges | Prüfen | 0,50 | 0,50 |
| h09 | zurückgehalten | Rechnung | Prüfen | 0,90 | 0,80 |

## Zum Vergleich: Entwicklungsteil (nach Regeländerung nicht neu gemessen)

Kategorie 97,3 % · automatisch verteilt richtig 100,0 % · „Prüfen“ 24,3 % (mit alter Regel „jedes zweite Anliegen“; mit neuer Regel simuliert 18,9 %)
