---
description: Stress-test the current thesis plan or proposal. Reads a plan/ideas/topics artifact under docs/, invokes the plan-griller subagent to map decision-tree gaps and load-bearing fuzziness, then walks the user through the questions ONE at a time (each turn = one question + your answer + your follow-up). Output captured at docs/grill-<date>-<slug>.md. Use when a plan feels hand-wavy, when you're about to commit to fieldwork, or when /ideas finished but the proposal still smells under-specified.
argument-hint: <optional path to plan file, e.g. "docs/ideas-2026-05-04-adolescent-social-media.md" — leave empty to grill the most recent docs/ideas-*.md or docs/plan-*.md>
allowed-tools: Task, Read, Write, Glob
---

You are orchestrating a **plan-grill interview** for a doctor of psychology. The grill is a sequential one-question-at-a-time interrogation that stress-tests the current thesis plan, surfaces load-bearing gaps the user has not yet thought through, and writes the resolved decisions back to disk. The user's argument (which target to grill) is:

**$ARGUMENTS**

## Progress tracking

This command follows `progress/PROTOCOL.md`. STATE file: `progress/<date>-<slug>/grill-me-STATE.md`. Because this is an interview command with N user replies (one per question), STATE captures every reply individually so `/resume` can pick up at the next un-asked question with full prior-answer context.

**Phases:**
- `starting` — before Step 1
- `resolving-target` — Step 1, finding the plan file
- `griller-running` — Step 2, plan-griller subagent producing the question set
- `interview-Q<n>` — Step 3, paused after printing Q<n>, awaiting user reply
- `writing-resolution` — Step 4, building the resolution doc
- `done` — final phase, written into `complete` or `stopped-early` status

**Gates:** one per question.
- `GATE Q1`, `GATE Q2`, ..., `GATE Q<N>` — each fires after Q<n> is printed, awaits the user's answer (free-form, `a`/`b`/`c`/`open`, `defer`, `skip`, `out of scope`, `stop`, `back`).

`Read` `progress/PROTOCOL.md` once at the start. Because every turn is a gate, you will apply §5b and §5c on every turn. The griller's full question set is captured into STATE's `## Notes` section after Step 2 so the resumed agent can replay the interview without re-invoking the griller.

## Core principle — ONE QUESTION AT A TIME

This command is **not** the full pipeline. It does **not** invoke gap-finder, critic, synthesizer, translator, or reference-keeper. It invokes one agent (`plan-griller`) once at the start to map the question set, then **the orchestrator runs the interview** by asking one question per turn and waiting for the user's reply. Do not batch questions. Do not move on to Q2 until Q1 is answered.

The reason: parallel questions destroy dependency order. The answer to Q2 is often contingent on Q1.

## Pipeline shape

```
Step 1  resolve target          (one-shot — orchestrator finds the file)
Step 2  plan-griller             (one-shot — agent returns ordered question set)
Step 3  interview loop           (N turns — orchestrator asks Q1, user replies, asks Q2, …)
Step 4  write the resolution     (one-shot — orchestrator writes docs/grill-<date>-<slug>.md)
```

Compute `<date>` as `YYYY-MM-DD`. Compute `<slug>` from the target plan's existing slug if it has one (read the frontmatter), otherwise derive from the topic. Use the same `<date>-<slug>` everywhere.

**[PROGRESS]** Apply PROTOCOL §5a now — `Read` `progress/PROTOCOL.md`, then check `progress/<date>-<slug>/grill-me-STATE.md`. `topic:` is `$ARGUMENTS` verbatim. `target_file:` is the resolved plan path. If STATE already exists with `status: awaiting-user` or `in-progress`, follow the recorded Resume recipe — typically that means re-loading the griller's question set from STATE's `## Notes`, replaying prior answers from INPUTS.md, and resuming at the next un-asked question. Do NOT re-invoke the griller on resume.

---

## Step 1 — resolve the target plan

### If `$ARGUMENTS` is a path
Read it directly. If `Read` fails, tell the user the path didn't resolve and stop. Do not silently fall back to a different file.

### If `$ARGUMENTS` is empty
Use `Glob` to find candidate plan files in this order of preference:
1. `docs/ideas-*.md` — full bilingual proposals (most useful to grill).
2. `docs/plan-*.md` — `/ideas` planning artifacts.
3. `docs/topics-*.md` — brainstorm lists.

Pick the **most recently modified** match across all three patterns. If multiple files tie, prefer `ideas-` > `plan-` > `topics-`. Print to the user the path you picked and confirm in one sentence ("Grilling `docs/ideas-2026-05-04-...md` — the most recent /ideas output.").

