---
name: icp-scorer
description: Scored Leads oder Accounts gegen eine ICP-Definition (Kriterien, Gewichtung, 0-100, Tier A/B/C/D) mit nachvollziehbarer Begründung. Nutzen, wenn eine Liste priorisiert oder ein einzelner Lead qualifiziert werden soll.
---

# ICP Scorer

Bewertet Leads gegen euer Ideal Customer Profile: transparent, mit Gewichtung
und Begründung pro Kriterium, statt Bauchgefühl. Der Wert liegt nicht in der
Zahl, sondern darin, dass zwei Personen (oder zwei Agent-Läufe) beim selben
Lead zum selben Ergebnis kommen und man bei jedem Score nachlesen kann, warum.

## Input

- Die ICP-Definition (Branche, Größe, Region, Rolle, Muss- und
  Kann-Kriterien). Liegt keine vor: erst gemeinsam eine aufstellen, dann
  scoren. Eine implizite ICP-Definition aus dem Kopf des Vertriebs ist der
  häufigste Grund für nicht reproduzierbare Scores.
- Der Lead oder die Liste (z. B. eine Clay-Table mit Enrichment-Spalten)
- Optional: historische Won/Lost-Daten, um die Gewichtung zu prüfen

## Workflow

1. ICP in eine Kriterien-Tabelle übersetzen: Kriterium, Gewicht (Summe 100),
   Messbar-Machung (woran erkennt man Erfüllung, aus welcher Datenquelle?).
   Jedes Kriterium ohne Messbar-Machung zurückgeben, nicht raten.
2. Muss-Kriterien zuerst prüfen. Ein verfehltes Muss-Kriterium heißt Tier D,
   egal wie gut der Rest aussieht. Das spart bei Listen den Großteil der
   Arbeit: Erst der Muss-Filter, dann das Fein-Scoring der Überlebenden.
3. Pro Kriterium bewerten: erfüllt (volle Punkte), teilweise (halbe), nicht
   (0), unbekannt (0 Punkte, aber als Datenlücke markieren, nicht als
   Ablehnung).
4. Score summieren und Tier vergeben:
   - **A** (80-100): sofort ansprechen
   - **B** (60-79): ansprechen, aber nach A
   - **C** (40-59): nur mit starkem Signal
   - **D** (< 40 oder Muss-Kriterium verfehlt): raus
5. Bei Listen: Verteilung ansehen. Landen 80 % der Leads in Tier A, ist die
   Definition zu weich; landen 80 % in D, war die Listenquelle falsch.
   Beides gehört als Beobachtung in den Output.

## Beispiel einer Kriterien-Tabelle

| Kriterium | Gewicht | Messbar-Machung |
|---|---|---|
| DACH-Region (MUSS) | - | Firmensitz laut Register / LinkedIn |
| B2B-Geschäftsmodell (MUSS) | - | Website: an wen wird verkauft |
| 20-500 Mitarbeiter | 30 | LinkedIn-Mitarbeiterzahl |
| Laufende Paid-Ads-Aktivität | 25 | Ad Libraries, Pixel im Quelltext |
| Marketing-Rolle im Haus | 25 | LinkedIn-Personensuche |
| Wachstum sichtbar | 20 | Headcount-Trend, offene Stellen |

## Output

```
| Kriterium | Gewicht | Befund | Quelle | Punkte |
|---|---|---|---|---|

Score: <n>/100 · Tier: <A/B/C/D>
Begründung: <2 Sätze>
Datenlücken: <was fehlt und wo man es herbekommt>
```

Bei Listen: eine Zeile pro Lead, sortiert nach Score, plus am Ende:
Tier-Verteilung, auffällige Muster, gesammelte Datenlücken (nach Häufigkeit
sortiert, damit klar ist, welches Enrichment sich lohnt).

## Regeln

- Unbekannt ist nicht dasselbe wie nicht erfüllt. Datenlücken benennen statt
  still abwerten.
- Die Gewichtung nie stillschweigend ändern. Wenn sie nicht passt,
  vorschlagen und bestätigen lassen.
- Keine Kriterien während des Scorings dazuerfinden, auch wenn ein Lead
  "sich falsch anfühlt". Das Gefühl notieren und als
  Definitions-Verbesserung vorschlagen, aber den Score nach der geltenden
  Definition vergeben.
- Score und Signal trennen: Der ICP-Score sagt, ob ein Account passt.
  Ob JETZT der richtige Zeitpunkt ist, sagt buying-signal-detector.
  Ein A-Account ohne Signal schlägt kein C-Account mit Signal automatisch;
  das ist eine bewusste Kampagnen-Entscheidung.

## Sonderfälle

- **Lead erfüllt alle Kann-Kriterien, aber ein Muss-Kriterium knapp nicht**
  (z. B. 18 statt 20 Mitarbeiter): Tier D nach Definition, aber als
  Grenzfall ausweisen. Die Definition schlägt den Einzelfall, der
  Grenzfall-Vermerk erlaubt die menschliche Ausnahme.
- **Zwei Datenquellen widersprechen sich:** die konservativere Bewertung
  nehmen und den Widerspruch als Datenlücke führen.
- **ICP-Definition existiert nur mündlich:** vor dem ersten Scoring die
  Tabelle aufstellen und bestätigen lassen. Das dauert 15 Minuten und ist
  die halbe Miete.

## Zusammenspiel

- Befunde liefern: company-research-agent (Firmographics),
  technographic-qualifier (Stack-Kriterien), linkedin-profile-analyzer
  (Rollen-Kriterien).
- Nach dem Scoring: Tier A/B an buying-signal-detector für die
  Timing-Frage, dann in die Sequenz.
- Mit verbundenem Clay Agent Plugin: Score, Tier und Datenlücken als
  Spalten in die Clay-Table zurückschreiben; die Lücken-Spalte steuert,
  welche Enrichments nachgekauft werden.

## Checkliste vor Abgabe

- [ ] Gewichte summieren auf 100, Muss-Kriterien sind keine Gewichte
- [ ] Jeder Befund hat eine Quelle
- [ ] Unbekannt als Lücke geführt, nicht als 0-Bewertung versteckt
- [ ] Tier-Verteilung kommentiert (bei Listen)
- [ ] Keine stillen Änderungen an Definition oder Gewichtung
