# Progress Tracking Protocol

Canonical schema and write protocol for the thesis-ideas plugin. Every command in this plugin
(`/analysis`, `/topics`, `/ideas`, `/grill-me`, `/defense`, `/revise`) reads and writes the files
described here so a user can pause mid-pipeline, leave the project, and come back any number of
days later — then run `/resume` to pick up exactly where they left off.

This is a **reference file** the commands `Read` at runtime. Schemas live here; the per-command
files only enumerate their own phase IDs and gate IDs and point at this protocol for the mechanics.

---

## 1. Files written by this protocol

```
progress/
  PROTOCOL.md                                # this file (read-only reference, never modified by commands)
  JOURNAL.md                                 # central event log + active-thread dashboard (every command updates)
  <date>-<slug>/                             # one directory per work thread, keyed by the date-slug used by other artifacts
    <command>-STATE.md                       # one STATE per (slug, command) pair — e.g. ideas-STATE.md, grill-me-STATE.md
    <command>-INPUTS.md                      # append-only verbatim log of every user reply (separate from STATE so STATE stays small)
    archive/                                 # prior runs of the same (slug, command), moved here when a fresh run starts
      <command>-STATE.<timestamp>.md
      <command>-INPUTS.<timestamp>.md
```

**Why per-(slug, command) STATE files instead of one big STATE per slug?**
A single slug like `2026-05-04-foo` can carry several artifacts (`docs/ideas-2026-05-04-foo.md`,
`docs/grill-2026-05-04-foo.md`, `docs/defense-2026-05-04-foo.md`). The user can have `/ideas`
already complete and `/grill-me` mid-interview on the same thesis. One STATE file per command
keeps those threads independent.

**`<command>` in filenames** drops the leading slash and any spaces: `/grill-me` → `grill-me`,
`/ideas` → `ideas`, `/revise` → `revise`. Use the same form in `JOURNAL.md`.

---

## 2. STATE.md schema

Every `<command>-STATE.md` file is YAML frontmatter followed by a fixed-shape body. The exact
shape (so the `/resume` command and the originating command can parse it without ambiguity):

```yaml
---
slug: <date>-<slug>                          # YYYY-MM-DD-lowercase-hyphenated
command: /analysis | /topics | /ideas | /grill-me | /defense | /revise
phase: <command-specific phase id>           # see each command file for its phase IDs
gate: <gate id, or "none">                   # "none" while running between gates
status: in-progress | awaiting-user | complete | stopped-early | failed | archived
started: <ISO-8601 UTC, e.g. 2026-06-01T14:18:02Z>
updated: <ISO-8601 UTC>
topic: <verbatim $ARGUMENTS at start, or "" for empty-arg invocations>
target_file: <path the command is operating on, if any — empty string otherwise>
artifacts:
  - path: <relative path written by this command>
    role: plan | brainstorm | report | references_index | resolution | transcript | revision | critique | context
    status: draft | approved | final
next_command: /<command> <args needed to resume manually>
inputs_count: <int — replies captured in INPUTS.md so far>
inputs_path: progress/<slug>/<command>-INPUTS.md
---

# Progress — <command> on <slug>

## Original invocation
`/<command> <verbatim arguments at start of the run>`

## Phase / gate map
<2-10 line listing of every phase and gate this command has, copied verbatim from the command file>

## Current state
- **Phase:** <phase id> — <one-line description from the command file's phase map>
- **Gate:** <gate id, or "none">
- **Last action:** <one short line, e.g. "wrote docs/plan-2026-06-01-foo.md and printed GATE 1">
- **Awaiting user reply:** <verbatim "what to reply with" block from the gate message; "running" if not at a gate; "completed" if status=complete>

## Resume recipe
**This is the only section /resume executes.** Step-by-step instructions the resumed agent
follows verbatim to pick up. Must include:
1. Files to `Read` first (this STATE, the relevant artifact(s), INPUTS.md if needed).
2. Which sub-agents are already done and should NOT be re-invoked.
3. Which step in the original command file to jump to.
4. The user's most recent reply (if there was one and it had not yet been acted on), and how to treat it.
5. If the user has not yet replied to the active gate: re-print the gate message verbatim (which lives in `next_command` and in the most recent `Awaiting user reply` block) and stop.

Be **explicit and self-contained**. The agent reading this might be a fresh context window
with zero memory of the earlier turns. Do not assume anything held in memory.

## Phase history
| # | Phase | Started | Completed | Gate hit | User reply summary |
|---|---|---|---|---|---|
| 1 | <phase id> | <ISO> | <ISO or "—"> | <gate id or "—"> | <one-line summary, or "—"> |

## Notes
Optional free-form notes the command wants future invocations to see (e.g. "gap-finder pruned to 0;
re-ran once before /critic; critic produced 4 surviving gaps"). Keep tight.
```