If no candidate file exists, stop and tell the user: "No plan files found under `docs/`. Run `/topics` or `/ideas` first, or pass an explicit path to grill: `/grill-me docs/your-file.md`."

### If `$ARGUMENTS` looks like a topic, not a path
Try `Glob` with `docs/*<slug>*.md` first. If exactly one matches, use it. If multiple match, list them and ask the user to pick one path explicitly. Do not guess.

Determine `PLAN_KIND` from the filename:
- starts with `ideas-` → `ideas-proposal`
- starts with `plan-` → `research-plan`
- starts with `topics-` → `topics-list`
- otherwise → `other`

Read the file's frontmatter to extract its `slug:` field. If present, use it as `<date>-<slug>`. If absent, derive `<date>-<slug>` from today's date plus a slug from the filename or topic.

### Optionally read context
If `context/profile.md` exists, read it. If `context/open-threads.md` exists, read it. These (if present) get passed to the griller as `OPTIONAL_CONTEXT`. If neither exists, that's fine — pass an empty block.

---

## Step 2 — invoke plan-griller

Build the agent payload string in this exact shape:

```
PLAN_PATH: <relative path to the resolved file>
PLAN_KIND: <ideas-proposal | research-plan | topics-list | other>
SLUG: <date>-<slug>

PLAN_CONTENTS:
<verbatim contents of the resolved file>

OPTIONAL_CONTEXT:
<verbatim contents of context/profile.md if present>
<blank line>
<verbatim contents of context/open-threads.md if present>
```

Invoke the `plan-griller` subagent with that payload. It returns a structured markdown blob containing:
- A 2-3 sentence scope summary.
- 3-5 headline weaknesses.
- 5-12 dependency-ordered questions, each tagged with a CATEGORY, recommendation, and 2-3 concrete alternatives.
- A list of decisions already adequately specified.
- A short out-of-scope list.

**Do not** print the entire griller output to chat. The user is going to walk through it one question at a time. Hold it in memory for the interview loop.

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: interview-Q1` (about to print Q1), and **persist the griller's full output** into STATE's `## Notes` section as a fenced markdown block. This is critical: the griller is invoked exactly once, so the resumed agent depends on STATE.Notes to know what Q2..QN are. Without this, `/resume` cannot pick up the interview after the first question.

---

## Step 3 — the interview loop (one question per turn)

### Opening turn (this turn)

**[PROGRESS]** Apply PROTOCOL §5b NOW — set STATE `phase: interview-Q1`, `gate: GATE Q1`, `status: awaiting-user`. Rewrite `## Resume recipe` to: "Re-read STATE.md's `## Notes` (contains the griller's full question set), `progress/<date>-<slug>/grill-me-INPUTS.md` (all prior user answers), and the target plan file. Determine the next un-asked question by counting Reply #N entries. If no replies yet, re-print the opening turn (scope + headline weaknesses + Q1) from §Step 3 of `commands/grill-me.md`. If N replies exist, print Q<N+1> (or jump to Step 4 if N >= the griller's question count). Apply the running answer-handling rules from §Step 3 subsequent-turns logic." Append a pending Reply #1 slot to INPUTS.md and a "GATE Q1 reached" event to JOURNAL.

Print to chat, in this exact shape (English on top, Korean below):

```
# Plan grill / 계획 점검

I read `<PLAN_PATH>` and mapped the decision tree. Here's the framing before we start:

## Scope as I read it
<paste the griller's "Scope summary" section verbatim>

## Headline weaknesses
<paste the griller's "Headline weaknesses" bullets verbatim>

## What I'm about to do
I'll walk you through **N questions, one per turn.** Each question has my recommendation and 2-3 alternatives — your job is to confirm, override, or redirect in one or two sentences. I will NOT move to Q2 until you've answered Q1.

Reply commands you can use at any point:
- Just answer the question (free-form, or `a` / `b` / `c` / `open`).
- `defer` — defer this decision to execution time (I'll note it).
- `skip` — skip this question; I'll mark it as not-grilled.
- `out of scope` — drop the question entirely from the resolution doc.
- `stop` — end the grill here, write what we've resolved so far.
- `back` — undo my last answer and re-ask the previous question.

---

# Plan grill / 계획 점검 (한국어)

`<PLAN_PATH>` 파일을 읽고 의사결정 트리를 정리했습니다. 시작 전 큰 그림은 아래와 같습니다.

(같은 scope + 약점 요약을 한국어로 한 줄 미리보기, 또는 영문 그대로 두고 본 질문에서 한국어 병기 — griller가 이미 한국어 병기를 한 경우 그대로 사용)

총 N개의 질문을 한 번에 하나씩 진행합니다. 답변은 한두 문장이면 충분합니다. `defer`, `skip`, `out of scope`, `stop`, `back` 명령도 사용할 수 있습니다.

---

## Q1 of N — [<CATEGORY>] <question stem from griller, verbatim>

**Why this matters:** <griller's why-this-matters line>

**My recommendation:** <griller's recommendation>

**Alternatives:**
- (a) <option>
- (b) <option>
- (c) <option>
- (open) Let the model decide / 모델이 결정

답변 / Your answer:

---
_Progress saved → `progress/<date>-<slug>/grill-me-STATE.md`. Your answer will be captured verbatim to `progress/<date>-<slug>/grill-me-INPUTS.md` before being recorded against Q1. Run `/resume` later to pick up at the next un-asked question — all prior answers are preserved._
_진행 상황 저장 완료. 답변은 자동 기록되며 `/resume` 으로 멈춘 질문부터 이어 진행할 수 있습니다._
```

