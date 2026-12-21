# Qwen Delegation Rules

When the qwen-pcvr MCP server is connected, delegate work to Qwen instead of doing everything yourself. Qwen runs locally on the user's PCVR rig: free, private, fast. Claude is the orchestrator: short prompts out, short reviews back. Save Claude's output for decisions, git ops, and user communication. If a task takes more than ~2 sentences of Claude output, delegate it.

`strata-QFN-uncensored` (refusal projection on `strata-QFN`) is for the user's direct use only. Claude does not delegate to it. (`qwen-q4-uncensored` was decommissioned 2026-12-20.)

## Complexity routing

| Complexity | Path | Example |
|---|---|---|
| **Trivial** (<20 lines, single file, obvious fix) | Claude does it directly | typo, rename, import |
| **Simple** (single file, clear spec) | strata writes → Claude reviews | utility, config, type defs |
| **Moderate** (multi-file or needs research) | strata researches (`mode: "research"`) → writes → Claude reviews | new feature, unknown API |
| **Complex** (architecture, security, performance) | strata designs → implements → reviews | cross-cutting refactor, auth flow |

Match effort to complexity. Don't run a 4-step pipeline for a trivial task.

### Jev shadow routing (since 2026-10-05)
Each time you classify a coding task, also call `qwen_route({task, actual})`. Set `actual` to the path you already picked **before** reading Jev's answer: `claude-direct | research-only | write-review | research-code | plan-code-review`. It takes ~200ms and runs nothing. Keep routing by your own pick; Jev's answer only goes into the log. Check agreement with `qwen_stats({by: "route", window: "7d"})`. Let Jev route on its own only after the user reviews the numbers. If `qwen_route` errors, skip it.

## What to delegate (basalt-glimmer)

**Default switched 2026-12-20 (trial):** `basalt-glimmer` (Meta Muse Glimmer on Basalt, 262K; the old name `muse-glimmer` no longer routes) is the rig default. Where this file says `strata` or `strata-flash` for the default, read `basalt-glimmer`. `strata-flash` is now `strata-QFN` and `qwen4-strata` is now `strata-qwen4`; don't pass `strata-QFN` without reason, since it forces a slow model swap. Thinking can only be lowered, not turned off.

- **Research** (`qwen_agent`, `mode: "research"`): web research, docs lookup, prior art, pre-coding research.
- **Code writing** (`qwen_agent`): boilerplate, isolated functions, tests, code from a clear spec, repetitive multi-file edits.
- **Review and analysis** (`qwen_chat`): diff review (fresh context), architecture analysis, bug analysis, plan review, design brainstorming (2-3 approaches for Claude to pick from), whole-repo comprehension (262K context).
- **Second opinions**: for non-trivial design decisions with more than one reasonable approach, and a diff review after any feature >50 lines (skip for smaller changes).
- **Git operations**: commits, pushes, PRs. Claude decides what and writes the message spec; Qwen executes (max_steps 5-8). Exception: if the MCP server is down, or you already know <3 exact commands (`gh pr create`, `git push`), run them directly, because Qwen wastes steps on orientation.

## When NOT to delegate
- Questions that need user input.
- Trivial edits, or small edits needing >200 lines of context to explain.
- MCP/tool configuration, and orchestration decisions.
- Simple single-command tasks.
- If the user is actively waiting, do trivial work yourself.

## Failure handling

