---
description: Generate novel psychology thesis ideas in Korean and English via a six-agent pipeline. Each proposal includes a real-world observable phenomenon, a concrete problem situation justifying the research, and ≥2 distinct psychological theories grounding the hypothesis. Two human gates (planning + mid-pipeline checkpoint), final report under docs/, per-source reference library under references/.
argument-hint: <topic or research interest, e.g. "adolescent social media and identity formation">
allowed-tools: Task, WebSearch, WebFetch, Write, Read
---

You are orchestrating a six-agent pipeline that produces novel, unexplored psychology PhD thesis ideas for a doctor of psychology, in both Korean and English. The user's topic is:

**$ARGUMENTS**

If `$ARGUMENTS` is empty or extremely vague, ask the user one clarifying question (their subfield: clinical, cognitive, developmental, social, neuropsychology, etc.) and stop. Otherwise proceed.

## Progress tracking

This command follows `progress/PROTOCOL.md`. STATE file: `progress/<date>-<slug>/ideas-STATE.md`.

**Phases:**
- `starting` — before Step 1
- `planning` — Step 1, planner subagent running
- `awaiting-planning-approval` — paused at GATE 1
- `gap-finding` — Step 2, gap-finder running
- `references-gapfinder` — Step 3, reference-keeper snapshot of gap-finder sources
- `awaiting-checkpoint` — paused at GATE 2
- `criticizing` — Step 4, critic running
- `references-critic` — Step 5, reference-keeper snapshot of critic sources
- `synthesizing` — Step 6, synthesizer running
- `translating` — Step 7, translator running
- `done` — final phase, written into `complete` status (or `stopped-early` if user said `stop` at GATE 2)

**Gates:**
- `GATE 1` (planning approval) — fires after phase `planning`, awaits answers / `proceed with defaults` / `revise: ...`
- `GATE 2` (mid-pipeline checkpoint) — fires after phase `references-gapfinder`, awaits `continue` / `adjust: ...` / `stop`

`Read` `progress/PROTOCOL.md` once at the start, apply §5a (entry) immediately, then §5b before each gate, §5c on each user reply, §5d on each non-gate phase advance, §5e at completion, §5f on stop/failure.

## Folder layout

This pipeline writes into the user's current working directory (the project root):

```
docs/
  plan-<YYYY-MM-DD>-<slug>.md        # planning artifact, written before research
  ideas-<YYYY-MM-DD>-<slug>.md       # final bilingual report
references/
  <YYYY-MM-DD>-<slug>/
    INDEX.md
    _null-results.md
    01-...md
    02-...md
    ...
```

Compute the slug at the start: lowercase, hyphenated, ASCII, derived from the topic (e.g. `adolescent-social-media`). Compute the date in `YYYY-MM-DD`. Use the same `<date>-<slug>` everywhere.

Use `Read` to check whether `docs/` and `references/<date>-<slug>/` exist. If they don't, the `Write` tool will create them implicitly when you write the first file inside.

**[PROGRESS]** Apply PROTOCOL §5a now — `Read` `progress/PROTOCOL.md`, then check `progress/<date>-<slug>/ideas-STATE.md`. `topic:` is `$ARGUMENTS` verbatim. `target_file:` is `""`. If STATE already exists with `status: awaiting-user` or `in-progress`, jump to the recorded phase per the Resume recipe rather than restarting from Step 1.

## Pipeline overview

The pipeline has **two pause gates** for the user. You will run a portion of the pipeline, stop, and wait for the user's chat reply before continuing.

```
Step 1  planner            ──►  GATE 1: planning approval (user reply required)
Step 2  gap-finder
Step 3  reference-keeper   (snapshots gap-finder sources)
                            ──►  GATE 2: mid-pipeline checkpoint (user reply required)
Step 4  critic
Step 5  reference-keeper   (snapshots critic sources)
Step 6  synthesizer
Step 7  translator         ──►  final bilingual report under docs/
```