### When the values are unknown or empty
Use `""` for empty strings, `[]` for empty lists, `"none"` for gates that don't apply this run.
Never omit a key — `/resume` parses by key presence.

---

## 3. INPUTS.md schema

Append-only verbatim log of every user reply. One section per reply:

```markdown
# User replies — <command> on <slug>

This is the verbatim, append-only log of every reply the user has typed to the orchestrator
during this `<command>` run. The orchestrator captures the reply here BEFORE acting on it, so
that even if the agent crashes mid-action the reply is not lost.

---

## Reply #1 — <ISO-8601 UTC>
- **Phase at time of reply:** <phase id>
- **Gate hit:** <gate id>
- **Captured into:** <where this reply gets folded into a downstream artifact, e.g. `docs/plan-<slug>.md ## User answers`>

**User reply (verbatim):**
```
<the user's reply, exactly as they typed it, inside a fenced code block to preserve whitespace>
```

---

## Reply #2 — <ISO-8601 UTC>
...
```

INPUTS.md is **never rewritten** — only appended. This guarantees that the durable record of
what the user typed survives even if STATE.md is corrupted or out of sync.

---

## 4. JOURNAL.md schema

Central index. Has three sections; the first two are rebuilt from scratch on each update, the
third is append-only.

```markdown
# Progress Journal

Central event log for all thesis-ideas command runs in this project. Updated by every command
at every state transition (entry, gate, phase advance, completion, stop, error).

## Active threads
Sorted by `updated:` newest first. Built by reading every `progress/*/{command}-STATE.md`
whose `status:` is `in-progress` or `awaiting-user`.

| Slug | Command | Phase | Status | Gate | Updated | STATE |
|---|---|---|---|---|---|---|
| 2026-06-01-adolescent-social-media | /ideas | gap-finder-snapshotted | awaiting-user | GATE 2 | 2026-06-01T14:32:18Z | [link](2026-06-01-adolescent-social-media/ideas-STATE.md) |

(If no active threads: write "No active threads.")

## Recently completed / stopped (last 20)
Sorted by `updated:` newest first. Built by reading every `progress/*/{command}-STATE.md`
whose `status:` is `complete`, `stopped-early`, `failed`, or `archived`. Cap at 20.

| Slug | Command | Status | Final phase | Updated | STATE |
|---|---|---|---|---|---|
| 2026-05-28-foo | /topics | complete | brainstorm-pruned | 2026-05-28T11:04:00Z | [link](2026-05-28-foo/topics-STATE.md) |

## Event log
Append-only. Newest events first (insert at the top of this section).

