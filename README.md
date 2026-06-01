# thesis-ideas — Claude Code Plugin

A Claude Code plugin for generating, sharpening, and defending psychology PhD thesis ideas in Korean and English. Five commands:

- **`/analysis [focus]`** — scan the current project directory, extract thesis-relevant context (researcher profile, prior ideation history, recurring themes, open threads), and write five structured summary files under `context/`. Read-only on source files. Run this first when you have existing project files (prior brainstorms, drafts, notes, references) so the downstream commands can build on what already exists rather than ignore it.
- **`/topics <topic>`** — quick breadth-first brainstorm. Two agents, two pauses: a perspective-shifting planner asks 4-6 fresh-angle questions to push you out of your default frame, then the brainstormer produces ≥20 candidate KO/EN one-liners you prune by number. Use this after `/analysis` to triage directions.
- **`/ideas <topic>`** — full six-agent pipeline with two human-in-the-loop gates. Produces 10-field bilingual proposals (each with a real-world observable phenomenon, a concrete problem situation, and ≥2 grounding psychological theories) plus a per-source reference library. **Every author-year citation in the proposal prose is an inline markdown hyperlink** to its per-source file (e.g. `[Smith (2023)](../references/<slug>/03-smith-2023-...md)`), so the reader can jump from a sentence straight to the source. Use this after `/topics` once you've picked 1-3 directions worth developing.
- **`/grill-me [path]`** — sharpen an in-progress plan. The `plan-griller` subagent reads any `docs/plan-*.md`, `docs/ideas-*.md`, or `docs/topics-*.md` adversarially, maps the decision tree, and emits 5-12 dependency-ordered questions tagged by category (POPULATION / DESIGN / MEASUREMENT / THEORY / PHENOMENON / PROBLEM / CONFOUND / STATS / ETHICS / NOVELTY / CULTURE / SCOPE / FEASIBILITY). The orchestrator then walks you through the questions **one per turn**, each with a recommendation and concrete alternatives. Resolutions land at `docs/grill-<date>-<slug>.md`. Use this when a plan feels hand-wavy or before committing to fieldwork.
- **`/defense [path]`** — simulate a hostile PhD defense committee. The `defense-committee` subagent reads any completed thesis proposal (default: most recent `docs/ideas-*.md`) and generates 8-12 difficulty-ordered questions interleaved across four perspectives: **[METHODOLOGIST]**, **[THEORIST]**, **[ETHICIST]**, **[APPLIED CLINICIAN]**. The orchestrator plays the committee, asking one question per turn, scoring each defense as **STRONG / ACCEPTABLE / WEAK / NOT DEFENDED** with a specific one-line reason, then ending with a two-minute closing question and a **verdict** (PASS / PASS WITH MINOR REVISIONS / PASS WITH MAJOR REVISIONS / FAIL). Transcript lands at `docs/defense-<date>-<slug>.md`.

## /analysis — project context snapshot

A single-pass, read-only scan of your current working directory. It finds markdown / text files (max depth 4, files > 50KB skipped, hard cap 100 files), excludes `.git/`, `node_modules/`, `context/` itself, and the usual build directories, then hands the contents to the `context-analyzer` subagent.

The agent writes five files to `context/`:

```
context/
  INDEX.md            # what was scanned, when, file count, headline description
  profile.md          # researcher profile inferred from files — subfield(s), populations, theories, methods, language preference
  prior-ideation.md   # summary of every prior /topics and /ideas run found in docs/, plus reference libraries on disk
  themes.md           # recurring constructs, Korean-specific terms (눈치, 체면, 정, 한, 화병, …), methodological recurrences
  open-threads.md     # explicit TODOs, implicit gaps, file-vs-file conflicts, interpretation uncertainties
```

Every non-trivial claim cites the file(s) it came from. The agent never fabricates — when a file is ambiguous, it surfaces that in `open-threads.md` rather than inventing a category for it.

Re-running `/analysis` overwrites `context/` with a fresh snapshot — the `generated:` frontmatter field on each file always reflects the current run. Pass an optional focus argument to bias the synthesis (e.g. `/analysis emphasize methodology preferences` or `/analysis emphasize Korean-specific constructs`).

