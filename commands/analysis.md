---
description: Scan all files in the current project directory, extract thesis-relevant context (researcher profile, prior ideation history, recurring themes, open threads), and write structured summary files to context/ that downstream commands (/topics, /ideas) can read as steering input. Run this BEFORE /topics or /ideas when you have existing project files (prior brainstorms, drafts, notes, references) you want the ideation pipeline to build on rather than ignore. Read-only on source files; only writes to context/.
argument-hint: <optional focus or angle, e.g. "emphasize methodology preferences" — leave empty for a balanced summary>
allowed-tools: Task, Read, Write, Glob, Grep
---

You are scanning the user's current working directory to extract project context for downstream thesis-ideation commands. Optional focus from the user:

**$ARGUMENTS**

If `$ARGUMENTS` is empty, treat it as a balanced full-spectrum summary request.

## Progress tracking

This command follows `progress/PROTOCOL.md`. STATE file: `progress/<date>-<slug>/analysis-STATE.md` (the slug here is `<date>-cwd-<basename>` since `/analysis` is not topic-scoped — see Step 1 for slug computation).

**Phases:**
- `starting` — before Step 1
- `inventory` — Step 1, glob + read the project files
- `synthesis` — Step 2, context-analyzer subagent running
- `writing` — Step 3, writing the five `context/` files
- `done` — final phase, written into `complete` status

**Gates:** none. `/analysis` is single-shot — no user pauses.

`Read` `progress/PROTOCOL.md` once at the start, then follow §5a (entry), §5d (phase advances), §5e (completion). Even though there are no gates, the journal entries let `/resume list` show the run alongside the others.

## What this command does

Reads the user's project files (markdown, text, prior `/topics` and `/ideas` outputs, reference indexes, personal notes) and synthesizes them into five structured summary files under `context/`. Those files are then available for `/topics` and `/ideas` to read at the start of their pipelines, so the next brainstorm or full proposal builds on what already exists rather than ignoring it.

This is **not** literature search. It only reads files that already exist in the CWD. No `WebSearch`, no `WebFetch`.

## Folder layout written by this command

```
context/
  INDEX.md           # what was scanned, when, file count, headline description
  profile.md         # researcher profile inferred from files (subfield, populations, theories, methods, language preference)
  prior-ideation.md  # summary of prior /topics and /ideas outputs (what was kept, dropped, developed)
  themes.md          # recurring constructs, keywords, Korean-specific terms
  open-threads.md    # unresolved questions, half-formed ideas, TODOs spotted in the files
```

If `context/` does not exist, the `Write` tool will create it implicitly. If it does exist, this command **overwrites** it with a fresh snapshot — note the prior `generated:` field in frontmatter before clobbering so the user knows when the previous snapshot was taken.

## Step 1 — inventory the directory

Use `Glob` to find relevant text files in the CWD:
- Include patterns: `**/*.md`, `**/*.txt`, `**/README*`
- Exclude paths matching any of: `.git/**`, `node_modules/**`, `.claude/**`, `.claude-plugin/**`, `.gsd/**`, `.bg-shell/**`, `dist/**`, `build/**`, `.next/**`, `__pycache__/**`, `context/**` (do not scan your own output — creates feedback loops on re-runs)
- Max depth: 4 levels
- Hard cap: 100 files. If you'd exceed it, scan the first 100 (sorted by modification time, newest first) and list the rest under "files not scanned (cap reached)" in INDEX.md.

