# thesis-ideas — Claude Code Plugin

A Claude Code plugin for generating, sharpening, defending, and revising psychology PhD thesis ideas in Korean and English. Seven commands (six pipeline commands + one resume command):

- **`/analysis [focus]`** — scan the current project directory, extract thesis-relevant context (researcher profile, prior ideation history, recurring themes, open threads), and write five structured summary files under `context/`. Read-only on source files. Run this first when you have existing project files (prior brainstorms, drafts, notes, references) so the downstream commands can build on what already exists rather than ignore it.
- **`/topics <topic>`** — quick breadth-first brainstorm. Two agents, two pauses: a perspective-shifting planner asks 4-6 fresh-angle questions to push you out of your default frame, then the brainstormer produces ≥20 candidate KO/EN one-liners you prune by number. Use this after `/analysis` to triage directions.
- **`/ideas <topic>`** — full six-agent pipeline with two human-in-the-loop gates. Produces 10-field bilingual proposals (each with a real-world observable phenomenon, a concrete problem situation, and ≥2 grounding psychological theories) plus a per-source reference library. **Every author-year citation in the proposal prose is an inline markdown hyperlink** to its per-source file (e.g. `[Smith (2023)](../references/<slug>/03-smith-2023-...md)`), so the reader can jump from a sentence straight to the source. Use this after `/topics` once you've picked 1-3 directions worth developing.
- **`/grill-me [path]`** — sharpen an in-progress plan. The `plan-griller` subagent reads any `docs/plan-*.md`, `docs/ideas-*.md`, or `docs/topics-*.md` adversarially, maps the decision tree, and emits 5-12 dependency-ordered questions tagged by category (POPULATION / DESIGN / MEASUREMENT / THEORY / PHENOMENON / PROBLEM / CONFOUND / STATS / ETHICS / NOVELTY / CULTURE / SCOPE / FEASIBILITY). The orchestrator then walks you through the questions **one per turn**, each with a recommendation and concrete alternatives. Resolutions land at `docs/grill-<date>-<slug>.md`. Use this when a plan feels hand-wavy or before committing to fieldwork.
- **`/defense [path]`** — simulate a hostile PhD defense committee. The `defense-committee` subagent reads any completed thesis proposal (default: most recent `docs/ideas-*.md`) and generates 8-12 difficulty-ordered questions interleaved across four perspectives: **[METHODOLOGIST]**, **[THEORIST]**, **[ETHICIST]**, **[APPLIED CLINICIAN]**. The orchestrator plays the committee, asking one question per turn, scoring each defense as **STRONG / ACCEPTABLE / WEAK / NOT DEFENDED** with a specific one-line reason, then ending with a two-minute closing question and a **verdict** (PASS / PASS WITH MINOR REVISIONS / PASS WITH MAJOR REVISIONS / FAIL). Transcript lands at `docs/defense-<date>-<slug>.md`.
- **`/revise [path] [target=<float>] [max=<int>] [critiques=<paths>]`** — incorporate external critique into the thesis. `critique-synthesizer` reads every critique source (advisor feedback, `/defense` transcripts, `/grill-me` resolutions, peer review, raw notes) and normalizes them into a single canonical list of actionable items with severity (CRITICAL / SHOULD-FIX / NICE-TO-HAVE) and category. Then a **Ralph loop** runs: `thesis-reviser` applies the items to a **copy** of the thesis (the original is never modified), `revision-scorer` independently scores each item 0-10 and computes a severity-weighted overall score, and the loop iterates until the overall score meets target (default **8.0/10.0**) with every CRITICAL ≥ 7.0 — or max iterations (default **5**) is reached. Each iteration writes `docs/<base>-rev<k>.md`; the transcript lands at `docs/revise-<date>-<slug>.md`. Regressions pause for user input (continue / revert / stop).
- **`/resume [<date>-<slug>|list|drop <date>-<slug>]`** — pick up where you (or a previous session) left off. With no args, resumes the most recent paused thread. With `list`, prints a dashboard of every active and recently-completed thread across all six commands. With a specific slug, resumes that thread. With `drop <slug>`, archives without resuming. **Every gate in every command durably captures your reply verbatim to disk before the agent acts on it**, so closing the terminal mid-pipeline (or coming back a week later) is safe. See [Progress tracking](#progress-tracking) below.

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

## /revise — incorporate critique via a Ralph loop

Pass a thesis path or leave it empty and the orchestrator picks the most recent `docs/ideas-*-rev*.md`, then `docs/ideas-*.md`, then `docs/thesis-*.md`. Pass critique paths via `critiques=path1,path2` or let the orchestrator search the project automatically — it looks at `docs/defense-*.md`, `docs/grill-*.md`, and root-level `critique*.md`, `critiques/*.md`, `reviews/*.md`, `feedback/*.md`, `review-*.md`, `feedback-*.md`, `advisor-*.md`, `committee-*.md` (plus the same patterns under `docs/`). If no critique files are found, the orchestrator asks you for the paths (or you can paste critique text directly in chat and it'll save it to `docs/critique-<date>-<slug>.md` first).

The flow:

1. **Synthesize.** The `critique-synthesizer` subagent reads every critique source, de-duplicates overlapping items, categorizes by domain (POPULATION / DESIGN / MEASUREMENT / THEORY / HYPOTHESIS / PHENOMENON / PROBLEM / CONFOUND / STATS / ETHICS / NOVELTY / CULTURE / SCOPE / FEASIBILITY / CLARITY / CITATIONS / DISCUSSION / OTHER), assigns severity (CRITICAL / SHOULD-FIX / NICE-TO-HAVE), anchors each item to a specific thesis section, and surfaces any **open ambiguities** where two critique sources contradict each other. You get to confirm, drop items, or resolve ambiguities before the loop starts.
2. **Ralph loop.** For each iteration `k` (capped at `max=`, default 5):
   - `thesis-reviser` reads the latest revision (the original on iteration 1, or `docs/<base>-rev<k-1>.md` on iteration 2+) plus the critique items plus the prior scorer's guidance, then produces a full revised thesis + a per-item change log. The orchestrator writes the revised thesis verbatim to `docs/<base>-rev<k>.md`.
   - `revision-scorer` independently reads the revised file (it does NOT trust the reviser's self-claims) and scores every critique item on a 0-10 rubric (10 = done-when satisfied; 4 = cosmetic; 0 = regression). It computes a **severity-weighted overall score** (CRITICAL ×3, SHOULD-FIX ×2, NICE-TO-HAVE ×1) and returns one of four verdicts:
     - **DONE** — overall ≥ target AND every CRITICAL ≥ 7.0 AND no item regressed below 4.0.
     - **CONTINUE** — below target; scorer emits specific guidance for iteration `k+1` naming which items still fail and what's missing.
     - **REGRESSION** — overall dropped from iteration `k-1`; the orchestrator pauses and asks you to continue / revert to `rev<k-1>.md` / stop.
     - **HALT-MAX-ITERATIONS** — `k == max` and not yet DONE; loop exits and the transcript surfaces remaining items.
3. **Transcript.** Once the loop exits (DONE, HALT-MAX-ITERATIONS, regression-stop, or user-stop), `docs/revise-<date>-<slug>.md` records every iteration's per-item score table, the reviser's change log, the scorer's audit highlights, the final per-item score sheet with initial-vs-final delta, items still below target, headline preserved strengths, and a recommended next step.

**Override flags:**

- `target=<float>` — override the target overall score (default 8.0, clamped to [5.0, 10.0]).
- `max=<int>` — override the iteration cap (default 5, clamped to [1, 10]).
- `critiques=<path1>,<path2>,...` — skip the search and use exactly these critique files.

**Resume support.** If you pass a `-rev<k>.md` file (or the orchestrator picks one automatically because it was the most recent thesis-like file), the loop resumes from `k+1` rather than starting over from the original. The transcript's `iterations_run` counts only iterations actually run in the current session.

**The original thesis is never modified.** Even if you re-run `/revise` ten times, the original `docs/ideas-...md` (without a `-rev` suffix) stays untouched. Every revision is a new file. Reverting a regression deletes only the regressed iteration's file, not earlier ones.

## Progress tracking

Every command in this plugin durably saves its state to disk at every pause gate, so you can leave a session mid-pipeline and come back any number of days later. The mechanism is a small set of files under `progress/` that all six pipeline commands write to (and `/resume` reads from):

```
progress/
  PROTOCOL.md                            # canonical schema (read-only reference)
  JOURNAL.md                             # central dashboard + append-only event log
  <date>-<slug>/
    <command>-STATE.md                   # current phase, gate, artifacts, Resume recipe — one per (slug, command) pair
    <command>-INPUTS.md                  # append-only verbatim log of every user reply
    archive/                             # prior runs of the same (slug, command) move here when a fresh run starts
```

### What gets saved, and when

| When | What is saved | Where |
|---|---|---|
| Command entry | Initial STATE (phase, topic, target file, started timestamp), STARTED event | `<command>-STATE.md`, `JOURNAL.md` |
| Before every gate print | Updated STATE (phase, gate, status=`awaiting-user`, Resume recipe), pending reply slot | `<command>-STATE.md`, `<command>-INPUTS.md`, `JOURNAL.md` |
| **Every user reply** | The user's reply, **verbatim, byte-for-byte**, with an ISO timestamp and the gate it was answering | `<command>-INPUTS.md` (BEFORE the agent acts on it) |
| Each non-gate phase advance | Updated STATE phase, event entry | `<command>-STATE.md`, `JOURNAL.md` |
| Per-iteration of `/revise`'s Ralph loop | Iteration summary (overall, verdict, rev_path, per-item table) | STATE's `## Notes` section |
| Completion | Final status, artifact paths marked `final`, COMPLETE event | `<command>-STATE.md`, `JOURNAL.md` |
| Stop / failure | `status: stopped-early` or `failed`, Resume recipe describing what's left | `<command>-STATE.md`, `JOURNAL.md` |

**Verbatim reply capture is the headline.** When you type a perspective answer at `/topics` GATE 1, a defense at `/defense` Q5, an `adjust:` directive at `/ideas` GATE 2, or a regression decision at `/revise`, your reply is appended to `progress/<date>-<slug>/<command>-INPUTS.md` *before* any agent runs on it. If the session crashes between your reply and the agent's response, the reply is not lost — `/resume` will find it and feed it back into the flow on the next run.

Every gate message in every command ends with a one-line footer that reminds you of this:

> _Progress saved → `progress/<date>-<slug>/<command>-STATE.md`. Your reply will be captured verbatim to `progress/<date>-<slug>/<command>-INPUTS.md` before any agent acts on it. Run `/resume` later to pick up here, or `/resume list` to see all active threads._

### How `/resume` works

- `/resume` (no args) — picks the newest active thread (status `awaiting-user` or `in-progress`) from `progress/JOURNAL.md` and follows its Resume recipe. Re-prints the active gate message if you hadn't replied yet, or folds in your most recent reply if you had.
- `/resume list` — prints the Active and Recently completed tables from `JOURNAL.md`. Read-only.
- `/resume <date>-<slug>` — resumes that specific thread. If multiple commands have active state on the same slug (e.g. `/ideas` paused at GATE 2 and `/grill-me` mid-interview), prints them and asks you to choose.
- `/resume <date>-<slug>/<command>` — explicit form. Resumes that specific (slug, command) pair.
- `/resume drop <date>-<slug>` — marks the thread as `archived` without resuming. Reversible (edit the STATE frontmatter `status:` back to `awaiting-user`).

`/resume` does not re-invoke any sub-agent that the original command already completed. The orchestrator's question set (e.g. plan-griller's questions, defense-committee's questions, critique-synthesizer's normalized items) is persisted into STATE's `## Notes` section after the one-shot agent finishes, so the resumed flow can replay the interview / iteration loop without spending tokens on agents that already ran.

### Interview-style commands (`/grill-me`, `/defense`)

Because these have one user reply per question, **every Q&A pair is preserved**:

- `/grill-me` — STATE.md captures the griller's full question set; INPUTS.md records your answer to each Q with timestamp. Resume picks up at the next un-asked question with all prior answers intact.
- `/defense` — same shape, plus the score (`STRONG` / `ACCEPTABLE` / `WEAK` / `NOT DEFENDED` + one-line reason) is appended to each INPUTS entry before the next question is printed. The verdict is rebuilt from these durable score entries — `/resume` can pick up at Q5 of an 8-question defense with the first four scores already locked in.

### Ralph loops (`/revise`)

Each iteration's overall score, verdict, rev path, and per-item table are appended to STATE's `## Notes`. `/resume` reads `## Notes`, sets the next iteration to `k+1` where `k` is the last completed iteration, and re-invokes thesis-reviser for iteration `k+1` with the scorer guidance recorded for `k`. The critique-synthesizer's normalized item list is captured once and reused across all iterations — never re-invoked.

### The contract

If `progress/PROTOCOL.md` and the per-command Progress tracking sections agree, you have a working resume guarantee. If you ever see a Resume recipe that references a step or sub-agent that no longer exists, `/resume` will stop and tell you what's wrong rather than silently producing bad work — see `commands/resume.md` §6e.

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

### Then incorporate critique with /revise

```
/revise
```

(or with overrides: `/revise docs/ideas-2026-05-04-foo.md target=8.5 max=7 critiques=docs/defense-2026-05-10-foo.md,feedback/advisor-park.md`)

The orchestrator locates the thesis (defaults to the most recent `docs/ideas-*-rev*.md` or `docs/ideas-*.md`), searches for critique documents (or uses your `critiques=` list, or asks if it finds nothing), normalizes them via `critique-synthesizer`, gates for your confirmation, then runs the Ralph loop. Each iteration writes `docs/<base>-rev<k>.md`; the scorer decides when to stop. Final transcript at `docs/revise-<date>-<slug>.md`. The original file is never touched.

## Output layout in your project

```
<your project>/
├── context/                                                       # /analysis output (read-only on everything else)
│   ├── INDEX.md
│   ├── profile.md
│   ├── prior-ideation.md
│   ├── themes.md
│   └── open-threads.md
├── progress/                                                      # progress tracking (every command writes here)
│   ├── PROTOCOL.md                                               # canonical schema reference
│   ├── JOURNAL.md                                                # central dashboard + append-only event log
│   └── 2026-05-04-adolescent-social-media/                        # one directory per <date>-<slug> thread
│       ├── ideas-STATE.md                                        # /ideas state (phase, gate, Resume recipe)
│       ├── ideas-INPUTS.md                                       # verbatim user replies during /ideas
│       ├── grill-me-STATE.md                                     # /grill-me state on the same slug (independent)
│       └── grill-me-INPUTS.md
├── docs/
│   ├── topics-plan-2026-05-04-adolescent-social-media.md         # /topics perspective-gate questions
│   ├── topics-2026-05-04-adolescent-social-media.md              # /topics brainstorm output
│   ├── plan-2026-05-04-adolescent-social-media.md                # /ideas planning artifact
│   ├── ideas-2026-05-04-adolescent-social-media.md               # /ideas final report (never modified by /revise)
│   ├── grill-2026-05-04-adolescent-social-media.md               # /grill-me resolutions
│   ├── defense-2026-05-04-adolescent-social-media.md             # /defense transcript + verdict
│   ├── ideas-2026-05-04-adolescent-social-media-rev1.md          # /revise iteration 1 (a copy, not the original)
│   ├── ideas-2026-05-04-adolescent-social-media-rev2.md          # /revise iteration 2
│   ├── ideas-2026-05-04-adolescent-social-media-rev3.md          # /revise iteration 3 (final, if scorer says DONE)
│   └── revise-2026-05-04-adolescent-social-media.md              # /revise full transcript (iteration history + final score sheet)
└── references/
    └── 2026-05-04-adolescent-social-media/
        ├── INDEX.md
        ├── _null-results.md
        ├── 01-smith-et-al-2023-korean-adolescents-identity.md
        ├── 02-park-2024-collectivist-self-concept-meta-analysis.md
        └── ...
```

`context/`, `docs/`, `references/`, and `progress/` live in your **current working directory** when you invoke any command, so each project accumulates its own research library and its own progress history. `/analysis` writes to `context/` and `progress/`. `/topics`, `/grill-me`, `/defense`, and `/revise` write to `docs/` and `progress/`. The full `/ideas` pipeline writes to `docs/`, `references/`, and `progress/`. `/resume` reads `progress/` and dispatches to the right command. `/revise` additionally **never modifies the original thesis** — every revision iteration is a separate `-rev<k>.md` file in `docs/`.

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
  revise.md                # /revise slash command (three-agent Ralph loop: synthesize critiques → revise → score, until target)
  resume.md                # /resume slash command (reads progress/ and auto-continues the most recent paused thread)
progress/
  PROTOCOL.md              # canonical schema + write protocol; every command reads this on entry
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
  critique-synthesizer.md  # normalizes N critique documents into a canonical actionable item list with severity (used by /revise)
  thesis-reviser.md        # applies critique items to a thesis copy and emits the full revised thesis + change log (used by /revise)
  revision-scorer.md       # independently scores the revised thesis 0-10 per item + overall, decides DONE/CONTINUE/REGRESSION/HALT (used by /revise)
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
