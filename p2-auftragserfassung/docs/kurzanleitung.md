# Kurzanleitung für den Innendienst: Bestellungen aus dem Postfach

Bestellungen, die im Ordner **Vertrieb/Bestellungen** landen, erfasst das System selbst als **Auftragsentwurf in ERPNext**. Es bucht **nie** – das tun nur Sie. Eine Ampel am Auftrag zeigt, wie viel Prüfung nötig ist.

## Wo Sie was finden

| Wo | Was |
|---|---|
| ERPNext → **Verkauf → Kundenauftrag**, Status „Entwurf“ | grüne und gelbe Bestellungen als Entwurf, Feld **Ampel (P2)** (grün/gelb), unten der Kommentar **„P2-Prüfung“** mit den Hinweisen, in der Seitenleiste unter den Anhängen das PDF der Bestellung |
| ERPNext → **Aufgaben (ToDo)**, Ihnen zugewiesen | rote Bestellungen: Grund, Absender, Betreff, Eingangszeit, Link zur Mail; das PDF hängt an der Aufgabe |
| Outlook, Ordner Vertrieb/Bestellungen | an jeder erledigten Mail eine Kategorie: **P2 grün**, **P2 gelb**, **P2 rot** oder **P2 Fehler** |

## Was Sie je Farbe tun

- **Grün** – vollständig, ohne Abweichung aus Sicht des Systems: Kunde, Artikel, Menge, Preis, Bestand, Lieferadresse und Termin passen. Kurz gegen das PDF prüfen und **buchen** (Absenden / „Submit“).
- **Gelb** – Entwurf mit Hinweisen: den Kommentar **„P2-Prüfung“** lesen, die genannten Punkte prüfen, im Entwurf korrigieren und **buchen**. Ist die Bestellung keine echte Bestellung oder schon erfasst: Entwurf **löschen**.
- **Rot** – kein Entwurf: Die Aufgabe sagt, warum (z. B. Scan ohne Text, Kunde nicht ermittelbar, Verdacht auf eingeschleuste Anweisung). Bestellung **von Hand erfassen** wie gewohnt und die Aufgabe schließen.

Ihre Änderungen am Entwurf werden beim Buchen festgehalten. Daraus entsteht die **Korrekturquote** der Statistik – sie zeigt, wie oft „grün“ doch eine Korrektur brauchte.

## Die häufigsten Hinweise

| Hinweis | Was zu tun ist |
|---|---|
| **Artikel unsicher zugeordnet** – Kunde schrieb „…“ → Artikel | prüfen, ob der vorgeschlagene Artikel gemeint ist; sonst den Artikel tauschen |
| **Kein passender Artikel für „…“** – nicht im Entwurf | Position von Hand ergänzen oder beim Kunden nachfragen |
| **Lieferadresse … ist beim Kunden nicht hinterlegt** | Adresse prüfen (fremde Adresse? Betrugsversuch?), bei Bedarf beim Kunden bestätigen lassen |
| **Bestand knapp** – bestellt …, verfügbar … | Liefertermin oder Teillieferung klären |
| **Preis weicht ab** – Kunde nennt …, Preisliste … | Absprache prüfen (Sonderpreis, Angebot?) |
| **Menge umgerechnet / nicht durch VPE teilbar / Einheit angenommen** | Menge im Entwurf kontrollieren |
| **Wunschtermin vor dem frühesten Liefertag** | Termin mit dem Kunden klären |
| **Liefertermin nicht angegeben – Standard …** | Standardtermin übernehmen oder anpassen |
| **Kunde nur über die Absender-Domain zugeordnet** | Absender ist kein bekannter Kontakt: Kunde prüfen |
| **Bestellnummer … schon vorhanden** | mögliche Doppelbestellung: vorhandenen Auftrag ansehen, ggf. Entwurf löschen |
| **Mailtext und PDF widersprechen sich** | beides lesen; der Entwurf folgt dem PDF |
| **Hinweis des Kunden: …** | z. B. neue Rechnungsadresse oder Bitte um Rückruf – bearbeiten wie gewohnt |
| **Mehrere PDFs angehängt** | Positionen beider PDFs stehen im Entwurf: doppelte Fassung streichen |

## Hinweise des Systems

- **Aufgabe „technischer Fehler“** (Kategorie **P2 Fehler** an der Mail): Die Bestellung ließ sich nach drei Versuchen nicht verarbeiten. Die Aufgabe sagt, ob schon ein Entwurf existiert („nicht neu erfassen“) oder ob Sie von Hand erfassen sollen.
- **Aufgabe aus dem Fehler-Workflow „P2 Fehler“:** Ein Teil der Automatik ist gestört (z. B. Dienst nicht erreichbar). Höchstens eine solche Aufgabe je Tag und Ablauf; bitte an die IT weitergeben. Bestellungen bleiben unmarkiert und werden nachgeholt, sobald alles wieder läuft.

## Was das System nie tut

- Es bucht keinen Auftrag – technisch nicht möglich.
- Es antwortet keinem Kunden und verschiebt oder löscht keine Mail.
- Es legt keine Kunden, Adressen oder Artikel an und ändert keine Stammdaten.

## Statistik

Im Browser auf der Statistikseite des Dienstes: Aufträge nach Ampelfarbe, Gründe, warum Aufträge an Sie gehen („Warum an den Menschen?“), Korrekturen, Korrekturquote grün, offene Entwürfe, Fehler, Kosten und Laufzeit je Auftrag. Oben rechts umschalten zwischen Live-Betrieb, Übungsläufen und einer gekennzeichneten Beispielansicht aus der Messung.