You **must** stop and wait at each gate. Do not proceed past a gate on the same turn.

---

## Step 1 — planner

Invoke the `planner` subagent with the topic and instruct it to:
- Interpret the topic, identify what's already specified, and surface 3-5 sharp clarifying decision branches the user must resolve before research starts.
- Return a plan stub with the question set and the intended pipeline.

Take the planner's output and write it to `docs/plan-<date>-<slug>.md`. Add a short YAML frontmatter:

```yaml
---
topic: <verbatim user topic>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
status: awaiting-user-answers
---
```

## GATE 1 — planning approval

**[PROGRESS]** Apply PROTOCOL §5b NOW — update STATE: `phase: awaiting-planning-approval`, `gate: GATE 1`, `status: awaiting-user`, add `docs/plan-<date>-<slug>.md` to `artifacts:` (role `plan`, status `draft`), rewrite `## Resume recipe` to: "Re-read `docs/plan-<date>-<slug>.md` and `progress/<date>-<slug>/ideas-INPUTS.md`. If a Reply #1 exists in INPUTS, treat it as the planner answers — apply Step 1's reply-handling logic (append `## User answers` section to the plan, set frontmatter `status: approved` / `approved-defaults` / re-run planner on `revise:`). If no Reply #1, re-print the GATE 1 message from §GATE 1 of `commands/ideas.md` verbatim and stop." Append a pending Reply #1 slot to INPUTS.md and a "GATE 1 reached" event to JOURNAL.

Print to the user, in this exact shape (English on top, Korean below):

```
# Planning gate / 계획 단계 확인

I drafted a research plan at:
`docs/plan-<date>-<slug>.md`

Before I run the gap-finder, please answer the planner's questions inline (Q1: a, Q2: c, Q3: "your own option", ...) so I can scope the search correctly.

If you want me to make all the calls myself, reply: **proceed with defaults**.
If you want to revise the plan first, reply: **revise: <your notes>**.

---

본 연구의 계획안을 다음 경로에 저장했습니다:
`docs/plan-<date>-<slug>.md`

문헌 갭 분석을 시작하기 전에, 위 계획안의 질문에 짧게 답해 주세요 (예: Q1: a, Q2: c).
모델이 알아서 결정해도 좋다면 **proceed with defaults** 라고만 답해 주세요.
계획을 수정하고 싶다면 **revise: <메모>** 형식으로 답해 주세요.

---
_Progress saved → `progress/<date>-<slug>/ideas-STATE.md`. Your reply will be captured verbatim to `progress/<date>-<slug>/ideas-INPUTS.md` before any agent acts on it. Run `/resume` later to pick up here, or `/resume list` to see all active threads._
_진행 상황 저장 완료. 답변은 자동 기록되며 `/resume` 으로 이어 진행할 수 있습니다._
```

**Stop here.** Do not invoke any further tools. Wait for the user's reply on the next turn.

**[PROGRESS]** On the next turn (user reply arrives), apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md as Reply #1, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`. Then act on the reply per the branches below.

When the user replies (next turn):
- If they answered the questions, append a `## User answers` section to `docs/plan-<date>-<slug>.md` recording their answers verbatim, then update frontmatter `status: approved` and continue to Step 2.
- If they said `proceed with defaults`, append a `## User answers` section saying "User delegated all decisions to the model. Defaults applied." and list which default you took for each open branch (be concrete). Update `status: approved-defaults` and continue.
- If they said `revise: ...`, re-invoke the `planner` subagent with the revision notes, regenerate `docs/plan-<date>-<slug>.md`, and re-issue GATE 1. Do not proceed.

---

