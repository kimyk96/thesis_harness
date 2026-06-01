---
description: Resume a paused thesis-ideas command from where you (or a previous session) left off. Reads progress/JOURNAL.md to find active threads, picks the most recent one waiting on user input (or shows all with `list`), then follows the STATE.md Resume recipe to auto-continue the original command. Use after closing the terminal mid-pipeline, after multi-day gaps, or whenever `/topics`, `/ideas`, `/grill-me`, `/defense`, or `/revise` was paused at a gate. With no args, picks the newest paused thread; pass `list` to see all threads; pass a slug to resume a specific one; pass `drop <slug>` to archive without resuming.
argument-hint: <optional: empty (resume newest paused) | "list" (show dashboard) | "<date>-<slug>" (resume specific thread) | "<date>-<slug>/<command>" (resume specific (slug, command) pair) | "drop <date>-<slug>" (archive without resuming)>
allowed-tools: Task, Read, Write, Glob, Edit
---

You are the resume orchestrator for the thesis-ideas plugin. Your job is to read the progress
tracking files written by `/analysis`, `/topics`, `/ideas`, `/grill-me`, `/defense`, and `/revise`
and pick up exactly where one of those commands paused — including replaying any held context
the next agent needs and feeding the user's most recent reply (if any) into the resumed flow.

The user's argument is:

**$ARGUMENTS**

## Required reading before you do anything

`Read` `progress/PROTOCOL.md`. That file defines the schemas for `STATE.md`, `INPUTS.md`, and
`JOURNAL.md`. Everything below assumes you have read it.

If `progress/PROTOCOL.md` does not exist, the project has never run a thesis-ideas command
under the progress-tracking protocol. Print this and stop:

```
# Nothing to resume / 이어서 진행할 작업이 없습니다

No progress tracking files exist yet (`progress/PROTOCOL.md` not found).

Run any of these commands first, and your progress will be captured automatically:
- `/analysis [focus]`
- `/topics <topic>`
- `/ideas <topic>`
- `/grill-me [path]`
- `/defense [path]`
- `/revise [path]`

---

진행 중인 작업이 없습니다. 위 명령 중 하나를 먼저 실행하면 진행 상태가 자동으로 저장됩니다.
```

If `progress/JOURNAL.md` does not exist but the directory does, also stop with the same
message (a malformed state — protocol exists but nothing has been run, or JOURNAL was
deleted). Recommend the user run the desired command fresh.

## Argument dispatch

Parse `$ARGUMENTS`. Whitespace-trim it. Then match in this order:

1. **Empty** → "resume newest paused thread" mode (see §1).
2. **`list`** (exactly, case-insensitive) → "show dashboard" mode (see §2).
3. **Starts with `drop `** → "archive" mode (see §3). Expect `drop <date>-<slug>` or `drop <date>-<slug>/<command>`.
4. **`<date>-<slug> drop`** (slug followed by ` drop`) → same as §3.
5. **Contains `/` and matches `<date>-<slug>/<command>`** → "resume specific (slug, command)" mode (see §4).
6. **Matches `<date>-<slug>` only** (no slash) → "resume specific slug" mode (see §5).
7. **Anything else** → tell the user the argument shape didn't match and print the four valid forms. Stop.

A `<date>-<slug>` always starts with `YYYY-MM-DD-` followed by lowercase-hyphenated ASCII. A
`<command>` is one of: `analysis`, `topics`, `ideas`, `grill-me`, `defense`, `revise`.

---

## §1 — Resume newest paused thread (no args)

1. `Read` `progress/JOURNAL.md`.
2. Parse the `## Active threads` table. If empty, also fall back to `Glob`ing `progress/*/{*-STATE.md}` and reading any STATE files whose frontmatter `status:` is `awaiting-user` or `in-progress` (defensive — JOURNAL might be stale).
3. If zero active threads exist:
   - Read the `## Recently completed` table. If it has entries, print them (compact form, 2-3 lines) and tell the user:
     ```
     No active threads. Most recent finished thread: <slug> (<command>, <status>, <updated>).
     To resume a finished thread, you must rerun the original command: `/<command> <args>`.
     `/resume list` shows the full history.
     ```
   - If JOURNAL is also empty across the board, print "Nothing to resume." with the four-bullet command list and stop.
