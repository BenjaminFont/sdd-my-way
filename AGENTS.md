# sdd-my-way — Agent Rules

A lean, **spec-driven** way of working with AI agents: a spec is only worth
something once it is **executable and bound to the code** — a living
specification that goes red the moment code and intent diverge.

This file is the entry point for OpenCode (and any AGENTS.md-compatible
agent). Claude Code reads the same project via `.claude/`. Both toolchains
share **one** source of truth — the files under `.claude/`.

## The core idea: WHAT vs. HOW

Behind every change there are only two questions:

- **WHAT / WHY** — the *business* requirement, in domain language. A
  domain expert (not a developer) could confirm it. → belongs in a **spec**.
- **HOW / WHEN** — the *technical* implementation: files, steps,
  architecture, tests. → belongs in a **plan**.

A spec exists **only** to clarify an open business question. If the
requirement is already clear, you do not need a spec — not even for
larger changes.

## The full workflow rules

The complete development workflow — track selection (Direct / Plan /
Spec), the fileless-vs-file decision, and the executable BDD chain — lives
in a dedicated file. It is loaded automatically via the `instructions`
field in `opencode.json`, but read it directly when planning a change:

@.claude/rules/development-workflow.md

## Reference formats

Load these on a need-to-know basis (do **not** preload):

- Spec format: @.claude/docs/how-to-write-specs.md
- Plan format: @.claude/docs/how-to-write-plans.md

## The skills

This repo ships five skills as `SKILL.md` definitions. OpenCode discovers
them natively and the agent loads them on demand via the `skill` tool
(based on each skill's `description`). They are **not** `/slash` commands
in OpenCode — describe the task and the agent will pick the right skill,
or name it explicitly ("use the gherkin-spec skill").

| Skill | What for |
|---|---|
| **sdd** | The orchestrator: guides Spec → Plan → (Tasks) → Implement. Picks the track first (Direct / Plan / Spec). |
| **example-mapping** | Facilitates an Example Mapping session: discovers rules (blue), examples (green), open questions (red) **by asking**, never by guessing. |
| **digitize-mapping** | Cards already exist (photo of the wall / loosely typed)? Transcribes them into the canonical `example-mapping.md` — **transcribes, invents nothing**. |
| **gherkin-spec** | Translates the green cards into an executable `.feature` (Given/When/Then) — one domain per file. |
| **bind-contract** | Binds the `.feature` to step definitions + Cucumber `strict`. The spec becomes **enforced**: red on drift. *Bind, don't generate.* |

The skill definitions live in `.opencode/skills/<name>/SKILL.md` (and a
mirror under `.claude/skills/` for Claude Code). See `README.md` for the
loading details and the one env var that avoids duplicate-name conflicts.

## Key principles

- **Bind, don't generate.** The `.feature` *is* the test — no second
  generated test file that can drift.
- **`strict` is constitutive.** A scenario without a step definition would
  otherwise count as green — exactly the drift we kill. Belongs in
  `cucumber.json`, not in a step file.
- **Facilitate / transcribe, do not invent.** The skills do not guess
  rules or examples — they ask you, or transcribe your cards.
- **RED ⟺ the spec contradicts the code.** Not every change goes red —
  only a genuine contradiction between scenario and behaviour.
- **Follow the user's language** (German / English).
