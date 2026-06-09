# sdd-my-way

Eine schlanke, **spec-getriebene** Arbeitsweise für die Entwicklung mit
KI-Agenten — als Sammlung von Claude-Code-Skills zum Selber-Ausprobieren.

Die Idee in einem Satz: **Eine Spec ist erst dann etwas wert, wenn sie
ausführbar und an den Code gebunden ist** — eine lebende Spezifikation,
die rot wird, sobald Code und Absicht auseinanderlaufen.

> Dies ist das Begleit-Repo zum Workshop *„Spec Driven Development &
> BMAD"*. Es enthält **meinen Weg** (Pfad B): Example Mapping →
> ausführbarer Gherkin-Contract, deterministisch erzwungen über Cucumber.

---

## Voraussetzungen

- [Claude Code](https://docs.claude.com/claude-code) **oder**
  [OpenCode](https://opencode.ai) — beide werden unterstützt.
- Dieses Repo lokal. Die Workflow-Regeln und die fünf Skills sind so
  abgelegt, dass **beide** Werkzeuge sie finden (Details unten).

```bash
git clone git@github.com:BenjaminFont/sdd-my-way.git
cd sdd-my-way
```

### Mit Claude Code

Die Skills liegen in `.claude/skills/` und werden von Claude Code
**automatisch erkannt**, sobald du Claude in diesem Ordner startest:

```bash
claude            # Claude Code im Repo-Ordner starten
```

Tippe `/` und du solltest die Skills sehen: `/sdd`, `/example-mapping`,
`/digitize-mapping`, `/gherkin-spec`, `/bind-contract`. Die Regeln in
`.claude/rules/` werden von Claude Code mitgeladen.

### Mit OpenCode

OpenCode ist anders aufgebaut als Claude Code — wichtig zu wissen:

- **Skills sind keine `/slash`-Befehle.** OpenCode entdeckt Skills über
  ein `skill`-Tool und lädt sie **bei Bedarf anhand der `description`**.
  Du tippst also nicht `/sdd`, sondern beschreibst die Aufgabe (oder
  nennst den Skill: *„nutze den `gherkin-spec`-Skill"*) — der Agent wählt
  den passenden aus.
- **Regeln** kommen aus `AGENTS.md` (im Repo-Root) plus der
  `instructions`-Liste in `opencode.json`, die auf
  `.claude/rules/development-workflow.md` zeigt. Beides liegt bereit.

```bash
opencode          # OpenCode im Repo-Ordner starten
```

Die Skills liegen für OpenCode in `.opencode/skills/` (native Location).
OpenCode liest **zusätzlich** Claude-kompatible Skills aus
`.claude/skills/` — weil die Skill-Namen über alle Orte hinweg
**eindeutig** sein müssen, schalte die Claude-Kopie für OpenCode ab:

```bash
export OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1   # vermeidet doppelte Skill-Namen
```

> Wer nur OpenCode nutzt, kann mit `OPENCODE_DISABLE_CLAUDE_CODE=1` die
> gesamte `.claude/`-Kompatibilität abschalten — die Regeln kommen dann
> allein aus `AGENTS.md` + `opencode.json`.

---

## Die Grundidee: WAS vs. WIE

Hinter jeder Änderung stehen nur zwei Fragen:

- **WAS / WARUM** — die fachliche Anforderung, in Domänensprache. Ein
  Fachexperte (kein Entwickler) könnte sie bestätigen. → gehört in eine
  **Spec**.
- **WIE / WANN** — die technische Umsetzung: Dateien, Schritte,
  Architektur, Tests. → gehört in einen **Plan**.

Eine Spec existiert **nur**, um eine offene fachliche Frage zu klären.
Ist die Anforderung bereits klar, brauchst du keine Spec — auch nicht
für größere Änderungen. Details in
[`.claude/rules/development-workflow.md`](.claude/rules/development-workflow.md).

---

## Die Skills

| Skill | Wofür |
|---|---|
| **`/sdd`** | Der Orchestrator: führt durch Spec → Plan → (Tasks) → Implement. Wählt zuerst den passenden Track (Direkt / Plan / Spec). |
| **`/example-mapping`** | Moderiert eine Example-Mapping-Session: entdeckt Regeln (blau), Beispiele (grün), offene Fragen (rot) **durch Fragen**, nicht durch Raten. |
| **`/digitize-mapping`** | Hast du die Karten schon (Foto der Wand / lose abgetippt)? Transkribiert sie ins kanonische `example-mapping.md` — **tippt ab, erfindet nichts**. |
| **`/gherkin-spec`** | Übersetzt die grünen Karten in eine ausführbare `.feature` (Given/When/Then) — eine Domäne pro Datei. |
| **`/bind-contract`** | Bindet die `.feature` an Step-Definitions + Cucumber `strict`. Die Spec wird **erzwungen**: rot bei Drift. *Binden, nicht generieren.* |

---

## Der empfohlene Weg (Acceptance-Test-Driven)

Auf dem **Spec-Track** ist dies der Standardweg. Die grünen Karten
bleiben nicht als Prosa liegen — sie werden ein **erzwungener
Contract**:

```
/example-mapping   (oder /digitize-mapping bei fertigen Karten)
   │  grüne Karten = Beispiele (Input → erwartetes Ergebnis)
   ▼
/gherkin-spec   →  features/<domain>.feature   (Szenarien = Akzeptanzkriterien)
   │
   ▼
/bind-contract  →  Cucumber + strict           (Contract steht ROT)
   │  die roten/pendenten Szenarien sind der ÄUSSERE Loop (ATDD)
   ▼
implementieren (innen: TDD pro Schritt) bis die .feature GRÜN ist
   │
   ▼
Drift-Demo: eine Grenze in der .feature ändern, die dem Code
widerspricht  →  ROTER Lauf
```

**Zwei Schleifen, zwei Aufgaben:**

- **Äußerer Loop (ATDD):** die `.feature`-Szenarien sind die
  Akzeptanzkriterien. Sie starten rot und definieren „fertig". Getrieben
  vom Example Mapping (die *richtigen* Regeln/Beispiele = **Korrektheit**).
- **Innerer Loop (TDD):** innerhalb jedes Plan-Schritts schreibst du
  Unit-Tests und Code, bis dieser Schritt steht.

Die Spec wird dabei **nicht** redundant: Example Map + Feature-Spec
tragen das WAS/WARUM, die `.feature` trägt das Verhalten, Cucumber das
Enforcement — drei verschiedene Aufgaben.

---

## Schritt für Schritt (eigenes Feature)

1. **Mappen.** `/example-mapping` und beschreibe dein Feature — oder, wenn
   die Karten schon existieren, fotografiere sie und nutze
   `/digitize-mapping <pfad-zum-bild>`.
2. **Szenarien ableiten.** `/gherkin-spec <pfad-zur-map>` →
   `features/<domain>.feature`.
3. **Binden.** `/bind-contract <pfad-zur-feature>` → Step-Definitions +
   `cucumber.json` mit `strict: true`. Vor dem Code ist der Contract rot.
4. **Bauen.** Implementiere (gern via `/sdd` für Plan + Schritt-für-
   Schritt) bis die `.feature` grün ist.
5. **Drift erleben.** Ändere eine Grenze in der `.feature`, die dem Code
   widerspricht, und lass Cucumber erneut laufen → roter Lauf.

---

## Wichtige Prinzipien

- **Bind, don't generate.** Die `.feature` *ist* der Test — keine zweite
  generierte Testdatei, die driften kann.
- **`strict` ist konstituierend.** Ein Szenario ohne Step-Definition
  zählt sonst als grün — genau der Drift, den wir töten. Gehört in die
  `cucumber.json`, nicht in eine Step-Datei.
- **Facilitate / transcribe, do not invent.** Die Skills raten keine
  Regeln oder Beispiele — sie fragen dich bzw. tippen deine Karten ab.
- **RED ⟺ Spec widerspricht Code.** Nicht jede Änderung wird rot — nur
  ein echter Widerspruch zwischen Szenario und Verhalten.

---

## Aufbau

```
AGENTS.md          # Regeln-Einstieg für OpenCode (verweist auf .claude/)
opencode.json      # lädt .claude/rules/ als OpenCode-instructions
.claude/
├── skills/        # die 5 Skills (von Claude Code auto-geladen)
│   ├── sdd/
│   ├── example-mapping/
│   ├── digitize-mapping/
│   ├── gherkin-spec/
│   └── bind-contract/
├── docs/          # Referenz-Formate
│   ├── how-to-write-specs.md
│   └── how-to-write-plans.md
└── rules/
    └── development-workflow.md   # Track-Auswahl + die BDD-Kette
.opencode/
└── skills/        # dieselben 5 Skills, OpenCode-Frontmatter
    ├── sdd/
    ├── example-mapping/
    ├── digitize-mapping/
    ├── gherkin-spec/
    └── bind-contract/
```

Die Skill-Inhalte sind in beiden Bäumen identisch; nur das Frontmatter
unterscheidet sich (OpenCode kennt nur `name`, `description`,
`compatibility`, `metadata`). `docs/` und `rules/` bleiben die **eine**
Quelle — beide Skill-Sätze verweisen darauf.

Die Skills sind stack-neutral; die `.feature`-Dateien und Step-
Definitions entstehen in der Sprache deines Projekts (cucumber-js,
pytest-bdd, Cucumber-JVM, …).