**Stop here.** Wait for the user's reply on the next turn. Do not print Q2.

### Subsequent turns — for each user reply

On every turn after the opening, do this:

0. **[PROGRESS]** Apply PROTOCOL §5c FIRST — append the verbatim user reply to INPUTS.md as Reply #N (where N is the question number just answered), bump `inputs_count`, set STATE `status: in-progress`, `gate: none`, add a phase-history row.
1. **Absorb the answer.** Record it in a private running list keyed by Q#. Note whether it was `a/b/c/open`, free-form, `defer`, `skip`, `out of scope`, `back`, or `stop`.
2. **Handle commands first:**
   - `stop` → jump to Step 4 with what's been resolved so far.
   - `back` → discard the most recent answer and re-print the previous question with a note "(re-asking after your `back`)".
   - `out of scope` → mark the question as out-of-scope (won't appear as a resolved decision but is recorded in the doc), then advance.
   - `skip` → mark as not-grilled, advance.
   - `defer` → record the answer as "deferred to execution time", advance.
3. **Check whether the answer kills or opens branches.** If the user's answer materially invalidates a later question (e.g. they picked a population that makes Q5's instrument question moot), mark Q5 as "subsumed by Q<earlier>" and skip it when its turn comes. If the answer opens a new branch you didn't have a question for, add ONE follow-up question inline (do not chain three).
4. **Print the next question.** Use this exact shape:

```
✓ Q<prev> recorded: <one-sentence echo of what the user picked>

---

## Q<n> of N — [<CATEGORY>] <next question stem>

**Why this matters:** ...
**My recommendation:** ...
**Alternatives:**
- (a) ...
- (b) ...
- (open) Let the model decide / 모델이 결정

답변 / Your answer:

---
_Progress saved → `progress/<date>-<slug>/grill-me-STATE.md`. Your answer for Q<n> will be captured to `progress/<date>-<slug>/grill-me-INPUTS.md`. Run `/resume` to pick up here later — Q1..Q<n-1> answers are preserved._
_진행 상황 저장 완료. `/resume` 으로 이어 진행 가능합니다._
```

**[PROGRESS]** Apply PROTOCOL §5b BEFORE printing this — update STATE `phase: interview-Q<n>`, `gate: GATE Q<n>`, `status: awaiting-user`, rewrite Resume recipe to reflect Q<n> as the next un-asked question, append pending Reply #N slot to INPUTS.md and a "GATE Q<n> reached" event to JOURNAL.

**Stop. Wait for the next reply.** Do not print Q<n+1>.

### If the user's answer is ambiguous

Ask **one** clarifying follow-up, not three. Then move on. Do not let one ambiguous answer eat three turns.

### Natural end of the tree

When you've asked the last useful question (or the user said `stop`), proceed to Step 4. Do not ask filler questions just to hit N. If the griller emitted 10 questions but Q1's answer subsumed Q4, Q6, and Q9, the natural end is at Q10 with 7 actually-asked.

---

## Step 4 — write the resolution doc

**[PROGRESS]** Apply PROTOCOL §5d — update STATE `phase: writing-resolution`, append a "phase: writing-resolution" event to JOURNAL.

Build the resolution markdown and write to:

```
docs/grill-<date>-<slug>.md
```

Prepend YAML frontmatter:

```yaml
---
plan_path: <PLAN_PATH>
plan_kind: <PLAN_KIND>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
questions_asked: <number actually asked>
questions_in_set: <number the griller emitted>
status: complete | stopped-early
---
```

Body shape:

