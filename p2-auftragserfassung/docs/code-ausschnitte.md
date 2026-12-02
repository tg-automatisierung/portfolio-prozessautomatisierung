# Code-Ausschnitte

Drei Ausschnitte aus dem privaten Code, wörtlich übernommen und gekürzt. Ausgelassene Zeilen sind mit „# …“ markiert, die Zeilennummern beziehen sich auf die Originaldatei.

## Die Ampel folgt Regeln, nicht der KI

Jeder Grund hat eine feste Farbe und einen lesbaren Satz. Der steht später am Entwurf.

**`pruefung.py`** · gekürzt (Zeilen 28–29, 40–46, 93–96)

```python
GRUENDE: dict[str, tuple[Literal["rot", "gelb"], str]] = {
    "KEINE_BESTELLUNG": ("rot", "Keine Bestellung erkannt (z. B. Anfrage)"),
# …
    "INJECTION": ("rot", "Verdacht auf eingeschleuste Anweisung: {detail}"),
    "ARTIKEL_UNSICHER": ("gelb", "Pos. {pos}: Artikel unsicher zugeordnet – Kunde schrieb „{text}“ → {item_code} "
                                 "(Trefferwert {score})"),
    "ARTIKEL_NICHT_ZUORDENBAR": ("gelb", "Pos. {pos}: kein passender Artikel für „{text}“ – nicht im Entwurf"),
    "BESTAND_KNAPP": ("gelb", "Pos. {pos}: {item_code} – bestellt {bedarf} {le}, verfügbar {verfuegbar} {le}"),
    "PREIS_ABWEICHUNG": ("gelb", "Pos. {pos}: {item_code} – Kunde nennt {kunde} €, Preisliste {liste} € je {uom}"),
    "EINHEIT_UMGERECHNET": ("gelb", "Pos. {pos}: {menge_kunde} {einheit_kunde} umgerechnet in {menge} {uom}"),
# …
def ampel(gruende: list[Grund]) -> Literal["grün", "gelb", "rot"]:
    if any(g.farbe == "rot" for g in gruende):
        return "rot"
    return "gelb" if gruende else "grün"
```

- Ein Verdacht auf eingeschleuste Anweisungen ist immer rot.
- Der Satz nennt, was der Kunde schrieb und was im ERP steht. Der Mitarbeiter muss nichts nachschlagen.
- Ein roter Grund genügt, dann entsteht kein Entwurf.
- Grün heißt: Es liegt kein einziger Grund vor. Eine Farbe von der KI gibt es nicht.

## Buchen kann nur ein Mensch

Das Recht fehlt in der Rolle, und ein Test gegen das laufende ERP prüft es.

**`seed_erp.py`** · gekürzt (Zeilen 37–38)

```python
INTEGRATION_EXTRA = {"Sales Order": ["write", "create"], "Comment": ["read", "create"],
                     "File": ["read", "create"], "ToDo": ["read", "write", "create"]}
```

**`test_erp_seed_live.py`** · gekürzt (Zeilen 50–58)

```python
def test_integration_creates_draft_but_cannot_submit(erp_integration, erp_admin):
    so = erp_integration.insert(make_order(po_no="TEST-E17"))
    try:
        assert so["docstatus"] == 0
        with pytest.raises(ErpError) as e:
            erp_integration.submit("Sales Order", so["name"])
        assert _forbidden(e.value)
    finally:
        raeume_auf(erp_admin, [("Sales Order", so)])  # gebucht (unerwartet): bleibt stehen und wird gemeldet
```

- Beim Auftrag nur ändern und anlegen. „submit“, also buchen, steht nicht dabei.
- Der Entwurf entsteht, ungebucht.
- Der Versuch zu buchen muss scheitern, mit „nicht erlaubt“.
- Sollte er doch gelingen, räumt der Test nichts still weg, sondern meldet es.

## Blind nachgemessen

So prüfe ich eine Änderung: an Fällen, die ohne Kenntnis der Änderung geschrieben sind.

- **Befund:** vier Bestellungen gelb statt grün, weil Regeln zu streng waren
- **Einfrieren:** 12 neue Fälle per Prüfsumme, vor der Änderung
- **Blind messen:** geschrieben von einem KI-Agenten, der die Änderung nicht kannte
- **Offen benennen:** hilft nur bei den bekannten Mustern

**`vergleich.py`** · gekürzt (Zeilen 42–44, 199–208)

```python
GLEICH = (("Commit", "git_commit"), ("Prompt-Hash", "prompt_sha256"), ("Schema-Hash", "schema_sha256"),
          ("Quellstand", "quellstand_sha256"), ("Dienststand (dienst_quellstand_sha256)", "dienst_quellstand_sha256"),
          ("Weg", "weg"), ("Zeitlimits", "zeitlimits"))
# …
    for name, schluessel in GLEICH:
        werte = {p.name: d.get(schluessel) for p, d in laeufe}
        fehlt = [n for n, w in werte.items() if not w]
        if fehlt:
            warnungen.append(f"{name} fehlt in: {', '.join(fehlt)}")
        verschieden = {_kurz(w) for w in werte.values() if w}
        if len(verschieden) > 1:
            warnungen.append(f"{name} unterschiedlich: " + "; ".join(f"{n}={_kurz(w)}" for n, w in werte.items()))
        elif verschieden and not fehlt:
            hinweise.append(f"{name}: gleich in allen Dateien ({next(iter(verschieden))[:12]})")
```

- Code, Prompt, Schema und der Stand des laufenden Dienstes stehen als Prüfsumme in jeder Ergebnisdatei.
- Fehlt eine Prüfsumme, ist der Vergleich nicht belegt.
- Weicht eine ab, meldet das Skript, dass der Vergleich nicht fair wäre.
