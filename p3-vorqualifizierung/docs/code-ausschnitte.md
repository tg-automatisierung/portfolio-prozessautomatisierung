# Code-Ausschnitte

Drei Ausschnitte aus dem privaten Code, wörtlich übernommen und gekürzt. Ausgelassene Zeilen sind mit „# …“ markiert, die Zeilennummern beziehen sich auf die Originaldatei.

## Kein Beleg, keine Wertung

Die KI liefert zu jeder Wertung ein Zitat. Dieser Code prüft, ob es wirklich auf der Website steht.

**`pruefung.py`** · gekürzt (Zeilen 100–109, 141–147)

```python
if len(zitat) < MIN_ZITAT:
    return "Zitat zu kurz", None
texte = {}
for url, text in seiten.items():
    texte.setdefault(_url(url), text)  # bei Kollision (Schrägstrich am Ende) gilt die erste
quelle = _url(beleg.quelle)
if quelle not in texte:
    return "Quelle ist keine der gelesenen Seiten", None
if not _wortgrenze(zitat, _normal(texte[quelle])):
    return "Zitat steht nicht im Text der Quelle", None
# …
    if grund is None:
        neu[name] = kurz or beleg
        if kurz:
            hinweise.append(f"{name}: Zitat auf {MAX_ZITAT} Zeichen gekürzt")
    else:
        neu[name] = Beleg(Ergebnis.OFFEN, "", "")
        hinweise.append(f"{name}: {beleg.ergebnis.value} auf offen gesetzt ({grund})")
```

- Zu kurze Zitate belegen nichts, ein einzelnes Wort steht fast überall.
- Die Seite muss eine sein, die das Programm wirklich gelesen hat.
- Das Zitat muss im Text dieser Seite stehen, an ganzen Wörtern.
- Hält der Beleg nicht, wird das Kriterium „offen“, egal wie sicher die KI war.

## Die KI wählt, der Code ruft ab

Kein frei klickender Agent: Die KI darf nur Seiten vorschlagen, die der Code selbst gefunden hat.

**`seitenwahl.py`** · gekürzt (Zeilen 98–111)

```python
gewaehlt: list[Link] = []
verworfen: list[str] = []
for eintrag in seiten:
    pfad = eintrag.get("pfad") if isinstance(eintrag, dict) else None
    if not isinstance(pfad, str):
        verworfen.append(UNGUELTIG)
        continue
    pfad = pfad.strip()
    link = nach_pfad.get(pfad)
    if link is None or (link not in gewaehlt and len(gewaehlt) >= MAX_SEITEN):
        verworfen.append(pfad)
    elif link not in gewaehlt:
        gewaehlt.append(link)
return gewaehlt, ergebnis, verworfen
```

- Was keine Textangabe ist, wird verworfen.
- Gesucht wird nur in der Liste, die der Code auf der Startseite gefunden hat.
- Eine erfundene oder fremde Adresse steht dort nicht und wird nie abgerufen.
- Höchstens drei Seiten je Firma, jede nur einmal.

## Ehrlich gezählt

So ist gemessen: Einstufung und Zählweise waren festgeschrieben, bevor ausgewertet wurde.

- **Zufall:** 65 Firmen mit festem Startwert aufgeteilt: 15 zum Üben, 50 zum Messen
- **Einfrieren:** Werkzeugstand vor der Messung per Git-Tag festgehalten
- **Blind einstufen:** 25 Firmen von Hand, ohne Ergebnisse zu sehen
- **Auswerten:** erst nachdem die Einstufung festgeschrieben war

**`auswertung.py`** · gekürzt (Zeilen 109–114, 190–201, 227–231)

```python
def punkte(werkzeug: Stufe, mensch: Stufe) -> float:
    if werkzeug == mensch:
        return 1.0
    if {werkzeug, mensch} == {Stufe.GEEIGNET, Stufe.EINSCHRAENKUNG}:
        return 0.5
    return 0.0
# …
    for b in bewertung:
        if b.nr not in l1:
            raise AuswertungsFehler(f"Firma {b.nr} fehlt in Lauf {lauf1}")
        w = Stufe(l1[b.nr][0])
        e.bewertet += 1
        if w == Stufe.PRUEFEN:
            e.pruefen_bewertet += 1
            p = float("nan")
        else:
            p = punkte(w, b.stufe)
            e.entschieden += 1
            e.treffer += p
# …
    for nr in sorted(set(l1) & set(l2), key=lambda x: (not x.isdigit(), int(x) if x.isdigit() else 0, x)):
        if l1[nr][0] == l2[nr][0]:
            e.gleich += 1
        else:
            e.abweichungen.append((nr, l1[nr][0], l2[nr][0]))
```

- Die Nachbarstufe zählt halb, alles andere gar nicht.
- Fehlt eine Firma, bricht die Auswertung ab, statt sie still wegzulassen.
- „prüfen“ zählt nicht als Treffer und nicht als Fehler, sondern als Anteil für den Menschen.
- Zwei Läufe werden Firma für Firma verglichen, jede Abweichung wird aufgelistet.
