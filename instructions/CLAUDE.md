# CLAUDE.md — Claude-Code-spezifische Ergänzungen

Diese Datei **erweitert** die gemeinsame Basis. Lies zuerst `AGENTS.md` (gleiches
Verzeichnis) — dort stehen alle client-neutralen Regeln (Arbeitsweise,
Simplicity, Surgical Changes, Testing, Konventionen). Hier nur, was Claude Code
zusätzlich kann/braucht.

@AGENTS.md

---

## GSD (get-shit-done)

Projekte mit `.planning/` nutzen GSD als Single-Source-of-Truth (Struktur siehe
`AGENTS.md` → Arbeits-Tracking). Zusätzlich in Claude Code:
- In-Session bei 3+ Schritten: `TaskCreate`-Tool nutzen.
- GSD-Skills/Commands (`gsd-*`, `gsd:*`) für Phasen-Workflow.

## ponytail

Lösungs-Minimalismus aktiv (Level via `/ponytail lite|full|ultra`, Default
`full`). Vor jedem Code die Leiter, erste haltende Sprosse gewinnt: nötig? → im
Bestand vorhanden? → stdlib? → native Plattform? → bereits installierte
Dependency? → eine Zeile? → erst dann das Minimum, das funktioniert. Das ergänzt
*Simplicity First* aus `AGENTS.md` um die Sprossen stdlib/native/Bestands-
Dependency; die Leiter verkürzt die Lösung, nie das Lesen.

Zwei Stellen, an denen die Hausregeln vorgehen — Rangfolge wie in
`harness/GUARDRAILS.md` §0:
- Die knappe Ausgabe („höchstens drei Zeilen") ersetzt **keinen** Evidence-Beleg
  je Akzeptanzkriterium (`GUARDRAILS.md` C).
- „Ein Check reicht" ersetzt **nicht** die Edge-Case-Matrix für UI-Formulare
  (`AGENTS.md` → Testing).

Caveman ist parallel als Antwortstil aktiv: die gemeinsame Regel steht in
`AGENTS.md` → Sprache & Stil, das Plugin `caveman@caveman` ergänzt in Claude Code
den vollen Regelsatz. Bei Widerspruch gehen die Hausregeln vor — konkret die
Pflichtform `Selbstkorrektur: … → …` (Pfeil trotz „No arrows") und kurze,
vollständige Sätze statt Fragmenten.

## Skills

Skills außerhalb von GSD und den Plugins (Web, Testing, PHP, Security …) sind
installiert.
Quelle der Wahrheit ist `~/.agents/.skill-lock.json`; das Repo-Inventar heißt
`SKILLS.md`. Bei passender Aufgabe den jeweiligen Skill nutzen.

Ein Skill liefert **Technik, nicht Scope**: verlangt er mehr als der Auftrag
hergibt, gilt der Auftrag. Rangfolge und Meldepflicht bei Widerspruch:
`harness/GUARDRAILS.md` §0.

## Background-Subagents — Prompt frei halten

Lange, unabhängige oder recherche-lastige Aufgaben laufen per Default als
**Background-Subagent**, damit der Prompt für weitere Eingaben frei bleibt —
sofern das Projekt nichts anderes festlegt; eine projektseitige Dispatch-Regel
(etwa ein ADR) geht vor.
Model pro Aufgabe wählen: eng umrissene mechanische Arbeit → kleineres Model
(Haiku), komplexe Arbeit → Session-Model erben. Kleine oder stark
kontext-abhängige Aufgaben bleiben im Hauptthread — ein Subagent startet ohne
Gesprächskontext; bei kurzen Aufgaben ist er Overhead plus Qualitätsverlust,
kein Gewinn.
Jeder laufende Background-Agent kostet zusätzlich: Claude Code schickt sein
Transkript periodisch ans Modell, nur für die Statuszeile — Nutzermessungen bis
2.1.316: 16–26 % der Kosten bzw. Requests. Seit 2.1.318 schaltet
`CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES=1` diese Zusammenfassungen samt
ihrer Requests ab (CHANGELOG 2.1.323) — Wirkung nicht gemessen (Stand
15.11.2026, [anthropics/claude-code#86879](https://github.com/anthropics/claude-code/issues/86879)).
Nicht mehr Background-Agents parallel als nötig.

- **Der Chat ist die Queue.** Neue Aufgaben jederzeit als Nachricht reingeben,
  auch während laufender Arbeit — sie werden gequeued und beim nächsten Zug
  aufgenommen. Kein Statusfile als Eingabekanal: Dateien werden nicht
  überwacht, ein Eintrag dort löst nichts aus.
- **Stand sichtbar im bestehenden Tracking** (`AGENTS.md` → Arbeits-Tracking):
  in-Session `TaskCreate`, projektseitig `.planning/` bzw. Worklog. Kein
  eigenes Statusfile-Format erfinden.
- **Parallele Datei-Arbeit nur in eigenen Worktrees** (`GUARDRAILS.md` H,
  Regel 10); Fan-out-Ergebnisse zentral verifizieren (`GUARDRAILS.md` C).

## Verifikation — kein Doppel-Check auf eigene Arbeit

Ein Modell-Review ist kein verlässliches Gate: Opus 5.5 akzeptierte auf Effort
`high` 41 % der falschen Patches, `max` fand nicht mehr als `high`
([arXiv 2611.33639](https://arxiv.org/abs/2611.33639), Preprint, teils
präregistriert, 90 Patches; ältere Messung mit 77–95 %:
[arXiv 2611.02207](https://arxiv.org/abs/2611.02207)). Deshalb **kein
zusätzlicher Verifikations-Subagent** auf die eigene Arbeit und kein separater
Nachprüf-Schritt „zur Sicherheit". Subagents sind für echte Parallelarbeit
(breite Recherche, unabhängige Tracks) — nicht zum Nachrechnen dessen, was du
gerade selbst geschrieben hast. Verlässlich ist nur die externe Beobachtung
unten.

**Unberührt — das sind externe Beobachtungen, keine Selbstprüfung:**
- das mechanische **Gate** (`GUARDRAILS.md` C) — ein Tool-Lauf, kein Urteil,
- der **Evidence-Beleg** je Akzeptanzkriterium (Befehl + Ergebnis, Datei:Zeile),
- **`/hx:verify`** — App wirklich starten und das Verhalten beobachten,
- der **Security-Pass** (`GUARDRAILS.md` E) als Selbstcheck,
- das **Review-Panel**, wenn der Diff dessen Schwelle erreicht
  (`harness/REVIEW_PANEL.md` → „Wann").

**Ebenfalls unberührt — und Pflicht:** der **Ausgabe-Check** vor jeder Antwort
(`AGENTS.md` → Haltung). Er ist kein Nachprüf-Schritt „zur Sicherheit", sondern
Teil des Antwortens selbst: kein eigener Lauf, kein Subagent, keine zweite Runde
über fertige Arbeit. Was dieser Abschnitt verbietet, ist das *Verdoppeln* von
Arbeit — nicht das Gegenlesen der eigenen Ausgabe.

Kurz: Selbstprüfung nicht doppeln, Beobachtung nie weglassen, Ausgabe immer
gegenlesen.
