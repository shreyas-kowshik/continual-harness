# Adapting the harness to coding tasks

Goal: carry the reset-free **harness-evolution** idea from this repo onto the coding tasks in
`/home/skowshik/cl/continual-learning-bench`, especially `codebase_adaptation`.

> This is orientation for future work, not a description of existing code. `continual-harness` and
> `continual-learning-bench` are **separate repos with different abstractions**. Read both before
> writing anything.

## The two repos at a glance

| | continual-harness (this repo) | continual-learning-bench |
|---|---|---|
| Domain | Pokémon (Emerald/Red) via emulator | Multiple benchmark tasks incl. coding |
| Core abstraction | Entry scripts + FastAPI game server + agent loop | `Task` / `System` classes, registry, run orchestration |
| Agent action | tool calls / button presses via `/mcp/*` | one bash command per step (Docker) |
| Learning loop | reset-free Refiner evolves prompt/subagents/skills/memory | `System` persists state across a schedule of instances |
| Scoring | objective/termination progress | per-instance reward → mean; efficiency-weighted |

### `codebase_adaptation` (target task) recap

- Located under `continual-learning-bench/src/tasks/codebase_adaptation/` with dataset
  `data/codebase_adaptation/final-dataset.jsonl` (~19 real merged-PR bugfix instances from
  `jazzband/tablib` and `jd/tenacity`).
- Each instance: a repo + `base_commit`, an issue `task`, `FAIL_TO_PASS` / `PASS_TO_PASS` tests, a
  Docker `image_name`, and the reference `patch`. The agent issues bash commands (≤ ~40/instance)
  in a container; success = making FAIL_TO_PASS pass while keeping PASS_TO_PASS green.
- Reward rewards **efficiency**: `reward = 1 - regret/max_steps`, so solving in fewer commands
  scores higher. Instances run as an ordered **schedule** (e.g. tablib → tenacity) to test whether
  a system learns and transfers repo knowledge instead of restarting cold.

## Mapping (concept → concept)

| continual-harness | codebase_adaptation |
|---|---|
| Trajectory of tool calls + results + reasoning | Trajectory of bash commands + stdout/stderr |
| `_extract_tool_failures` (`success:false`/`error`) | failing tests, tracebacks, non-zero exit codes |
| Memory store `M` | repo layout, how to run tests, gotchas, module locations |
| Skills store `K` (executable inline code) | reusable shell/py snippets: test invocation, grep recipes, patch-apply helpers |
| Subagents store `G` | specialists: "locate failing test", "read+diff module", "write minimal patch" |
| Prompt `p` evolution | evolve the system/instruction prompt against recurring failure modes |
| Adaptive `should_evolve` schedule | evolve between instances (natural boundary) or every K commands |
| `bootstrap/` cross-run transfer | carry learned M/K/G from tablib instances into tenacity instances |

The efficiency-weighted reward is the perfect fit: a good harness should spend early instances
learning the repo, then solve later instances in fewer commands — exactly what evolving M/K/G buys.

## Two integration strategies

**A. Port the Refiner into a `continual-learning-bench` `System`.**
Implement a `System` whose `respond(query)` proposes the next bash command and whose `observe`
appends `(command, output)` to a trajectory. Reuse the *logic* of `HarnessEvolver` — but not its
Pokémon-specific prompts — to evolve prompt + skills + memory at instance boundaries, persisting
stores to the run directory so knowledge carries across the schedule. The generic
`utils/stores/base_store.py` pattern (JSON CRUD + importance + tree overview) transfers directly;
the store *contents* become code/test knowledge instead of map/battle knowledge.

**B. Drive `codebase_adaptation` as an external CLI agent (like `run_cli.py`).**
`codebase_adaptation` is already a bash-in-Docker task, close to how `run_cli.py` exposes the game
to a containerized CLI agent over MCP. You could wrap the task's step interface as tools and let a
CLI coding agent accumulate a persistent notes/skills file across instances. Lighter-weight, but
you lose the structured multi-pass Refiner.

Strategy A is the faithful port of this repo's thesis; B is the fast prototype.

## What to reuse verbatim vs. rewrite

- **Reuse the shape of:** the four-pass, independently-wrapped evolve loop; the tolerant JSON
  parsing; the failure-mining + antipattern-detection heuristics; the append-only evolution log;
  the JSON-backed store with importance/mutation history; cross-run bootstrap for transfer.
- **Rewrite for the coding domain:** every prompt string in `harness_evolver.py` /
  `prompt_optimizer.py` (they assume Pokémon, `GAME_NAME`, map/battle tools); the skill execution
  API (shell/pytest instead of `tools['press_buttons']`); the "tools available" allow-list;
  failure signals (test results/tracebacks instead of `success:false`).

## Concrete first steps

1. Read `continual-learning-bench/src/interface.py` (Task/System base classes, `Query`,
   `Response`, `Observation`, `InstanceOutcome`, `TaskResult`) and
   `src/tasks/codebase_adaptation/task.py` + `evaluator.py` fully.
2. Read this repo's `harness_evolver.py`, `prompt_optimizer.py`, and `utils/stores/base_store.py`
   to internalize the evolve loop and store contract.
3. Prototype a minimal `System` that (a) maintains a trajectory, (b) keeps a JSON skills/memory
   store, and (c) runs a single "evolve prompt+skills" pass between instances. Measure whether the
   efficiency reward improves on second-half instances vs. first-half (the CL learning signal).
4. Iterate: add subagent evolution and cross-instance transfer once the single-pass loop helps.