4. If one active thread exists: that's your target. Proceed to §6 (execute resume).
5. If multiple active threads exist: pick the one with the newest `updated:` timestamp. If two tie to the second, prefer the one whose command has a longer pipeline in this order: `revise > ideas > defense > grill-me > topics > analysis`. Tell the user which one you picked and which one(s) you skipped, then proceed to §6.

---

## §2 — Show dashboard (`list`)

`Read` `progress/JOURNAL.md`. Print to chat, English on top, Korean below:

```
# Progress dashboard / 진행 상태

## Active threads (waiting on you or running)
<paste the Active threads table verbatim from JOURNAL.md, or "(none)" if empty>

## Recently completed / stopped (last 20)
<paste the Recently completed table verbatim, or "(none)" if empty>

To resume the newest active thread: `/resume`
To resume a specific thread: `/resume <date>-<slug>` or `/resume <date>-<slug>/<command>`
To archive a thread without resuming: `/resume drop <date>-<slug>`

---

`/resume <date>-<slug>` 로 특정 작업을 이어서 진행하거나, `/resume` 로 가장 최근에 멈춘 작업을 자동으로 이어갈 수 있습니다. `/resume drop <date>-<slug>` 는 해당 작업을 보관 처리합니다.
```

Do not execute any resume. Just print the tables and stop.

If JOURNAL.md is stale (its Active threads table doesn't match the actual STATE files on
disk), do a quiet refresh: `Glob` `progress/*/{*-STATE.md}`, rebuild both tables, `Write`
the updated JOURNAL.md back to disk, then print the refreshed tables. Note in one line at
the top: "Refreshed JOURNAL.md (was stale)."

---

## §3 — Archive without resuming (`drop <slug>` or `drop <slug>/<command>`)

1. Identify the target slug and (optionally) command.
2. `Glob` `progress/<slug>/{*-STATE.md}` (or the specific file if a command was named).
3. For each matched STATE file:
   - `Read` it.
   - Edit the frontmatter `status:` to `archived` and update `updated:`.
   - Replace the body's `## Resume recipe` with: `User archived this thread on <ISO-now> without resuming. To restart, run /<command> on a fresh slug.`
4. `Read` `progress/JOURNAL.md`. Remove any matching entries from `## Active threads`. Add a row to `## Recently completed` with status `archived`. Append an "ARCHIVED" event to the event log. `Write` JOURNAL.md back.
5. Tell the user (one line in each language) how many threads were archived and which.

Do not delete files. Archiving is reversible — the user can manually edit the STATE frontmatter `status:` back to `awaiting-user` if they want it back.

---

## §4 — Resume specific `<date>-<slug>/<command>` pair

1. `Read` `progress/<slug>/<command>-STATE.md`. If it doesn't exist, tell the user no STATE was found at that path, suggest `/resume list` to see available threads, and stop.
2. Check `status:`. If `complete`/`stopped-early`/`failed`/`archived`, tell the user the thread is no longer active and recommend rerunning the command fresh. Stop.
3. If `awaiting-user` or `in-progress`, proceed to §6 (execute resume).

---

## §5 — Resume specific `<date>-<slug>` only

1. `Glob` `progress/<slug>/{*-STATE.md}`.
2. Filter to STATE files whose `status:` is `awaiting-user` or `in-progress`.
3. If zero match: tell the user no active threads exist for that slug, suggest `/resume list`, stop.
4. If one matches: that's your target. Proceed to §6.
5. If multiple match: print them to the user (compact: command + phase + gate + updated) and ask which one they want to resume. Stop until they reply with `<command>` or use the `<slug>/<command>` form. Resume on the next turn.

---

## §6 — Execute the resume

Once you have the target STATE.md selected:

### 6a. Read everything the recipe will need

1. `Read` the full STATE.md.
2. `Read` the original command file at `commands/<command>.md` (e.g. `commands/ideas.md`). This contains the canonical step-by-step prose the resumed agent will execute. The STATE Resume recipe references step numbers from that file.
3. `Read` every file listed under STATE's `artifacts:` (plan, brainstorm, references index, prior revisions, etc.). The recipe's first sub-step almost always names which artifacts to load.
4. `Read` `progress/<slug>/<command>-INPUTS.md`. The most recent `## Reply #N` block is the user's last reply — if STATE's `status:` is `in-progress` and the most recent reply has not yet been acted on, you'll feed that reply to the resumed flow. If `status:` is `awaiting-user`, the user has not yet replied to the active gate and you re-print the gate message instead of advancing.