`/topics` and `/ideas` can read this folder on their next run if you pass `use context/` in your topic argument — the planners will fold the profile and open-threads into their question sets so they don't ask things you already answered in earlier files.

## /topics — quick brainstorm

Two agents, two chat pauses. The first pause is a **perspective gate**: the `topic-planner` reads your topic, identifies the "obvious" frame a typical grad student would default to (population, construct, mechanism, method, lens, context), and asks 4-6 questions that each invert one axis — population inversion, mechanism inversion, method inversion, theoretical inversion, temporal, cultural/linguistic, negative-space, ethics/power, etc. Reply with letters (`Q1: b, Q3: open`), free-form text, `all open`, `more questions`, or `skip planning`.

The second pause is the **prune gate**: the `topic-brainstormer` produces ≥20 KO/EN one-liners (steered by your perspective answers) at `docs/topics-<date>-<slug>.md`. Reply with `drop: 2, 5, 9`, `keep: 3, 7`, `all good`, `redo: <notes>`, or `develop: 3, 7` (which prints suggested `/ideas` invocations to run on the next turn). No literature search, no full proposals, no references — just breadth.

## /ideas — full pipeline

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
- `docs/ideas-<date>-<slug>.md` — the final bilingual KO/EN report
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

## /grill-me — stress-test the plan

Pass a path explicitly (`/grill-me docs/ideas-2026-05-04-...md`) or leave it empty and the orchestrator will pick the most recent `docs/ideas-*.md`, then `docs/plan-*.md`, then `docs/topics-*.md`. The `plan-griller` runs once, reads the target adversarially, and returns a dependency-ordered question set. The orchestrator then walks you through the questions **one per turn**: each turn prints exactly one question plus the griller's recommendation and 2-3 concrete alternatives, you reply in one or two sentences, the next turn prints the next question.

Inline commands you can use at any point during the interview:

- Free-form answer, or just `a` / `b` / `c` / `open` to pick an alternative.
- `defer` — defer this decision to execution time (recorded in the resolution doc).
- `skip` — skip this question; marked as not-grilled.
- `out of scope` — drop the question from the resolution doc entirely.
- `stop` — end the grill early; the orchestrator writes what's been resolved so far and flags `status: stopped-early` in the doc's frontmatter.
- `back` — undo your last answer and re-ask the previous question.

The grill is **collaborative** — the griller suggests an answer, you confirm/override. Difference from `/defense`: the defense is adversarial (no recommendations, every answer gets scored).

Output: `docs/grill-<date>-<slug>.md` with a `## Resolved decisions` section listing each Q#, what the griller recommended, the user's resolution, and the net effect on the plan.

## /defense — simulate a defense committee

Pass a path or leave it empty (defaults to most recent `docs/ideas-*.md`). The `defense-committee` reads the thesis plus its `references/<slug>/INDEX.md` (if present) and returns 8-12 questions interleaved across four perspectives:

- **[METHODOLOGIST]** — design, measurement, confounds, effect-size assumptions.
- **[THEORIST]** — theoretical foundation, ≥2 distinct theories, construct validity.
- **[ETHICIST]** — IRB, vulnerable populations, debrief, recruitment power.
- **[APPLIED CLINICIAN / POLICY]** — so-what, translation, smallest effect that would matter.

The orchestrator plays the committee. Each turn:
1. Prints exactly one question (no recommendation — you must produce the defense yourself).
2. Waits for your reply.
3. Scores the defense **STRONG**, **ACCEPTABLE**, **WEAK**, or **NOT DEFENDED** with a specific one-line reason citing what your answer covered or missed.
4. Advances to the next question.

Inline commands during the defense:

- Free-form defense (1-3 sentences).
- `pass` — explicitly decline to defend (scored `NOT DEFENDED`).
- `clarify` — ask the committee one clarifying question; they answer in-character in 1-2 sentences, then re-pose the same question.
- `back` — withdraw your last answer and re-defend the previous question.
- `stop` — end the defense early; the committee delivers a verdict on what was defended.

