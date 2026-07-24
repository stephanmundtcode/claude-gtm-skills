---
name: email-sequence-writer
description: Schreibt komplette Cold-Email-Sequenzen (3-5 Steps: Hook, Value, Proof, Breakup) für B2B im DACH-Raum, Sie-Form. Nutzen, wenn eine neue Sequenz für ein Segment oder eine Kampagne gebraucht wird.
---

# Email Sequence Writer

Schreibt eine vollständige Cold-Email-Sequenz für ein Segment: vom ersten Hook
bis zur Breakup-Mail, aufeinander aufbauend statt dreimal dieselbe Mail. Eine
gute Sequenz ist ein Argument in Raten: Jeder Step fügt einen neuen Gedanken
hinzu, statt den alten lauter zu wiederholen.

## Input

- Zielsegment (wer, welche Rolle, welche Branche, welche Firmengröße)
- Angebot und der eine zentrale Value dafür (nicht drei; wenn drei geliefert
  werden, den stärksten auswählen lassen)
- Proof-Material (Case, Zahl, Kundenname, falls freigegeben; ohne Freigabe
  anonymisiert: "ein Maschinenbauer aus NRW")
- Optional: Personalisierungs-Variablen aus Clay ({{firstname}}, {{company}},
  {{signal}}, ...)
- Optional: was in dem Segment schon gelaufen ist (alte Sequenzen, Learnings,
  Reply-Muster)

## Sequenz-Architektur (Default: 4 Steps)

| Step | Tag | Job der Mail | Länge |
|---|---|---|---|
| 1 | 0 | Hook: Signal oder Problem, ein Gedanke, weiche CTA | 50-80 Wörter |
| 2 | +3 | Value: der konkrete Nutzen, anders angeflogen als Step 1 | 50-90 Wörter |
| 3 | +7 | Proof: Case oder Zahl, harte CTA (Terminvorschlag) | 60-90 Wörter |
| 4 | +12 | Breakup: kurz, freundlich, Tür offen | 30-50 Wörter |

Abweichungen sind erlaubt und werden begründet: 3 Steps bei sehr senioren
Zielpersonen (weniger ist mehr), 5 Steps, wenn zwei unterschiedliche
Value-Angles wirklich tragen (dann Step 2a und 2b, nie zweimal derselbe).

## Workflow

1. Segment und Value verdauen: Was ist der Status quo dieser Zielgruppe, und
   was kostet er sie? Der Hook entsteht aus dieser Differenz, nicht aus dem
   Produkt.
2. Die Angle-Entscheidung treffen: Problem-first (Step 1 benennt einen
   Schmerz) oder Signal-first (Step 1 hängt an {{signal}}). Signal-first nur,
   wenn die Kampagne wirklich pro Prospect ein Signal liefert.
3. Steps schreiben, in Reihenfolge, jeder mit eigenem Gedanken. Nach jedem
   Step prüfen: Würde diese Mail auch allein funktionieren, wenn der
   Empfänger die vorigen nie gesehen hat?
4. Betreffzeilen zuletzt schreiben, wenn der Inhalt steht. Pro Step eine,
   plus eine Alternative für A/B.
5. Die ganze Sequenz laut gegenlesen (im Kopf): Klingt ein Satz nach
   Broschüre oder Botschafter-Deutsch, wird er umgeschrieben.

## Regeln

- Sie-Form, DACH-B2B. Kurz: die Längen aus der Tabelle sind Obergrenzen,
  keine Ziele.
- Eine CTA pro Mail, nie zwei. Die CTA-Härte steigt über die Sequenz:
  Step 1 fragt nach Relevanz ("ist das bei Ihnen gerade Thema?"), Step 3
  nach einem Termin.
- Kein Link in Step 1. Links ab Step 2 nur, wenn sie Beweis sind (Case),
  nicht Deko.
- Jeder Step muss allein funktionieren, darf aber auf den vorigen
  referenzieren ("kurzer Nachtrag zu meiner Mail von Montag").
- Betreffzeilen klein und konkret, 2-4 Wörter, kein Clickbait, keine Emojis,
  keine Großschreibung ganzer Wörter.
- Keine KI-Tells: keine Gedankenstriche als Stilmittel, keine Floskeln,
  keine Adjektiv-Ketten, kein "ich hoffe, es geht Ihnen gut".
- Die Breakup-Mail ist freundlich und endgültig. Kein Guilt-Tripping
  ("leider habe ich nichts von Ihnen gehört"), keine dritte Terminanfrage.
- Personalisierungs-Variablen als Platzhalter setzen und markieren, was die
  Erstzeile pro Prospect individuell braucht (dafür: personalization-writer).

## Beispiel (Step 4, Breakup)

> Betreff: kurz abschließen
>
> Guten Tag {{firstname}}, ich nehme Sie hiermit von meiner Liste. Falls
> {{thema}} bei Ihnen später relevant wird: Eine kurze Antwort auf diese
> Mail reicht, dann steigen wir genau da wieder ein. Ihnen weiterhin viel
> Erfolg.

## Sonderfälle

- **Sehr kleine Zielgruppe (< 100 Prospects):** weniger Automatisierung,
  mehr Individualisierung. Die Sequenz wird zum Gerüst, Step 1 wird pro
  Prospect handgeschrieben.
- **Reply mitten in der Sequenz:** Sequenz stoppt sofort, weiter mit
  objection-handler. Das gehört als Betriebsregel in den Output.
- **Segment mit hoher Skepsis (z. B. wurde schon oft schlecht angeschrieben):**
  Anti-Pitch-Öffnung erwägen: Step 1 gibt etwas (Beobachtung, Benchmark),
  statt etwas zu wollen.

## Zusammenspiel

- Den zentralen Value schärfen: competitor-analyzer (was können nur wir
  sagen).
- {{signal}}-Befüllung: buying-signal-detector und news-signal-synthesizer.
- Individuelle Erstzeilen: personalization-writer.
- Mit verbundenem Clay Agent Plugin: Variablen direkt auf Spalten der
  Clay-Table mappen und die Sequenz als Vorlage dort ablegen.

## Output

Pro Step: Betreff (+ Alternative), Body, Tag des Versands. Danach 3 Zeilen
Begründung: warum dieser Angle für dieses Segment, welche Variable den
größten Hebel hat, und die Stopp-Regel bei Reply.

## Checkliste vor Abgabe

- [ ] Jeder Step hat genau einen Gedanken und genau eine CTA
- [ ] Kein Link in Step 1, Längen-Obergrenzen eingehalten
- [ ] Jeder Step funktioniert auch allein gelesen
- [ ] Betreffzeilen 2-4 Wörter, konkret, ohne Clickbait
- [ ] Breakup ohne Guilt-Tripping
- [ ] Variablen markiert und auf Datenquellen gemappt