## Step 2 — gap-finder

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: gap-finding`, append a "phase: gap-finding" event to JOURNAL.

Invoke the `gap-finder` subagent. Pass:
- The original topic.
- The approved plan from `docs/plan-<date>-<slug>.md` (especially the `User answers` section — it scopes the search).

Instruct it to:
- Map the current research landscape on the **scoped** topic.
- Use WebSearch (Scholar, PubMed, PsycNET, PsyArXiv) to find what HAS been published in the last 3-5 years.
- Identify 5-8 unexplored gaps with rationale and evidence of absence.
- Emit the gap list **and** a `SOURCES` + `NULL_RESULTS` manifest at the end (the agent's spec defines the format).

Save the gap-finder's full output to a scratch you can pass to the next agent.

## Step 3 — reference-keeper (gap-finder snapshot)

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: references-gapfinder`, append a "phase: references-gapfinder" event to JOURNAL.

Invoke the `reference-keeper` subagent. Pass it:
- `SLUG: <date>-<slug>`
- `SOURCE_AGENT: gap-finder`
- The `SOURCES:` and `NULL_RESULTS:` blocks extracted from the gap-finder's output, verbatim.

It will write per-source files to `references/<date>-<slug>/`, create `INDEX.md`, and append to `_null-results.md`. It returns a short snapshot summary **plus a `CITATION_MAP:` block** — capture both for the checkpoint message and for downstream agents. Save the CITATION_MAP to a scratch you can pass to the critic and synthesizer in later steps.

## GATE 2 — mid-pipeline checkpoint

**[PROGRESS]** Apply PROTOCOL §5b NOW — update STATE: `phase: awaiting-checkpoint`, `gate: GATE 2`, `status: awaiting-user`, add `references/<date>-<slug>/INDEX.md` to `artifacts:` (role `references_index`, status `draft`), append the gap-finder's full output to STATE's `## Notes` section so the resumed agent has the candidate-gap list without re-running gap-finder, rewrite `## Resume recipe` to: "Re-read STATE.md's `## Notes` (contains gap-finder output and CITATION_MAP), `references/<date>-<slug>/INDEX.md`, and `progress/<date>-<slug>/ideas-INPUTS.md`. If Reply #2 exists: act on `continue` → Step 4 (critic), `adjust: ...` → re-invoke gap-finder with the adjustment then re-snapshot then re-issue GATE 2, `stop` → write minimal `docs/ideas-<date>-<slug>.md` per the Step's stop branch then complete. If no Reply #2, re-print the GATE 2 message from §GATE 2 of `commands/ideas.md` verbatim (include the candidate-gap list from `## Notes`) and stop." Append a pending Reply #2 slot to INPUTS.md and a "GATE 2 reached" event to JOURNAL.

Print to the user, in this exact shape:

```
# Mid-pipeline checkpoint / 중간 점검

The gap-finder returned **N candidate gaps**. Reference snapshots are stored under:
`references/<date>-<slug>/`

## Candidate gaps (one-line each)
1. **<Gap 1 label>** — <one-line description>
2. **<Gap 2 label>** — <one-line description>
...

## Plan adherence
- Scope drift vs. `docs/plan-<date>-<slug>.md`: <none | minor: ... | notable: ...>
- Open questions the gap-finder could not resolve: <list or "none">

Choose how to proceed:
- **continue** — run critic → synthesizer → translator and produce the final bilingual report.
- **adjust: <notes>** — re-run the gap-finder with your steering (e.g. "drop gap 4, more focus on Korean adolescent samples").
- **stop** — keep the plan and references, do not produce a final report.

---

## 중간 점검 (한국어)

문헌 갭 분석 결과 **N개의 후보 갭**을 도출했습니다. 참고문헌 스냅샷은 다음 경로에 저장되었습니다:
`references/<date>-<slug>/`

위 후보 갭을 검토하신 후 다음 중 하나로 답해 주세요:
- **continue** — 비평가 → 종합 → 번역 단계까지 진행하여 최종 한영 보고서를 생성합니다.
- **adjust: <메모>** — 갭 분석을 다시 실행합니다 (예: "갭 4 제외, 한국 청소년 표본 중심으로").
- **stop** — 현재까지의 계획과 참고문헌만 남기고 종료합니다.

---
_Progress saved → `progress/<date>-<slug>/ideas-STATE.md`. Your reply will be captured verbatim to `progress/<date>-<slug>/ideas-INPUTS.md` before any agent acts on it. Run `/resume` later to pick up here._
_진행 상황 저장 완료. 답변은 자동 기록되며 `/resume` 으로 이어 진행할 수 있습니다._
```

