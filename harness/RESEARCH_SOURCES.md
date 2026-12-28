# RESEARCH_SOURCES.md — Quellen für die Trend-Recherche

**Lade wenn:** Eine Recherche nach neuen Erkenntnissen, Standards, Best Practices oder
Werkzeugen läuft (Skill `trend-scout`), oder eine Quelle soll aufgenommen/verworfen werden.

Single-Source-of-Truth für den Quellen-Roster. Jede Zeile trägt die **Kadenz** (wie oft
geprüft), die **verifizierte Abrufmechanik** (was tatsächlich funktioniert) und das
**Qualitätsurteil** (warum die Quelle hier steht). Ein Eintrag ohne diese drei ist kein
Eintrag — siehe „Neue Quelle aufnehmen".

Abgrenzung: `linklist.md` ist eine Nachschlage-Liste zum Arbeiten. Diese Datei listet
Quellen, die **periodisch abgefragt** werden, um Änderungen zu finden.

---

## 1. Methode & Harness-Engineering

**Jeden Lauf, billig — greifen als Ausschluss:**

| Quelle | Mechanik | Urteil |
|---|---|---|
| [anthropic.com/engineering](https://www.anthropic.com/engineering) | `curl` + grep auf `(Mon) DD, YYYY`; nur Einträge mit Label „Engineering" bzw. nach „Grid view" zählen — die Seite trägt ein Research-Karussell mit eigenen Daten; Post-Links zeigen auf `/research/<slug>` (Stand 10.11.2026) | Methoden-Primärquelle. Hersteller mit Produktionsdaten. Posts wieder aktiv: 25.05., 13.10., 06.11., 13.11., 25.11.2026 (Stand 28.12.2026; der Post vom 13.11. steht nur in „Grid view", nicht mit Label „Engineering" davor; der vom 25.11. ist kein Harness-Thema). Ausschluss nur zusammen mit claude.dev. |
| [claude.dev](https://claude.dev/) | `curl https://claude.dev/` (`/blog/` leitet dorthin), grep auf `(Mon) DD, YYYY` + `href="/blog/<slug>/"`; je Post JSON-LD `datePublished` + `articleSection` (Engineering / Playbooks / Agents) | Anthropics Engineering-Posts erscheinen **seit mindestens 24.07.2026 hier** statt auf anthropic.com/engineering. Hersteller: Produkt-Interesse, Zahlen meist aus eigenen Tests ohne Kontrollarm. Dichteste Methodenquelle des Laufs vom 28.12.2026: sieben neue Posts seit 15.11., letzter vom 21.12.2026. |
| [martinfowler.com/articles/harness-engineering.html](https://martinfowler.com/articles/harness-engineering.html) | `curl` + grep auf `Significant Revisions` | Vokabular/Konzepte. Revisionsdatum im Dokument. |
| [Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md) | **nur die Raw-URL.** Mit `curl`+`awk` lesen, nicht per Fetch-Zusammenfassung. Die Datei trägt keine Daten — Release-Daten je Version über `gh api 'repos/anthropics/claude-code/releases?per_page=12' --jq '.[] \| "\(.tag_name) \(.published_at)"'` (Stand 15.11.2026) | Plattform-Takt. Eine Plattform-Änderung kann eine Harness-Regel verbilligen oder erübrigen. |
| [simonwillison.net/tags/coding-agents/](https://simonwillison.net/tags/coding-agents/) | `curl` + grep auf `<h3>` und Datum | Der **unabhängige Prüfer** der Liste: verifiziert primär und widerspricht Hersteller-Zahlen. |

Die ersten drei sind der günstigste Ausschluss: unverändertes Datum → kein Fund, ohne
weitere Abrufe. Ein Ausschluss gilt nur, solange die Quelle noch der Ort ist, an dem
publiziert wird — ein über Monate stehendes Datum ist ein Anlass, das zu prüfen.

**Jeden Lauf, teurer:**

| Quelle | Mechanik | Urteil |
|---|---|---|
| [arxiv.org/list/cs.SE/recent](https://arxiv.org/list/cs.SE/recent) | `curl` auf `?skip=0&show=50`, IDs + Titel parsen. **`export.arxiv.org` scheitert in der Sandbox** (0 Byte), die API-URL per Fetch läuft in den Timeout. `recent` umfasst nur die letzten fünf Mailings — Lücke zum Vorlauf über `/list/cs.SE/YYYY-MM?skip=0&show=500` schließen (erster Abruf 429, zweiter 200; Stand 10.11.2026). `recent?skip=0&show=500` liefert alle fünf Mailings in einem Abruf (Stand 15.11.2026). Abstract und Kommentarfeld (Venue) je Paper: `curl https://arxiv.org/abs/<id>`, dann `blockquote.abstract` und `td.comments` parsen (33 Abrufe ohne Fehler, Stand 28.12.2026) | Primärforschung. Durchweg ungeprüfte Preprints → Qualitätsfilter §4 zwingend. |

**Quartalsweise:**

| Quelle | Mechanik | Urteil |
|---|---|---|
| [cognition.com/blog](https://cognition.com/blog) | `curl` (301 von cognition.ai); Daten stehen als `YYYY-MM-DD` neben `href="/blog/<slug>"` — grep auf `(Mon) DD, YYYY` findet nichts (Stand 10.11.2026) | Zweiter Hersteller mit Produktionsdaten. Methoden-Posts selten, dazwischen Produkt/Umsatz. |

## 2. Werkzeuge & GitHub-Trends

| Quelle | Mechanik | Urteil |
|---|---|---|
| [github.com/trending](https://github.com/trending?since=weekly) | `curl` + grep auf `href="/<owner>/<repo>/stargazers"` (ein grep auf `href="/owner/repo"` trifft auch Navigation; Stand 15.11.2026); `?since=weekly` bzw. `daily` | Breit und sprachunabhängig, also viel Rauschen. Taugt zum Entdecken, nicht zum Urteilen. **Kadenz: wöchentlich.** |
| GitHub Search API | **`gh search repos` statt `curl`** — authentifiziert 30 Anfragen/min statt 10. `--sort stars`, Query mit `created:>YYYY-MM-DD` für Neues | Gezielter als Trending: sucht einen Begriff statt eines Zeitfensters. |
| [agentskills.io/specification](https://agentskills.io/specification) | `curl` + grep auf JSON-LD `"dateModified"` (Wert 04.08.2026, geprüft 28.12.2026); `gitLastModified` ist leer | Primär-Spec des Skill-Formats, das die Repo-Skills (`skills/`) client-übergreifend tragen. Von Anthropic gestartet, offene Beiträge, kein Normungsgremium. **Kadenz: quartalsweise.** |

Stars sind **Aufmerksamkeit, nicht Qualität** — ein Werkzeug mit 7k Stars und zwei Wochen
Historie ist ein Kandidat, kein Standard. Was ein GitHub-Fund belegen muss, steht in §4.

## 3. KI-News (Tool- und Standard-Schicht)

Der breite Nachrichten-Roster liegt im Scheduled Task **`ki-news`** (Lab-Blogs,
Preprint-Server, Reddit/HN, YouTube, Newsletter, EU-AI-Act). Hier **nicht duplizieren** —
sonst laufen zwei Routinen gegen dieselben Seiten und melden dasselbe zweimal.

Für die Trend-Recherche wird aus dieser Schicht nur abgefischt, was **Methode, Standard
oder Werkzeug** betrifft:

| Quelle | Mechanik | Urteil |
|---|---|---|
| [news.ycombinator.com](https://hn.algolia.com/?query=coding%20agent&sort=byPopularity&type=story) | Algolia-API `hn.algolia.com/api/v1/search?query=…&tags=story&numericFilters=created_at_i%3E<epoch>` — `>` **URL-kodiert** als `%3E`, sonst kommt kein JSON (Stand 15.11.2026); nach `points` sortieren | Früher Indikator für Werkzeuge. Kommentare oft wertvoller als der Link. **Kadenz: wöchentlich.** |
| [hamel.dev](https://hamel.dev/) | `curl`, grep auf `data-listing-date-sort` (Epoch-ms) + `data-listing-title-sort`; sichtbares Datum ist `M/D/YY`, ein grep auf `(Mon) DD, YYYY` findet nichts (letzter Post 17.12.2026, Stand 28.12.2026) | LLM-Evals aus der Praxis — einschlägig fürs Gate-Thema. **Kadenz: monatlich.** |

Ist eine Meldung aus `ki-news` methodisch einschlägig, wird sie **hier** geprüft (gegen
§4), nicht dort — das Briefing berichtet, diese Routine urteilt.

## 4. Qualitätsprüfung — für Funde und für neue Quellen

### Ein Fund zählt erst, wenn er trägt
- **Papers:** zuerst das arxiv-Kommentarfeld auf **Venue-Annahme** prüfen (ICSE/FSE/ASE/
  MSR/EMSE). Ohne Annahme zählt ein Fund erst mit **Kontrollarm und Fallzahl**.
  Positionspapiere und N=1-Erfahrungsberichte sind die teuersten Fehlläufe.
- **Werkzeuge:** Was ist gemessen, gegen was? Ein README mit Benchmark-Tabelle ohne
  Kontrollarm ist Marketing. Ein Werkzeug qualifiziert sich über einen **reproduzierbaren
  Lauf**, nicht über Stars oder Release-Takt.
- **Blog-/Video-Praktikerberichte:** ohne Erhebung → **kein Methodenfund**. Sie dürfen
  einen Verdacht begründen, nie eine Regel.
- **Ebenen-Filter:** Agent-*Bau*, Benchmark-Design, RL-Training und Hook-/OS-Enforcement
  sind keine Methodenregeln für ein Solo-Dev-Set. Das schließt die Mehrzahl der Funde aus.

### Eine neue Quelle wird aufgenommen, wenn
1. **Sie in dieser Session aufgelöst ist** — abgerufen, nicht aus Erinnerung. Löst sie
   nicht auf: nicht aufnehmen und das benennen.
2. **Sie datiert ist.** Ohne Datum am Eintrag ist nicht entscheidbar, ob etwas neu ist —
   damit ist die Quelle nicht pollbar und als Routine-Quelle wertlos.
3. **Die Abrufmechanik geprüft ist.** Welcher Befehl liefert die Liste? Scheitert der
   Weg (JS-Rendering, Consent-Wall, 403, Timeout), wird **das** notiert statt einer
   Quelle, die im nächsten Lauf wieder Zeit kostet.
4. **Sie etwas trägt, das der Roster nicht schon hat.** Eine zweite Quelle, die dieselbe
   Primärquelle referiert, verdoppelt nur die Abrufkosten. Aggregatoren und
   Awesome-Listen sind Linksammlungen ohne Erhebung → **nein**.
5. **Ihr Qualitätsurteil benannt ist** — ein Satz, warum sie hier steht und was sie
   nicht kann (Bias, Produkt-Interesse, fehlende Erhebung).

Erfüllt sie das, kommt sie mit Kadenz + Mechanik + Urteil in die passende Tabelle oben.
Erfüllt sie es nicht, kommt sie nach §5 — damit kein Folgelauf sie erneut prüft.

## 5. Geprüft und bewusst nicht aufgenommen

| Quelle | Grund |
|---|---|
| [metr.org/blog](https://metr.org/blog) | Lebt, misst aber **Modelle** (Predeployment-Evals, Task-Horizons), nicht Harness-Methode. |
| openai.com/index/harness-engineering | **403 für Fetch**, mehrfach bestätigt. Nicht pollbar; bleibt Sekundärzitat. |
| [huyenchip.com/blog](https://huyenchip.com/blog/) | Gestrichen 2026-10-13: letzter Post 16.01.2025, seit über anderthalb Jahren kein Ertrag. Wieder aufnehmen nur bei neuer Publikationstätigkeit. |
| YouTube-Kanäle zu Agenten-Praxis | Titel-Triage möglich (`WebSearch` mit `allowed_domains`), Inhalte nicht: Consent-Wall, kein `yt-dlp`. Hat noch nie eine Methodenregel getragen. |
| Awesome-Listen (`awesome-harness-engineering` u. a.) | Linksammlung ohne Erhebung. Einmal nach neuen Primärquellen durchsehen, nicht aufnehmen. |
| Medium-/SEO-Schicht zu „agent harness" | Wiederholt geprüft, nie ein Methodenfund. |
| arxiv cs.AI / cs.CL als zweiter Paper-Feed | Geprüft 2026-10-15: alle einschlägigen Paper des Laufs (2602.11988, 2603.00539, 2610.10610, 2610.14460) haben `cs.SE` als Primärkategorie — der bestehende Feed fängt sie. Mehr Volumen, kein Mehrertrag. |
| [modelcontextprotocol.io/specification/versioning](https://modelcontextprotocol.io/specification/versioning) | Löst auf, datierte Versionen. Aber Plattform-Ebene: Client-Unterstützung zeigt der Claude-Code-CHANGELOG, das Repo führt nur Server-Auswahl (`MCP_SERVERS.md`), keine Protokoll-Details. |
| [havoptic.com](https://www.havoptic.com/whats-new/claude-code) | Aggregator des Claude-Code-CHANGELOG; einziger Mehrwert sind Release-Daten. Primär bleibt die Raw-URL. |
| Paper-Aggregatoren: [hyper.ai](https://hyper.ai/en/news/42900), [awesome-ai-agent-papers](https://github.com/VoltAgent/awesome-ai-agent-papers), [corca.substack.com](https://corca.substack.com/about) | Sekundär, referieren arxiv-Primärquellen → verdoppeln Abrufkosten (§4 Punkt 4). |
| [ArxivDigest](https://github.com/dmytro-spodarets/ArxivDigest) | Werkzeug zum Filtern von arxiv-Feeds, keine Quelle. |
| doublepulsar.com | Geprüft 2026-11-02: Cloudflare-Sperre („Attention Required“) für `curl`, nicht pollbar. Meldungen von dort über die Primärquelle (Advisory des Entdeckers) prüfen. |
| apiiro.com/blog | Geprüft 2026-11-10: 403 für `curl` und Fetch, nicht pollbar. Meldungen von dort über HN-Thread bzw. Primär-Issue prüfen. |
| Papers with Code | [Eingestellt](https://www.codesota.com/papers-with-code/shutdown); nicht mehr pollbar. |

---

**Pflege:** Dieser Roster ist Teil der Methode, nicht Sammelbecken. Eine Quelle, die drei
Läufe in Folge nichts liefert und auch nichts ausschließt, wird gestrichen statt
mitgeschleppt — Abrufkosten ohne Ertrag sind dasselbe Problem wie ein ungenutzter Kontext.
