# Posteingang vorsortieren mit Antwortentwürfen

**Ausgangslage.** In vielen Betrieben landet alles in einem Sammelpostfach: Produktfragen, Bestellungen, Reklamationen, Rechnungen, Bewerbungen und Werbung. Jemand im Innendienst liest jede Mail, leitet sie weiter und beantwortet wiederkehrende Produktfragen von Hand – Zeit, die für die eigentliche Kundenbetreuung fehlt. Beispiel: ein technischer Großhändler für Befestigungstechnik, Werkzeug und Arbeitsschutz.

**Was automatisiert ist – und wo der Mensch freigibt.** Neue E-Mails werden automatisch in die Abteilungsordner verteilt. Unsichere und heikle Fälle – etwa eine Rechnung mit geänderter Bankverbindung oder eine Mail, die das System manipulieren will – kommen in einen Ordner „Prüfen“. Für Produktanfragen liegt ein Antwortentwurf aus dem eigenen Katalog bereit, ohne Preise, Termine oder Zusagen. Gesendet wird nur von Hand; das System hat technisch kein Senderecht.

**Messergebnis aus dem Testlauf.** 124 Test-E-Mails, davon 25 einzeln geschriebene Grenzfälle; gemessen auf 87 zurückgehaltenen. **Vier von fünf E-Mails verteilt das System selbst, im Test alle 69 in den richtigen Abteilungsordner.** Jede fünfte (**19,8 %**) legt es einem Menschen vor, darunter alle 8 heiklen Fälle, etwa gefälschte Bankverbindungen und Manipulationsversuche. Die Art der Anfrage erkennt es zu **98,8 %** richtig (85 von 86). Das Sortieren braucht rund **80 % weniger Zeit**: im Schnitt 4 statt 21 Sekunden je E-Mail (berechnet aus einer Stoppuhr-Messung). Alle 14 geprüften Antwortentwürfe mit Fachangaben waren richtig; wo der Katalog keine Antwort hatte, hat das System das gesagt (3 von 3).

**Kosten pro Vorgang.** Im Test 0 € (kostenlose KI-Stufe, mit ihr sind die 98,8 % gemessen). Für den Echtbetrieb ist ein anderes, bezahltes Modell empfohlen: rund 12 Cent für 1.000 E-Mails, im selben Test zu 98,9 % richtig.

**Wo die Daten bleiben.** Namen, Adressen, Telefonnummern und Bankdaten werden vor jedem KI-Aufruf lokal durch Platzhalter ersetzt; die Zuordnung bleibt auf dem eigenen Rechner. Im Test wurden alle 92 Personendaten erkannt und ersetzt. Das Protokoll speichert keinen Mailtext. Für echte Kundendaten: bezahlter KI-Tarif ohne Training, Auftragsverarbeitungsvertrag, möglichst Verarbeitung in der EU.

**Angebundene Systeme.** Outlook-Postfach über die Microsoft-Schnittstelle; Produktkatalog als Wissensdatenbank; Übersicht (Dashboard) mit Anfragen je Kategorie, Spitzenzeiten und meistgefragten Artikeln. Funktioniert genauso mit Microsoft 365 und anderen Mail-Anbietern.

**Übergabe.** Kurzanleitung für den Innendienst (Ordner, „Prüfen“ abarbeiten, Entwurf freigeben), Einweisung von etwa einer Stunde, Fehlerhinweise erscheinen direkt im Postfach.

*Werkzeuge: n8n · Microsoft Graph · Python (FastAPI) · Docker · PostgreSQL mit pgvector · Presidio und GLiNER (Pseudonymisierung) · Gemini, OpenAI, Claude (austauschbar)*
