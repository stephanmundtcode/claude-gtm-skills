---
name: competitor-analyzer
description: Analysiert einen Wettbewerber (den eigenen oder den eines Prospects) auf Positionierung, Angebot, Stärken und Schwächen, und leitet Differenzierung für Outreach oder Sales ab. Nutzen bei Fragen wie "wie positionieren wir uns gegen X" oder "der Prospect arbeitet schon mit Y".
---

# Competitor Analyzer

Zerlegt einen Wettbewerber in Positionierung, Angebot und Schwachstellen und
macht daraus verwendbare Differenzierung: für die nächste Mail, den nächsten
Call oder die eigene Messaging-Arbeit. Der Skill kennt zwei Einsatzfälle, die
er sauber trennt: den strategischen (wie stehen WIR gegen X) und den
taktischen (der Prospect arbeitet schon mit X, was sagen wir).

## Input

- Name oder Domain des Wettbewerbers (Pflicht)
- Einsatzfall: strategisch (Messaging) oder taktisch (konkreter Prospect)
- Kontext: eigenes Angebot; beim taktischen Fall zusätzlich, was über die
  Zusammenarbeit des Prospects mit dem Wettbewerber bekannt ist

## Workflow

1. **Positionierung lesen:** Homepage, Pricing-Seite, Case Studies. Welches
   Versprechen, welche Zielgruppe, welcher Ton? Auch die zeitliche
   Entwicklung ansehen (Web Archive): Eine Firma, die ihr Versprechen alle
   12 Monate wechselt, hat keins gefunden.
2. **Angebot kartieren:** Leistungen, Pakete, sichtbare Preise,
   Vertragsmodelle, Mindestlaufzeiten. Was steht NICHT auf der Website
   (oft: Preise, Team-Größe, Kündigungsfristen)? Auch das ist ein Befund.
3. **Außenwahrnehmung:** Bewertungsportale, Erfahrungsberichte,
   Mitarbeiter-Bewertungen (hohe Fluktuation beim Dienstleister ist ein
   Service-Risiko für dessen Kunden). Was Kunden loben und was sie
   bemängeln, getrennt sammeln.
4. **Muster in den Cases:** Welche Kundengröße, welche Branchen tauchen in
   den Referenzen auf? Daraus ergibt sich, für wen der Wettbewerber wirklich
   gebaut ist, und für wen nicht.
5. **Lücken finden:** Was verspricht der Wettbewerber nicht? Wo ist er
   langsam, teuer, generisch oder unflexibel? Nur Lücken zählen, die sich
   belegen lassen.
6. **Differenzierung ableiten:** 3 Punkte, an denen das eigene Angebot
   konkret anders ist. Der Selbst-Test: Könnte der Wettbewerber denselben
   Satz über sich sagen, ist es keine Differenzierung.

## Output

```
# Wettbewerber: <Name> · Einsatzfall: <strategisch / taktisch>

## Positionierung in einem Satz
## Angebot und Pricing (soweit sichtbar)
## Für wen gebaut (Muster aus den Cases)
## Stärken (ehrlich)
## Schwächen und Lücken (belegt)
| Lücke | Beleg | Relevanz für unsere Zielgruppe |
|---|---|---|

## Unsere Differenzierung (3 Punkte)
je: Behauptung + woran der Prospect sie überprüfen kann

## Formulierung für den Prospect-Fall
"Sie arbeiten bereits mit <X>? ..." (2-3 Sätze, Sie-Form, ohne den
Wettbewerber schlechtzureden)
```

Beim strategischen Einsatzfall entfällt der letzte Block, dafür kommt ein
Abschnitt "Messaging-Konsequenzen": welche eigenen Claims schärfen, welche
fallen lassen, weil der Wettbewerber sie glaubwürdiger besetzt.

## Regeln

- Wettbewerber nie öffentlich oder im Outreach abwerten. Differenzierung
  argumentiert über den eigenen Value, nicht über fremde Schwächen.
- Stärken ehrlich benennen. Eine Analyse, in der der Wettbewerber nur
  schlecht ist, ist wertlos und führt zu arroganten Calls.
- Jede Lücke braucht einen Beleg (Bewertung, fehlende Angabe, Case-Muster).
  "Wirkt irgendwie generisch" ist kein Befund.
- Preis-Differenzierung nur verwenden, wenn die eigene Preisposition
  wirklich stabil darunter oder mit klarem Mehrwert darüber liegt.
- Analyse datieren. Wettbewerber-Analysen altern schnell; nach 6 Monaten
  gilt sie als Verdacht, nicht als Stand.

## Sonderfälle

- **Der Wettbewerber ist deutlich größer:** nicht in der Breite
  differenzieren (verliert man), sondern in Fokus, Geschwindigkeit,
  Seniorität der tatsächlich arbeitenden Leute.
- **Inhouse-Team statt Agentur als "Wettbewerber":** eigener Fall. Die
  Differenzierung läuft über Spezialisierungs-Tiefe und Werkzeug-Zugang,
  nie über "wir sind besser als Ihr Team".
- **Kaum öffentliche Informationen:** das Ergebnis ist dann dünn und wird
  auch so ausgewiesen. Keine Lücken erfinden, um die Analyse zu füllen.
- **Wettbewerber kürzlich übernommen oder fusioniert:** Positionierung und
  Team sind oft noch im Umbruch. Datum der Übernahme im Output nennen, die
  Analyse gilt nur als Momentaufnahme.

## Zusammenspiel

- Der taktische Fall wird meist von objection-handler ausgelöst
  (Status-quo-Einwand) und liefert ihm die Substanz für die Antwort.
- Firmendaten zum Wettbewerber holt company-research-agent, dessen
  Tech-Stack technographic-qualifier.
- Beim strategischen Fall fließen die Messaging-Konsequenzen in
  email-sequence-writer (Angles) ein.

## Checkliste vor Abgabe

- [ ] Einsatzfall benannt (strategisch / taktisch)
- [ ] Stärken-Abschnitt ist substanziell, nicht Alibi
- [ ] Jede Lücke hat einen Beleg
- [ ] Alle 3 Differenzierungspunkte bestehen den Selbst-Test
- [ ] Prospect-Formulierung kommt ohne Abwertung des Wettbewerbers aus
- [ ] Analyse trägt ein Datum
