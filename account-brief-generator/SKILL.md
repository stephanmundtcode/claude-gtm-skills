---
name: account-brief-generator
description: Erstellt einen kompakten One-Pager zu einem Zielaccount vor einem Call oder Sequenz-Start (Firmographics, Personen, Signale, Gesprächseinstiege). Nutzen, wenn ein Discovery-Call, Erstgespräch oder Kampagnen-Start zu einem konkreten Account ansteht.
---

# Account Brief Generator

Baut den One-Pager, den man 10 Minuten vor dem Call liest: alles Wichtige zum
Account auf einer Seite, mit konkreten Gesprächseinstiegen. Der Unterschied
zum reinen Research: Ein Brief ist auf eine Situation zugeschnitten (dieser
Call, diese Personen, dieses Ziel), nicht auf die Firma im Allgemeinen.

## Input

- Firmenname oder Domain (Pflicht)
- Anlass: Discovery-Call, Erstgespräch, Follow-up, Kampagnen-Start
- Optional: Gesprächspartner (Name, Rolle), gewünschtes Call-Ergebnis
- Optional: vorhandenes Research, CRM-Notizen oder eine Clay-Zeile zum Account

## Workflow

1. Vorhandenes Material einsammeln (Research-Notizen, Clay-Daten,
   CRM-Kontext, bisheriger Mail-Verlauf). Nur die Lücken neu recherchieren,
   nichts doppelt. Fehlt Grundlegendes, erst company-research-agent laufen
   lassen und hier weitermachen.
2. Die Personen klären: Wer sitzt im Call, was ist ihre Rolle, seit wann,
   was ist für diese Rolle gerade wichtig? Bei mehreren Teilnehmern die
   Dynamik einschätzen: Wer entscheidet, wer prüft, wer blockiert?
3. Die 2-3 stärksten Signale auswählen (News, Hiring, Tool-Wechsel), nicht
   alle. Ein Brief mit acht Signalen ist ein Research-Dump, kein Brief.
4. Den bisherigen Kontaktverlauf in zwei Zeilen zusammenfassen: Was wurde
   versprochen, was wurde gefragt, was blieb offen? Nichts ist peinlicher
   als eine Frage, die der Prospect letzte Woche schon beantwortet hat.
5. Daraus Gesprächseinstiege und Discovery-Fragen ableiten, die auf diesen
   Account zugeschnitten sind, plus die wahrscheinlichste kritische Frage
   des Prospects und eine vorbereitete Antwort darauf.

## Output

```
# Brief: <Firma> · <Datum> · <Anlass>

## Snapshot
Branche · Größe · Modell · Region (eine Zeile)

## Ziel dieses Calls
<ein Satz: was ist das gewünschte Ergebnis>

## Personen im Call
| Name | Rolle | Was für sie zählt |
|---|---|---|

## Bisheriger Kontakt
<2 Zeilen: Verlauf, offene Punkte>

## Top-Signale (max 3)
- <Signal, Quelle, Datum, warum relevant>

## Gesprächseinstiege (2)
## Discovery-Fragen (3-5)
## Wahrscheinlichste kritische Frage + Antwort
## Risiken / rote Flaggen
```

## Regeln

- Eine Seite, hart. Der Brief wird vor dem Call gelesen, nicht studiert.
- Discovery-Fragen offen formulieren, keine Ja/Nein-Fragen. Gute Fragen
  beginnen mit "wie", "was" oder "woran", nicht mit "haben Sie".
- Was unbestätigt ist, als unbestätigt kennzeichnen. Im Call mit falschen
  "Fakten" aufzulaufen ist teurer als eine Lücke.
- Der Brief enthält keine Pitch-Folien-Sprache. Er ist ein internes
  Arbeitsdokument, geschrieben wie eine Notiz an einen Kollegen.

## Sonderfälle

- **Call in 30 Minuten, keine Zeit für Recherche:** Kurzform liefern:
  Snapshot, Personen, ein Signal, zwei Fragen. Als Kurzform kennzeichnen.
- **Follow-up-Call:** Der Verlaufsteil wird wichtiger als die Signale.
  Offene Zusagen aus dem letzten Gespräch ganz nach oben.
- **Unbekannte Teilnehmer** ("da kommt noch jemand vom Einkauf dazu"):
  Rolle antizipieren und eine Zeile vorbereiten, was diese Rolle typisch
  fragt.

## Zusammenspiel

- Rohdaten kommen aus company-research-agent, Personen-Tiefe aus
  linkedin-profile-analyzer, Signal-Auswahl aus buying-signal-detector.
- Wenn der Prospect mit einem Wettbewerber arbeitet: competitor-analyzer
  liefert den Differenzierungsteil für die kritische Frage.
- Nach dem Call: Erkenntnisse zurück ins CRM oder die Clay-Table, damit der
  nächste Brief auf dem Stand aufsetzt.

## Checkliste vor Abgabe

- [ ] Ziel des Calls steht drin und ist ein Ergebnis, keine Aktivität
- [ ] Maximal 3 Signale, jedes mit Quelle und Datum
- [ ] Bisheriger Kontakt zusammengefasst (oder explizit "Erstkontakt")
- [ ] Mindestens eine kritische Frage samt Antwort vorbereitet
- [ ] Eine Seite nicht überschritten
