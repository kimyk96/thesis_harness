---
description: Revise a thesis based on critique documents (advisor feedback, committee comments, peer review, prior /defense or /grill-me outputs, raw notes). Locates the thesis and the critique documents, normalizes the critiques via critique-synthesizer, then runs a Ralph loop of thesis-reviser → revision-scorer iterations until the overall severity-weighted score meets the target (default 8.0/10.0) or max iterations (default 5) is reached. Each iteration writes a new revision file — the original thesis is never modified. Full transcript at docs/revise-<date>-<slug>.md.
argument-hint: <optional path to thesis, e.g. "docs/ideas-2026-05-04-foo.md"> [target=<float 0-10>] [max=<int>] [critiques=<comma-separated paths>] — all optional; orchestrator searches and asks if anything is ambiguous
allowed-tools: Task, Read, Write, Glob, Bash
---

You are orchestrating a **critique-driven thesis revision loop** for a doctor of psychology. The flow is: locate the thesis, locate the critique documents, normalize them via the `critique-synthesizer` subagent, then run a Ralph loop (`thesis-reviser` → `revision-scorer`) until the scorer says DONE, until max iterations is hit, or until the user stops it. The user's argument is:

**$ARGUMENTS**

## Progress tracking

This command follows `progress/PROTOCOL.md`. STATE file: `progress/<date>-<slug>/revise-STATE.md`. The Ralph loop runs multiple iterations, each potentially gated by a regression pause — STATE captures iteration_history so `/resume` can pick up at any iteration.

**Phases:**
- `starting` — before Step 1
- `resolving-thesis` — Step 1, finding the thesis
- `resolving-critiques` — Step 2, finding critique documents (may pause if 0 found or if confirming the list)
- `awaiting-critique-confirmation` — paused if Step 2 asked the user to confirm the critique list or supply paths
- `parsing-args` — Step 3, target score and max iterations
- `synthesizing-critiques` — Step 4, critique-synthesizer running
- `awaiting-loop-gate` — paused at Step 5 GATE (loop confirmation)
- `iteration-<k>-revising` — Step 6a, thesis-reviser running for iteration k
- `iteration-<k>-scoring` — Step 6c, revision-scorer running for iteration k
- `awaiting-regression-decision` — paused at Step 6e on REGRESSION verdict
- `writing-transcript` — Step 7, building the transcript
- `done` — final phase, written into `complete`, `stopped-early`, `stopped-on-regression`, or `failed`

**Gates:**
- `GATE 2a` (no critiques found) — fires in Step 2 if zero critique files were found, awaits paths / pasted text / cancel
- `GATE 2b` (confirm critique list) — fires in Step 2 if ≥1 critique file was found, awaits `proceed` / `add <path>` / `drop <path>` / `target=... max=...`
- `GATE 5` (loop confirmation) — fires after Step 4, awaits `go` / `stop` / `drop C3, C7` / `A1: ... A2: ...`
- `GATE 6E-<k>` (regression pause at iteration k) — fires when the scorer returns REGRESSION, awaits `a` (continue) / `b` (revert) / `c` (stop)

`Read` `progress/PROTOCOL.md` once at the start. The Ralph loop's iteration history (per-iteration overall + per-item table + verdict + revision file path) must be appended to STATE's `## Phase history` and to STATE's `## Notes` section so `/resume` knows what's been scored and where the latest revision lives.

## Core principles

1. **Never modify the original thesis.** Every revision is a new file. The first iteration reads the original; iterations N>1 read iteration N-1's output.
2. **Ralph loop terminates on score, not vibes.** The scorer decides DONE / CONTINUE / REGRESSION / HALT-MAX-ITERATIONS. The orchestrator does not override that verdict.
3. **One-shot agent invocations per phase.** `critique-synthesizer` runs exactly once at the start. `thesis-reviser` and `revision-scorer` alternate, one invocation each per iteration.
4. **Ask the user for critique paths only if you cannot find any.** Search common locations first. Do not ask if anything reasonable was found.
5. **All revision files land in `docs/`.** The original stays put. The transcript lands at `docs/revise-<date>-<slug>.md`.
6. **Every iteration writes a `.diff` sidecar and a top-of-file changelog header.** After each `docs/<base>-rev<k>.md` is written, the orchestrator also writes `docs/<base>-rev<k>.diff` — a unified diff against the prior revision (or the original on iteration 1) — computed mechanically (not by an agent) so it is ground-truth audit data the reviser cannot lie about. The reviser additionally embeds a compact `## Revision changelog (iteration k)` block right after the frontmatter of the revised thesis so the reader gets a summary at the top before scanning the body. Reader's mental model: changelog header = "what + why" summary; `.diff` = exact line-level changes.

## Pipeline shape

