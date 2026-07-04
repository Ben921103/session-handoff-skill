---
name: session-handoff
description: Generate a structured handoff document when an AI work session ends, so the next session (any AI, any day) can resume without re-asking. Trigger the FULL flow only on explicit wrap-up intent — "wrap up this session", "make a handoff", "session end", "prepare to continue later" (any language). If the user only asks for a light summary ("what did we do?"), summarize in chat and ASK before writing any file.
---

# Session Handoff

AI sessions die; work shouldn't. This skill turns the current session into a handoff document plus a copy-paste resume prompt, so the next session starts working instead of asking questions.

Design principle: **continuity over memory** — never trust that the next session remembers anything. Everything it needs must be in the handoff file or in files the resume prompt tells it to read.

Scope guard: run the full flow only when the user clearly wants to close out the session. A request for a quick recap is not a handoff — answer it in chat, then offer: "Want me to save this as a handoff file for next session?"

---

## Step 0: Locate the handoff setup (first run = onboarding)

Check for `handoffs/config.md` in the project root (or `.claude/handoffs/config.md`).

- **Found**: read it. It defines the handoff directory, the resume-prompt first line, and optional memory files. Follow it.
- **Not found**: onboard — but confirm before creating anything:
  1. Confirm the project root and where config + handoffs should live (critical when the session touched multiple projects — never guess).
  2. Ask which file(s) every new session must read first (e.g. `CLAUDE.md`, `README.md`, a notes file).
  Then create the config so future runs skip this step.

Config format:

```markdown
# Handoff config
- handoff_dir: handoffs/
- always_read: ["CLAUDE.md"]   # files every new session must read first
- resume_first_line: ""        # optional override; empty = auto-generated from always_read (see Step 5)
- memory_file: ""              # optional: where lessons-learned proposals go (empty = skip Step 3)
```

**No config and user unavailable** (e.g. automated run): use defaults (`handoffs/`, `always_read: []`), and mark the handoff header `resumption-confidence: low (no always_read configured)` — a resume prompt that doesn't tell the next session what to read is a weaker guarantee, and the file must say so.

## Step 1: Scan the session, classify all work

Work from the **visible conversation plus hard evidence** — file-write records, tool outputs, files on disk. If earlier history is unavailable (long session, context compaction), do NOT pretend completeness: add `history-coverage: partial` to the handoff header and phrase accordingly ("within the visible portion of this session…").

Sort every piece of work into three buckets:

**✅ Done** — evidence required
- Format: "task name (output: file/state)", keep each item short
- Qualifies ONLY if there is an actual file-write record or explicit user confirmation. "I explained it in chat" is not done.

**🔍 Identified / not executed**
- Things discussed, discovered, or promised but never written down or acted on
- These are the items most often silently lost between sessions — list them all

**⏸ Incomplete / paused**
- Planned and started (or explicitly planned) but not finished

## Step 2: Next steps and warnings

- **Next steps**: max 3, priority-ordered. Item #1 must name a concrete starting point (which file, which command, which decision).
- **Warnings filter**: include ONLY what the next session must know to avoid mistakes — rule changes, odd states, unresolved cross-session issues. Exclude anything already written in the `always_read` files (the next session reads those anyway; duplication drifts out of date).

## Step 3: Lessons learned (only if `memory_file` is set)

Answer four questions; propose additions to the memory file (propose, don't silently write, unless the user has pre-authorized direct writes in the config):

1. Did this session violate or work around any project rule? → propose a rule update
2. Did it repeat a previously recorded mistake? → propose strengthening that record
3. Did a new effective pattern emerge? → propose recording it
4. Did a new failure mode emerge? → record as "did X, because Y it caused Z, next time do W" (the cause is mandatory — a failure record without a cause can't prevent anything)

No findings → write "none this session" and move on. Don't pad.

## Step 4: Write the handoff file

**Numbering — never overwrite**: first `ls <handoff_dir>/handoff-YYYY-MM-DD-session*.md` for today's date, then use the next free N (no files today = session1). If the target filename somehow exists, bump N again — overwriting a handoff is data loss by definition.

Save to `<handoff_dir>/handoff-YYYY-MM-DD-sessionN.md`:

```markdown
---
title: "Session handoff — YYYY-MM-DD session N"
date: YYYY-MM-DD
type: handoff
history-coverage: full | partial
resumption-confidence: normal | low (no always_read configured)
---

## Done
## Identified / not executed
## Incomplete / paused
## Next steps (priority order)
## Warnings
## Lessons learned
## Resume prompt
```

## Step 5: Output the resume prompt in chat

**First line rule (mechanical, not creative):**
- If `resume_first_line` is set in config → use it verbatim.
- Else if `always_read` is non-empty → generate exactly: `Read <files, comma-separated>, then continue the previous task.`
- Else → `Continue the previous task using the handoff file below.` followed by the handoff file path (and the handoff is already marked low-confidence).

Mandatory format — every field present:

```
<first line, per rule above>

Progress summary:
- Done: [semicolon-separated "task (output: X)" items]
- Identified but not executed: [items, or "none"]
- Incomplete: [items, or "none"]

Start with:
[task name (starting point: X)]

Warnings:
- [filtered items, or "none"]
```

---

## Quality check (before finishing)

- Every "Done" item has a file-write or confirmation behind it? (If not, demote to Identified.)
- Next step #1 concrete enough that the next session needn't ask anything?
- Warnings free of things already in `always_read` files?
- Resume prompt first line follows the Step 5 rule exactly?
- File number chosen via `ls`, not memory?

## Edge cases

- Very short session → still output the full format; empty sections say "none".
- Multiple projects touched in one session → one handoff per project root, not one merged file; confirm each root with the user.
- Light-summary request (not a wrap-up) → summarize in chat, offer to save, write nothing without a yes.

---

*v0.1 — generic edition, derived from a personal-vault handoff workflow battle-tested over 6+ weeks of daily multi-session use. The structure survived because every field earns its place: "Done requires evidence" kills wishful reporting; "Identified" is where work silently dies without it; the mechanical first-line rule is what makes resumption zero-question.*
