# Architecture

How a run is wired together, end to end. Two entry points share the same game server.

## Client / server split

```
run.py / run_cli.py  (orchestrator process)
        │  spawns subprocesses
        ├── server/app.py            FastAPI game server (default port 8000)
        │     ├── EmeraldEmulator (mGBA)  or  RedEmulator (PyBoy)
        │     ├── HTTP: /health /state /action /checkpoint /backup /termination_condition
        │     ├── MCP tools: /mcp/get_game_state /mcp/press_buttons /mcp/navigate_to
        │     │              /mcp/process_memory /mcp/process_skill /mcp/process_subagent
        │     │              /mcp/complete_direct_objective /mcp/replan_objectives ...
        │     └── WebSocket /ws  → live frames
        ├── frame server (port+1)    lightweight frame streaming for the web UI (/stream)
        └── agent
              ├── run.py:      agents/PokeAgent.py (in-repo VLM agent)
              └── run_cli.py:  Docker container running an external CLI agent (Claude/Gemini/Codex/
                               Hermes) that talks to the server through an MCP SSE proxy
                               (server/cli/pokemon_mcp_server.py, stdio ↔ HTTP)
```

`run.py` runs the harness *inside* this repo (you control the agent loop and evolution).
`run_cli.py` treats an off-the-shelf coding CLI as the agent; the harness is exposed to it as MCP
tools, and a termination monitor thread stops/restarts based on `--termination-condition`.

## The agent loop (PokeAgent)

Per step: fetch game state (`/mcp/get_game_state` → formatted text + screenshot) → build prompt
(system prompt + memory/skills context + trajectory window) → call the `VLMBackend` → execute the
returned tool calls against `/mcp/*` → append to the trajectory. Repeat until objective/termination.

Tool availability is not fixed: `agents/tools/registry.py::build_tools_for_scaffold(scaffold)`
returns the tool set for the active scaffold. Expert scaffolds get pathfinding + walkthrough +
wiki + built-in subagents; `continualharness`/`simple` deliberately do not, so the agent must
learn to build those capabilities itself.

## Stores (learned state)

All three subclass `utils/stores/base_store.py` — a JSON-backed CRUD store keyed by `id`/`path`,
with `importance`, `mutation_history`, timestamps, caching, and a `get_tree_overview()` summary.

- `utils/stores/memory.py` — long-term game knowledge (locations, events, team state).
- `utils/stores/skills.py` — reusable behaviors; a skill may carry executable inline Python run via
  the `run_skill` tool (API: `tools['press_buttons'](...)`, `tools['get_game_state']()`, `args`,
  set `result`).
- `utils/stores/subagents.py` — definitions of custom subagents (name, handler_type, allowed
  tools, system instructions, directive, return condition), executed by the subagent executor.

The agent mutates these live via `process_memory` / `process_skill` / `process_subagent` tools;
the Refiner also mutates them (see `harness-evolution.md`).

## Subagents

`agents/subagents/` holds specialists (battler, planner, reflect, verify, summarize, gym/red
puzzle). Specs and allowed-tool lists live in `agents/subagents/utils/registry.py`; execution and
history windowing in `agents/subagents/utils/`. Built-in subagents are available to `pokeagent`;
`continualharness` grows its own via evolution into the subagent store.

## Objectives

`agents/objectives/` defines `DirectObjective` items (id, description, action_type, category,
target, completion_condition, priority). Emerald has ~214 story + ~55 battling objectives
(`all_obj_categorized.py`); Red has its own set. Selected with `--direct-objectives`
(`categorized_full_game` or `autonomous_objective_creation`) and `--direct-objectives-start`.
Completion is signaled with the `complete_direct_objective` tool.

## Data persistence

`utils/data_persistence/run_data_manager.py` lays out per-run directories:

- `.pokeagent_cache/{run_id}/` — `checkpoint.state`, `cumulative_metrics.json`, `memory.json`,
  `skills.json`, `subagents.json`, `evolution_log.jsonl`, and `bootstrap/` (artifacts to seed the
  next run, including any `EVOLVED_ORCHESTRATOR_POLICY.md`).
- `run_data/{run_id}/` — `agent_logs/`, `end_state/` (incl. `videos/` when `--record`),
  `prompt_evolution/`, `metadata.json`.

Checkpoints/backups: `--load-checkpoint` resumes a run; `POST /backup` + `--backup-state` snapshot
and restore; `--bootstrap-from PATH` imports learned artifacts across independent runs (transfer).

## LLM backends & metrics

`utils/agent_infrastructure/vlm_backends.py` is a single `VLMBackend` facade over OpenAI,
Anthropic, Google Generative AI, Vertex, and OpenRouter, handling per-provider tool schemas.
`cli_agent_backends.py` wraps external CLIs. Token/cost accounting is centralized in
`utils/data_persistence/llm_logger.py`; session readers under `utils/metric_tracking/` parse each
backend's logs. Route new model calls through the facade so metrics stay complete.
