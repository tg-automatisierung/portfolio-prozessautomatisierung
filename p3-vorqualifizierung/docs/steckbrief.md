# Vorqualifizierung von Geschäftskunden

**Ausgangslage.** Der Vertrieb hat eine Liste mit Firmen, etwa von einer Messe, aus Anfragen oder aus eigener Recherche, und will wissen, welche davon als Neukunden passen. Heute heißt das: jede Website von Hand öffnen, lesen, einschätzen, Notizen machen – Zeit, die im Verkaufsgespräch fehlt. Beispiel: ein technischer Großhändler für Befestigungstechnik, Werkzeug und Arbeitsschutz, der Handwerks- und Industriebetriebe in Südbaden sucht.

**Was automatisiert ist – und wo der Mensch entscheidet.** Das Werkzeug liest je Firma wenige Seiten der Website und prüft vier Kriterien aus einem Zielprofil: Bedarf, Region, Größe und Ausschluss (Wettbewerber, reines Büro). Zu jeder Wertung hält es ein wörtliches Zitat mit Fundstelle fest; die Einstufung folgt aus einer festen Regel. Es entsteht eine Rangliste mit Kurzinfo und Ansatzpunkten fürs Erstgespräch. Was sich nicht belegen lässt, geht als „prüfen“ an den Menschen. Das Werkzeug versendet nichts; den Kontakt nimmt der Vertrieb auf.

**Messergebnis.** 50 echte Firmen aus Südbaden, bei der Entwicklung nicht verwendet; 25 davon blind von Hand eingestuft, ohne die Ergebnisse zu sehen. **20 dieser 25 hat das Werkzeug selbst eingestuft, alle 20 wie von Hand** (100 %); die übrigen 5 hat es zur Prüfung vorgelegt. Im ganzen Test hat es 36 von 50 Firmen eingestuft und 14 vorgelegt (**28 %**). Von Hand dauerte die Einschätzung 2,5 Minuten je Firma; mit dem Werkzeug recherchiert der Mensch nur noch die „prüfen“-Fälle – rund **70 % weniger Recherchezeit** (gerechnet), die Aufbereitung inbegriffen: Kurzinfo, Belege und Ansatzpunkte liegen schon vor. Zwei Läufe ergaben für 94 % der Firmen dieselbe Stufe.

**Kosten pro Vorgang.** Rund 0,08 Cent je Firma, also etwa **77 Cent für 1.000 Firmen**. Laufzeit rund 30 Sekunden je Firma, ohne Aufsicht.

**Wo die Daten bleiben.** Gespeichert werden nur Firmendaten: Stufe, kurze Zitate, Quellen mit Abrufdatum. Namen, E-Mail-Adressen und Telefonnummern in Seiten- und Linktexten werden vor jedem KI-Aufruf lokal durch Platzhalter ersetzt; Seitentexte werden nie gespeichert. Einzelunternehmen werden nicht bewertet, weil ihre Firmendaten Personendaten sind. Websites werden schonend gelesen: robots.txt wird beachtet, Sperren werden nicht umgangen.

**Angebundene Systeme.** Eingabe als CSV-Liste, Ergebnis als HTML-Bericht (ohne Server, filter- und sortierbar) und als CSV, die sich über den CSV-Import in gängige CRM-Systeme übernehmen lässt. Das Zielprofil ist eine Textdatei: Ein anderer Vertrieb braucht ein neues Profil, keinen neuen Code.

**Übergabe.** Kurzanleitung für den Vertrieb (Liste vorbereiten, Bericht lesen, „prüfen“ abarbeiten), Einweisung von etwa einer Stunde.

*Werkzeuge: Python · OpenAI (strukturierte Ausgabe) · Pseudonymisierung lokal (GLiNER) · SQLite · HTML-Bericht*