```
Step 1  resolve thesis path                       (one-shot)
Step 2  resolve critique documents                (one-shot — search, then ask only if 0 found)
Step 3  parse target score and max iterations     (from args, with defaults 8.0 and 5)
Step 4  critique-synthesizer                       (one-shot — normalized item list)
Step 5  show synthesized critique + ask to proceed (one chat gate)
Step 6  Ralph loop                                 (1..max_iter iterations)
          - thesis-reviser  (one invocation per iteration, prepends changelog header)
          - write rev<k>.md file
          - write rev<k>.diff sidecar (unified diff against prior revision)
          - revision-scorer (one invocation per iteration)
          - if DONE or HALT-MAX-ITERATIONS: exit loop
          - if CONTINUE or REGRESSION: next iteration uses scorer guidance
Step 7  write transcript + final summary           (one-shot)
```

Compute `<date>` as `YYYY-MM-DD`. Compute `<slug>` from the thesis's frontmatter `slug:` field if present, otherwise derive from the filename. Use the same `<date>-<slug>` everywhere.

**[PROGRESS]** Apply PROTOCOL §5a now — `Read` `progress/PROTOCOL.md`, then check `progress/<date>-<slug>/revise-STATE.md`. `topic:` is `$ARGUMENTS` verbatim. `target_file:` is the resolved thesis path (set after Step 1). If STATE already exists with active status, follow the recorded Resume recipe — typically that means re-loading the critique-synthesizer's output and any prior iteration history from STATE's `## Notes`, then jumping to the recorded phase. Do NOT re-invoke critique-synthesizer or any prior thesis-reviser/revision-scorer pass on resume.

---

## Step 1 — resolve the target thesis

### Parse `$ARGUMENTS`
The argument string may contain:
- A path (the thesis to revise).
- `target=<float>` — override default target score (8.0).
- `max=<int>` — override default max iterations (5).
- `critiques=<comma-separated paths>` — explicit critique paths, skipping the search.

Strip the recognized flags out of the argument string. Whatever remains is treated as the thesis path (or topic).

### If a thesis path is provided
Read it. If `Read` fails, tell the user the path didn't resolve and stop. Do not silently fall back.

### If no thesis path
Use `Glob` to find candidate thesis files in this preference order:
1. `docs/ideas-*-rev*.md` — already-in-progress revisions (resume the most recent rev rather than starting over from `ideas-*.md`).
2. `docs/ideas-*.md` — bilingual proposals from `/ideas`.
3. `docs/thesis-*.md`, `thesis.md`, `final.md` at the project root — externally-written completed theses.
4. `docs/*.md` files containing `# Discussion`, `# Results`, or `# Conclusion` headers (cap at 5, prefer most recently modified).

Pick the most recently modified candidate. If none exist, stop and tell the user: "No thesis files found. Pass an explicit path: `/revise docs/your-thesis.md`."

If you picked a `-rev<k>.md` file, tell the user in one sentence ("Resuming revision of `docs/ideas-...-rev3.md` — the most recent rev. To revise the original instead, run `/revise docs/ideas-...md`."). Do not auto-jump to the original unless the user asks.

Determine `THESIS_KIND` from the file:
- starts with `ideas-` (with or without `-rev<k>` suffix) → `ideas-proposal`
- starts with `thesis-` or contains a `# Discussion` / `# Results` / `# Conclusion` header → `completed-thesis`
- otherwise → `other`

Read the file's YAML frontmatter to extract its `slug:` field. If present, use it as `<date>-<slug>`. If absent, derive `<date>-<slug>` from today's date plus a filename-derived slug.

### Determine the revision base name
If the thesis is `docs/ideas-2026-05-04-foo.md`, the revision base is `ideas-2026-05-04-foo` and revisions will land at `docs/ideas-2026-05-04-foo-rev1.md`, `-rev2.md`, etc.

If the thesis is already a `-rev<k>.md` (e.g. `docs/ideas-2026-05-04-foo-rev3.md`), the revision base is `ideas-2026-05-04-foo` and the next iteration starts at `rev4.md`. Set the loop's starting iteration counter to `k + 1`.

---

## Step 2 — resolve the critique documents

### If `critiques=...` was passed in `$ARGUMENTS`
Split on commas. Read each path. If any path fails to `Read`, list the failed paths and stop — do not silently drop one.

### Otherwise, search the filesystem in this preference order

Search **only the project root** and the obvious subdirectories. Do not recurse beyond the listed paths.

1. `docs/defense-*.md` — `/defense` transcripts (most recent first).
2. `docs/grill-*.md` — `/grill-me` resolutions (most recent first).
3. Project root: `critique*.md`, `critiques/*.md`, `reviews/*.md`, `feedback/*.md`, `review-*.md`, `feedback-*.md`, `advisor-*.md`, `committee-*.md`.
4. `docs/critique*.md`, `docs/review*.md`, `docs/feedback*.md`.

Collect every hit. If the same item lives at two paths (e.g. `feedback.md` and `feedback-2.md`), include both.

### If 0 critique files were found
**[PROGRESS]** Apply PROTOCOL §5b NOW — update STATE `phase: awaiting-critique-confirmation`, `gate: GATE 2a`, `status: awaiting-user`, rewrite Resume recipe to: "Re-read `progress/<date>-<slug>/revise-INPUTS.md`. If a reply exists, parse it (paths / pasted text / cancel) per §Step 2 of `commands/revise.md` and resume Step 2. If no reply, re-print the GATE 2a message from §Step 2 of `commands/revise.md` verbatim and stop." Append pending Reply slot and "GATE 2a reached" event.