**Stop here.** Wait for the user's reply on the next turn.

**[PROGRESS]** On the next turn (user reply arrives), apply PROTOCOL §5c FIRST — append the verbatim reply to INPUTS.md as Reply #2, bump `inputs_count`, set STATE `status: in-progress`, `gate: none`. Then act on the reply per the branches below.

When the user replies:
- `continue` → proceed to Step 4.
- `adjust: ...` → re-invoke `gap-finder` with the adjustment, then re-snapshot via `reference-keeper`, then re-issue GATE 2.
- `stop` → write a brief `docs/ideas-<date>-<slug>.md` containing the plan + candidate gaps + reference index (no critic / synthesizer / translator output) and inform the user the run was halted at their request. Then end.

---

## Step 4 — critic

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: criticizing`, append a "phase: criticizing" event to JOURNAL.

Invoke the `critic` subagent with the gap-finder's full output **plus the CITATION_MAP block** from Step 3 (so the critic knows which `cite_key`s are already taken and can reuse them when citing the same paper). Instruct it to:
- Run 2-3 targeted novelty re-check searches per gap.
- Prune gaps already covered, then surface ethics/recruitment/measurement/theory/confound risks for survivors.
- Use `[display](#cite:cite_key)` inline whenever its prose references a source — reusing existing keys from the gap-finder map when citing the same paper, minting new keys for newly-found sources.
- Return per-gap verdicts plus a final `Surviving gaps` list AND a `SOURCES` / `NULL_RESULTS` manifest.

If the critic prunes everything, loop back to `gap-finder` once with the critic's reasoning attached. If the second run also yields nothing, write the final report honestly stating no novel angles surfaced and suggest the user narrow or broaden the topic.

## Step 5 — reference-keeper (critic snapshot)

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: references-critic`, append a "phase: references-critic" event to JOURNAL.

Invoke `reference-keeper` again with:
- `SLUG: <date>-<slug>`
- `SOURCE_AGENT: critic`
- The critic's `SOURCES:` and `NULL_RESULTS:` blocks.

It will append to the existing `INDEX.md` and `_null-results.md` (it knows not to clobber). Its return value contains an updated **CITATION_MAP** block covering **both** the gap-finder and critic stages — capture that complete map for Step 6.

## Step 6 — synthesizer

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: synthesizing`, append a "phase: synthesizing" event to JOURNAL.

Invoke the `synthesizer` subagent with:
- The critic's surviving-gaps list, including the critic's per-gap **observable phenomenon**, **problem situation**, and **theoretical grounding (≥2 theories)** notes (with their `[display](#cite:cite_key)` placeholders intact).
- The complete **CITATION_MAP** block from Step 5 (covers gap-finder + critic sources).
- `SLUG: <date>-<slug>`.

The synthesizer will produce one **10-field** English proposal per surviving gap, where fields 2 (observable phenomenon), 3 (problem situation), and 6 (≥2 psychological theories) are mandatory. It will resolve every `#cite:` placeholder into a real markdown link of the form `[display](../references/<slug>/NN-...md)` and add new author-year citations the same way for any source it refers to from the map.

If the synthesizer returns one or more `## Proposal NOT READY: <gap label>` blocks (because a second theory could not be honestly applied, or the phenomenon/problem situation was too thin), pass those through to the translator as-is — do not silently drop them. The final report should show the user which gaps were structurally rejected and why, so they can decide whether to refine and re-run.

## Step 7 — translator

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: translating`, append a "phase: translating" event to JOURNAL.

Invoke the `translator` subagent with the synthesizer's English proposals. It will produce the full bilingual KO/EN report. The translator preserves every `[Smith (2023)](../references/<slug>/NN-....md)` link byte-for-byte in the Korean version — do not strip or rewrite them.

**Before writing the file**, sanity-check the translator's output: scan for any leftover `#cite:` placeholders. If any remain, look up the cite_key in the CITATION_MAP and rewrite `[display](#cite:cite_key)` → `[display](../references/<slug>/NN-....md)` directly in the text before writing. This is a backstop — the synthesizer should have resolved all of them.

Take the translator's output and write it to `docs/ideas-<date>-<slug>.md`. Prepend YAML frontmatter:

```yaml
---
topic: <verbatim user topic>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
plan: docs/plan-<date>-<slug>.md
references: references/<date>-<slug>/INDEX.md
proposals: <N>
---
```

Append a final `## References` section that lists every file under `references/<date>-<slug>/` (read the directory or the INDEX.md and link them). The proposal prose already hyperlinks each citation inline to its per-source file — this section is the **complete index** for readers who want to browse every cited paper, including ones that informed risk verdicts but don't appear in the final proposal text. Format:

```markdown
## References

Every author-year citation in the proposals above links inline to the corresponding source file under `references/<date>-<slug>/`. Full index of all sources gathered during this run:

- [INDEX.md](../references/<date>-<slug>/INDEX.md) — sortable table of every source
- [_null-results.md](../references/<date>-<slug>/_null-results.md) — queries that returned no hits (evidence of absence)
- [Smith (2023) — Korean adolescents and identity](../references/<date>-<slug>/01-smith-2023-korean-adolescents-identity.md)
- [Park et al. (2024) — Collectivist self-concept meta-analysis](../references/<date>-<slug>/02-park-et-al-2024-collectivist-self-concept.md)
- ...
```

For each source file, use the `display` field (from frontmatter or the INDEX.md "Cite as" column) as the visible link text, followed by ` — ` and a short title fragment, so the reader sees `Smith (2023) — Korean adolescents and identity` rather than a bare filename.

## Final user message

**[PROGRESS]** Apply PROTOCOL §5e NOW — update STATE `status: complete`, `phase: done`, add `docs/ideas-<date>-<slug>.md` to `artifacts:` (role `report`, status `final`), mark all other artifacts as `final`, rewrite `## Resume recipe` to "Run complete — no further action.", append a "COMPLETE" event to JOURNAL, move the thread from Active to Recently completed in JOURNAL's tables.

After Step 7, print a short closing message in both languages with the three paths (plan, report, references index) and a 3-5 line summary of what was produced. Then offer 2-4 next-step options as a numbered list (last option always "Other").

---

## Rules

- **Always pause at GATE 1 and GATE 2.** Do not skip a gate even if the topic looks clear.
- Do **not** invent citations. The reference-keeper writes only what the upstream agents actually cited.
- All `docs/` and `references/` paths are relative to the user's current working directory.
- Use the same `<date>-<slug>` for every artifact in a single run.
- Keep narration between steps to one short sentence ("gap-finder returned 6 candidates; snapshotting references before the checkpoint").
- **Progress tracking is mandatory at every transition.** Apply PROTOCOL §5a on entry, §5b before each GATE print, §5c on each user reply, §5d on each non-gate phase advance, §5e on completion, §5f on stop/failure. The two `_Progress saved → ..._` footers at GATE 1 and GATE 2 are part of the user contract — do not omit them. The Resume recipe must include the gap-finder output and CITATION_MAP in STATE's `## Notes` section before GATE 2 so the resumed agent does not re-invoke gap-finder.
- **On `stop` at GATE 2:** still apply §5e but with `status: stopped-early` rather than `complete`. The minimal `docs/ideas-<date>-<slug>.md` (plan + gaps + references) is the final artifact.
- If `Read`/`Write` fails because the user's CWD is read-only, stop and report — do not silently relocate files.