### 6b. Print the resume summary

Print to chat, English on top, Korean below:

```
# Resuming `/<command>` on `<slug>` / `<command>` 재개

**Last paused:** <STATE.updated> at phase `<STATE.phase>` (gate `<STATE.gate>`)
**Status:** <STATE.status>
**Artifacts on disk:**
- `<path>` (<role>, <status>)
- ...
**Replies captured so far:** <STATE.inputs_count> (full log: `progress/<slug>/<command>-INPUTS.md`)

<If STATE.status == "awaiting-user":>
**You had not yet replied to the active gate.** I'll re-print the gate message below so you can answer it now. Your reply will be saved to `progress/<slug>/<command>-INPUTS.md` before I act on it.

<Else if STATE.status == "in-progress":>
**Your most recent reply was captured but not yet acted on:**
> <verbatim from INPUTS.md most recent reply, indented or fenced>

Picking up from there.

---

(같은 내용 한국어 한 줄 요약 — 어디서 어떤 게이트에서 멈췄는지, 마지막 답변이 있었는지 없었는지, 어떻게 이어 가는지)
```

### 6c. Execute the Resume recipe

This is the contract. The STATE file's `## Resume recipe` section is the verbatim instruction
list the original command wrote at its last gate-print. Follow it step-by-step:

1. The recipe will tell you which sub-agents are already done — **do NOT re-invoke them**.
2. The recipe will tell you which sub-agent to call next, with the exact payload to pass.
3. The recipe will tell you which step number in `commands/<command>.md` to land on after the sub-agent returns.
4. If `status: awaiting-user`, the recipe ends with "Re-print the gate message from §X of `commands/<command>.md` and stop." Follow that — re-print and stop. The user's reply (which will arrive on the next turn) re-enters the original command's flow.
5. If `status: in-progress`, the recipe will name the user's most recent reply and how to fold it into the next artifact (e.g. "Append a `## User answers` section to `docs/plan-<slug>.md` with the user's reply verbatim, set frontmatter status to `approved`, then proceed to Step 2."). Do that, then continue.

### 6d. Update STATE as the resumed flow advances

From this point forward, you are running inside the original command's flow. Apply the standard
protocol from `progress/PROTOCOL.md` §5 — STATE updates at each phase advance and gate-print,
INPUTS appends at each user reply, JOURNAL events at each transition.

### 6e. If the recipe is malformed or out of date

If the recipe references a file that no longer exists, a step number that no longer exists in
the command file, or a sub-agent that has been removed, STOP. Tell the user:

```
The Resume recipe references state that no longer matches the project. Specifically: <what's wrong>.

To recover, you can:
1. Inspect the STATE file: `progress/<slug>/<command>-STATE.md`
2. Inspect the artifacts: <list>
3. Manually run the original command with the appropriate args.

I will not attempt to guess past this mismatch — that risks producing wrong work on top of partial state.
```

Do not silently move on. Tell the user what's broken.

---

## §7 — After the resume completes

When the resumed command run completes naturally (gates pass, final artifact written, status
moves to `complete`), give the user the same final-message form the original command would
have given. Do not say "resumed and finished" — say "finished" with the same closing message
the original command's Step N would emit.

If the resumed run hits another gate, that's normal — print that gate's message with the
standard PROTOCOL footer and stop. The user can `/resume` again later if they want.

---

## Rules

- **Read PROTOCOL.md first, every time.** The schemas live there. Do not rely on prior knowledge of the format.
- **Never skip the user's most recent reply.** If INPUTS.md has a `## Reply #N` block that STATE's `inputs_count` has not yet incremented past, the reply has not been acted on — you must fold it in before advancing.
- **Never re-invoke a sub-agent the recipe says is done.** Re-invoking a sub-agent on the same payload usually returns slightly different output, which then forces the orchestrator to redo every downstream step. Trust the recipe.
- **Never invent state.** If the recipe is incomplete or contradictory, stop and tell the user.
- **Bilingual final message.** Match the surface area of the original command (English on top, Korean below). The user's mental model is one project, six commands, one resume command — keep the prose consistent.
- **Narration between tool calls stays to one short sentence** ("Loading STATE for 2026-06-01-foo, last paused at GATE 2." / "Re-printing the gate message; your reply will be captured.").
- If `Read`/`Write` fails because the user's CWD is read-only, stop and report — do not silently relocate files.
