# Code-Ausschnitte

Drei Ausschnitte aus dem privaten Code, wörtlich übernommen und gekürzt. Ausgelassene Zeilen sind mit „# …“ markiert, die Zeilennummern beziehen sich auf die Originaldatei.

## Der Code entscheidet, nicht die KI

Die KI ordnet ein. Ob eine E-Mail automatisch verteilt wird, legt danach diese Regelkette fest.

**`classify.py`** · gekürzt (Zeilen 144–152, 155–159, 161, 170)

```python
if not valid:
    reason = "invalid_output"
elif rules.hit:
    reason = f"rule:{rules.hit}"
elif injection:
    reason = "model_injection_flag"
elif category == "sonstiges":
    reason = "sonstiges"
elif any(CATEGORY_FOLDER[o] != CATEGORY_FOLDER[category] for o in others):
# …
    reason = "multiple_intents"
elif confidence < threshold:
    reason = "low_confidence"
else:
    reason = None
# …
review = reason is not None
# …
    target_folder=REVIEW_FOLDER if review else CATEGORY_FOLDER[category],
```

- Eine Antwort, die nicht ins Schema passt, geht an den Menschen.
- Ein Treffer der festen Regeln geht vor, egal was die KI meldet.
- Die Selbsteinschätzung der KI zählt erst ganz zum Schluss, weil auf sie kein Verlass ist.
- Sobald irgendein Grund vorliegt, ist der Ordner „Prüfen“.

## Nur ein Lauf zur selben Zeit

Alle zwei Minuten startet ein Lauf. Die Sperre verhindert, dass zwei dieselbe E-Mail bearbeiten.

**`live.py`** · gekürzt (Zeilen 41–49)

```python
def acquire_lock(name: str, holder: str, ttl_s: int = 1800, conn: psycopg.Connection | None = None) -> bool:
    def run(c):
        row = c.execute(
            "insert into run_lock (name, holder, expires_at) values (%s, %s, now() + make_interval(secs => %s)) "
            "on conflict (name) do update set holder = excluded.holder, expires_at = excluded.expires_at "
            "where run_lock.expires_at < now() or run_lock.holder = excluded.holder returning holder",
            (name, holder, ttl_s),
        ).fetchone()
        return row is not None
```

**`test_live.py`** · gekürzt (Zeilen 70–76, 80–82)

```python
def test_lock_excludes_second_holder_until_released(conn):
    assert live.acquire_lock("live", "run-1", ttl_s=600, conn=conn) is True
    assert live.acquire_lock("live", "run-2", ttl_s=600, conn=conn) is False
    live.release_lock("live", "run-2", conn=conn)  # fremder Halter darf nicht freigeben
    assert live.acquire_lock("live", "run-2", ttl_s=600, conn=conn) is False
    live.release_lock("live", "run-1", conn=conn)
    assert live.acquire_lock("live", "run-2", ttl_s=600, conn=conn) is True
# …
def test_expired_lock_can_be_taken(conn):
    assert live.acquire_lock("live", "run-1", ttl_s=-1, conn=conn) is True  # sofort abgelaufen (abgestürzter Lauf)
    assert live.acquire_lock("live", "run-2", ttl_s=600, conn=conn) is True
```

- Prüfen und Setzen passieren in einem einzigen Datenbankbefehl, dazwischen kann nichts geraten.
- Nach einem Absturz läuft die Sperre ab und blockiert nicht für immer.
- Ein fremder Lauf darf die Sperre nicht freigeben.
- Auch der Absturz ist als Test festgehalten.

## Vom Fund zum Test

So gehe ich mit einem Fehler um. Beispiel: Dateinamen von Anhängen gingen unverändert an die KI.

- **Fund:** Ablaufdiagramm gegen den Code geprüft
- **Korrektur:** im System, nicht nur im Text
- **Test:** hält den Fehler dauerhaft fest
- **Nachmessung:** 119 von 124 Eingaben zeichengleich, die 5 mit Anhang: gleiche Kategorie, gleicher Ordner

**`classify.py`** · vorher und nachher

```diff
-attachments = ", ".join(f"{a.name} ({a.content_type})" for a in mail.attachments) or "keine"
+attachments = _attachment_summary(mail.attachments)
```

**`classify.py`** · gekürzt (Zeilen 94–102)

```python
def _attachment_label(content_type: str) -> str:
    mime = content_type.split(";", 1)[0].strip().lower()
    return "Bild" if mime.startswith("image/") else ATTACHMENT_LABEL.get(mime, "Datei")


def _attachment_summary(attachments: list[Attachment]) -> str:
    if not attachments:
        return "keine"
    return f"{len(attachments)} ({', '.join(_attachment_label(a.content_type) for a in attachments)})"
```

**`test_classify.py`** · gekürzt (Zeilen 171–174, 182–190)

```python
def test_attachment_name_never_reaches_the_model():
    prompt = prompt_with(("Lebenslauf_Max_Muster.pdf", "application/pdf"), ("Foto Muster.jpg", "image/jpeg"))
    assert "Muster" not in prompt and "Lebenslauf" not in prompt
    assert "Anhänge: 2 (PDF, Bild)\n" in prompt
# …
@pytest.mark.parametrize("content_type", [
    'application/pdf; name="Lebenslauf_Max_Muster.pdf"',  # Dateiname als Parameter
    "Max Muster",                                          # frei erfundener Typ
    "application/x-max-muster",
    "image/max-muster",
])
def test_content_type_is_not_passed_through(content_type):
    # Auch der Typ kommt vom Absender: nur Bezeichnungen aus der festen Liste dürfen in den Prompt
    assert "muster" not in prompt_with(("a.pdf", content_type)).lower()
```

- Vorher: Dateiname und Typ kamen vom Absender und gingen wörtlich mit.
- Jetzt: nur Anzahl und Art, aus einer festen Liste.
- Der Test prüft den Text, der wirklich beim Anbieter ankommt, nicht nur die Hilfsfunktion.
- Auch der Typ kann einen Namen enthalten. Deshalb zählt nur, was in der Liste steht.