After the numbered questions, the committee asks a mandatory **two-minute closing**: "If you had two more years and unlimited funding, what is the ONE follow-up study you would run, and what would it prove that this thesis could not?" That answer disproportionately weights the verdict.

**Verdict rubric:**
- **PASS / 통과** — ≥70% STRONG, zero WEAK on headline vulnerabilities, zero NOT DEFENDED.
- **PASS WITH MINOR REVISIONS / 경미한 수정 후 통과** — ≥50% STRONG and the candidate identified the right fixes for WEAK items; closing was ACCEPTABLE+.
- **PASS WITH MAJOR REVISIONS / 상당한 수정 후 통과** — predominantly ACCEPTABLE, or WEAK on 1-2 headline vulnerabilities, or a WEAK closing.
- **FAIL / 불합격** — WEAK on multiple headline vulnerabilities, multiple NOT DEFENDED, or non-responsive closing.

Output: `docs/defense-<date>-<slug>.md` with a question-by-question transcript (verbatim answers + scores + committee reasons), a score summary table, the verdict with 3-5-sentence rationale, and recommended revisions if the verdict was not PASS.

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

### Snapshot the project first with /analysis (optional)

```
/analysis
```

or with a focus:

```
/analysis emphasize Korean-specific constructs
```

This scans your CWD and writes five context files to `context/`. Skip this command on the very first run of a fresh project — it has nothing to find. Run it once you have a few `docs/topics-*.md` or `docs/ideas-*.md` outputs, or your own notes, that you want the downstream commands to take into account.

### Triage with /topics

```
/topics adolescent social media use and identity formation in East Asian collectivist cultures
```

1. **Perspective gate**: the planner prints 4-6 fresh-angle questions (each inverting a different axis: population, mechanism, method, theory, time, culture, etc.) at `docs/topics-plan-<date>-<slug>.md`. Reply with `Q1: b, Q3: open, Q4: c+d` — or `all open` to let the model decide on every axis, `more questions` to get 2-3 more on different axes, or `skip planning` to go straight to the list.
2. **Prune gate**: the brainstormer returns a numbered KO/EN list of ≥20 candidates (steered by your perspective answers) in chat and at `docs/topics-<date>-<slug>.md`. Reply with `drop: 2, 5, 9`, `keep: 3, 7, 11`, `all good`, `redo: <notes>`, or `develop: 3, 7`. The file is updated in place (strikethrough on dropped items + a `## User pruning` audit section).

### Then go deep with /ideas

```
/ideas adolescent social media use and identity formation in East Asian collectivist cultures
```

Then:
1. **GATE 1**: Reply with answers to the planner's questions, e.g. `Q1: a, Q2: c, Q3: Korean adolescents 14-16` — or just `proceed with defaults`.
2. **GATE 2**: Review the candidate gaps printed in chat. Reply `continue` to ship, `adjust: drop gap 4, more focus on diaspora samples` to redirect, or `stop` to halt with just the plan + references saved.
3. The final bilingual report lands at `docs/ideas-<date>-<slug>.md` with every cited source archived under `references/<date>-<slug>/`. **Click any author-year citation in the report** (e.g. `Smith (2023)`) to jump straight to the corresponding source file — both the English and Korean sides carry the same inline hyperlinks.

If you give either command a topic that's too vague at the very start, the orchestrator asks one subfield question and stops before invoking any agent.

### Sharpen the plan with /grill-me

```
/grill-me
```

(or pass an explicit path: `/grill-me docs/ideas-2026-05-04-adolescent-social-media.md`)

The plan-griller emits a dependency-ordered question set; the orchestrator walks you through it **one question per turn**, each with a recommendation. Reply with `a` / `b` / `open` / free-form, or use `defer` / `skip` / `out of scope` / `back` / `stop` at any time. Resolutions land at `docs/grill-<date>-<slug>.md`. Re-run on the same file later to continue from where you stopped.

### Then defend it with /defense

```
/defense
```

(or pass an explicit path: `/defense docs/ideas-2026-05-04-adolescent-social-media.md`)

