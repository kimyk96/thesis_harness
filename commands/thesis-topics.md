---
description: Quick breadth-first brainstorm of ≥20 candidate psychology thesis topic ideas (one-line each, KO/EN). One lightweight planning gate where the topic-planner asks fresh-perspective questions to push you outside your default frame, then the topic-brainstormer produces the numbered list you can prune by dropping numbers. Use this BEFORE /thesis-ideas to triage directions cheaply.
argument-hint: <topic or research interest, e.g. "adolescent social media and identity formation">
allowed-tools: Task, Write, Read
---

You are running a **lightweight two-agent** brainstorm: a perspective-shifting planner runs first, the user answers a short fresh-angle question set, then the brainstormer produces ≥20 candidate topic ideas the user can prune. The user's topic is:

**$ARGUMENTS**

If `$ARGUMENTS` is empty or extremely vague, ask the user one clarifying question (their subfield: clinical, cognitive, developmental, social, neuropsychology, etc.) and stop. Otherwise proceed.

This command is **not** the full pipeline. There is no gap-finder, no critic, no synthesizer, no translator, no reference-keeper, no mid-pipeline gate. Do **not** invoke any agent other than `topic-planner` and `topic-brainstormer`.

## When to use this vs. /thesis-ideas

- `/thesis-topics` (this command) — cheap, fast, breadth-first. Use when the user is still deciding *which direction* to go.
- `/thesis-ideas` — expensive, deep, with literature search and full proposals. Use after the user has picked 1-3 surviving ideas from this command and wants them developed.

## Pipeline

```
Step 1  topic-planner       ──►  GATE 1: perspective-shift questions (user reply required)
Step 2  topic-brainstormer
                            ──►  GATE 2: prune the list (user reply required)
Step 3  apply prune         ──►  final list under docs/
```

You **must** stop and wait at GATE 1 and GATE 2. Do not run the brainstormer on the same turn as the planner.

Compute `<date>` as `YYYY-MM-DD` and `<slug>` as a lowercase hyphenated ASCII slug derived from the topic. Use the same `<date>-<slug>` everywhere.

---

## Step 1 — invoke topic-planner

Invoke the `topic-planner` subagent with the user's topic verbatim. It returns a fresh-perspective question set (4-6 questions, each on a different axis: population inversion, mechanism inversion, method inversion, theoretical inversion, temporal, cultural/linguistic, negative-space, practical-stakes, ethics/power, boundary case) plus a "default expansion" paragraph describing what the brainstormer will cover if the user replies "open" to every question.

Take the planner's output and write it to:

```
docs/thesis-topics-plan-<date>-<slug>.md
```

Prepend YAML frontmatter:

```yaml
---
topic: <verbatim user topic>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
mode: breadth-first-brainstorm
phase: planning
status: awaiting-user-perspectives
---
```

## GATE 1 — perspective shift

Print to chat, in this exact shape (English on top, Korean below):

```
# Perspective gate / 관점 확인

I drafted a fresh-perspective question set at:
`docs/thesis-topics-plan-<date>-<slug>.md`

The brainstormer will produce ≥20 ideas regardless of how you answer — your replies just steer it **away from the obvious frame** so the list explores territory you might not have considered yet.

<paste the planner's question set verbatim — including the "Default frame I detected" block and the questions, but you can omit the "Default expansion" paragraph from chat since it's in the file>

---

## How to reply / 답변 방법

Pick whichever feel useful, skip the rest. Examples:
- `Q1: b, Q3: open, Q4: c+d` — answer some, leave others open
- `Q1: b, Q2: "older Korean adults instead"` — give your own option
- `all open` — let the model decide on every axis (uses the default expansion)
- `more questions` — I'll have the planner add 2-3 more on different axes
- `skip planning` — go straight to the brainstorm with no perspective steering

답변 예시: `Q1: b, Q3: open` 또는 `all open` 또는 `skip planning`.
```

**Stop here.** Do not invoke the brainstormer. Wait for the user's reply on the next turn.

### If the user replies `more questions`

Re-invoke `topic-planner` with the original topic plus a note: "User wants 2-3 additional questions on axes not yet covered. Already asked: <list axes from current questions>." Append the new questions to the existing file (do not overwrite — preserve the original Q1..Qn, add Q{n+1}.. underneath). Re-issue the GATE 1 message with the appended questions only.

### If the user replies `skip planning`

Skip Step 2's steering merge — invoke the brainstormer with the bare topic. Update frontmatter `status: skipped`, append a short note: "User skipped perspective planning."

### Otherwise — merge answers and proceed

Update the planning file:
- Append a `## User answers` section recording each Q# and the user's pick (letter, "open", or verbatim free-form text).
- Update frontmatter `status: answered`.

Then proceed to Step 2.

---

## Step 2 — invoke topic-brainstormer

Build a steering string by combining:
1. The user's verbatim original topic.
2. A short "Steering from perspective gate" block summarizing the user's non-open answers as concrete directions (e.g. "Bias the brainstorm toward older-adult populations, EMA/diary methods, and Korean-specific constructs like 눈치 and 체면. De-emphasize Instagram-only contexts.").
3. If the user picked "open" on every question or replied `skip planning`, just pass the verbatim topic with no steering block.

Invoke the `topic-brainstormer` subagent with that combined string. It will return a numbered markdown list of ≥20 ideas (English headline + Korean headline + 1-2 tags per idea) plus a short coverage-notes section.

Take that output and write it as-is to:

```
docs/thesis-topics-<date>-<slug>.md
```

