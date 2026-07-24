---
name: news-signal-synthesizer
description: Sammelt News und Ereignisse zu einem Account und verdichtet sie zu einem Outreach-Angle (was ist passiert, warum zählt es, wie frisch ist es, welche Erstzeile folgt daraus). Nutzen, wenn aus Nachrichtenlage ein konkreter Gesprächsaufhänger werden soll.
---

# News & Signal Synthesizer

Aus zehn News-Schnipseln einen Angle machen: Der Skill sammelt, filtert und
verdichtet die Nachrichtenlage eines Accounts zu genau einem verwendbaren
Aufhänger. Der Unterschied zum reinen Sammeln: Am Ende steht keine
Link-Liste, sondern eine Erzählung ("diese Firma bewegt sich gerade von A
nach B") und daraus eine Erstzeile, die dieses Momentum trifft.

## Input

- Account (Firmenname oder Domain)
- Das eigene Angebot in einem Satz
- Optional: bereits gesammelte News-Items (z. B. aus einer Clay-Spalte oder
  aus company-research-agent), damit nichts doppelt gesucht wird
- Optional: Zeithorizont (Default: 6 Monate)

## Workflow

1. **Sammeln:** News der letzten 6 Monate aus getrennten Quell-Klassen:
   - Eigen-PR (Pressemeldungen, Firmen-Posts auf LinkedIn)
   - Fremdberichterstattung (Fachpresse, Wirtschaftsmedien, Lokalpresse)
   - Personen-Ebene (Posts und Jobwechsel des Managements)
   - Datenbanken (Funding, Register-Änderungen)
   Die Klassen getrennt halten: Eigen-PR sagt, wie die Firma gesehen werden
   will; Fremdberichte, wie sie gesehen wird. Die Differenz ist oft der
   interessanteste Befund.
2. **Filtern:** Alles raus, was kein Handeln beim Account auslöst.
   Ein Jubiläums-Post ist keine News. Ein neuer CMO schon. Faustregel:
   Ändert das Ereignis Budget, Prioritäten oder Personen? Wenn nein, raus.
3. **Gewichten:** pro verbleibendem Item Frische (Datum), Tragweite
   (betrifft die ganze Firma oder ein Randthema?) und Quelle (belegt durch
   Fremdbericht > Eigen-PR).
4. **Verdichten:** Die Items zu einer Erzählung verbinden: Was verändert
   sich bei der Firma gerade, und in welche Richtung? Wenn die Items keine
   gemeinsame Richtung haben, das aushalten und sagen, statt eine Story zu
   erzwingen.
5. **Übersetzen:** Aus der Erzählung einen Outreach-Angle bauen: das
   frischeste starke Signal als Aufhänger, das eigene Angebot als logische
   Folge. Dazu das Zeitfenster: Manche Angles halten Monate (Expansion),
   manche Tage (Presse-Echo).

## Output

```
# Signal-Synthese: <Firma> · <Datum>

## Lage in 2 Sätzen
## Relevante Ereignisse
| Datum | Ereignis | Quelle | Klasse | Gewicht |
|---|---|---|---|---|

## Erzählung
<2-3 Sätze: von wo nach wo bewegt sich die Firma>

## Der Angle
<3 Sätze: Aufhänger, Verbindung zum Angebot, Timing>
Zeitfenster: <wie lange trägt der Angle noch>
Alternative: <zweitbester Angle in einer Zeile>

## Beispiel-Erstzeile (Sie-Form)
<1-2 Sätze, bereit für den personalization-writer zum Verfeinern>
```

## Regeln

- Jedes Ereignis mit Datum und Quelle. Ohne Datum keine Aussage über
  Frische.
- Ein Angle, nicht drei. Wenn die Lage zwei Angles hergibt, den stärkeren
  wählen und den zweiten als Alternative in einer Zeile nennen.
- Nichts dramatisieren: aus einer Routine-Meldung kein "spannendes
  Momentum" konstruieren. Lieber sagen, dass die Nachrichtenlage dünn ist.
- Negative News (Stellenabbau, Rechtsstreit, schlechte Presse) sind kein
  Aufhänger, auch nicht "einfühlsam verpackt". Sie gehören als Kontext in
  die Lage-Beschreibung und können ein Grund sein, den Account gerade
  NICHT anzuschreiben.
- Eigen-PR nie als Fakt übernehmen ("Marktführer für...").
  Als Selbstbeschreibung kennzeichnen oder weglassen.
- Die Erstzeile referenziert das Ereignis, erzählt es aber nicht nach.
  Der Prospect kennt seine eigenen News.

## Sonderfälle

- **Nachrichtenlage praktisch leer** (kleine Firma, keine Presse): auf
  die Personen-Ebene ausweichen (Management-Posts) oder ehrlich an
  job-posting-analyzer übergeben; Stellenanzeigen sind bei kleinen Firmen
  oft die einzige "Presse".
- **PR-Welle (viele Meldungen, ein Ereignis):** alles auf das eine
  Ereignis eindampfen. Fünf Artikel über dieselbe Series A sind ein Item
  mit fünf Quellen.
- **Widersprüchliche Meldungen** (Expansion angekündigt, gleichzeitig
  Stellenabbau gemeldet): beides zeigen, nichts glätten. Der Widerspruch
  selbst kann der Gesprächseinstieg auf Entscheider-Ebene sein, aber nur
  bei sehr seniorer Zielperson und mit Fingerspitzengefühl.

## Zusammenspiel

- Roh-Input kommt oft aus company-research-agent (News-Abschnitt);
  umgekehrt liefert die Synthese dessen "Relevanz für uns" die Substanz.
- Das gewichtete Top-Ereignis geht als Signal an buying-signal-detector.
- Die Beispiel-Erstzeile wird von personalization-writer verfeinert und in
  Sequenzen des email-sequence-writer als {{signal}}-Variable eingesetzt.
- Mit verbundenem Clay Agent Plugin: Angle, Zeitfenster und Top-Ereignis
  in die Clay-Table zurückschreiben; das Zeitfenster-Feld steuert, wann
  der Angle verfällt und neu synthetisiert werden muss.

## Checkliste vor Abgabe

- [ ] Jedes Item hat Datum, Quelle und Klasse
- [ ] Rauschen (Jubiläen, Routine-PR) rausgefiltert
- [ ] Genau ein Angle, Alternative maximal eine Zeile
- [ ] Zeitfenster des Angles benannt
- [ ] Keine negativen News als Aufhänger
- [ ] Erstzeile erzählt das Ereignis nicht nach