The committee asks 8-12 questions plus a mandatory two-minute closing, one per turn, interleaved across [METHODOLOGIST] / [THEORIST] / [ETHICIST] / [APPLIED]. Each answer is scored **STRONG / ACCEPTABLE / WEAK / NOT DEFENDED** with a specific reason. Use `pass`, `clarify`, `back`, or `stop` as needed. The transcript and verdict land at `docs/defense-<date>-<slug>.md`.

## Output layout in your project

```
<your project>/
├── context/                                                       # /analysis output (read-only on everything else)
│   ├── INDEX.md
│   ├── profile.md
│   ├── prior-ideation.md
│   ├── themes.md
│   └── open-threads.md
├── docs/
│   ├── topics-plan-2026-05-04-adolescent-social-media.md         # /topics perspective-gate questions
│   ├── topics-2026-05-04-adolescent-social-media.md              # /topics brainstorm output
│   ├── plan-2026-05-04-adolescent-social-media.md                # /ideas planning artifact
│   ├── ideas-2026-05-04-adolescent-social-media.md               # /ideas final report
│   ├── grill-2026-05-04-adolescent-social-media.md               # /grill-me resolutions
│   └── defense-2026-05-04-adolescent-social-media.md             # /defense transcript + verdict
└── references/
    └── 2026-05-04-adolescent-social-media/
        ├── INDEX.md
        ├── _null-results.md
        ├── 01-smith-et-al-2023-korean-adolescents-identity.md
        ├── 02-park-2024-collectivist-self-concept-meta-analysis.md
        └── ...
```

`context/`, `docs/`, and `references/` live in your **current working directory** when you invoke any of the five commands, so each project accumulates its own research library. `/analysis` writes only to `context/` and never touches `docs/` or `references/`. `/topics`, `/grill-me`, and `/defense` write only to `docs/`. The full `/ideas` pipeline writes to both `docs/` and `references/`.

## Plugin layout

```
.claude-plugin/
  plugin.json              # plugin manifest
  marketplace.json         # one-plugin marketplace manifest
commands/
  analysis.md              # /analysis slash command (project context snapshot, single agent, no gates)
  topics.md                # /topics slash command (two agents, two pauses)
  ideas.md                 # /ideas slash command (orchestrator with two gates)
  grill-me.md              # /grill-me slash command (one agent + sequential one-per-turn interview)
  defense.md               # /defense slash command (one agent + sequential one-per-turn defense + verdict)
agents/
  context-analyzer.md      # synthesizes scanned project files into five context summaries (used by /analysis)
  topic-planner.md         # asks fresh-perspective questions to push user out of default frame (used by /topics)
  topic-brainstormer.md    # generates ≥20 one-line bilingual topic ideas (used by /topics)
  planner.md               # interprets topic, asks clarifying questions, drafts plan (used by /ideas)
  gap-finder.md            # literature gap mapping (WebSearch)
  reference-keeper.md      # writes per-source md files to references/ from upstream manifests
  critic.md                # novelty re-check + risk surfacing, prunes aggressively
  synthesizer.md           # full 10-field proposal drafting (English)
  translator.md            # KO/EN bilingual translation + final assembly
  plan-griller.md          # adversarial decision-tree mapper, emits dependency-ordered questions (used by /grill-me)
  defense-committee.md     # simulated 4-perspective hostile committee, emits interleaved defense questions (used by /defense)
README.md
```

## Tools used

- `WebSearch` — gap-finder and critic verify novelty against published work (`/ideas` only)
- `WebFetch` — reference-keeper optionally fetches sources for a factual abstract (`/ideas` only)
- `Task` — orchestrators dispatch to subagents (used by all three commands)
- `Glob` / `Read` — `/analysis` inventory and file scan
- `Write` / `Read` — context, plan, references, and final report files

## Notes

- Novelty is grounded against current published literature via WebSearch, not just model knowledge.
- Korean translations use established academic psychology terms (인지행동치료, 매개효과, 구조방정식모형, etc.), not literal translations.
- The reference library is append-only across runs and across stages — the critic snapshot adds to gap-finder's index without clobbering.
- Null search results are recorded as evidence of absence under `_null-results.md` — they are part of the audit trail, not a failure mode.
- The critic prunes aggressively. If everything is pruned, the orchestrator loops the gap-finder once with feedback before reporting "no novel angles."