Ask the user, in this exact shape (English + Korean):

```
# No critique documents found / 비평 문서를 찾을 수 없습니다

I searched these locations and found nothing:
- `docs/defense-*.md`, `docs/grill-*.md`
- `critique*.md`, `critiques/*.md`, `reviews/*.md`, `feedback/*.md`, `review-*.md`, `feedback-*.md`, `advisor-*.md`, `committee-*.md` (in project root)
- `docs/critique*.md`, `docs/review*.md`, `docs/feedback*.md`

Where are the critique documents I should incorporate? Reply with one or more relative paths (comma-separated), or paste the critique text directly in chat and I'll save it to `docs/critique-<date>-<slug>.md` before continuing.

---

비평 문서를 찾을 수 없습니다. 비평/리뷰 문서가 어디에 있는지 알려주세요. 상대 경로(쉼표로 구분)로 답하거나, 비평 내용을 채팅에 직접 붙여넣으면 `docs/critique-<date>-<slug>.md`로 저장한 뒤 진행합니다.

---
_Progress saved → `progress/<date>-<slug>/revise-STATE.md`. Your reply (paths or pasted critique text) will be captured verbatim to `progress/<date>-<slug>/revise-INPUTS.md` before any agent runs. Run `/resume` later to pick up here._
_진행 상황 저장 완료. `/resume` 으로 이어 진행 가능합니다._
```

**Stop. Wait for the user's reply.**

**[PROGRESS]** On the next turn, apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`.

On the user's reply:
- If they gave paths → `Read` each; on failure list and stop.
- If they pasted text → `Write` it to `docs/critique-<date>-<slug>.md` and use that as the single critique source.
- If they reply something else (e.g. "never mind") → stop cleanly with no files written.

### If ≥1 critique file was found
**[PROGRESS]** Apply PROTOCOL §5b NOW — update STATE `phase: awaiting-critique-confirmation`, `gate: GATE 2b`, `status: awaiting-user`, rewrite Resume recipe to: "Re-read `progress/<date>-<slug>/revise-INPUTS.md` for the user's add/drop/target reply. Apply adjustments, then proceed to Step 3. If no reply yet, re-print the GATE 2b message from §Step 2 of `commands/revise.md` verbatim." Append pending Reply slot and "GATE 2b reached" event.

Tell the user, in one chat message, the list you'll use and confirm before proceeding:

```
# Revising `<THESIS_PATH>` with these critique sources

- `<path 1>` (<one-line: defense transcript / grill resolution / advisor feedback / etc., inferred from filename + first 5 lines>)
- `<path 2>` (...)
- ...

**Target overall score:** <TARGET_SCORE>/10.0
**Max iterations:** <MAX_ITERATIONS>

Reply `proceed` to start, `add <path>` to include another critique source, `drop <path>` to exclude one, or `target=<float> max=<int>` to adjust thresholds. Default `proceed` if you say nothing useful.

---

`<THESIS_PATH>`을(를) 위 비평 문서들로 수정합니다. 진행하려면 `proceed`, 자료를 추가/제외하려면 `add <경로>`/`drop <경로>`, 점수 기준 조정은 `target=<수> max=<정수>`로 답하세요.

---
_Progress saved → `progress/<date>-<slug>/revise-STATE.md`. Your reply will be captured verbatim to `progress/<date>-<slug>/revise-INPUTS.md`. Run `/resume` later to pick up here._
_진행 상황 저장 완료. `/resume` 으로 이어 진행 가능합니다._
```

**Stop. Wait for the user's reply.** Apply any adjustments. Move on when the user says `proceed` or equivalent.

**[PROGRESS]** On the next turn, apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`.

---

## Step 3 — parse target score and max iterations

Defaults:
- `TARGET_SCORE` = 8.0
- `MAX_ITERATIONS` = 5

Overrides come from `$ARGUMENTS` (`target=...`, `max=...`) or from the Step 2 confirmation reply. Clamp:
- `TARGET_SCORE` in [5.0, 10.0]. If the user passes ≤5.0, tell them the loop will terminate trivially and ask if they meant `target=8.0`.
- `MAX_ITERATIONS` in [1, 10]. If they pass >10, tell them and cap at 10.

---

## Step 4 — invoke critique-synthesizer

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: synthesizing-critiques`, append a "phase: synthesizing-critiques" event to JOURNAL.

Build the payload string in this exact shape:

```
THESIS_PATH: <relative path to the resolved file>
THESIS_KIND: <ideas-proposal | completed-thesis | other>
SLUG: <date>-<slug>

THESIS_CONTENTS:
<verbatim contents of the resolved thesis file>

CRITIQUE_DOCUMENTS:
=== CRITIQUE 1: <path or "(pasted by user)"> ===
<verbatim contents>

=== CRITIQUE 2: <path> ===
<verbatim contents>

...
```

Invoke the `critique-synthesizer` subagent with that payload. It returns a structured markdown blob with sources reviewed, headline issues, normalized critique items (C1..CN), considered-but-not-raising list, and open ambiguities.

Hold the full output in memory — `thesis-reviser` and `revision-scorer` will both reference the "Normalized critique items" section verbatim.

**[PROGRESS]** Persist the critique-synthesizer's full output into STATE's `## Notes` section as a fenced markdown block. The synthesizer runs exactly once, so `/resume` depends on STATE.Notes for the critique item list across all iterations.

---

## Step 5 — show synthesized critique and gate the loop

**[PROGRESS]** Apply PROTOCOL §5b NOW — update STATE `phase: awaiting-loop-gate`, `gate: GATE 5`, `status: awaiting-user`, rewrite Resume recipe to: "Re-read STATE.md's `## Notes` (synthesizer output) and `progress/<date>-<slug>/revise-INPUTS.md` for the user's go/stop/drop/A# reply. Apply per §Step 5 of `commands/revise.md`, then enter the Ralph loop at Step 6. If no reply yet, re-print the GATE 5 message from §Step 5 of `commands/revise.md` verbatim." Append pending Reply slot and "GATE 5 reached" event.

Print to chat:

```
# Critique synthesized / 비평 정리 완료

`critique-synthesizer` normalized <K> items from <N> critique source(s).

## Headline issues
<paste the synthesizer's "Headline issues" bullets verbatim — usually 3-5 lines>

## All critique items (one-line preview)
<for each C# item, one line: "C1 [CRITICAL/SHOULD-FIX/NICE-TO-HAVE] [CATEGORY] — <one-line statement>">

## Open ambiguities the reviser cannot resolve alone
<paste the synthesizer's "Open ambiguities" bullets verbatim, OR "None — proceeding cleanly.">

---

## Next: Ralph loop
- **Target:** overall ≥ <TARGET_SCORE>/10.0, every CRITICAL ≥ 7.0, no item regression below 4.0.
- **Max iterations:** <MAX_ITERATIONS>.
- **Per iteration:** thesis-reviser produces `docs/<base>-rev<k>.md`, then revision-scorer scores it.

Reply `go` to start the loop. Reply `stop` to abort cleanly with no revisions written. Reply with item numbers to drop (e.g. `drop C3, C7`) before starting.

If `<open ambiguities count> > 0`: also reply with one-line resolutions for each ambiguity (e.g. `A1: use the community-sample side; A2: keep the cross-sectional design`) — these get folded into the critique item list before the reviser sees them.

---

(같은 내용 한국어 한 줄 요약 — 라프 루프를 시작하려면 `go`, 중단하려면 `stop`, 항목 제외는 `drop C3, C7`, 모호한 항목 해결은 `A1: ...` 형식으로 답하세요.)

---
_Progress saved → `progress/<date>-<slug>/revise-STATE.md`. Your reply will be captured to `progress/<date>-<slug>/revise-INPUTS.md`. Run `/resume` later to start the loop._
_진행 상황 저장 완료. `/resume` 으로 라프 루프를 이어 시작할 수 있습니다._
```

**Stop. Wait for the user's reply.**

**[PROGRESS]** On the next turn, apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`.

On the user's reply:
- `go` → proceed to Step 6.
- `stop` → exit cleanly, no transcript written, no files modified.
- `drop C3, C7, ...` → mark those items as out-of-scope; they won't be passed to the reviser. Confirm in one sentence ("Dropping C3, C7. K' = <new count> items going into the loop.") and proceed.
- `A1: ..., A2: ...` → fold each resolution into the critique item list as a note (`User resolution: <text>`), so the reviser knows which branch to take. Confirm and proceed.

---

## Step 6 — the Ralph loop

Initialize:
- `iteration = starting_iteration` (1 by default, or `k+1` if resuming from `-rev<k>.md`).
- `prior_overall = "N/A"`.
- `prior_per_item = "N/A"`.
- `prior_scorer_guidance = "N/A"`.
- `latest_thesis_path = <original thesis path>`.
- `iteration_history = []` (list of `{iteration, overall, per_item, verdict, rev_path}`).

### Per-iteration sub-steps

For each iteration `k` (continuing until DONE or HALT-MAX-ITERATIONS):

#### 6a. Invoke thesis-reviser

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: iteration-<k>-revising`, append event to JOURNAL.

Build the payload string:

```
THESIS_PATH: <latest_thesis_path>
THESIS_KIND: <THESIS_KIND>
SLUG: <date>-<slug>
ITERATION: <k>
TARGET_SCORE: <TARGET_SCORE>

PRIOR_OVERALL_SCORE: <prior_overall>
PRIOR_PER_ITEM_SCORES:
<prior_per_item, one line per item: "C1 = 7.5", or "N/A">
SCORER_GUIDANCE_FOR_THIS_ITERATION:
<prior_scorer_guidance verbatim, or "N/A on iteration 1">

CRITIQUE_ITEMS:
<verbatim "Normalized critique items" section from critique-synthesizer, with any user ambiguity resolutions folded in and dropped items removed>

THESIS_CONTENTS:
<verbatim contents of latest_thesis_path>
```

Invoke the `thesis-reviser` subagent with that payload. It returns two clearly-separated sections: the full revised thesis, then a change log.

#### 6b. Write the revision file

Extract the revised thesis section. **Write it verbatim** to:

```
docs/<base>-rev<k>.md
```

The reviser preserves frontmatter. Sanity-check that the file has a frontmatter block (look for `^---` on line 1); if missing, prepend one with `revised_from: <original thesis path>`, `slug: <date>-<slug>`, `iteration: <k>`, `revised: <YYYY-MM-DD>`.

Sanity-check that the file has a `## Revision changelog (iteration <k>)` header right after the frontmatter — the reviser is told to emit one. If it's missing (reviser drift), do NOT inject one yourself; instead note it in the chat print below as "⚠ reviser omitted the embedded changelog header — see `docs/<base>-rev<k>.diff` and the change log section instead". The diff sidecar still gives the reader truthful change data.

Hold the change log in memory.

#### 6b.5. Write the diff sidecar

Determine the prior path:
- Iteration 1: `prior_path = <original thesis path>`.
- Iteration k > 1 on the CONTINUE path: `prior_path = docs/<base>-rev<k-1>.md`.
- Iteration k > 1 immediately after a `b` (revert) at the previous GATE 6E: `prior_path = latest_thesis_path` (which the revert reset to `docs/<base>-rev<k-2>.md` or the original).

Set `new_path = docs/<base>-rev<k>.md` and `diff_path = docs/<base>-rev<k>.diff`.

Invoke `Bash` to write the unified diff:

```bash
git diff --no-index --no-color "<prior_path>" "<new_path>" > "<diff_path>" ; exit 0
```

`git diff --no-index` exits 0 (identical) or 1 (differs) — both are success for our purpose. The trailing `; exit 0` swallows the differ-exit code so the Bash invocation looks clean. Git is present in this repo (it's a git repo), so this is the default path. If `git` is unexpectedly unavailable, fall back to Python's `difflib`:

```bash
python -c "import sys,difflib;a=open(sys.argv[1],encoding='utf-8').read().splitlines(keepends=True);b=open(sys.argv[2],encoding='utf-8').read().splitlines(keepends=True);sys.stdout.write(''.join(difflib.unified_diff(a,b,fromfile=sys.argv[1],tofile=sys.argv[2])))" "<prior_path>" "<new_path>" > "<diff_path>"
```

After writing, `Read` the first 5 lines of `<diff_path>`:
- If the file is empty (0 bytes), the two thesis files are byte-identical — the reviser produced no actual edits this iteration. This is a soft warning, not a failure. Surface it in the chat print below ("⚠ rev<k> is byte-identical to <prior>; the reviser made no edits this pass").
- Otherwise the file should start with `diff --git` (git output) or `--- <prior_path>` (Python output). If it starts with neither, log the actual first line in chat and continue — the scorer can still run.

Print to chat:

```
## Iteration <k>/<MAX_ITERATIONS> — reviser pass complete

Wrote `docs/<base>-rev<k>.md` and `docs/<base>-rev<k>.diff` (unified diff vs. `<prior_path>`).

**Reviser change summary:** <paste the change log's "Summary" sentence verbatim>
**Embedded changelog header:** see `## Revision changelog (iteration <k>)` at the top of `docs/<base>-rev<k>.md`.
**Line-level changes:** open `docs/<base>-rev<k>.diff` in VS Code (or any unified-diff viewer) to see exactly what moved.
<if byte-identical: "⚠ rev<k> is byte-identical to <prior_path> — the reviser made no edits this iteration. The scorer will likely return REGRESSION or HALT.">
<if changelog header missing: "⚠ reviser omitted the embedded `## Revision changelog` header — diff sidecar still reflects the true changes.">

Scoring …
```

#### 6c. Invoke revision-scorer

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: iteration-<k>-scoring`, append the freshly written `docs/<base>-rev<k>.md` to `artifacts:` (role `revision`, status `draft`), append event to JOURNAL.

Build the payload string:

```
THESIS_PATH: docs/<base>-rev<k>.md
THESIS_KIND: <THESIS_KIND>
SLUG: <date>-<slug>
ITERATION: <k>
TARGET_SCORE: <TARGET_SCORE>
MAX_ITERATIONS: <MAX_ITERATIONS>

ORIGINAL_THESIS_PATH: <original thesis path>
ORIGINAL_THESIS_CONTENTS:
<verbatim contents of the original thesis>

REVISED_THESIS_CONTENTS:
<verbatim contents of docs/<base>-rev<k>.md>

REVISER_CHANGE_LOG:
<verbatim Change log section from thesis-reviser this iteration>

CRITIQUE_ITEMS:
<verbatim "Normalized critique items" section, same as the reviser saw>

PRIOR_OVERALL_SCORE: <prior_overall>
PRIOR_PER_ITEM_SCORES:
<prior_per_item, or "N/A">
```

Invoke the `revision-scorer` subagent. It returns a verdict (DONE / CONTINUE / REGRESSION / HALT-MAX-ITERATIONS), overall score, per-item table, item-by-item audit, headline strengths, critical remaining gaps, regression check, and (if continuing) guidance for the next iteration.

#### 6d. Print iteration summary

Print to chat (terse):

```
## Iteration <k> score: <X.X>/10.0 — **<VERDICT>**

| Severity | At target | Below target | Regressed |
|---|---|---|---|
| CRITICAL | <a/b> | <list of C#s below 7.0> | <list of C#s that dropped ≥1.0> |
| SHOULD-FIX | <a/b> | <list of C#s below TARGET_SCORE> | <list> |
| NICE-TO-HAVE | <a/b> | <list> | <list> |

<one-sentence framing from the scorer's verdict line>
```

Record into `iteration_history`:
- iteration = k
- overall = <X.X>
- per_item = <full per-item table>
- verdict = <DONE | CONTINUE | REGRESSION | HALT-MAX-ITERATIONS>
- rev_path = `docs/<base>-rev<k>.md`
- diff_path = `docs/<base>-rev<k>.diff`
- diff_prior_path = `<prior_path used at Step 6b.5>`
- scorer_full_output = <verbatim>

**[PROGRESS]** Append a `## Iteration k summary` block to STATE.md's `## Notes` section containing: iteration number, overall score, verdict, rev_path, and the full per-item table. This is what makes the loop resumable — the next agent invocation reads STATE.Notes to know which iterations are done and what the prior scorer guidance was. Also append a row to STATE's `## Phase history` for the iteration.

#### 6e. Loop control

- If verdict is `DONE`: break out of the loop and proceed to Step 7. Mark `final_rev_path = docs/<base>-rev<k>.md`.
- If verdict is `HALT-MAX-ITERATIONS`: break out of the loop and proceed to Step 7. Mark `final_rev_path = docs/<base>-rev<k>.md` and set `status = halt-max-iterations` (the transcript surfaces unfinished items).
- If verdict is `CONTINUE`:
  - Update `prior_overall = <X.X>`, `prior_per_item = <per-item table>`, `prior_scorer_guidance = <Guidance for iteration k+1 section>`.
  - Update `latest_thesis_path = docs/<base>-rev<k>.md`.
  - Increment `k`. Continue.
- If verdict is `REGRESSION`:
  - **Pause and tell the user.** Apply PROTOCOL §5b NOW — update STATE `phase: awaiting-regression-decision`, `gate: GATE 6E-<k>`, `status: awaiting-user`, rewrite Resume recipe to: "Re-read STATE's `## Notes` (iteration history) and `progress/<date>-<slug>/revise-INPUTS.md` for the user's a/b/c reply. Apply the regression branch from §Step 6e of `commands/revise.md` and continue the loop or jump to Step 7. If no reply yet, re-print the regression message from §Step 6e of `commands/revise.md` verbatim, naming iteration <k> and the regressed items." Append pending Reply slot and "GATE 6E-<k> reached" event. Print to chat:

```
## Regression detected at iteration <k>

The reviser made some items worse than iteration <k-1>:
- <list of regressed items with prior and current scores>

I can:
(a) **continue** — let the reviser try again with scorer guidance flagging the regression
(b) **revert** — drop `docs/<base>-rev<k>.md`, fall back to `docs/<base>-rev<k-1>.md` as the latest, and try again from there
(c) **stop** — exit the loop here; transcript will mark `status: stopped-on-regression`

Reply `a` / `b` / `c`.

---
_Progress saved → `progress/<date>-<slug>/revise-STATE.md`. Your `a`/`b`/`c` reply will be captured to `progress/<date>-<slug>/revise-INPUTS.md` before any rollback happens. Run `/resume` later if you need to think about it — iteration history is preserved._
_진행 상황 저장 완료. `/resume` 으로 이어 진행 가능합니다._
```

  **Stop. Wait for the user's reply.**

  **[PROGRESS]** On the next turn, apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`.

  Apply their choice:
  - `a` → continue, treating regression like CONTINUE (do not delete `rev<k>.md`; the next reviser pass starts from it with the regression-flagged guidance).
  - `b` → delete `docs/<base>-rev<k>.md` AND `docs/<base>-rev<k>.diff`, set `latest_thesis_path` back to `docs/<base>-rev<k-1>.md` (or the original if k=1), but keep `iteration_history[k]` for the transcript with a `reverted: true` flag (record the deleted `rev_path` and `diff_path` so the transcript can name what was rolled back). Decrement `k` by 1 so the next reviser pass writes to `rev<k>.md` again with new guidance. Do not increment beyond MAX_ITERATIONS.
  - `c` → break out and proceed to Step 7 with `status = stopped-on-regression`. `final_rev_path = docs/<base>-rev<k-1>.md` (the last good revision) if k>1, else the original.

#### 6f. User interrupt

At any point between iterations, if the user types `stop` (e.g. in a chat reply during a regression pause), break out of the loop and proceed to Step 7 with `status = stopped-by-user`. `final_rev_path = docs/<base>-rev<k>.md` (the most recently written file).

---

## Step 7 — write the transcript and final summary

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: writing-transcript`, append event to JOURNAL.

### Compute final stats

- `final_overall = iteration_history[-1].overall` (post any revert/stop)
- `final_verdict = iteration_history[-1].verdict`
- `iterations_run = len(iteration_history)`
- `final_rev_path = <as set in Step 6e/6f>`

### Build the transcript and write to:

```
docs/revise-<date>-<slug>.md
```

Prepend YAML frontmatter:

```yaml
---
thesis_original: <original thesis path>
thesis_kind: <THESIS_KIND>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
target_score: <TARGET_SCORE>
max_iterations: <MAX_ITERATIONS>
iterations_run: <int>
final_revision: <final_rev_path>
final_overall_score: <float>
final_verdict: <DONE | HALT-MAX-ITERATIONS | stopped-on-regression | stopped-by-user>
critique_sources:
  - <path 1>
  - <path 2>
  - ...
critique_items_total: <int>
critique_items_dropped_by_user: <int>
---
```

Body shape:

```markdown
# Revision transcript — <date>-<slug>
**Thesis revised:** `<original thesis path>` (<THESIS_KIND>)
**Final revision:** `<final_rev_path>`
**Final score:** <X.X>/10.0 (target: <TARGET_SCORE>) — **<VERDICT>**
**Iterations:** <int> of <MAX_ITERATIONS>

## Critique sources
<one bullet per path>
- `<path>` (<one-line: defense transcript / grill resolution / advisor feedback / etc.>)
- ...

## Normalized critique items
<paste the synthesizer's "Normalized critique items" section verbatim, including any user resolutions folded in and a `[DROPPED BY USER]` tag on items the user dropped at Step 5>

## Open ambiguities and how they were resolved
<one bullet per ambiguity from the synthesizer, with the user's Step-5 resolution (if any) appended in italic>

## Per-iteration history

### Iteration 1 — overall <X.X>/10.0 — verdict <…>
**Revised file:** `docs/<base>-rev1.md`
**Diff sidecar:** `docs/<base>-rev1.diff` (vs. `<diff_prior_path>`)
**Reviser summary:**
> <change-log summary sentence verbatim>

**Embedded changelog header (Added / Removed / Changed):**
<paste the embedded `## Revision changelog (iteration 1)` block from `docs/<base>-rev1.md` verbatim — the reader gets the at-a-glance change summary here without having to open the rev file>

**Per-item scores:**
| Item | Severity | Category | Score | Disposition |
|---|---|---|---|---|
| C1 | ... | ... | ... | ... |

**Scorer audit highlights:** 1-2 sentences from the scorer's verdict framing line.
**Scorer guidance for next iteration:** if applicable, 2-4 bullet points naming the items targeted next.

### Iteration 2 — ...
(repeat for every iteration in iteration_history, in order; mark reverted iterations with a `**REVERTED**` flag and explicitly note "Revision file and diff sidecar were deleted on revert.")

## Final per-item score sheet
The scorer's last per-item table, in full.

| Item | Severity | Category | Final Score | Initial Score | Delta | Done-when satisfied? |
|---|---|---|---|---|---|---|

## Items still below target (if any)
<for each remaining item, one entry naming the C#, what specifically is missing, and what a future revision pass should do>

## Headline preserved strengths
<from final scorer's "Headline strengths" — items the user should preserve in any further revision>

## Recommended next steps for the candidate
- If `final_verdict == DONE`: "Run `/defense <final_rev_path>` to verify the revised thesis defends cleanly."
- If `final_verdict == HALT-MAX-ITERATIONS`: "The loop ran out of iterations with <N> items still below target. Either run `/revise <final_rev_path>` again with a higher `max=` cap, or address the remaining items manually before defending."
- If `final_verdict == stopped-on-regression`: "Regression at iteration <k> was not resolved. Inspect `docs/<base>-rev<k-1>.md` (the last good revision) and `docs/<base>-rev<k>.md` (the regressed one) to understand what went wrong, then re-run."
- If `final_verdict == stopped-by-user`: "Run `/revise <final_rev_path>` to continue from the current state."

## Files written this run
- <list of every revision file written, in order, each paired with its `.diff` sidecar — e.g. `docs/<base>-rev1.md` + `docs/<base>-rev1.diff`, `docs/<base>-rev2.md` + `docs/<base>-rev2.diff`, ...>
- <plus this transcript: `docs/revise-<date>-<slug>.md`>
- <if any iterations were reverted: a one-line note "Reverted: docs/<base>-rev<k>.md and docs/<base>-rev<k>.diff (deleted)">
```

### Final user message

**[PROGRESS]** Apply PROTOCOL §5e NOW — update STATE `status:` to `complete` (DONE), `stopped-early` (HALT-MAX-ITERATIONS or user `stop`), `stopped-on-regression`, or `failed` (matching the `final_verdict`). Set `phase: done`. Add `docs/revise-<date>-<slug>.md` and `<final_rev_path>` to `artifacts:` (roles `transcript` and `revision`, status `final`). Mark prior iteration revision files as `status: final` too (they are durable artifacts even if not the final-final). Rewrite Resume recipe to "Run complete — final revision: `<final_rev_path>`. No further action.", append a "COMPLETE" event to JOURNAL with the verdict and iteration count, move thread to Recently completed.

Print, in both languages:

```
# Revision complete / 수정 완료

**Final revision:** `<final_rev_path>`
**Final score:** <X.X>/10.0 — **<VERDICT>**
**Iterations:** <int> of <MAX_ITERATIONS>

<one or two sentences on the highest-leverage items addressed and any remaining gaps>

Transcript at:
`docs/revise-<date>-<slug>.md`

---

# 수정 완료 (한국어)

**최종 수정본:** `<final_rev_path>`
**최종 점수:** <X.X>/10.0 — **<VERDICT>**
**반복 횟수:** <int> / <MAX_ITERATIONS>

전체 기록: `docs/revise-<date>-<slug>.md`
```

Then a numbered next-step list, last option always "Other":
1. Run `/defense <final_rev_path>` to verify the revised thesis defends cleanly
2. Run `/grill-me <final_rev_path>` to surface any new gaps the revision introduced
3. Re-run `/revise <final_rev_path>` (after collecting new critique) to continue tightening
4. Other

---

## Rules

- **Original thesis is read-only.** Never `Write` to the original path. Every iteration writes a new `-rev<k>.md`.
- **Every revision iteration writes a `.diff` sidecar.** `docs/<base>-rev<k>.diff` is a unified diff against the prior revision (or the original on iteration 1), computed mechanically by `git diff --no-index` — not by an agent — so it is ground-truth audit data the reviser cannot lie about. The reader opens `.diff` files in VS Code (or any unified-diff viewer) to see exactly which lines moved between iterations. Sidecars are deleted only when the user picks `b` (revert) at a regression gate, in lockstep with the rev file they describe.
- **Every revision file embeds a `## Revision changelog (iteration k)` header.** The header sits right after the frontmatter and lists Added / Removed / Changed groupings with one-line "what + why" rationales, each optionally tagged with the C# it addresses. Reader-first: the user can scan the header before reading the body. The header is emitted by `thesis-reviser`. On iteration k > 1 the reviser STRIPS the prior iteration's header before emitting its own — each rev shows only its own iteration's changelog, never a stack. Cumulative iteration-by-iteration history lives in the transcript (Step 7) and across the `.diff` files.
- **One agent invocation per phase.** `critique-synthesizer` runs once. Each iteration runs `thesis-reviser` once and `revision-scorer` once. No back-and-forth within an iteration.
- **The scorer's verdict is authoritative.** The orchestrator does not override DONE / HALT-MAX-ITERATIONS / CONTINUE / REGRESSION. Only the user can override (via the regression pause).
- **The reviser's output goes verbatim to disk.** Do not edit, summarize, or "polish" the revised thesis content before writing. If the reviser emitted a placeholder like `[CITATION NEEDED: ...]`, that placeholder lands in the file.
- **Bilingual structure is preserved.** If the thesis is KO/EN, every revision is KO/EN. If the reviser left a `<!-- TRANSLATE: ... -->` marker, surface that count in the per-iteration summary.
- **No silent file deletion.** The only time a revision file is deleted is when the user picks `b` (revert) at a regression pause. Even then, the transcript records that iteration with a `reverted: true` flag.
- **Pause on regression — never auto-continue past one.** A regression often signals the reviser is over-fitting; the user should decide.
- **Stop is always honored.** `stop` at any chat gate produces a clean transcript with the appropriate `status:` and `final_verdict:`.
- **Narration between tool calls stays to one short sentence** ("Synthesizer returned <K> items; gating before the loop." / "Iteration 2 scored 7.4; scorer says CONTINUE; running iteration 3." / "Scorer says DONE at 8.6; writing transcript.").
- **Bilingual final message.** English on top, Korean below — same pattern as the other commands in this plugin.
- **Progress tracking is mandatory at every transition.** Apply PROTOCOL §5a on entry, §5b before each GATE print (2a, 2b, 5, 6E-<k>), §5c on each user reply, §5d on each non-gate phase advance (synthesizing, revising, scoring, writing-transcript), §5e on completion, §5f on stop/failure. The `_Progress saved → ..._` footer is part of every gate print. STATE's `## Notes` must hold the critique-synthesizer's full output (referenced across all iterations) AND a per-iteration summary block (overall, verdict, rev_path, per-item table) so `/resume` can pick up mid-loop without re-running prior iterations.
- **Resuming mid-Ralph-loop:** `/resume` reads STATE.Notes for iteration history, sets `iteration = k+1` where k is the last completed iteration, sets `latest_thesis_path` to the rev_path of that iteration, and re-invokes thesis-reviser for iteration k+1 with the scorer guidance recorded for k. The synthesizer is never re-invoked.
- If `Write` fails because the user's CWD is read-only, stop and report — do not silently relocate.
