# Kurzanleitung für den Innendienst

Das Sammelpostfach sortiert sich selbst vor. Alle paar Minuten verteilt das System neue E-Mails in die Abteilungsordner. Es verschickt **nie** etwas – Antworten gehen nur raus, wenn Sie selbst auf „Senden“ klicken.

## Die Ordner

| Ordner | Was dort landet | Ihre Aufgabe |
|---|---|---|
| **Vertrieb** | Produktanfragen, Angebotsanfragen | wie gewohnt bearbeiten; bei Produktanfragen liegt oft schon ein Antwortentwurf bereit |
| **Vertrieb/Bestellungen** | sicher erkannte Bestellungen | Ist die Auftragserfassung (Projekt P2) in Betrieb, werden sie dort automatisch als Auftragsentwurf in ERPNext erfasst, sonst wie gewohnt von Hand bearbeiten. Eine Bestellung, die in „Prüfen“ gelandet ist, nach der Sichtung hierher ziehen |
| **Service** | Reklamationen, Rücksendungen, Fragen zum Liefertermin | wie gewohnt bearbeiten |
| **Buchhaltung** | Rechnungen, Zahlungen, Gutschriften, Mahnungen | wie gewohnt bearbeiten |
| **Personal** | Bewerbungen | weiterleiten an die Personalverantwortlichen |
| **Werbung-Spam** | Newsletter, Werbung, Kaltakquise | gelegentlich durchsehen, dann löschen |
| **Prüfen** | alles, was ein Mensch entscheiden sollte (siehe unten) | **täglich abarbeiten** und in den richtigen Ordner ziehen |
| **Entwürfe** | Antwortentwürfe der KI | prüfen, anpassen, selbst senden |

## Was kommt nach „Prüfen“ – und warum?

- **Mehrere Anliegen für verschiedene Abteilungen** (z. B. Bestellung und Reklamation in einer Mail): bitte beide Anliegen weitergeben.
- **Verdacht auf Manipulation** (die Mail versucht, dem System Anweisungen zu geben): ganz normal lesen und einordnen.
- **Rechnung mit neuer Bankverbindung:** Vorsicht, typischer Betrugsversuch. Die neue Bankverbindung immer telefonisch über eine **bekannte** Nummer bestätigen lassen, nie über Angaben aus der Mail.
- **Nur Anhang, kein Text:** Anhang öffnen und einordnen.
- **Passt in keine Kategorie / unsicher:** einordnen oder beantworten.
- **Aus dem Junk-Ordner:** Eine echte Anfrage war im Spamfilter hängen geblieben. Eindeutiger Spam bleibt im Junk-Ordner.
- **Absender nicht freigegeben** (nur im Testbetrieb): Die Mail wurde nicht an die KI geschickt.

## Antwortentwurf prüfen und senden

1. Den Entwurf im Ordner **Entwürfe** öffnen (er hängt als Antwort an der Kundenmail, Empfänger und Betreff „AW:“ sind gesetzt).
2. Die **erste Zeile in eckigen Klammern** lesen:
   - **Quellen:** aus welchen Katalogeinträgen die Fakten stammen (Artikelnummern).
   - **„Antwort nicht in der Wissensdatenbank“:** Der Katalog beantwortet die Frage nicht vollständig – bitte selbst klären.
   - **Prüfhinweise**, z. B. `price_or_date` (es steht doch ein Preis oder Datum im Text), `invalid_article_ref` (Artikelnummer existiert nicht), `commitment` (Zusage wie „sofort lieferbar“): bitte genau prüfen.
3. Den Text fachlich prüfen – die KI kann Feinheiten falsch darstellen. Preise, Liefertermine und Zusagen ergänzen nur Sie.
4. **Die Hinweiszeile löschen** und senden.

## Hinweise des Systems

- **„[Automatik-Fehler] …“** im Ordner „Prüfen“: Eine E-Mail konnte nach drei Versuchen nicht automatisch verarbeitet werden. Sie liegt daneben – bitte von Hand bearbeiten.
- **„[Automatik-Fehler] Dienst nicht erreichbar“**: Die Vorsortierung läuft gerade nicht. Neue Mails bleiben im Posteingang und werden automatisch nachgeholt, sobald der Dienst wieder läuft. Bitte der IT melden.

## Übersicht

Die **Übersicht** (Dashboard im Browser, die Adresse nennt Ihnen die IT) zeigt, wie viele Anfragen je Kategorie eingehen, wie viel nach „Prüfen“ geht und warum, welche Artikel am häufigsten gefragt werden und zu welchen Zeiten die meiste Post kommt. Die Übersicht enthält keine Kundendaten, nur Summen. Die KI-Kosten stehen in Euro (umgerechnet aus US-Dollar, Kurs und Datum in der Fußzeile).
