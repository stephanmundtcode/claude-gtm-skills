---
name: job-posting-analyzer
description: Wertet Stellenanzeigen einer Zielfirma aus und macht daraus Outreach-Signale (Wachstum, Pain, Stack, Prioritäten). Nutzen, wenn offene Stellen als Kaufsignal oder Personalisierungs-Quelle genutzt werden sollen.
---

# Job Posting Analyzer

Stellenanzeigen sind öffentliche Prioritäten-Listen: Wo eine Firma einstellt,
hat sie ein Problem, das sie lösen will, und sie beschreibt es dort oft
ehrlicher als irgendwo sonst. Dieser Skill übersetzt Anzeigen in
Outreach-Angles. Er ist eines der am meisten unterschätzten Werkzeuge im
Signal-based Outbound, weil die Daten öffentlich, aktuell und kostenlos sind.

## Input

- Eine oder mehrere Stellenanzeigen (Link oder Text), oder eine Domain zum
  Selbst-Scannen (Karriereseite, Job-Portale, LinkedIn Jobs)
- Das eigene Angebot in einem Satz
- Optional: der Zeitraum, der interessiert (Default: aktuell offene Stellen
  plus die letzten 3 Monate)

## Was eine Anzeige verrät

| Beobachtung | Lesart |
|---|---|
| Rolle wird neu geschaffen ("zum Aufbau von...") | neues Thema, Budget vorhanden |
| Rolle seit Monaten offen / mehrfach neu ausgeschrieben | Problem besteht, Lösung fehlt |
| Mehrere Stellen im selben Team | Skalierung, Wachstumsdruck |
| Tools in den Anforderungen | der reale Stack, ehrlicher als die Website |
| "Aufbau von ..." im Aufgabenteil | Fähigkeit existiert intern noch nicht |
| Senior-Rolle + keine Juniors | die Arbeit soll eingekauft, nicht aufgebaut werden |
| Rolle in neuer Stadt / neuem Land | Expansion, dort fehlt alles |
| Befristung oder Freelance-Ausschreibung | Testballon, Budget da, Commitment nicht |
| Sehr breites Aufgabenprofil ("eierlegende Wollmilchsau") | Firma weiß noch nicht, was sie braucht |

## Workflow

1. Anzeigen sammeln und pro Anzeige extrahieren: Rolle, Team, Seniorität,
   genannte Tools, Aufgaben mit "Aufbau"-Charakter, Ausschreibungsdauer
   (soweit sichtbar), Standort.
2. Auch die Lücken lesen: Welche naheliegende Rolle wird NICHT gesucht?
   Eine Firma, die drei Sales-Rollen ausschreibt, aber kein Marketing,
   sagt damit etwas über ihre Pipeline-Strategie.
3. Muster über alle Anzeigen bilden: Welche Teams wachsen, welche
   Fähigkeiten fehlen offenbar, welche Tools ziehen ein?
4. Gegen das eigene Angebot halten: Wo überschneidet sich die gesuchte
   Fähigkeit mit dem, was wir liefern? Drei mögliche Brücken:
   - **Überbrückung:** "bis die Stelle besetzt ist" (Time-to-Hire in dem
     Bereich liegt oft bei 3-6 Monaten, das Problem wartet nicht)
   - **Ersatz:** "statt der Stelle" (nur wenn das Angebot die Rolle
     wirklich abdeckt, sonst unglaubwürdig)
   - **Ergänzung:** "damit die neue Person schneller wirksam wird"
     (der neue Verantwortliche als eigentlicher Ansprechpartner)
5. Den Angle formulieren: die offene Stelle als Aufhänger, das Angebot als
   Brücke, mit Beispiel-Erstzeile.

## Output

```
# Hiring-Analyse: <Firma> · <Datum>

## Offene Stellen (relevant)
| Rolle | Team | Seit wann | Signal-Lesart |
|---|---|---|---|

## Tools aus den Anforderungen
<Liste, je mit Anzeige als Quelle>

## Muster
<2-3 Sätze: welche Teams wachsen, was fehlt, was NICHT gesucht wird>

## Outreach-Angle
Brücken-Typ: <Überbrückung / Ersatz / Ergänzung>
<3 Sätze Begründung + eine Beispiel-Erstzeile in Sie-Form>
```

## Regeln

- Nur echte, aktuell sichtbare Anzeigen verwenden, mit Link und Datum.
  Aggregator-Portale können Wochen hinterherhinken; im Zweifel die
  Karriereseite der Firma als Wahrheit nehmen.
- Bereits offline genommene Anzeigen nicht als aktuelles Signal verwenden,
  auch wenn sie noch im Cache eines Portals auftauchen.
- Den Aufhänger nicht überdrehen: "Ich habe gesehen, Sie suchen X" ist der
  Einstieg, nicht die halbe Mail.
- Den Ersatz-Angle ("Sie brauchen die Stelle gar nicht") nur fahren, wenn
  er wirklich trägt. Er wirkt sonst anmaßend und beleidigt nebenbei die
  Hiring-Entscheidung des Empfängers.
- Nicht auf einzelne Formulierungen in Anzeigen einschießen; HR-Texte sind
  oft Templates. Das Muster über mehrere Anzeigen zählt, nicht das
  einzelne Wort.

## Sonderfälle

- **Keine offenen Stellen:** auch ein Befund. Entweder kein Wachstum
  (schwaches Segment-Signal) oder Einstellungsstopp (vorsichtig
  formulieren). Kurz ausweisen, nicht künstlich Signale erzeugen.
- **Die ausgeschriebene Rolle ist der eigene Ansprechpartner** (z. B.
  "Head of Marketing gesucht" und genau den würde man anschreiben): Dann
  den aktuellen Verantwortlichen oder die Geschäftsführung ansprechen,
  Angle: Übergangsphase.
- **Sehr viele Stellen auf einmal (> 20):** vermutlich Funding-Event oder
  Expansion. Dann ist das Meta-Signal (Wachstumssprung) der Angle, nicht
  eine einzelne Stelle. An buying-signal-detector zurückspielen.

## Zusammenspiel

- Tool-Funde gehen an technographic-qualifier (Stack-Beleg-Qualität:
  Stellenanzeige ist dort die zweitbeste Quelle).
- Das Hiring-Signal fließt in buying-signal-detector (Score) und die
  Beispiel-Erstzeile in personalization-writer (Verfeinerung).
- Bei "neue Rolle besetzt"-Befunden: linkedin-profile-analyzer auf die
  neue Person ansetzen, sobald sie sichtbar ist.

## Checkliste vor Abgabe

- [ ] Jede Anzeige mit Link und Datum
- [ ] Auch die Nicht-gesucht-Lücken betrachtet
- [ ] Brücken-Typ explizit gewählt und begründet
- [ ] Erstzeile in Sie-Form, Aufhänger nicht überdreht
- [ ] Tool-Funde an den Stack-Teil übergeben
