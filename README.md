# session-handoff

**AI sessions die; your work shouldn't.**

A Claude skill that turns the current conversation into a structured handoff document plus a copy-paste resume prompt — so the next session (any AI, any day) starts working instead of asking questions.

## Why

Every AI work session ends the same way: context is gone, and tomorrow's session starts from zero. The usual fixes — pasting old chat logs, hoping the model "remembers" — don't survive real multi-day work.

This skill packages the session instead. Three design decisions carry all the weight:

1. **"Done" requires evidence.** A task only counts as done if there's a file-write or explicit confirmation behind it. This kills wishful reporting — the #1 source of silently lost work.
2. **An explicit "Identified / not executed" bucket.** Things discussed but never written down are where work goes to die. They get their own section so the next session picks them up.
3. **A fixed first line in the resume prompt.** Every resume prompt starts by telling the next session exactly which files to read. Resumption becomes zero-question.

Battle-tested over 6+ weeks of daily multi-session use on a real knowledge-management project.

## Install

Download `session-handoff.skill` from Releases and install it in Claude (Cowork / Claude Code), or copy the `session-handoff/` folder into your skills directory.

## Use

Just say "wrap up this session" / "make a handoff" when you're done. First run confirms your project root and asks two setup questions (where to store handoffs, which files every new session must read), then saves them to `handoffs/config.md` — later runs skip straight to work.

### Config example

```markdown
# Handoff config
- handoff_dir: handoffs/
- always_read: ["CLAUDE.md", "docs/architecture.md"]
- resume_first_line: ""    # empty = auto-generated from always_read
- memory_file: "NOTES.md"  # optional; empty = skip lessons-learned
```

### What you get back

A handoff file (`handoffs/handoff-2026-07-04-session2.md`) plus a resume prompt like:

```
Read CLAUDE.md, docs/architecture.md, then continue the previous task.

Progress summary:
- Done: auth middleware refactor (output: src/auth.ts); test plan drafted (output: docs/test-plan.md)
- Identified but not executed: rate-limit bug in /api/login (needs investigation)
- Incomplete: none

Start with:
rate-limit bug (starting point: reproduce with tests/login.spec.ts)

Warnings:
- CI config changed this session — .github/workflows/test.yml now requires Node 22
```

Paste that into tomorrow's session; it starts working, not asking. Handoff numbering is collision-safe (`ls` first, next free N), long sessions with truncated history are honestly marked `history-coverage: partial`, and multi-project sessions get one handoff per project root.

## License

MIT

---

# session-handoff（繁體中文）

**AI session 會結束，但工作不該跟著消失。**

這是一個 Claude skill：在工作 session 結束時，把整段對話打包成結構化交接文件＋一段可直接複製的銜接提示詞，讓下一個 session（任何 AI、任何一天）直接開工，而不是重新問一遍。

## 為什麼

每個 AI 工作 session 的結局都一樣：context 沒了，明天從零開始。常見解法——把舊對話貼回去、賭模型「記得」——撐不過真實的多日工作。

這個 skill 改成把 session 打包。三個設計決定承擔了全部重量：

1. **「完成」需要證據。** 有檔案寫入紀錄或明確確認才算完成——擋掉最常見的美化回報。
2. **獨立的「識別但未執行」區。** 討論過卻沒寫下來的事，是工作靜默消失的地方；它們有自己的段落，下個 session 會接住。
3. **銜接提示詞的固定首行。** 每段銜接提示詞都以「先讀哪些檔」開頭，接續變成零提問。

在真實知識管理專案上，每天多場 session、連續六週以上實戰驗證。

## 安裝

從 Releases 下載 `session-handoff.skill` 安裝到 Claude（Cowork／Claude Code），或把 `session-handoff/` 資料夾複製到你的 skills 目錄。

## 使用

工作收尾時說「幫我做 session 銜接」／「wrap up this session」即可。首次執行會先確認專案根目錄，再問兩個設定問題（交接檔放哪、新 session 必讀哪些檔），存進 `handoffs/config.md`，之後直接開工。config 範例與銜接提示詞輸出範例見上方英文段。編號防覆寫（先 `ls` 再取下一號）、長對話歷史不完整會誠實標 `history-coverage: partial`、多專案 session 一專案一份交接檔。

## 授權

MIT
