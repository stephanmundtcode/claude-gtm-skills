---
name: buying-signal-detector
description: Findet und bewertet Kaufsignale zu einem Account oder einer Account-Liste (News, Hiring, Tool-Wechsel, Personalwechsel, Wachstum). Nutzen, wenn entschieden werden soll, welche Accounts JETZT angesprochen werden und mit welchem Aufhänger.
---

# Buying-Signal Detector

Scannt einen Account (oder eine Liste) auf Signale, die auf Kaufbereitschaft
hindeuten, und priorisiert sie. Signal-based statt Spray-and-Pray: Nicht die
Liste wird abgearbeitet, sondern die Accounts, bei denen gerade etwas
passiert, das den eigenen Value akut macht.

## Input

- Ein Account (Domain) oder eine Liste, z. B. aus einer Clay-Table
- Das eigene Angebot in einem Satz (damit "relevant" definierbar ist)
- Optional: welche Signal-Typen fürs eigene Geschäft erfahrungsgemäß am
  besten konvertieren (dann werden diese höher gewichtet)

## Signal-Katalog

| Signal | Beispiel | Stärke |
|---|---|---|
| Funding / Budgetereignis | Series A, neuer Investor, starkes Jahresergebnis | hoch |
| Relevante Rolle ausgeschrieben | "Performance Marketing Manager gesucht" | hoch |
| Personalwechsel im Buying Center | neuer CMO seit < 90 Tagen | hoch |
| Tool-Einführung oder -Wechsel | neues CRM, neuer Ads-Stack | mittel |
| Expansion | neuer Markt, neuer Standort, neue Produktlinie | mittel |
| Auslauf-Indiz beim Status quo | Agentur-Ausschreibung, Dienstleister-Bewertung | mittel |
| Content-Aktivität zum Thema | Posts über das Problemfeld | niedrig |
| Allgemeines Wachstum | Headcount +20 % in 12 Monaten | niedrig |
| Website-Relaunch | neues Design, neue Positionierung sichtbar | niedrig |

Die Stärke ist ein Default, kein Naturgesetz. Wenn der Input sagt, dass
z. B. Personalwechsel historisch am besten konvertiert, wird entsprechend
umgewichtet und das im Output vermerkt.

## Workflow

1. Pro Account die Quellen prüfen: News, Job-Portale, LinkedIn (Firma und
   Management), Website-Änderungen, vorhandene Enrichment-Daten.
2. Jedes gefundene Signal einordnen: Typ, Stärke, Alter, Quelle. Signale
   älter als 6 Monate zählen nicht mehr als Kaufsignal; sie dürfen als
   Kontext erwähnt werden, gehen aber nicht in den Score ein.
3. Kombinationen erkennen: Zwei mittlere Signale, die zusammenpassen
   (Funding + relevante Stelle ausgeschrieben), sind stärker als die Summe
   ihrer Teile. Solche Kombinationen explizit benennen.
4. Pro Account einen Signal-Score bilden (hoch = 3, mittel = 2, niedrig = 1,
   Summe über alle frischen Signale, Kombinations-Bonus +2).
5. Für die Top-Accounts einen konkreten Play vorschlagen: welches Signal
   wird der Aufhänger, welcher Kanal, welche Dringlichkeit, wer im Account
   wird angesprochen.

## Output

```
| Account | Signale | Score | Frischestes Signal | Vorgeschlagener Play |
|---|---|---|---|---|
```

Danach pro Top-Account 2-3 Sätze: das Signal, warum es zählt, der Aufhänger,
die empfohlene Dringlichkeit (diese Woche / diesen Monat / beobachten).

Am Ende ein kurzer Abschnitt "Nicht anfassen": Accounts, die trotz Signalen
gerade nicht angesprochen werden sollten (frische schlechte Presse, laufende
Restrukturierung), mit Begründung.

## Regeln

- Kein Signal ohne Quelle und Datum.
- Lieber 5 Accounts mit echten Signalen als 50 mit "könnte man mal
  anschreiben".
- Negative Ereignisse (Stellenabbau, Klage, Shitstorm) sind keine
  Kaufsignale, auch wenn sie theoretisch Bedarf erzeugen. Sie gehören in
  "Nicht anfassen", nicht in den Score.
- Der Score vergleicht Accounts innerhalb EINER Liste. Scores aus
  verschiedenen Läufen nicht gegeneinander vergleichen, die Basis
  verschiebt sich.

## Sonderfälle

- **Liste ohne jedes Signal:** ehrlich sagen. Dann ist die Liste das
  Problem (falsches Segment) oder der Zeitpunkt. Nicht künstlich Signale
  aus Rauschen konstruieren.
- **Ein Account mit sehr vielen Signalen:** prüfen, ob gerade eine
  PR-Welle läuft (Messe, Funding-Announcement). Viele Meldungen am selben
  Tag sind EIN Ereignis, nicht fünf.

## Zusammenspiel

- Einzelne Signal-Typen vertiefen: job-posting-analyzer (Stellen),
  news-signal-synthesizer (News-Lage), technographic-qualifier
  (Tool-Wechsel).
- Der Play mündet in personalization-writer (Erstzeile) und
  email-sequence-writer (Sequenz).
- Mit verbundenem Clay Agent Plugin: Score und frischestes Signal als
  Spalten in die Clay-Table zurückschreiben und die Liste danach sortieren.

## Checkliste vor Abgabe

- [ ] Jedes Signal hat Typ, Quelle, Datum
- [ ] Keine Signale älter als 6 Monate im Score
- [ ] Kombinationen geprüft und benannt
- [ ] "Nicht anfassen"-Abschnitt vorhanden (auch wenn leer, dann explizit)
- [ ] Top-Plays nennen Aufhänger UND Kanal UND Dringlichkeit
