# thesis-ideas — Claude Code Plugin

A Claude Code plugin for generating psychology PhD thesis ideas in Korean and English. Two commands:

- **`/thesis-topics <topic>`** — quick breadth-first brainstorm. Two agents, two pauses: a perspective-shifting planner asks 4-6 fresh-angle questions to push you out of your default frame, then the brainstormer produces ≥20 candidate KO/EN one-liners you prune by number. Use this first to triage directions.
- **`/thesis-ideas <topic>`** — full six-agent pipeline with two human-in-the-loop gates. Produces 10-field bilingual proposals (each with a real-world observable phenomenon, a concrete problem situation, and ≥2 grounding psychological theories) plus a per-source reference library. **Every author-year citation in the proposal prose is an inline markdown hyperlink** to its per-source file (e.g. `[Smith (2023)](../references/<slug>/03-smith-2023-...md)`), so the reader can jump from a sentence straight to the source. Use this after `/thesis-topics` once you've picked 1-3 directions worth developing.

## /thesis-topics — quick brainstorm

Two agents, two chat pauses. The first pause is a **perspective gate**: the `topic-planner` reads your topic, identifies the "obvious" frame a typical grad student would default to (population, construct, mechanism, method, lens, context), and asks 4-6 questions that each invert one axis — population inversion, mechanism inversion, method inversion, theoretical inversion, temporal, cultural/linguistic, negative-space, ethics/power, etc. Reply with letters (`Q1: b, Q3: open`), free-form text, `all open`, `more questions`, or `skip planning`.

The second pause is the **prune gate**: the `topic-brainstormer` produces ≥20 KO/EN one-liners (steered by your perspective answers) at `docs/thesis-topics-<date>-<slug>.md`. Reply with `drop: 2, 5, 9`, `keep: 3, 7`, `all good`, `redo: <notes>`, or `develop: 3, 7` (which prints suggested `/thesis-ideas` invocations to run on the next turn). No literature search, no full proposals, no references — just breadth.

## /thesis-ideas — full pipeline

Given a research topic or area of interest, it runs six specialized subagents:

1. **planner** — interprets the topic, asks 3-5 sharp clarifying questions to scope the search, drafts a research plan
2. **gap-finder** — maps the research landscape and identifies 5-8 unexplored gaps via WebSearch (Scholar/PubMed/PsycNET/PsyArXiv)
3. **reference-keeper** — snapshots gap-finder's sources to one md file each under `references/` and emits a citation map (cite_key → display string + file path) that downstream agents use to render inline hyperlinks
4. **critic** — re-checks novelty per gap, surfaces ethics/recruitment/measurement/theory/confound risks, prunes aggressively
5. **reference-keeper** — snapshots critic's sources, appends to the existing reference index
6. **synthesizer** — converts surviving gaps into full 10-field thesis proposal sketches (English), with every cited paper rendered as an inline markdown hyperlink to its per-source file
7. **translator** — translates each proposal into proper Korean academic terminology and assembles the bilingual report, preserving every inline citation link byte-for-byte in the Korean version

Output:
- `docs/plan-<date>-<slug>.md` — the research plan with the user's answers
- `docs/thesis-ideas-<date>-<slug>.md` — the final bilingual KO/EN report
- `references/<date>-<slug>/` — one markdown file per source the agents actually used, plus an `INDEX.md` and a `_null-results.md` audit trail

## Pipeline shape — two pause gates

```
planner ──► GATE 1: planning approval (you reply with answers)
        │
        ├─► gap-finder ──► reference-keeper
        │                  │
        │                  └─► GATE 2: mid-pipeline checkpoint (continue / adjust / stop)
        │                                                       │
        │                                                       ├─► critic ──► reference-keeper
        │                                                       │
        │                                                       └─► synthesizer ──► translator ──► docs/
```

Each gate is a chat pause. The orchestrator prints a question (in both English and Korean), stops, and waits for your reply on the next turn before continuing.

- **GATE 1** lets you scope the research before any tokens are spent on web searches.
- **GATE 2** lets you redirect or stop after you see the candidate gaps, before tokens are spent on the critic, synthesizer, and translator.

If you'd rather delegate everything, you can answer GATE 1 with `proceed with defaults` and GATE 2 with `continue`.

## Installation

`/plugin install` requires a marketplace, not a bare plugin directory. This repo ships its own `.claude-plugin/marketplace.json`, so add the directory as a marketplace first, then install:

```
/plugin marketplace add C:/repo/harness/thesis_ideas_harness
/plugin install thesis-ideas@thesis-ideas-harness
```

To update after editing files in the repo:

```
/plugin marketplace update thesis-ideas-harness
```

To uninstall:

```
/plugin uninstall thesis-ideas@thesis-ideas-harness
/plugin marketplace remove thesis-ideas-harness
```

### Alternative — skip plugins entirely

If you don't want to deal with the marketplace, copy the contents into `.claude/` in any project:

