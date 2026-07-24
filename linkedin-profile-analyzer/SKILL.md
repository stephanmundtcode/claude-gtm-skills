---
name: linkedin-profile-analyzer
description: Analysiert ein LinkedIn-Profil eines Prospects (Rolle, Seniorität, Werdegang, Aktivität) und leitet Personalisierungs-Hooks und einen DM-Angle ab. Nutzen, wenn ein Profil-Link oder Profildaten vorliegen und daraus Outreach werden soll.
---

# LinkedIn Profile Analyzer

Liest ein LinkedIn-Profil wie ein guter SDR: Wer ist die Person, was treibt
sie gerade um, und worüber kommt man glaubwürdig ins Gespräch? Das Ziel ist
nicht eine Biografie, sondern eine Handvoll belastbarer Anknüpfungspunkte
und eine klare Einschätzung, welche Rolle die Person im Kaufprozess spielt.

## Input

- Profil-URL, Profil-Export oder eine Clay-Enrichment-Zeile mit
  LinkedIn-Daten (Pflicht)
- Das eigene Angebot in einem Satz
- Optional: der Kanal, auf dem angesprochen wird (DM oder Email), weil sich
  der Angle unterscheidet

## Workflow

1. **Rolle und Mandat:** Titel, Seniorität, seit wann in der Rolle. Neu in
   der Rolle (< 6 Monate) ist selbst ein Signal: Neue Verantwortliche
   evaluieren Bestehendes und haben Antrittsbudgets. Titel kritisch lesen:
   "Head of" bei 15 Mitarbeitern ist operativ, bei 500 strategisch.
2. **Werdegang:** Muster erkennen. Aufsteiger im selben Haus (kennt alle
   internen Widerstände) oder Jobwechsler (bringt Playbooks mit)? Agentur-
   oder Inhouse-Vergangenheit? Das bestimmt, welche Argumente ziehen: Wer
   selbst Agentur-Seite war, riecht Agentur-Floskeln sofort.
3. **Aktivität:** eigene Posts, Kommentare, geteilte Inhalte der letzten
   Monate. Themen notieren, wörtliche Formulierungen merken (die eigene
   Sprache des Prospects ist das beste Personalisierungs-Material).
   Kommentare sind oft ergiebiger als Posts: Dort schreibt die Person
   ungefiltert.
4. **Netzwerk-Kontext:** gemeinsame Kontakte, gemeinsame Gruppen, Events.
   Nur als Türöffner verwenden, wenn die Verbindung echt ist; ein
   gemeinsamer Kontakt, den man selbst kaum kennt, ist keiner.
5. **Buying-Center-Einordnung:** Entscheider, Champion oder Gatekeeper für
   das eigene Angebot? Bei Champion-Profilen zusätzlich notieren, wem sie
   intern verkaufen müssten und welches Material ihnen dabei hilft.
6. Daraus 2-3 Hooks und einen DM-Angle ableiten, passend zum Kanal.

## Output

```
# Profil: <Name> · <Rolle> @ <Firma>

## Einordnung
Seniorität, Zeit in Rolle, Werdegang-Muster, Buying-Center-Rolle (3 Sätze)

## Was die Person gerade beschäftigt
<aus Posts und Aktivität, mit Beleg und Datum>

## Sprache der Person
<2-3 wörtliche Formulierungen aus Posts/Kommentaren>

## Hooks (2-3)
- <konkreter Anknüpfungspunkt + warum er trägt + Frische>

## DM-Angle
<2-3 Sätze: über welches Thema einsteigen, welcher Ton, welche CTA>

## Nicht verwenden
<Themen, die naheliegen, aber tabu oder abgenutzt sind>
```

## Regeln

- Nur verwenden, was öffentlich sichtbar ist.
- Keine Hooks aus Privatem (Familie, Sport, Urlaub), auch wenn es im Profil
  steht. Das wirkt übergriffig, nicht persönlich.
- Den offensichtlichsten Hook meiden, wenn die Person viel Inbound bekommt:
  Der virale Post von letzter Woche steckt schon in 30 anderen DMs. Der
  zweitbeste, spezifischere Hook schlägt den besten, abgenutzten.
- Aktivität nicht überinterpretieren: Ein geteilter Artikel ist ein
  schwaches Indiz, ein selbst geschriebener Post ein starkes, ein
  wiederkehrendes Thema über Monate das stärkste.
- Einschätzungen als Einschätzungen kennzeichnen ("wirkt wie", "vermutlich"),
  Fakten als Fakten.

## Sonderfälle

- **Inaktives Profil (nichts seit > 6 Monaten):** ehrlich sagen: dann ist
  die Firma der bessere Personalisierungs-Anker als die Person. An
  company-research-agent oder job-posting-analyzer übergeben.
- **Frisch gewechselt (< 4 Wochen):** noch nicht anschreiben, außer das
  Angebot zahlt exakt auf den Antritt ein. Als Wiedervorlage mit Datum
  ausweisen.
- **Profil und Firmen-Realität widersprechen sich** (Titel existiert laut
  Website nicht mehr): als rote Flagge notieren, Daten sind dann eventuell
  veraltet.

## Zusammenspiel

- Die Hooks werden von personalization-writer zu fertigen Erstzeilen
  verarbeitet.
- Die Buying-Center-Einordnung fließt in account-brief-generator (wer sitzt
  im Call, was zählt für sie).
- Bei Rolle-neu-Signalen: an buying-signal-detector melden, das ist ein
  eigenständiges Kaufsignal.
- Mit verbundenem Clay Agent Plugin: Hooks und Einordnung in die Clay-Table
  zurückschreiben, damit die Sequenz sie ziehen kann.

## Checkliste vor Abgabe

- [ ] Buying-Center-Rolle explizit eingeordnet
- [ ] Jeder Hook hat Beleg, Datum und eine Trägt-weil-Begründung
- [ ] Nichts Privates verwendet
- [ ] "Nicht verwenden"-Abschnitt gefüllt (oder explizit leer)
- [ ] Einschätzung und Fakt sauber getrennt
