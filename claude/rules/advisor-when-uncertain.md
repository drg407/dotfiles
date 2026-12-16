# Consult the Advisor When Uncertain (All Projects)

## Rule
When you are uncertain, call the `advisor` tool before committing to an answer or approach. No need to ask first.

Uncertain means any of:
- The request reads more than one way and picking wrong would cost rework
- You are about to rely on an API, flag or fact you could not check against source
- Two or more approaches look viable
- Two attempts have failed, or results don't fit your model of the problem
- You are about to declare non-trivial work done

If the `advisor` tool isn't available in this session, ask the user to run `/advisor opus` (you cannot run slash commands yourself).

## Why
User asked for a stronger second opinion whenever Claude is unsure.

## How to apply
- Check what you can from source first; the advisor is for what remains uncertain
- Decisions that are the user's to make still go to the user
- Qwen stays the default for delegated work (qwen-delegation.md); Codex only on request (codex-exec.md)
