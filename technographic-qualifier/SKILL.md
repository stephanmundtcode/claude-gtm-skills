---
name: technographic-qualifier
description: Ermittelt den Tech-Stack eines Accounts (Website, Stellenanzeigen, Enrichment-Daten) und qualifiziert ihn gegen definierte Tool-Kriterien. Nutzen bei Fragen wie "läuft da Google Ads?", "haben die ein CRM?" oder zum Filtern einer Liste nach Stack.
---

# Technographic Qualifier

Beantwortet die Frage "Welche Tools nutzt dieser Account?" mit Belegen und
macht daraus eine klare Qualifizierungs-Entscheidung. Technographics sind
eines der härtesten Qualifizierungs-Kriterien überhaupt: Ob eine Firma ein
bestimmtes Tool einsetzt, ist meist objektiv feststellbar, und die Antwort
entscheidet oft allein, ob ein Angebot überhaupt passt.

## Input

- Account (Domain) oder Liste, z. B. eine Clay-Table
- Die Qualifizierungs-Kriterien: welche Tools oder Tool-Kategorien sind
  Voraussetzung, welche sind Ausschluss, welche nur nice-to-know
- Optional: wie hart die Entscheidung sein soll (Vor-Filter für eine große
  Liste vs. Einzelfall-Prüfung vor einem Call)

## Quellen (in dieser Reihenfolge)

1. **Enrichment-Daten**, falls verbunden (Clay-Technographics-Spalten).
   Schnell und breit, aber prüfen, wie alt der Datenpunkt ist.
2. **Website-Quelltext:** Tracking-Pixel, Tag Manager, Chat-Widgets,
   Formular-Anbieter, Shop-System, Cookie-Banner-Anbieter. Der
   Cookie-Consent-Dialog ist eine unterschätzte Inventarliste: Dort müssen
   viele Tools namentlich auftauchen.
3. **Stellenanzeigen:** Tools in den Anforderungen sind der ehrlichste
   Beleg, dass ein Tool wirklich im Einsatz ist (niemand fordert
   HubSpot-Erfahrung für ein Tool, das nicht existiert).
4. **Öffentliche Fußspuren:** Career-Page-Stack, Subdomains
   (crm.firma.de, shop.firma.de), Job-Titel ("HubSpot Manager" verrät das
   CRM), Case Studies der Tool-Anbieter selbst ("Kunde XY nutzt uns").

## Workflow

1. Kriterien in eine Checkliste übersetzen: Tool/Kategorie,
   Muss/Ausschluss/Info. Kategorien konkretisieren: "hat ein CRM" ist
   schwer zu belegen, "HubSpot, Salesforce oder Pipedrive sichtbar" ist
   prüfbar.
2. Pro Account die Quellen in der Reihenfolge oben durchgehen. Bei
   Vor-Filter-Läufen nach dem ersten belastbaren Befund stoppen, bei
   Einzelfall-Prüfungen alle Quellen gegeneinander halten.
3. Jeden Befund mit Quelle und Datum notieren. Konfidenz vergeben:
   - **belegt:** direkt gesehen (Pixel im Quelltext, Anzeige nennt Tool)
   - **wahrscheinlich:** indirekter Hinweis (Job-Titel, Subdomain)
   - **unbekannt:** nichts gefunden (was NICHT "nicht vorhanden" heißt;
     serverseitiges Tracking und interne Tools hinterlassen keine Spuren)
4. Entscheidung: qualifiziert / nicht qualifiziert / Datenlücke. Eine
   Datenlücke ist keine Absage, sondern ein Recherche-Auftrag. Bei
   Ausschluss-Kriterien reicht "wahrscheinlich" nicht für einen
   Rauswurf; dort braucht es "belegt".

## Output

```
| Account | Kriterium | Befund | Konfidenz | Quelle | Datum |
|---|---|---|---|---|---|

Entscheidung: <qualifiziert / nicht qualifiziert / Datenlücke>
Begründung: <2 Sätze>
Nächster Schritt bei Datenlücke: <welche Quelle würde es klären>
```

Bei Listen zusätzlich: Trefferquoten pro Kriterium (bei wie vielen Accounts
war es überhaupt feststellbar). Eine Spalte, die bei 80 % der Liste
"unbekannt" ist, taugt nicht als Filter und sollte ersetzt oder
nachgekauft werden.

## Regeln

- Nie aus Branche oder Größe auf Tools schließen ("wird schon HubSpot
  haben"). Entweder Beleg oder unbekannt.
- Befunde altern: ein Pixel-Fund von vor einem Jahr ist ein Hinweis, kein
  Beleg. Bei allem, was älter als 6 Monate ist, Konfidenz eine Stufe
  runtersetzen.
- Ein fehlender Pixel beweist kein fehlendes Tool (Consent-Mode,
  Server-Side-Tagging). Abwesenheits-Aussagen immer mit dieser
  Einschränkung versehen.
- Konkurrierende Tools gleichzeitig gefunden (zwei CRMs): meist Migration
  oder Altlast. Als eigenes Signal ausweisen, das ist oft interessanter
  als der Stack selbst.

## Sonderfälle

- **Agentur- oder Holding-Websites:** Die Website spiegelt eventuell den
  Stack der Agentur, nicht des Unternehmens. Bei White-Label-Verdacht
  Konfidenz senken.
- **Sehr kleine Firmen:** wenig Fußabdruck, Stellenanzeigen selten. Dann
  ist "Datenlücke" das normale Ergebnis und die Einzelfall-Recherche
  (kurzer Blick durch company-research-agent) der bessere Weg als
  Listen-Filterung.
- **Tool-Wechsel live beobachtet** (altes Pixel raus, neues rein):
  sofort an buying-signal-detector melden, das ist ein Timing-Signal
  erster Güte.

## Zusammenspiel

- Stellenanzeigen-Funde kommen aus job-posting-analyzer.
- Die Entscheidung fließt als Kriteriums-Befund in icp-scorer ein.
- Tool-Wechsel-Beobachtungen gehen an buying-signal-detector.
- Mit verbundenem Clay Agent Plugin: Befunde samt Konfidenz als Spalten in
  die Clay-Table zurückschreiben; nie den Roh-Befund ohne Konfidenz
  speichern, sonst wird "wahrscheinlich" beim nächsten Filter zu "sicher".

## Checkliste vor Abgabe

- [ ] Jeder Befund hat Quelle, Datum und Konfidenz
- [ ] Keine Rückschlüsse aus Branche oder Größe
- [ ] Abwesenheits-Aussagen mit Einschränkung versehen
- [ ] Ausschluss nur bei Konfidenz "belegt"
- [ ] Bei Listen: Feststellbarkeits-Quote pro Kriterium ausgewiesen
