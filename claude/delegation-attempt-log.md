# Qwen / Pi Delegation Attempt Log (global)

Applies to every project and to Pi runs. Not auto-loaded: read it before delegating a task type listed here; append after each delegation or retro.

Format borrowed from arXiv 2611.18856 (Self-Improvement Memory): group by recurring failure mode, and under each keep every attempt with prediction written BEFORE the run and observed result after, including regressions and non-fixes. Don't log rejected ideas that were never run. Seeded 2026-11-18 from the enhancerForReddit memory `feedback_delegate_approach_to_qwen.md` (Qwen = qwen-q4, Oct 2026; re-baseline if the model changes).

## FM1: Qwen run blows context or step budget before finishing
- **Attempt (2026-10-07):** named the fixtures folder in the task text. Predicted: Qwen finds the right fixture fast. Observed: context blown at step 0. **Dead end** — never name that folder; tell Qwen not to open/cat/grep the big .html fixtures and to truncate all output.
- **Attempt (2026-10-07):** "prove red" as ONE python command with a `finally:` restore, plus a step budget ("commit by step 35"). Predicted: no more step-limit runs. Observed: runs finished in 15–45 steps. **Worked.**
- **Attempt (2026-10-07):** raise max_tokens to 32768 and instruct "a few sentences of thinking, then a tool; small edits" after one run spent its whole per-turn output budget reasoning on a hard two-file change. Observed: no recurrence in that session. **Worked (single observation).**
- **Attempt (2026-12-15, strata-flash, vaporTracker):** plan quoted a JS line whose regex held non-breaking spaces; max_steps 15. Predicted: finishes. Observed: finished background.js, then spent the remaining steps hexdumping that line. **Dead end.**
- **Attempt (2026-12-15, strata-flash, vaporTracker):** plan said "never retype those regex lines, edit only the named lines, don't investigate non-breaking spaces"; max_steps 45. Predicted: completes. Observed: all 6 sections done in 39 steps, tests passed. **Worked (single observation).**

## FM2: Qwen takes destructive or unsupported actions
- `git stash -u` used despite untracked user files → forbid `git stash` explicitly in the brief.
- `rm` is blocked for Qwen → Claude does file deletion.

## FM3: Delegated tests that can't fail
- **Attempt (2026-10-06, imgur/pastebin embeds):** list the mutations the reviewer will apply in the spec's acceptance section. Predicted: Qwen writes tests that can fail. Observed: Claude's independent mutation check caught 10 of 11; the miss was a behaviour absent from the spec's own table. **Mostly worked** — every behaviour must be a spec table row.
- **Open:** one hard diff (iPhone theme proxy) had two real gaps its tests missed, so non-trivial diffs still need a human-level read by Claude.

## FM4: Claude pre-writes code for Qwen to retype
- **Attempt (live-comment-preview, 2026-10-06):** prototype first, then generate a copy-paste plan. Observed: 27K Qwen tokens byte-identical to the prototype, no Claude token savings. **Dead end.** Replaced by delegating the approach (spec + behaviour tables + acceptance checks); that worked on imgur/pastebin with no fix round. **Not yet tested:** a feature with no existing structure to extend.

## Not a Qwen failure (don't log as one)
- A run that goes quiet may be queued behind the user's own use of the rig (one model at a time). Check before stopping it.
