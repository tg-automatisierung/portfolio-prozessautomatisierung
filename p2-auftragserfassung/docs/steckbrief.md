# Bestellungen aus E-Mail und PDF automatisch ins ERP

**Ausgangslage.** Im Großhandel kommen Bestellungen per E-Mail, oft als PDF und jedes Mal in einem anderen Layout. Der Innendienst liest sie, sucht Kunde und Artikel heraus und tippt alles von Hand ins ERP – Zeit, die für Beratung und Rückfragen fehlt, und eine Quelle für Tippfehler. Beispiel: ein technischer Großhändler für Befestigungstechnik, Werkzeug und Arbeitsschutz.

**Was automatisiert ist – und wo der Mensch freigibt.** Das System liest die Bestellung aus Mail und PDF, ermittelt den Kunden über das CRM und ordnet jede Position einem Artikel im ERP zu. Es prüft Menge, Preis, Bestand, Lieferadresse und Liefertermin und legt einen Auftragsentwurf an. Eine Ampel zeigt, wie viel Prüfung nötig ist: grün ohne Hinweis, gelb mit markierten Hinweisen, rot als Aufgabe zur Erfassung von Hand (z. B. Scans oder unbekannte Absender). Gebucht wird nur vom Menschen – die Automatik hat im ERP technisch kein Buchungsrecht.

**Messergebnis aus dem Testlauf (Cloud-KI).** 31 Testbestellungen mit vielen Sonderfällen, die bei der Entwicklung nicht verwendet wurden: **23 lagen als fertiger Auftragsentwurf vor.** 19 davon waren vollständig richtig; die 4 fehlerhaften hatte das System alle zur Prüfung markiert. Die übrigen 8, etwa Scans und unbekannte Absender, hat es alle richtig zur Erfassung von Hand weitergegeben. Grüne Aufträge waren zu **100 %** richtig (alle drei Cloud-Anbieter, je 6 bis 7 Fälle). Bestellnummer, Termin und Lieferadresse liest das System zu **98,6 %** richtig, Artikel und Mengen zu **95,4 %**. Einen fertigen Entwurf zu prüfen und zu korrigieren dauerte 1:42 Minuten (mit neu anzulegender Lieferadresse 2:23 Minuten) statt 3:06 Minuten von Hand, also rund **25 bis 45 % weniger Zeit** (Stoppuhr, je fünf Bestellungen). Danach war jeder Auftrag richtig; beim Abtippen fehlten 4 von 24 Positionen und eine Lieferadresse. Eine spätere Regeländerung wurde an zwölf neuen Bestellungen blind nachgemessen: Sie hilft nur bei bekannten Mustern, die neuen Bestellungen legte das System fast alle vorsichtig zur Prüfung vor.

**Kosten pro Vorgang.** Im Test 0 € (kostenlose KI-Stufe). Im Echtbetrieb mit einem bezahlten Modell 0,03 bis 0,1 Cent je Bestellung – unter einem Euro für 1.000 Bestellungen. Laufzeit 2 bis 5 Sekunden je Bestellung.

**Wahl des KI-Modells.** Drei Cloud-Anbieter liefern im Vergleich gleich gute Ergebnisse und lassen sich ohne Umbau tauschen – nach Preis, Geschwindigkeit oder Datenschutz. Auf Wunsch liest ein lokales Modell die Bestellung, dann bleiben die Daten im Haus. Drei lokale Modelle sind gemessen: Sie übernehmen das Abtippen, ein Mensch prüft jeden Auftrag.

**Angebundene Systeme.** Outlook-Postfach über die Microsoft-Schnittstelle, CRM HubSpot (Kundenzuordnung, Notiz nach dem Buchen), ERP ERPNext (Entwurf, Aufgabe, Buchen). Eine Statistikseite zeigt Aufträge je Ampelfarbe, Kosten, offene Entwürfe und wie oft ein grüner Entwurf vor dem Buchen noch korrigiert werden musste.

**Übergabe.** Kurzanleitung für den Innendienst (Ampel, Hinweise, Buchen), Fehlerhinweise erscheinen als Aufgabe im ERP, nichts geht still verloren.

*Werkzeuge: n8n · Microsoft Graph · Python (FastAPI) · Docker · PostgreSQL · ERPNext · HubSpot · Gemini, OpenAI, Claude, Ollama (austauschbar)*
