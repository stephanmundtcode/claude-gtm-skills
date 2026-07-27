---
name: company-research-agent
description: Führt tiefes Research zu einer Zielfirma durch (Website, News, Jobs, Tech, Funding) und liefert ein strukturiertes Ergebnis. Nutzen, wenn ein Account verstanden werden soll, bevor Outreach, Call oder Qualifizierung passieren.
---

# Company Research Agent

Recherchiert eine Zielfirma end-to-end und verdichtet alles zu einem
strukturierten Research-Dokument, das direkt in Outreach oder einen Call
einfließen kann. Der Skill ersetzt die 45 Minuten Tab-Chaos vor einem
wichtigen Erstkontakt durch einen wiederholbaren Ablauf mit immer demselben
Output-Format.

## Input

- Firmenname oder Domain (Pflicht)
- Optional: wonach konkret gesucht wird (z. B. "machen die schon Paid Ads?",
  "wie groß ist das Sales-Team?")
- Optional: eine vorhandene Clay-Zeile zum Account, damit nichts doppelt
  recherchiert wird

## Workflow

1. **Basis:** Website lesen. Was verkaufen sie, an wen, mit welchem
   Pricing-Modell? Die Über-uns- und die Karriere-Seite mitnehmen, dort steht
   oft mehr Wahrheit als auf der Startseite.
2. **Größe und Struktur:** Mitarbeiterzahl, Standorte, Wachstum der letzten
   12 Monate (LinkedIn, Handelsregister, Clay-Enrichment falls verbunden).
   Bei Gruppen-Strukturen klären, welche Gesellschaft der eigentliche
   Ansprechpartner ist.
3. **News:** die letzten 6 Monate. Funding, Launches, Personalwechsel im
   Management, Expansion, Auszeichnungen. Pressemeldungen der Firma selbst
   und Fachpresse getrennt betrachten: Eigen-PR ist ein schwächerer Beleg.
4. **Hiring:** offene Stellen scannen. Welche Rollen, welche Teams wachsen,
   welche Tools stehen in den Anforderungen? (Für die tiefe Auswertung:
   job-posting-analyzer.)
5. **Tech und Marketing:** sichtbarer Stack, laufende Werbeanzeigen
   (Ad Libraries), Content-Aktivität auf LinkedIn, SEO-Fußabdruck grob.
6. **Menschen:** die 2-3 relevantesten Personen fürs Buying Center
   identifizieren, mit Rolle und Zeit im Unternehmen.
7. Alles zu dem Output unten verdichten. Jede Aussage braucht eine Quelle.
   Was nicht belegbar ist, wird als "unbestätigt" markiert oder weggelassen.

## Output

```
# Research: <Firma>

## TL;DR (3 Sätze)
## Was sie machen
Produkt, Zielgruppe, Modell, Preisniveau soweit sichtbar

## Größe und Entwicklung
Mitarbeiter, Standorte, Wachstumsrichtung mit Zeitraum

## Aktuelle Signale (News, Hiring, Wechsel)
| Datum | Signal | Quelle |
|---|---|---|

## Tech- und Marketing-Stack
## Relevante Personen
| Name | Rolle | Anmerkung |
|---|---|---|

## Relevanz für uns
Warum jetzt ansprechen, oder warum nicht (ehrliche Einschätzung)

## Offene Fragen
Was sich nicht klären ließ und wo man es herbekäme

## Quellen
```

## Regeln

- Fakten von Interpretation trennen. Interpretation gehört nur in "Relevanz
  für uns", nirgendwo sonst.
- Keine Halluzinationen: lieber ein kurzes, sauberes Research als ein langes
  mit erfundenen Details. Umsatzzahlen ohne Quelle haben im Dokument nichts
  verloren.
- Maximal eine Seite. Wer mehr Tiefe will, fragt nach.
- Alter der Quellen immer mitführen. Ein Signal ohne Datum ist kein Signal.

## Sonderfälle

- **Sehr kleine Firma (< 10 Leute):** Register und LinkedIn geben wenig her.
  Dann Gründer-Profile als Hauptquelle nehmen und das im Output kennzeichnen.
- **Konzern-Tochter:** Recherche auf die Einheit begrenzen, die angesprochen
  wird. Konzern-News sind fast nie ein brauchbares Signal für die Tochter.
- **Widersprüchliche Zahlen** (LinkedIn sagt 80 Mitarbeiter, Website sagt
  200): beide nennen, Quelle daneben, keine stillschweigende Entscheidung.
- **Firma kürzlich umbenannt oder umfirmiert:** alte und neue Bezeichnung
  beide suchen, sonst fehlt die Hälfte der News und Bewertungen landet unter
  dem falschen Namen.

## Zusammenspiel

- Liefert die Rohdaten für account-brief-generator (Call-Vorbereitung) und
  icp-scorer (Qualifizierung).
- Signale mit Kaufindiz an buying-signal-detector übergeben, News-Lage an
  news-signal-synthesizer.
- Mit verbundenem Clay Agent Plugin: Ergebnis-Felder zurück in die
  Clay-Table schreiben (Größe, Stack, Top-Signal), damit die Liste
  filterbar bleibt.

## Checkliste vor Abgabe

- [ ] Jede Aussage hat eine Quelle mit Datum
- [ ] TL;DR trägt allein (der Rest ist Beleg, nicht Voraussetzung)
- [ ] "Relevanz für uns" enthält eine echte Empfehlung, kein "kommt darauf an"
- [ ] Offene Fragen sind benannt statt zugekleistert
- [ ] Eine Seite nicht überschritten
