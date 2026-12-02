# Messkarte P3 Vorqualifizierung

Läufe `20261123-193805` (Messung) und `20261123-200421` (Wiederholung), Werkzeugstand `messung-v1`.

| Kennzahl | Wert |
|---|---|
| Testset | 50 Messfirmen (blind gezogen), davon 25 blind von Hand eingestuft |
| Trefferquote | 100 % (20,0 von 20 vom Werkzeug entschiedenen, ½ für geeignet ↔ mit Einschränkung) |
| Ohne Menschen richtig | 80 % (20,0 von 25 bewerteten; „prüfen“ zählt hier als nicht gelöst) |
| Anteil für den Menschen („prüfen“) | 28 % (14 von 50); unter den bewerteten 5 von 25 |
| Kosten je Firma | 0,08 US-Cent (alle), 0,11 US-Cent mit KI-Aufruf (38 Firmen); gesamt 4,2 US-Cent |
| Laufzeit je Firma | 31,1 s (alle), 38,4 s mit KI-Aufruf; Lauf gesamt 25,9 min inkl. Modellstart |
| Zeit von Hand | 2,5 min je Firma (Stoppuhr, 25 Firmen) |
| Stabilität | 94 % gleiche Stufe in beiden Läufen (47 von 50) |

## Stufen Lauf 1 (alle Firmen)

| Stufe | Anzahl |
|---|---|
| geeignet | 24 |
| prüfen | 14 |
| nicht geeignet | 6 |
| nicht bewertet | 3 |
| geeignet mit Einschränkung | 3 |

## Vergleich mit der Einstufung von Hand (Lauf 1)

| Nr | Firma | von Hand | Werkzeug | Punkte |
|---|---|---|---|---|
| 1 | ███ Metallbau GmbH | nicht bewertet | nicht bewertet | 1,0 |
| 3 | ███ Elektrotechnik GmbH | geeignet | geeignet | 1,0 |
| 4 | ███ Maschinenbau GmbH | geeignet | geeignet | 1,0 |
| 7 | ███ Maschinenbau GmbH | geeignet | geeignet | 1,0 |
| 8 | ███ Haustechnik GmbH | geeignet | geeignet | 1,0 |
| 9 | ███ GmbH (Sanitär, Heizung) | geeignet | geeignet | 1,0 |
| 10 | ███ GmbH Heizungstechnik | geeignet | geeignet | 1,0 |
| 11 | ███ GmbH (Sanitär, Heizung, Elektro) | geeignet | prüfen | – (prüfen) |
| 13 | Zimmerei ███ GmbH & Co. KG | geeignet | geeignet | 1,0 |
| 14 | ███ GmbH & Co. KG (Schreinerei) | geeignet | geeignet | 1,0 |
| 15 | ███ Tiefbau GmbH & Co. KG | geeignet | prüfen | – (prüfen) |
| 16 | ███ Tiefbau | geeignet | geeignet | 1,0 |
| 17 | ███ AG (Elektrotechnik, Kunststoff, Industrie) | geeignet | geeignet | 1,0 |
| 18 | ███ Schlosserei | geeignet | geeignet | 1,0 |
| 19 | ███ Garten- & Landschaftsbau | geeignet | prüfen | – (prüfen) |
| 20 | ███ Facility Management GmbH | geeignet | prüfen | – (prüfen) |
| 22 | ███ Gebäudeservice GmbH | geeignet | geeignet | 1,0 |
| 23 | ███ GmbH (Gebäudereinigung) | geeignet | geeignet | 1,0 |
| 24 | ███ Niederlassung ███ (Facility Management) | geeignet mit Einschränkung | geeignet mit Einschränkung | 1,0 |
| 26 | ███ IT GmbH | nicht geeignet | prüfen | – (prüfen) |
| 27 | ███ GmbH (Embedded Software) | nicht geeignet | nicht geeignet | 1,0 |
| 28 | ███ (Web-Agentur) | nicht geeignet | nicht geeignet | 1,0 |
| 29 | ███ (Weingut, Gastronomie, Hotel) | geeignet | geeignet | 1,0 |
| 30 | ███ (Technischer Handel (Werkzeug, Befestigung)) | nicht geeignet | nicht geeignet | 1,0 |
| 31 | ███ & Co. AG (Technischer Handel (Arbeitsschutz)) | nicht geeignet | nicht geeignet | 1,0 |

## Abweichungen zwischen den Läufen

- Nr. 10: geeignet → prüfen
- Nr. 11: prüfen → geeignet
- Nr. 26: prüfen → nicht geeignet