```
mkdir -p .claude/agents .claude/commands
cp agents/*.md .claude/agents/
cp commands/*.md .claude/commands/
```

The slash command and subagents will load directly without `/plugin install`.

## Usage

### Triage first with /thesis-topics

```
/thesis-topics adolescent social media use and identity formation in East Asian collectivist cultures
```

1. **Perspective gate**: the planner prints 4-6 fresh-angle questions (each inverting a different axis: population, mechanism, method, theory, time, culture, etc.) at `docs/thesis-topics-plan-<date>-<slug>.md`. Reply with `Q1: b, Q3: open, Q4: c+d` — or `all open` to let the model decide on every axis, `more questions` to get 2-3 more on different axes, or `skip planning` to go straight to the list.
2. **Prune gate**: the brainstormer returns a numbered KO/EN list of ≥20 candidates (steered by your perspective answers) in chat and at `docs/thesis-topics-<date>-<slug>.md`. Reply with `drop: 2, 5, 9`, `keep: 3, 7, 11`, `all good`, `redo: <notes>`, or `develop: 3, 7`. The file is updated in place (strikethrough on dropped items + a `## User pruning` audit section).

### Then go deep with /thesis-ideas

```
/thesis-ideas adolescent social media use and identity formation in East Asian collectivist cultures
```

Then:
1. **GATE 1**: Reply with answers to the planner's questions, e.g. `Q1: a, Q2: c, Q3: Korean adolescents 14-16` — or just `proceed with defaults`.
2. **GATE 2**: Review the candidate gaps printed in chat. Reply `continue` to ship, `adjust: drop gap 4, more focus on diaspora samples` to redirect, or `stop` to halt with just the plan + references saved.
3. The final bilingual report lands at `docs/thesis-ideas-<date>-<slug>.md` with every cited source archived under `references/<date>-<slug>/`. **Click any author-year citation in the report** (e.g. `Smith (2023)`) to jump straight to the corresponding source file — both the English and Korean sides carry the same inline hyperlinks.

If you give either command a topic that's too vague at the very start, the orchestrator asks one subfield question and stops before invoking any agent.

## Output layout in your project

```
<your project>/
├── docs/
│   ├── thesis-topics-plan-2026-05-04-adolescent-social-media.md  # /thesis-topics perspective-gate questions
│   ├── thesis-topics-2026-05-04-adolescent-social-media.md       # /thesis-topics brainstorm output
│   ├── plan-2026-05-04-adolescent-social-media.md                # /thesis-ideas planning artifact
│   └── thesis-ideas-2026-05-04-adolescent-social-media.md        # /thesis-ideas final report
└── references/
    └── 2026-05-04-adolescent-social-media/
        ├── INDEX.md
        ├── _null-results.md
        ├── 01-smith-et-al-2023-korean-adolescents-identity.md
        ├── 02-park-2024-collectivist-self-concept-meta-analysis.md
        └── ...
```

`docs/` and `references/` live in your **current working directory** when you invoke either command, so each project accumulates its own research library. `/thesis-topics` only writes to `docs/`; `references/` is populated only by the full `/thesis-ideas` pipeline.

## Plugin layout

```
.claude-plugin/
  plugin.json              # plugin manifest
  marketplace.json         # one-plugin marketplace manifest
commands/
  thesis-topics.md         # /thesis-topics slash command (two agents, two pauses)
  thesis-ideas.md          # /thesis-ideas slash command (orchestrator with two gates)
agents/
  topic-planner.md         # asks fresh-perspective questions to push user out of default frame (used by /thesis-topics)
  topic-brainstormer.md    # generates ≥20 one-line bilingual topic ideas (used by /thesis-topics)
  planner.md               # interprets topic, asks clarifying questions, drafts plan (used by /thesis-ideas)
  gap-finder.md            # literature gap mapping (WebSearch)
  reference-keeper.md      # writes per-source md files to references/ from upstream manifests
  critic.md                # novelty re-check + risk surfacing, prunes aggressively
  synthesizer.md           # full 10-field proposal drafting (English)
  translator.md            # KO/EN bilingual translation + final assembly
README.md
```

## Tools used

- `WebSearch` — gap-finder and critic verify novelty against published work
- `WebFetch` — reference-keeper optionally fetches sources for a factual abstract
- `Task` — orchestrator dispatches to the six subagents
- `Write` / `Read` — plan, references, and final report files

## Notes

- Novelty is grounded against current published literature via WebSearch, not just model knowledge.
- Korean translations use established academic psychology terms (인지행동치료, 매개효과, 구조방정식모형, etc.), not literal translations.
- The reference library is append-only across runs and across stages — the critic snapshot adds to gap-finder's index without clobbering.
- Null search results are recorded as evidence of absence under `_null-results.md` — they are part of the audit trail, not a failure mode.
- The critic prunes aggressively. If everything is pruned, the orchestrator loops the gap-finder once with feedback before reporting "no novel angles."
