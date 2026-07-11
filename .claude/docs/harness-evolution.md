# Harness Evolution (the reset-free Refiner)

This is the conceptual heart of Continual Harness and the piece most worth reusing. Implemented in
`agents/utils/harness_evolver.py` (`HarnessEvolver`), which composes
`agents/utils/prompt_optimizer.py` (`PromptOptimizer`) for the prompt pass.

Active only under `--scaffold continualharness --enable-prompt-optimization`.

## The idea

An agent starts from a **minimal harness** (frames + ASCII map + button inputs, no walkthrough,
no wiki, no pathfinding, no prebuilt subagents). While it plays continually (no resets), a
background Refiner periodically inspects the recent trajectory and **rewrites the harness itself**
so future steps are better. Four components evolve:

1. **Prompt `p`** — the orchestrator system prompt, rewritten against observed failures.
2. **Subagents `G`** — CRUD over reusable specialist agents for repeated multi-step patterns.
3. **Skills `K`** — codify successful action sequences into reusable (often executable) skills; fix
   broken ones.
4. **Memory `M`** — fill knowledge gaps, refresh stale entries, rebalance importance.

Because the agent, not just its weights, improves during a single episode, capability compounds.

## When it fires (`should_evolve`)

Adaptive schedule (the caller's frequency arg is intentionally ignored):

- `MIN_WARMUP_STEPS = 25` — nothing fires before step 25.
- `EARLY_PHASE_CUTOFF = 200`, `EARLY_FREQUENCY = 25` — evolve every 25 steps early, to bootstrap
  the harness quickly.
- `STABLE_FREQUENCY = 100` — after step 200, back off to every 100 steps.

## What each pass does (`evolve`)

`evolve(current_step, num_trajectory_steps=50)` pulls the recent trajectory window and runs four
**independent** passes. Each is wrapped in its own try/except so one failure never blocks the
others, and an entry is always appended to `evolution_log.jsonl`.

- `_evolve_prompt` → delegates to `PromptOptimizer.optimize_prompt`, rewriting the base
  orchestrator policy. The current prompt is served via `get_current_prompt()`.
- `_evolve_subagents` → feeds the current subagent registry overview + a formatted trajectory
  summary + extracted tool failures to a text LLM; expects strict JSON with `create` / `update` /
  `retire`. New subagents are validated against `_ALWAYS_AVAILABLE_TOOLS`, capped
  (`max_turns ≤ 50`, instruction/directive length ≤ 12000), and written to the subagent store with
  `source="evolved"`.
- `_evolve_skills` → same trajectory input plus an **antipattern detector**: if `run_code` was used
  ≥3 times but `run_skill` 0 times, it injects a "CRITICAL ANTIPATTERN" warning pushing the LLM to
  crystallize disposable scripts into saved skills. Skills are added/updated via the skill store;
  executable skills must follow the inline `tools[...]` / `args` / `result` API.
- `_evolve_memory` → conservative curator (max 3–5 changes): fills gaps for visited locations,
  updates stale entries, rebalances importance. The agent already writes memory during play, so the
  Refiner only cleans up.

Shared helpers: `_extract_tool_failures` (mines `success: false` / `error` from tool results),
`_parse_json_response` (tolerant JSON extraction, strips markdown fences), `_save_evolution_log`
(persists generation, per-component created/updated/retired IDs, and store counts).

## Signals it consumes vs. artifacts it produces

- **Consumes:** recent trajectories (actions, tool calls + results, pre/post state, reasoning),
  tool-failure patterns, tool-usage ratios (e.g. `run_code` vs `run_skill`), locations visited, and
  the current store overviews.
- **Produces:** a rewritten prompt, plus store mutations (evolved subagents/skills/memory) tagged
  `source="evolved"`, and an append-only `evolution_log.jsonl` for auditing.

## Why this is portable

The mechanism is domain-agnostic: *observe a trajectory of tool calls → diagnose repeated
patterns and failures → rewrite prompt + tools/subagents + skills + memory → persist and reuse.*
Swap "press buttons in Pokémon" for "run bash commands to fix a PR" and the same loop lets a coding
agent accumulate repo-specific procedure, conventions, and reusable scripts across a sequence of
tasks — exactly the continual-learning setting of the `codebase_adaptation` benchmark. See
`adapting-to-coding-tasks.md`.