### 2026-06-01T14:32:18Z — /ideas — 2026-06-01-adolescent-social-media
- Phase transition: gap-finder → reference-keeper (gap-finder snapshot) → GATE 2 (mid-pipeline checkpoint)
- Status: awaiting-user
- Awaiting reply: `continue` | `adjust: <notes>` | `stop`
- Reply will be saved to: progress/2026-06-01-adolescent-social-media/ideas-INPUTS.md (#3)

### 2026-06-01T14:18:02Z — /ideas — 2026-06-01-adolescent-social-media
- Phase transition: planner → GATE 1 (planning approval)
- Status: awaiting-user
- Awaiting reply: answers to planner Qs, `proceed with defaults`, or `revise: ...`
- Reply will be saved to: progress/2026-06-01-adolescent-social-media/ideas-INPUTS.md (#1)
```

---

## 5. When commands write — the protocol every command follows

### 5a. Entry (immediately after computing `<date>-<slug>`)
Compute `<command>` as the slash-command name without the slash (`/ideas` → `ideas`).

Check `progress/<slug>/<command>-STATE.md`:

- **Does not exist.** This is a fresh run.
  1. Create `progress/<slug>/<command>-STATE.md` with `status: in-progress`, `phase: starting`, `gate: none`, `started: <now>`, `updated: <now>`, `topic: <$ARGUMENTS>`, `target_file: <if applicable>`, `artifacts: []`, `inputs_count: 0`, `inputs_path: progress/<slug>/<command>-INPUTS.md`.
  2. Create `progress/<slug>/<command>-INPUTS.md` with the standard header (no replies yet).
  3. Append a "STARTED" event to `progress/JOURNAL.md` (creating JOURNAL.md if missing).
  4. Update the JOURNAL "Active threads" table.

- **Exists with `status: in-progress` or `awaiting-user`.** This is a continuation. The user re-typed the command without using `/resume`.
  1. `Read` the STATE.md fully.
  2. Honor the `Resume recipe` — jump to the recorded phase, replay any held data, do not re-invoke completed sub-agents.
  3. Inform the user in one line that you're continuing from the recorded state, name the phase, and proceed.

- **Exists with `status: complete | stopped-early | failed | archived`.** This is a re-run on a slug that already finished.
  1. Move the existing files to `progress/<slug>/archive/<command>-STATE.<timestamp>.md` and `<command>-INPUTS.<timestamp>.md`.
  2. Initialize fresh STATE and INPUTS as if it were a new run.
  3. Append a "RESTARTED (prior run archived)" event to JOURNAL.

### 5b. Before printing any GATE message that asks the user to reply
1. Update STATE.md:
   - `phase:` to the current phase id
   - `gate:` to the gate id
   - `status: awaiting-user`
   - `updated: <now>`
   - `next_command:` to the verbatim string the user can type to manually resume (e.g. `/resume 2026-06-01-foo` or the literal command + its expected reply)
   - **Rewrite the `## Resume recipe` section** so it reflects the exact state the next agent must pick up from.
   - **Rewrite the `## Current state` section** so `Awaiting user reply:` matches the gate's "what to reply with" block verbatim.
2. Append a pending entry to INPUTS.md noting the phase + gate and a placeholder for the reply.
3. Append a phase-transition event to JOURNAL.md and rewrite the Active threads table.
4. **Then print the gate message** with a one-line footer the user will see:
   ```
   _Progress saved → `progress/<slug>/<command>-STATE.md`. Your reply will be captured to `progress/<slug>/<command>-INPUTS.md`. Run `/resume` next session to pick up here._
   ```
   That footer is mandatory at every gate. The user needs to see that the system is preserving their input.

### 5c. On the next turn, when the user replies
1. **Before doing anything else**, append the verbatim reply to INPUTS.md as the next `## Reply #N` block. Use a fenced code block to preserve whitespace.
2. Update STATE.md: bump `inputs_count`, set `status: in-progress`, set `gate: none`, set `updated: <now>`. Add a row to `## Phase history` with the reply summary.
3. Append a "USER REPLIED" event to JOURNAL.md.
4. Now act on the reply (run the next sub-agent, write the next artifact, etc.).

### 5d. On a non-gate phase advance (e.g. running the next sub-agent in a pipeline)
1. Update STATE.md: `phase:` to the new phase id, `updated: <now>`. Add a row to phase history when the phase completes.
2. Append a "PHASE TRANSITION" event to JOURNAL.md.
3. Rewrite Active threads table.

### 5e. On final completion (the command's natural end)
1. Update STATE.md: `status: complete`, `phase: <final phase id>`, `gate: none`, `updated: <now>`. Mark `Current state` → `Awaiting user reply: completed`. Replace `Resume recipe` with `Run complete — no further action; this thread can be archived or rerun on a new topic.`
2. Append final artifact paths to `artifacts:` with `status: final`.
3. Append a "COMPLETE" event to JOURNAL.md.
4. Rewrite the JOURNAL Active threads and Recently completed tables.

### 5f. On stop / error
- User-requested stop (e.g. `stop` reply at a gate): `status: stopped-early`. Resume recipe → `User stopped this run. Run /<command> again on a fresh slug to start over, or pass an explicit path to resume the underlying artifact directly.`
- Agent error (Write fails, agent returned malformed output the orchestrator could not recover from): `status: failed`. Resume recipe → describe what went wrong and what files were left in place.
- In both cases, append the matching event to JOURNAL.md.

### 5g. The footer the user sees at every gate
Every gate-message print MUST end with this footer (or a one-line bilingual equivalent in the
Korean half of the message if the command renders bilingually):

> _Progress saved → `progress/<date>-<slug>/<command>-STATE.md`. Your reply will be captured verbatim to `progress/<date>-<slug>/<command>-INPUTS.md` before any agent acts on it. Run `/resume` later to pick up here, or `/resume list` to see all active threads._

This is non-negotiable. The whole point of the protocol is the user's confidence that their
input is durably saved.

---

## 6. Phase IDs — listed in each command file

This protocol does not enumerate phase IDs — each command file defines its own under a
`## Progress tracking` section near the top. The shape is:

```markdown
## Progress tracking

This command follows `progress/PROTOCOL.md`. STATE file: `progress/<date>-<slug>/<command>-STATE.md`.

**Phases:**
- `starting` — before Step 1
- `<phase-id-1>` — <one-line description>
- `<phase-id-2>` — <one-line description>
- ...
- `<final phase id>` — written into `complete` status

**Gates** (each phase that pauses for user reply lists its gate ID):
- `GATE 1` (<short label>) — fires after phase `<X>`, awaits <what>
- `GATE 2` (<short label>) — fires after phase `<Y>`, awaits <what>

See `progress/PROTOCOL.md` for the write protocol (§5).
```

---

## 7. How `/resume` uses these files

The `/resume` command:
1. Reads `progress/JOURNAL.md`.
2. With no args: picks the most recently `updated:` thread whose `status:` is `awaiting-user` or `in-progress`. If none, says so and stops.
3. With `list`: prints the Active threads + Recently completed tables (no execution).
4. With `<date>-<slug>`: picks any STATE in `progress/<date>-<slug>/` that is `awaiting-user` or `in-progress`. If multiple (e.g. both `ideas-STATE.md` and `grill-me-STATE.md` are active for the same slug), prints them and asks the user to pick.
5. With `<date>-<slug>/<command>`: picks that exact STATE.
6. With `drop <date>-<slug>` or `<date>-<slug> drop`: marks every active STATE for that slug as `archived` (without executing the resume).

Once a STATE is selected, `/resume`:
1. Reads the selected STATE.md fully.
2. Reads the `## Resume recipe` section.
3. Reads the listed artifacts (the STATE block tells it which files to load).
4. Prints a one-line "Resuming `/<command>` on `<slug>` — was paused at `<gate>` waiting for `<what>`." summary.
5. **Executes the Resume recipe verbatim.** This is the contract — the command's Resume recipe must be self-contained enough that the resumed agent can act on it without any prior conversation context.

`/resume` does not invoke the original command's `.md` file directly (Claude Code does not
allow nested slash invocation). Instead, the Resume recipe is the agent's blueprint — it
tells the agent which sub-agents to call, which files to read, and which step of the original
pipeline to land on. The original command file is referenced from the Resume recipe so the
agent can `Read` it for the surrounding prose.

---

## 8. Concurrency and safety

- **No concurrent commands per (slug, command) pair.** The user cannot legitimately have two
  `/ideas` runs on the same slug in flight. If they try, the second one's entry step (5a) sees
  an active STATE and continues from it rather than starting fresh.
- **Different commands on the same slug are fine.** `/grill-me` can run while `/ideas` is paused
  at GATE 2 — they write to different STATE files.
- **JOURNAL.md is a Read-then-Write rewrite each update.** This is acceptable because the file
  stays small (Active threads is bounded by reality, Recently completed is capped at 20, Event
  log is the only growing section and entries are short). If two commands attempt to update
  JOURNAL.md at the same instant, the later writer's Read picks up the earlier writer's append
  — no conflict, but no atomic guarantee either. This plugin is single-user single-session, so
  it's fine.

---

## 9. What this protocol does NOT do

- It does not back up the actual artifacts (the `docs/`, `references/`, `context/` outputs).
  Those are the commands' responsibility. STATE.md only points at them.
- It does not interpret command semantics. The commands themselves know what their gates mean
  and what user replies are valid — STATE just captures the verbatim string.
- It does not enforce phase ordering. If a command's Resume recipe is wrong, `/resume` will
  follow it and produce wrong results. The recipe is the command's contract with `/resume`,
  and the command file is responsible for keeping it correct at every state transition.
