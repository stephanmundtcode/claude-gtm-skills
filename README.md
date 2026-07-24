# 12 Claude GTM Skills

12 Skills für Claude Code, mit denen ihr Research, Qualifizierung und Copywriting
für euer Outbound direkt aus dem Terminal fahrt. Gebaut aus der Analyse von
hunderten Clay-Tables. Kostenlos, macht damit, was ihr wollt.

## Installation

1. Repo klonen oder als Zip herunterladen, dann die Skill-Ordner nach
   `~/.claude/skills/` kopieren (oder in euer Projekt unter `.claude/skills/`):

   ```
   git clone https://github.com/stephanmundtcode/claude-gtm-skills.git
   cp -r claude-gtm-skills/*/ ~/.claude/skills/
   ```

2. Claude Code neu starten (Skills werden nur beim Start geladen).
3. Skill per Slash-Command aufrufen, z. B. `/icp-scorer`, oder einfach beschreiben,
   was ihr wollt: Claude zieht sich den passenden Skill selbst.

Die Skills funktionieren standalone. Richtig stark werden sie zusammen mit dem
Clay Agent Plugin (`/plugin install clay@clay-plugins`), weil Claude dann eure
Clay-Tables direkt lesen und befüllen kann.

## Warum diese 12

Kein zufälliges Sammelsurium: Die drei Gruppen in der Tabelle unten
(Research, Qualifizierung, Copy) sind der Ablauf, den ein GTM-Team von Hand
durchläuft, bevor eine Mail rausgeht. Jeder Skill deckt eine Stufe ab und
kann einzeln oder als Kette laufen.

## Die 12 Skills

| Skill | Was er macht |
|---|---|
| `company-research-agent` | Tiefes Company-Research zu einem Zielaccount |
| `linkedin-profile-analyzer` | Liest ein LinkedIn-Profil auf Hooks und Angle |
| `job-posting-analyzer` | Macht aus Stellenanzeigen Outreach-Signale |
| `news-signal-synthesizer` | Verdichtet News zu einem Account in einen Angle |
| `technographic-qualifier` | Qualifiziert Accounts über ihren Tech-Stack |
| `icp-scorer` | Scored Leads gegen euer ICP, mit Begründung |
| `buying-signal-detector` | Findet und bewertet Kaufsignale |
| `competitor-analyzer` | Analysiert Wettbewerber und leitet Differenzierung ab |
| `personalization-writer` | Personalisierte Erstzeilen, die nicht nach KI klingen |
| `email-sequence-writer` | Schreibt komplette Cold-Email-Sequenzen |
| `objection-handler` | Antwortvorschläge auf typische Einwände in Replies |
| `account-brief-generator` | Ein One-Pager pro Account, vor dem Call |

## Von wem

Gebaut von Stephan Mundt, Founder's Associate bei
[Arvana](https://arvana.io) · Signal-Based Outbound und Paid Ads für B2B im DACH-Raum.
Wir steuern unsere gesamte Agentur aus Claude Code heraus. Fragen oder Feedback? Meldet euch
auf LinkedIn, oder öffnet ein Issue hier im Repo.
