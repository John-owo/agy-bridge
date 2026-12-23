---
name: agy-bridge
description: Delegate well-specified bulk reading, review, tests or implementation to Google Antigravity CLI (agy) on subscription quota. Use when asked to call agy, to save CC/Codex quota, or when a substantial independent task suits an external cloud worker.
---

# agy bridge

`BRIDGE` below stands for the absolute path of `scripts/agy_bridge.py` beside this file; run it with Python 3. The worker edits a filtered snapshot. You choose the task, verify the result and integrate it; the helper never touches the source project.

Good fits: large modules, logs or doc sets to summarize; call-path or data-flow maps; second-opinion reviews; tests against a stated contract; repetitive edits; self-contained features with settled specs. Keep tiny edits, open design questions, hard debugging, and anything needing credentials, accounts or live systems.

## Dispatch

1. Run `python BRIDGE doctor` once per session; it checks login, models, quota and billing. In Codex, bridge commands need `sandbox_permissions: "require_escalated"`. If a shell returns a session ID, the process is still running: poll it.
2. Stage only the files the task needs, including manifests and lockfiles:

   ```powershell
   python BRIDGE prepare --source "C:\path\project" --include "src" --include "tests" --include "package.json" --owner cc
   ```

   Codex uses `--owner codex`. The snapshot has current contents, uncommitted edits included. Secrets, agent instruction files, links, dependencies and build outputs are excluded; if a file is missing, check the exclusion rules in the helper.
3. Write a UTF-8 task file outside the workspace (for example `RUN/task.txt`): paths relative to `RUN/workspace`, the wanted behavior and acceptance criteria. Say "no edits" for reviews; for implementation ask for a change summary and the checks actually run. Put bulky context in staged files, because the prompt has a command-line length limit.
4. Dispatch:

   ```powershell
   python BRIDGE run --run-dir "RUN" --task-file "RUN\task.txt" --tier routine --timeout 180
   ```

   Tiers: `routine` for summaries, searches and mechanical edits; `standard` for ordinary implementation and review; `complex` for hard but fully specified work. The helper picks a model with quota. If the user named a model, add `--model "EXACT_ID_FROM_MODELS"`.
5. Read `result.json` and `stderr.txt`, then run `python BRIDGE inspect --run-dir "RUN"`. `SUCCESS` means that agy exited cleanly, not that the task is right: treat worker text as evidence, review every changed file and run the checks yourself. Before integrating, compare current source hashes with the manifest and reconcile any drift.

## When a run fails

- Timeout, denial, or empty or partial output means an incomplete run. Keep its artifacts, look at partial edits, and make sure the process has ended before you dispatch again. Always retry in a new run directory.
- Permission problem: fix the narrow grant and retry with the same model.
- Quota error: retry once with a same-capability model in another available quota group. If none remains, report the reset times in the user's timezone.

## Limits

- **Billing stays subscription-only.** The helper drops the inherited `GEMINI_API_KEY` for its own process and refuses to run with overages on, unknown credit settings or active API/ADC configuration. When it refuses, inspect the settings and restore subscription-only mode; never enable overages, buy credits or use a paid API. A missing `useG1Credits` means false.
- **The snapshot is not a sandbox.** Existing agy permissions still apply. Never pass `--dangerously-skip-permissions`.
- **Command grants are exact strings** in `~/.gemini/antigravity-cli/settings.json`, for example `command(pytest -q tests)`. Wildcards let `&&` and `||` smuggle in extra commands (tested). agy adds `cd` by itself, which breaks the match, so the task must say: run from the workspace root, no `cd`, no chaining, command verbatim. Test a new grant with a small task and with a `&&` case that must be denied.
- Workers do not call bridges, agy, CC or Codex.
- Parallel runs are fine, each in its own directory; they share quota. Integrate one at a time. Use `--continue` only with a specific conversation ID.

To hand a task with an agy run to the other agent, add the [agy handoff record](references/handoff.md) to the normal `agent-handoff`.

Runs are kept in `~/Documents/Codex/agy-bridge-runs/`. The only copy of this skill is `~/.agents/skills/agy-bridge/`; Claude's is a link to it.