For each file found:
1. Skip if file size > 50KB (track path + size in a "skipped (too large)" list — the agent will surface these in INDEX.md so the user knows they exist but weren't read).
2. Otherwise `Read` it fully.

If the resulting inventory is empty (no relevant files in CWD), skip Step 2 and write a minimal `context/INDEX.md` noting "no prior project context found" with today's date, plus the four other files each containing a single sentence saying the file is empty because nothing was found yet. Then go to Step 4.

Compute `<date>` as `YYYY-MM-DD`. Compute `<cwd_basename>` as the last segment of the absolute path of the current working directory (for naming in INDEX.md only).

**[PROGRESS]** Define `<slug>` for this run as `<date>-cwd-<cwd_basename>`. Apply PROTOCOL §5a now — `Read` `progress/PROTOCOL.md`, check `progress/<slug>/analysis-STATE.md`, then initialize / continue / archive-and-restart per the protocol. `topic:` in STATE is the `$ARGUMENTS` value (or `""` if empty). `target_file:` is `""` (analysis has no target). Set `phase: inventory` once Step 1 begins and update STATE after the glob completes.

## Step 2 — invoke context-analyzer

Build a single payload string for the agent in this exact shape:

```
USER_FOCUS: <$ARGUMENTS verbatim, or "none — balanced summary">
GENERATED_DATE: <YYYY-MM-DD>
CWD_BASENAME: <last segment of cwd>

FILE_INVENTORY:
- <relative path 1> (<size bytes>)
- <relative path 2> (<size bytes>)
- ...

SKIPPED_FILES (too large):
- <path> (<size>)
- ...

FILES_NOT_SCANNED (cap reached):
- <path>
- ...

FILES:
<file path="<relative path 1>">
<verbatim contents of file 1>
</file>

<file path="<relative path 2>">
<verbatim contents of file 2>
</file>
...
```

Invoke the `context-analyzer` subagent with that payload. It will return a single markdown blob containing five `## FILE: <name>` blocks, each holding the body to be written verbatim into `context/<name>`.

**[PROGRESS]** Set STATE `phase: synthesis` before invoking, then `phase: writing` once the agent returns. Append events to JOURNAL per PROTOCOL §5d.

## Step 3 — write the five files

Parse the agent's output. For each `## FILE: <name>` block, extract the body (everything between the header line and the next `## FILE:` header, or end of output) and write it to `context/<name>`. Prepend YAML frontmatter to each file:

```yaml
---
generated: <YYYY-MM-DD>
source: /analysis
focus: <$ARGUMENTS verbatim, or "balanced">
files_scanned: <number of files actually read>
files_skipped_size: <number skipped for size, or 0>
files_not_scanned_cap: <number not scanned due to 100-file cap, or 0>
---
```

Write each of the five files exactly once: `INDEX.md`, `profile.md`, `prior-ideation.md`, `themes.md`, `open-threads.md`. Do not skip any — if the agent returned an empty body for one, write the file with a single sentence "No content extracted from the scanned files for this section." rather than omitting the file. Downstream commands expect all five to exist.

**[PROGRESS]** Apply PROTOCOL §5e now — update STATE `status: complete`, `phase: done`, append all five `context/*.md` paths to `artifacts:` with role `context` and status `final`, update JOURNAL Active threads → Recently completed, append "COMPLETE" event.

## Step 4 — final user message

Print a 5-8 line summary in both languages (English on top, Korean below):

```
# Context snapshot / 프로젝트 컨텍스트 정리

I scanned <N> files in your project directory and wrote a five-file context summary to:
`context/`

- `INDEX.md` — <one-line preview taken from the agent's INDEX headline>
- `profile.md` — <one-line preview>
- `prior-ideation.md` — <one-line preview>
- `themes.md` — <one-line preview>
- `open-threads.md` — <one-line preview>

<If files were skipped for size or capped:> Note: <K> files were skipped for size and <M> were not scanned due to the 100-file cap. See `context/INDEX.md` for the full list.

`/topics` and `/ideas` can read this folder on their next run to steer toward what you've already built — point them at it explicitly with "use context/" in your topic argument, or refresh the snapshot first with `/analysis <new focus>`.

---

프로젝트 디렉터리 내 <N>개 파일을 스캔하고 다음 경로에 5개의 컨텍스트 요약 파일을 작성했습니다:
`context/`

<같은 5개 파일 한국어 한 줄 미리보기>

이후 `/topics` 또는 `/ideas` 명령을 실행할 때 `context/`의 내용을 참고하여 기존 작업과 일관된 방향으로 진행할 수 있습니다.
```

Then a numbered next-step list, last option always "Other":
1. Run `/topics <topic>` — pass `use context/` in your topic if you want explicit steering from this snapshot
2. Run `/ideas <topic>` — same; the planner will read `context/profile.md` and `context/open-threads.md` for grounding
3. Refresh with a different emphasis — `/analysis emphasize Korean-specific constructs`
4. Other

---

## Rules

- **Read-only on the source files.** This command never edits or deletes the files it scans. It only writes to `context/`.
- **No literature search.** Do not invoke `WebSearch`, `WebFetch`, or any tool other than `Glob`, `Read`, `Write`, `Task`.
- **No fabricated content.** If a file's intent is unclear, the agent records that in `open-threads.md` rather than inventing context. The agent's spec enforces this.
- **Overwrite on re-run.** Subsequent `/analysis` runs replace the five files in `context/` with a fresh snapshot. The user controls when to refresh — you do not need to ask for confirmation before overwriting, but the `generated:` frontmatter field always reflects the current run.
- **Skip your own output.** `context/**` must be excluded from the scan glob. Otherwise the second run reads the first run's summary and feeds it back into the analyzer, which compounds noise.
- **Bounded scan.** Hard cap 100 files, max depth 4, skip files > 50KB individually. If the cap is hit, list the not-scanned files in `INDEX.md` so the user knows what's missing.
- **Keep narration tight.** One short sentence per phase ("Found 14 files; reading them.", "Agent returned five blocks; writing to `context/`.").
- **Bilingual final message.** English on top, Korean below — same pattern as the other two commands in this plugin.
- **Progress tracking is mandatory.** Even with no gates, write STATE on entry and on completion per `progress/PROTOCOL.md` §5a and §5e. `/resume list` should be able to see the run.
- **On failure** (e.g. `Write` to `context/` fails because the directory is read-only): apply PROTOCOL §5f — update STATE `status: failed`, write a Resume recipe that names what's wrong, append a `FAILED` event to JOURNAL, then stop and report to the user.
- If `Write` fails because the user's CWD is read-only, stop and report — do not silently relocate the output.
