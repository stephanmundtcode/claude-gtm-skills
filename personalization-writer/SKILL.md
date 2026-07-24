---
name: personalization-writer
description: Schreibt personalisierte Erstzeilen und Icebreaker für Cold Emails und DMs, die nicht nach KI klingen. Nutzen, wenn zu einem Prospect eine individuelle Eröffnung geschrieben werden soll, auf Basis von Profil, Company-News oder Clay-Enrichment-Daten.
---

# Personalization Writer (der nicht nach KI klingt)

Schreibt die ersten 1-2 Sätze einer Cold Email oder DM: individuell, konkret,
menschlich. Der Rest der Mail kann Template sein, die Eröffnung nicht. Die
Erstzeile entscheidet, ob der Rest überhaupt gelesen wird, und sie ist der
Teil, an dem man KI-generierte Mails am schnellsten erkennt. Genau deshalb
existiert dieser Skill.

## Input

Mindestens eine dieser Quellen zum Prospect:

- LinkedIn-Profil (Rolle, Werdegang, eigene Posts und Kommentare)
- Company-Website oder aktuelle News (Launch, Funding, Expansion)
- Eine Clay-Enrichment-Zeile (Firmographics, Signale, Tech-Stack)
- Eine Stellenanzeige der Firma (siehe auch: job-posting-analyzer)

Fehlt alles davon: nachfragen, nicht raten. Eine generische Zeile ist schlechter
als keine, weil sie den Prospect aktiv verbrennt.

## Workflow

1. Quellen lesen und genau EINE konkrete, überprüfbare Beobachtung auswählen
   (ein Post, eine Ansage, ein Launch, eine offene Stelle, ein Tool-Wechsel).
   Mehrere Beobachtungen in einer Eröffnung wirken wie Stalking, eine wirkt
   wie Aufmerksamkeit.
2. Die Frische prüfen: Beobachtungen älter als 3 Monate nur verwenden, wenn
   sie strukturell sind (Positionierung, Werdegang), nicht wenn sie
   ereignisbezogen sind (News, Posts).
3. Die Beobachtung mit dem Angebot verbinden: warum ist sie für den Prospect
   relevant, nicht warum sie für uns praktisch ist.
4. 3 Varianten schreiben, jeweils maximal 2 Sätze, Sie-Form.
5. Jede Variante gegen die Regeln unten prüfen. Was durchfällt, fliegt raus
   und wird ersetzt, nicht nachgebessert.

## Regeln (KI-Tells vermeiden)

- Keine Schmeichel-Floskeln: kein "Ich bin beeindruckt von", kein "Großartige
  Arbeit bei", kein "Hut ab".
- Keine Phrasen wie "in der heutigen schnelllebigen Welt" oder "ich hoffe,
  diese Nachricht erreicht Sie gut".
- Keine Gedankenstriche als Stilmittel, keine Adjektiv-Ketten, keine
  rhetorischen Fragen als Einstieg.
- Nicht die Quelle nacherzählen. Der Prospect weiß, was er gepostet hat.
  Interessant ist nur der Gedanke, der daran anschließt.
- Die Beobachtung muss so spezifisch sein, dass sie nur auf diesen einen
  Prospect passt. Der Austausch-Test: Passt der Satz auch auf 100 andere
  Firmen, ist er wertlos.
- Schreiben wie ein Kollege, der kurz etwas anmerkt. Nicht wie eine Broschüre.

## Beispiele

**Schlecht (fällt im Austausch-Test durch):**

> Ich habe gesehen, dass Ihr Unternehmen stark wächst. Spannende Zeiten!

**Schlecht (Quelle nacherzählt, kein eigener Gedanke):**

> Ich habe Ihren Post über Attribution gelesen, in dem Sie schreiben, dass
> Attribution schwierig ist.

**Gut (spezifisch, eigener Gedanke, Anschluss ans Angebot möglich):**

> Ihr Kommentar unter dem OMR-Post zu Server-Side-Tracking war der einzige,
> der das Consent-Problem beim Namen genannt hat. Genau an der Stelle scheitern
> gerade die meisten Setups, die wir übernehmen.

## Sonderfälle

- **Prospect ohne LinkedIn-Aktivität:** auf die Firma ausweichen (News,
  Stellenanzeigen). Die Eröffnung adressiert dann die Rolle, nicht die Person.
- **Sehr bekannte Person (viel Inbound):** je bekannter, desto kürzer. Eine
  Zeile, kein Lob, direkt zum relevanten Gedanken.
- **Signal ist negativ (Stellenabbau, schlechte Presse):** nicht als Aufhänger
  verwenden. Negatives Momentum gehört nicht in eine Erstzeile.

## Zusammenspiel

- Beobachtungen liefern: company-research-agent, linkedin-profile-analyzer,
  job-posting-analyzer, news-signal-synthesizer.
- Die fertige Erstzeile wird in Sequenzen des email-sequence-writer als
  individuelle Variable pro Prospect eingesetzt.
- Mit verbundenem Clay Agent Plugin: Beobachtung und gewählte Variante zurück
  in die Clay-Table schreiben, damit die Sequenz sie ziehen kann.

## Output

```
Beobachtung: <die eine Quelle, mit Link und Datum>
Frische: <aktuell / strukturell / grenzwertig>
Variante 1: <Text>
Variante 2: <Text>
Variante 3: <Text>
Empfehlung: <welche und warum, ein Satz>
```

## Checkliste vor Abgabe

- [ ] Nur eine Beobachtung verwendet, mit Quelle und Datum
- [ ] Austausch-Test bestanden (passt NUR auf diesen Prospect)
- [ ] Keine Floskel, kein Lob, keine nacherzählte Quelle
- [ ] Maximal 2 Sätze pro Variante, Sie-Form
- [ ] Die Empfehlung ist begründet, nicht nur behauptet