Prepend YAML frontmatter:

```yaml
---
topic: <verbatim user topic>
slug: <date>-<slug>
generated: <YYYY-MM-DD>
mode: breadth-first-brainstorm
status: awaiting-user-prune
---
```

If `docs/` does not exist, the `Write` tool will create it implicitly.

## GATE 2 — prune the list

Print to chat, in this exact shape (English on top, Korean below):

```
# Topic ideas / 주제 아이디어 (breadth-first)

I drafted **N candidate thesis topic ideas** at:
`docs/thesis-topics-<date>-<slug>.md`

<paste the full numbered list here verbatim from the agent output, including tags — so the user can prune in-chat without opening the file>

---

## How to prune / 정리 방법

Reply with one of:
- **drop: 2, 5, 9, 12-14** — I'll mark those as dropped and keep the rest.
- **keep: 3, 7, 11** — I'll mark only those as kept and drop everything else.
- **all good** — I'll keep all N and stop.
- **redo: <notes>** — I'll regenerate the list with your steering (e.g. "more Korean-sample ideas, fewer fMRI").
- **develop: 3, 7** — I'll hand idea 3 and 7 to the full `/thesis-ideas` pipeline (you'll need to run `/thesis-ideas` separately on the next turn — I'll print the suggested invocation).

번호로 정리해 주세요. 예: `drop: 2, 5, 9` 또는 `keep: 3, 7, 11` 또는 `all good`.
전체 재생성: `redo: <메모>`. 특정 아이디어를 본격 파이프라인으로 발전시키려면 `develop: 3, 7`.
```

**Stop here.** Do not invoke any further tools. Wait for the user's reply on the next turn.

## Step 3 — apply the user's prune (next turn)

When the user replies, edit `docs/thesis-topics-<date>-<slug>.md` to record their decision. Use `Read` to get the current file content, then `Write` to rewrite it with the changes.

### `drop: <numbers>`
- For each dropped number, prepend `~~` and append `~~` to the English and Korean headlines (markdown strikethrough), and add a trailing tag `` `dropped` `` on the same line as the existing tags.
- Append a `## User pruning` section at the bottom recording: which numbers the user dropped, the timestamp (the date is `<YYYY-MM-DD>`), and a one-line count of survivors.
- Update frontmatter `status: pruned`.

### `keep: <numbers>`
- Same as `drop`, but invert: strike through every idea whose number is **not** in the keep list, tag those with `` `dropped` ``.
- Append `## User pruning` section noting which numbers were kept and the survivor count.
- Update frontmatter `status: pruned`.

### `all good`
- No edits to the list.
- Append `## User pruning` section: "User kept all N ideas."
- Update frontmatter `status: kept-all`.

### `redo: <notes>`
- Re-invoke `topic-brainstormer` with the user's steering notes appended to the original topic + the prior perspective-gate steering (e.g. `<topic> — perspective-gate: <prior steering>; refinement: more Korean-sample ideas, fewer fMRI`).
- **Overwrite** `docs/thesis-topics-<date>-<slug>.md` with the new list (same frontmatter, but bump a `revision: 2` field, then `revision: 3` on subsequent redos).
- Re-issue GATE 2's print-and-prune message with the new list.

### `develop: <numbers>`
- Apply the keep-list logic (strike through everything else, mark survivors).
- Update frontmatter `status: pruned-for-development`.
- Print to chat: which ideas the user wants developed (with their headlines) and the suggested next invocation, e.g.:
  ```
  Run the full pipeline on each idea:
  /thesis-ideas <headline of idea 3>
  /thesis-ideas <headline of idea 7>
  ```
- Do **not** auto-invoke `/thesis-ideas`. The user must run it themselves so they can confirm the framing.

## Step 4 — final user message

After applying the prune, print a 2-4 line summary in both languages:
- The path to the file.
- The number of survivors / total.
- The status (pruned / kept-all / pruned-for-development).
- 2-4 numbered next-step options, last option always "Other". Examples:
  1. Develop one of the survivors with `/thesis-ideas <headline>`
  2. Prune further — reply `drop: <more numbers>` or `keep: <subset>`
  3. Regenerate from scratch — reply `redo: <notes>`
  4. Other

---

## Rules

- **No literature search.** Do not invoke `gap-finder`, `critic`, `WebSearch`, or `WebFetch`. This is pure ideation.
- **No full proposals.** Each idea stays at one line each in English and Korean. If the user wants depth, point them at `/thesis-ideas`.
- **Two pauses, no more.** GATE 1 (perspective shift) and GATE 2 (prune). Do not add a third gate. Do not skip GATE 1 unless the user replies `skip planning`.
- **The planner does not narrow.** Its job is the opposite of `/thesis-ideas` planning: it pushes the user out of their default frame. If you find yourself asking "which age band" you are in the wrong command — that's `/thesis-ideas` planner territory.
- **Stay numbered.** The user prunes by number. If you regenerate via `redo`, renumber from 1 — don't preserve old numbers.
- **Preserve files across iterations.** Edits to the brainstorm file (drop / keep / develop) are in-place rewrites of the same path. `redo` overwrites with a `revision:` bump. The planning file is never overwritten — `more questions` appends, it does not rewrite.
- **Keep narration to one short sentence between tool calls.** ("Planner returned 5 questions; writing to docs/." / "Brainstormer returned 24 ideas; writing to docs/." / "Marking 3 dropped.").
- If `Write` fails because the user's CWD is read-only, stop and report — do not silently relocate the file.
