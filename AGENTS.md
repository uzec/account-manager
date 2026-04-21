Do not use 'git commit' command until explicitly asked.

## CHANGELOG

`CHANGELOG.md` records what changed and why, newest first, one section per commit, in Simplified Chinese like the README. Record each change under `## 未提交` as it is made.

- **Tidying:** before a commit (for example when asked to tidy the CHANGELOG), check `## 未提交` against the actual change (`git diff`). Every sub-item must match one change in the diff; delete the ones that don't (usually unchanged parts, the full picture after the change, or process). Add what the diff has and the entries lack. Numbers must match the code, and the wording must not claim more than was done. Then rename the heading to the commit's title (e.g. `## Beta N: <摘要>`).
- **Tone:** an objective record. Don't address the reader (no "你"), and no chatty asides. Decisions the user has to make go in the conversation, not here.
- **Only the changed result:** write what the changed part is like now, with what it was before, or why, in one parenthesised sentence when needed. No process ("先……再……", "发现……于是……", "试了……", the debugging story). No full picture after the change either: the README holds that, and the entry points there in a phrase.
- **One change, one sub-item:** one entry per change, its bold title stating the result, with where it lives in parentheses (file, message, function). Under it, one sub-item per change, one or two sentences each. A change is one thing `git diff` shows: a behavior, a number or default, an interface or file that moved, whether existing `.am` files still open and keep their settings. Many changes, many sub-items; a change with a single point is the title line alone, with no sub-items.
- **No padding:** these aren't changes and don't get written: unchanged parts (unless a reader would assume they changed, e.g. old `.am` files still open); per-item appearance and algorithm details, which the code and its comments hold; lists of functions and call sites; mechanical edits such as added fields, renames or formatting; anything that repeats the title. A refactor or formatting pass that keeps behavior is one line saying what was merged into what; how that was shown goes under `实测`.
- **Measurements:** the conclusion only, with its source (a test, a command).
- **Each section ends with these, in this order** (leave out what doesn't apply):
  - `实测`: one line per run, "date, conditions, result", key numbers only, before → after. Give the date only, not a time of day, and name the machine generically ("CI runner", "development machine"): no model, memory, OS or tool point release, screen, path, network, location, account name or real balance.
  - `测试新增 N 个`: one line per area, "area N 个：what it guards against". Don't list what each test checks. Existing tests adjusted along the way aren't mentioned unless what they guard changed.
  - `文档`: which documents changed, and which parts.
  - `合计` (every section has it, last): N .rs files changed (M new), lines added and removed; data and config files by name, or "无"; dependencies unchanged, or what was added or removed; tests from A to B (the pass count of `cargo test`). "没有改代码" when no code changed.