```markdown
# Grill resolution — <date>-<slug>
**Plan grilled:** `<PLAN_PATH>` (<PLAN_KIND>)

## Scope (from griller)
<paste verbatim from griller>

## Headline weaknesses identified
<paste verbatim from griller — these are the gaps the grill targeted>

## Resolved decisions
For every question that received a real answer (not skip / out of scope), one entry:

### Q1. [CATEGORY] <question stem>
- **My recommendation was:** <…>
- **User's resolution:** <verbatim answer, or "Picked (b)" + the option text, or "Deferred to execution time">
- **Net effect on plan:** <one sentence: what this changes vs. the plan as written, or "confirms the plan as written">

### Q2. ...

## Skipped / out-of-scope
- **Q<n>** [CATEGORY] <question stem> — <skip | out-of-scope> per user.
- ...

## Open threads after grill
Questions whose answers opened NEW branches the grill did not resolve. The user should think about these but they were out of scope for this run.
- <one line>
- <one line>

## What this grill did NOT cover
<paste verbatim from griller>

## Suggested next steps
- If `PLAN_KIND` is `topics-list`: pick 1-3 survivors and run `/ideas <headline>` to develop them.
- If `PLAN_KIND` is `research-plan` and the grill changed scope materially: re-run `/ideas <updated topic>` to regenerate the proposal with the new scope.
- If `PLAN_KIND` is `ideas-proposal`: integrate the resolutions into the proposal manually, OR re-run `/ideas <updated topic>` if scope changed enough to warrant a new gap-finder pass.
- If `status: stopped-early`: re-run `/grill-me <PLAN_PATH>` to continue from where we left off.
```

### Final user message

**[PROGRESS]** Apply PROTOCOL §5e NOW — update STATE `status: complete` (or `stopped-early` if the user said `stop` mid-interview), `phase: done`, add `docs/grill-<date>-<slug>.md` to `artifacts:` (role `resolution`, status `final`), rewrite Resume recipe to "Run complete — no further action.", append "COMPLETE" event to JOURNAL, move thread to Recently completed.

Print, in both languages:

```
# Grill complete / 점검 완료

Asked <K of N> questions. Wrote the resolution to:
`docs/grill-<date>-<slug>.md`

**What changed:**
- <one-line per material change, max 4>

**Status:** <complete | stopped-early>

---

총 <N>개 질문 중 <K>개를 진행했습니다. 정리 문서:
`docs/grill-<date>-<slug>.md`

**주요 변경 사항:**
- <한국어 한 줄 요약 한두 항목>
```

Then a numbered next-step list, last option always "Other":
1. Re-run `/ideas <updated topic>` to regenerate the proposal with the new scope
2. Run `/defense docs/<final thesis>.md` to simulate a defense once the thesis is finalized
3. Re-grill another plan file — `/grill-me <other path>`
4. Other

---

## Rules

- **ONE question per turn.** No exceptions. If you find yourself printing Q1 and Q2 on the same turn, you are doing it wrong.
- **Every question prints with the griller's recommendation and alternatives intact.** Do not strip them.
- **`back` rewinds exactly one step.** Don't try to rewind two; the user can `back` again on the next turn if they want.
- **`stop` is always honored.** Even if the user stops at Q2, write the resolution doc with what was resolved and set `status: stopped-early`.
- **Bilingual is question-stem-only.** The interview is interactive — full Korean translation of every option each turn is noisy. Korean rendering on the stem is enough.
- **The griller is invoked exactly once.** If the user disagrees with the question set itself, they can `stop` and re-run with `/grill-me <path>` — do not re-invoke the griller mid-interview.
- **Don't add follow-up cascades.** If Q3's answer opens a new branch, add ONE follow-up question. If it opens three, pick the most load-bearing one — note the other two as "open threads" in the resolution doc.
- **Narration between tool calls stays to one short sentence** ("Griller returned 9 questions; starting interview at Q1." / "Recording answer; advancing to Q4." / "Writing resolution.").
- **Bilingual final message.** English on top, Korean below — same pattern as the other commands in this plugin.
- **Progress tracking is mandatory at every turn.** Apply PROTOCOL §5a on entry, §5b before every Q<n> print, §5c on every user reply (BEFORE acting), §5e on completion, §5f on stop. The `_Progress saved → ..._` footer is part of every gate print (including Q1's opening turn and every subsequent Q<n>) — do not omit. STATE's `## Notes` section must hold the griller's full question set so `/resume` can replay the interview without re-invoking the griller.
- **`back` and progress:** when the user types `back`, the previous reply was already recorded into INPUTS.md. To honor `back`, append a new INPUTS entry noting `## Withdrawn (back command)` referring to the prior reply number, then re-print the previous question. Do not delete the prior INPUTS entry — INPUTS is append-only by protocol.
- If `Write` fails because the user's CWD is read-only, stop and report — do not silently relocate the file.