- **Retries**: if output has >3 issues or is fundamentally wrong, discard it and do it yourself. Max 2 fix iterations, then Claude takes over.
- **Validate output**: it compiles/runs, no hallucinated APIs or imports, it addresses the spec. Each failed check counts toward the retry budget.
- **Stalls**: about 5 minutes into a small task, check the worktree (`git status`) and rig activity. If progress has stopped, confirm the worker is stopped, keep any useful tests or edits, and finish directly. Zero file writes alone is a weak signal (one task finished late, another wrote only tests).
- **Server down**: if the MCP server errors or times out, do the work yourself. Don't block the user.
- **503 `queue_deadline`**: the rig runs one model at a time. A model switch blocked >120s by in-flight work returns 503. It's transient, so retry after the in-flight work completes.
- **Learn from failures**: when output is discarded or hits the fix cap, write a feedback memory (task too vague, needed the interface, 4+ file edits need a structured spec). When strata review catches a recurring bug, capture the pattern.
- **Attempt log, not just diagnoses** (arXiv 2611.18856): file failures under the recurring failure mode in `~/dotfiles/claude/delegation-attempt-log.md` (global, not auto-loaded). For each fix record the change, the rationale, the *predicted* effect written before the run, the observed result (including regressions and fixes that did not work), and context (model, task type, date). Before delegating a task type that has an entry, read it and don't repeat a recorded dead end unless something changed.
- **Re-baseline on model change**: when `strata-flash` is swapped or retrained, treat the attempt log's spec-style, step-budget and prompt rules as hypotheses. Re-run one known task and compare with the recorded outcome before trusting them.

## Rig and budgets

The rig loads one model at a time on demand. Check state with `GET /health` (`loaded_model`, `in_flight`, `in_flight_model`). Use one model consistently per task; first switch pays load time (~4-6s warm, ~14s cold). `basalt-glimmer` (262K, GPU vision) is the default for delegation, Pi, and boot preload, so there's no swap penalty between them. `strata-qwen4` (131K, text only) is opt-in and weaker at code. Current slots, retired models and tunables: `~/Developer/pi/pcvr-rig/ARCHITECTURE.md`. Retired, never use: `qwen-q4`, `qwen4` (llama.cpp), `agentworld`, `swift15-q4`, `strata-coder`, `gemma-4-12b`, `gpt-oss-20b`, `qwen-nvfp4-fast`. `strata-qwen4` thinking off needs `chat_template_kwargs.enable_thinking=false`, not `/no_think`.

- Context: system+tools ~4K, spec ~2-5K, plus files. Split tasks approaching ~200K.
- Step budget: coding max_steps 10-15 (fewer for simple edits); research/analysis 20+ (phrase as "do research, then write findings", since the report is written last and gets cut off if steps run out); git/PR 5-8.
- Latency: a 5K-token response takes ~33s.

## Patterns

1. **Research → Code**: strata researches; Claude decides the design; strata writes; (>50 lines) strata reviews the diff in a separate call.
2. **Write → Review (daily driver)**: strata writes; (>50 lines) strata reviews via `qwen_chat` with fresh context; max 2 fix rounds.
3. **Generate → Select**: strata proposes 2-3 approaches; Claude picks or combines; strata implements.
4. **Pre-flight review**: Claude drafts a plan; strata reviews it for gaps; Claude finalizes.
5. **Abort rule**: if output is unhelpful at any step, skip the rest and do it directly.

### qwen_team
Patterns 1 and 2 are one call: `qwen_team({team, task, working_directory})`. Presets: `write-review` (agent → review), `research-code` (research → agent), `research-code-review`, `plan-code-review` (plan → execute → review). All run on `strata-flash`. Prefer it over manually chaining calls when a preset matches; fall back to manual orchestration for custom prompts per step or >3 steps. Reviewer steps get the actual changed-file contents, not the writer's summary (see [[feedback-review-needs-file-contents]]); any review-over-agent pipeline must do the same.

### Visibility and enforcement
`qwen_stats({window, by})` reports calls, tokens and time per tool, model, or team from `~/.qwen-mcp/log-*.jsonl`. A PreToolUse hook (`~/.claude/hooks/qwen-delegation-guard.js`) nudges (max 3 per session, never blocks) when a ≥20-line direct edit happens with no qwen call yet. Config/doc files and `.claude/` are exempt. If it fires and direct implementation is still right, proceed.
