---
name: objection-handler
description: Formuliert Antwortvorschläge auf Einwände in Prospect-Replies (keine Zeit, kein Budget, haben schon eine Agentur, schicken Sie Infos, kein Interesse). Nutzen, wenn eine echte Antwort eines Prospects vorliegt und eine gute Reaktion gebraucht wird.
---

# Objection Handler

Nimmt eine echte Prospect-Antwort und liefert 2-3 Antwortvorschläge, die das
Gespräch offen halten, ohne aufdringlich zu werden. Eine Reply, auch eine
ablehnende, ist das wertvollste Ereignis in einer Cold-Sequenz: Jemand hat
gelesen und reagiert. Dieser Skill sorgt dafür, dass dieser Moment nicht mit
einer Standard-Antwort verspielt wird.

## Input

- Die Original-Reply des Prospects (wörtlich, Pflicht; paraphrasierte
  Wiedergaben verfälschen den Ton)
- Kontext: was wurde angeboten, welche Stufe der Sequenz, was ist das Ziel
  (Call, Antwort, Timing-Frage)
- Optional: was über den Account bekannt ist (Brief, Research, Clay-Zeile)

## Workflow

1. Einwand klassifizieren:
   - **Timing** ("gerade keine Zeit", "melden Sie sich in Q3")
   - **Budget** ("zu teuer", "kein Budget")
   - **Status quo** ("haben schon eine Agentur / machen das intern")
   - **Abwimmeln** ("schicken Sie mir Unterlagen")
   - **Zuständigkeit** ("da bin ich der falsche Ansprechpartner")
   - **Hartes Nein** ("kein Interesse")
2. Den wahren Einwand hinter der Formulierung benennen. "Schicken Sie Infos"
   heißt fast immer "ich sehe den Value noch nicht". "Keine Zeit" heißt oft
   "keine Priorität". Die Antwort adressiert den wahren Einwand, nicht den
   Wortlaut.
3. Ton der Reply lesen: knapp und genervt verlangt eine andere Antwort als
   freundlich und ausweichend. Die Antwort spiegelt die Energie, nie mehr.
4. Pro Vorschlag: kurz anerkennen, einen neuen Gedanken anbieten, eine kleine,
   leichte nächste Aktion vorschlagen. Sie-Form, maximal 4 Sätze.
5. Beim harten Nein: sauber und freundlich schließen, Tür offen lassen,
   nicht weiter pushen.

## Spielzüge pro Einwand-Typ

| Einwand | Was funktioniert | Was nie funktioniert |
|---|---|---|
| Timing | konkreten Wiedervorlage-Monat anbieten und halten | "dauert nur 15 Minuten" |
| Budget | Value neu rahmen, Kosten des Status quo benennen | sofort Rabatt anbieten |
| Status quo | ergänzen statt ersetzen, Zweitmeinung anbieten | den Bestand schlechtreden |
| Abwimmeln | eine einzige spitze Frage statt PDF-Anhang | 8-seitige Broschüre schicken |
| Zuständigkeit | um Weiterleitung oder Namen bitten, kurz | dieselbe Pitch-Mail nochmal |
| Hartes Nein | bedanken, schließen, Tür offen lassen | "darf ich fragen, warum?" |

## Beispiel

**Reply:** "Danke, aber wir arbeiten seit Jahren mit einer Agentur zusammen."

**Vorschlag A (direkt):**

> Verstanden, dann will ich Ihnen die auch nicht ausreden. Eine Frage lassen
> Sie mich trotzdem stellen: Bekommen Sie von dort aktiv Vorschläge, oder
> liefern die vor allem ab, was bestellt wird? Falls Zweiteres: genau da sind
> wir anders, und ein Vergleich kostet Sie eine halbe Stunde.

**Vorschlag B (weicher):**

> Das spricht erstmal für die Agentur. Falls Sie irgendwann eine Zweitmeinung
> zu einem konkreten Thema wollen (Tracking, Kampagnenstruktur, Reporting),
> melden Sie sich gern. Ich schicke bis dahin nichts weiter.

## Regeln

- Nie den Einwand wegdiskutieren oder belehren.
- Kein Rabatt-Reflex bei Budget-Einwänden. Erst Value neu rahmen.
- Keine Floskeln wie "Ich verstehe Ihre Bedenken vollkommen".
- Die Antwort muss sich auf die konkrete Reply beziehen, nicht auf die
  Kategorie. Zwei verschiedene "keine Zeit"-Replies verdienen zwei
  verschiedene Antworten.
- Maximal eine Frage pro Antwort. Zwei Fragen wirken wie ein Verhör.
- Timing-Zusagen ("melde mich im September") wandern in ein System, nicht
  ins Gedächtnis. Im Output als Follow-up-Task ausweisen.

## Zusammenspiel

- Kontext zum Account liefern account-brief-generator und
  company-research-agent.
- Bei Status-quo-Einwänden mit bekanntem Wettbewerber: competitor-analyzer
  liefert die Differenzierung für die Antwort.
- Mit verbundenem Clay Agent Plugin: Einwand-Typ und Ergebnis in die
  Clay-Table zurückschreiben, damit Muster über Kampagnen sichtbar werden
  (welcher Einwand häuft sich in welchem Segment).

## Output

```
Einwand-Typ: <Kategorie>
Dahinter steckt vermutlich: <ein Satz>
Ton der Reply: <ein Wort>
Vorschlag A (direkt): <Text>
Vorschlag B (weicher): <Text>
Empfehlung: <A oder B, warum, ein Satz>
Follow-up-Task: <falls Timing-Zusage: was, wann>
```
