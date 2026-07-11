# Code Flow & Mental Models

A guided walkthrough of how `continual-harness` executes, end to end. Read this top-to-bottom
once to build a mental model, then use the "Where to look for X" index at the bottom as a map.

All references are `file:line` against the repo as of this writing; line numbers drift, so treat
them as starting points and confirm by reading.

---

## 0. The one-paragraph mental model

There are **two processes that talk over HTTP**: a **game server** (owns the emulator) and an
**agent** (decides what to do). The server exposes the game as REST + `/mcp/*` tools and runs the
emulator in a frame-stepped loop. The agent repeatedly: reads game state → asks an LLM what to do →
calls tools on the server → logs the step. In the flagship `continualharness` mode, every N steps a
**Refiner** rewrites the agent's own prompt/subagents/skills/memory from the recent trajectory.
Two entrypoints wire this up: `run.py` (agent lives *in this repo*) and `run_cli.py` (agent is an
external CLI like Claude Code, running in Docker, reaching the server through an MCP proxy).

```
┌────────────────┐   HTTP  /state /action /mcp/*   ┌──────────────────────┐
│     AGENT      │ ──────────────────────────────▶ │     GAME SERVER      │
│ PokeAgent or   │ ◀────────────────────────────── │  server/app.py       │
│ external CLI   │   state text + screenshot        │  + emulator (mGBA/   │
└────────────────┘                                  │    PyBoy) frame loop │
                                                     └──────────────────────┘
```

---

## 1. Process & thread topology

`run.py` (or `run_cli.py`) is the **orchestrator process**. It spawns subprocesses and then either
runs the agent in-process (`run.py`) or supervises a container (`run_cli.py`).

```
orchestrator process (run.py)
├── subprocess: python -m server.app --port P        ← the game server
│     ├── main thread:      game_loop()  (emulator frame stepping)   server/app.py:769
│     ├── daemon thread:    run_fastapi_server() (uvicorn, port P)    server/app.py:911
│     └── daemon thread:    periodic_milestone_updater()              server/app.py:445
├── subprocess: python -m server.frame_server --port P+1   ← live frame stream for web UI
└── in-process: PokeAgent.run()  (the agent loop)          agents/PokeAgent.py:2997
```

For `run_cli.py`, the last item is replaced by:
```
├── subprocess: MCP SSE proxy  (server/cli/pokemon_mcp_server.py)   run_cli.py:392
└── supervised: Docker container running an external CLI agent      run_cli.py:635
      + daemon thread: termination_monitor()                        run_cli.py:482
```

Key idea: **the emulator only advances in the server's main-thread `game_loop`**. Everything the
agent does is an HTTP request that either reads cached state or *enqueues* an action; the loop
consumes the queue frame by frame. This decoupling is why the agent must wait for actions to drain
(`_wait_for_actions_complete`, `agents/PokeAgent.py:2140`).

---

## 2. Entrypoint A — `run.py` (in-repo VLM agent)

`main()` at `run.py:291`. Flow, in order:

1. **Parse args** (`run.py:293–362`). Scaffold choices come from `CUSTOM_AGENT_CONFIGS`
   (`run.py:16–90`): `pokeagent`, `simple`, `simplest`, `continualharness`, `autonomous_cli`,
   `vision_only`. Each maps to a module/class and capability flags
   (`use_backend`, `supports_prompt_optimization`, …).
2. **Set `GAME_TYPE` env immediately** (`run.py:367`). This must happen *before* importing anything
   from `agents/`, because `agents/prompts/paths.py` reads `GAME_TYPE` at module import time.
3. **Resolve first objective** for run naming (`run.py:381`, `agents.objectives.get_first_objective_info`).
4. **Create the run** (`run.py:396`, `initialize_run_data_manager`). The **client owns the run_id**;
   it is handed to the server via the `RUN_DATA_ID` env var. `save_metadata` records argv + args.
5. **Optional pre-run mutations**:
   - `--backup-state` → `restore_cache_from_backup` then force `--load-checkpoint` (`run.py:430`).
   - `--clear-memory` → zero out `memory.json` (`run.py:449`).
   - `--bootstrap-from` → `bootstrap_stores(...)` imports prior skills/memory/subagents and an
     evolved prompt; sets `BOOTSTRAP_ACTIVE=1` and `args.bootstrap_prompt_path` (`run.py:466`).
6. **Start the server** (`start_server`, `run.py:106`): launches `python -m server.app`, passing
   `--port`, `--game`, `--record`, and either `--load-state`/checkpoint. Env carries `RUN_DATA_ID`,
   `LLM_SESSION_ID`, `GAME_TYPE`, and — for `simple`/`simplest`/`continualharness` —
   `EXCLUDE_BUILTIN_SUBAGENTS=1`. **Single-writer metrics:** the server sets
   `LLM_METRICS_WRITE_ENABLED=true`; the client then sets it to `false` (`run.py:494`). Sleeps 3s.
7. **Start the frame server** on `port+1` (`start_frame_server`, `run.py:196`).
8. **Start the agent** (`start_custom_agent`, `run.py:212`): dynamically `__import__`s the agent
   module/class, builds kwargs (server_url, model, backend, scaffold, prompt-optimization window,
   bootstrap paths), instantiates it, and calls `agent.run()` (`run.py:285–288`).
9. **`finally`**: terminate server + frame server subprocesses (`run.py:530`).

---

## 3. The game server — `server/app.py`

Entered as `__main__` at `server/app.py:5007`; real work starts near `server/app.py:4638`.

### 3.1 Startup
- Parse args, build the emulator via `setup_environment` (`server/app.py:578`) into the module
  global `env` (an `EmeraldEmulator` or `RedEmulator`).
- Optionally `load_state` (`server/app.py:4820`) and mark the `GAME_RUNNING` milestone.
- Start `periodic_milestone_updater` (daemon) and `run_fastapi_server` (daemon uvicorn), then call
  `game_loop()` on the **main thread** (`server/app.py:4849–4889`).

### 3.2 The frame loop — `game_loop` (`server/app.py:769`)
Runs while `running`. Each iteration:
1. `handle_input` (`server/app.py:627`) — noop-ish in server mode.
2. **Action-queue state machine** (`server/app.py:783–878`): actions have hold/release frame
   budgets from `SPEED_PRESETS`. The loop holds `current_action` for `hold` frames, then releases
   for `release` frames, then pops the next item from `action_queue`. A `WAIT` action presses
   nothing but consumes time. `step_count` increments **only when an action completes**
   (`server/app.py:889`).
3. `step_environment(actions_pressed)` (`server/app.py:633`) advances the emulator.
4. `update_display`, FPS logging, then `time.sleep(1/current_fps)` (dialog runs at 2× speed).

Mental model: the agent's `press_buttons` call returns almost immediately after *enqueuing*; the
real button-holding happens asynchronously here.

### 3.3 HTTP + MCP surface
FastAPI routes are declared throughout `server/app.py`. Categories:
- **Lifecycle / state:** `/health`, `/status`, `/state` (comprehensive state, `:1380`),
  `/screenshot`, `/checkpoint`, `/backup`, `/termination_condition` (`:2289`).
- **Streaming:** `/stream` (web UI), `/ws/frames` websocket (`:1058`), `/agent_stream`.
- **MCP tools (agent-facing):** `/mcp/get_game_state` (`:2821`), `/mcp/get_map_data` (`:2981`),
  `/mcp/press_buttons` (`:3116`), `/mcp/navigate_to` (`:3545`), `/mcp/complete_direct_objective`
  (`:3217`), `/mcp/replan_objectives`, and the store CRUD tools `/mcp/process_memory` (`:3673`),
  `/mcp/process_skill` (`:3711`), `/mcp/process_subagent` (`:3749`), plus expert tools
  `/mcp/lookup_pokemon_info` (`:3775`), `/mcp/get_walkthrough` (`:3930`).

The store CRUD endpoints read/write the same JSON stores the agent and Refiner use (see §6.2).

---

## 4. The agent — `agents/PokeAgent.py`

### 4.1 Construction — `PokeAgent.__init__` (`agents/PokeAgent.py:180`)
Sets up everything the loop needs:
- Scaffold flags: `include_builtins` is false for `simple`/`simplest`/`continualharness`
  (`:206`); this + `EXCLUDE_BUILTIN_SUBAGENTS` control which tools/subagents exist.
- **`self.runtime = PokeAgentRuntime(...)`** (`:222`): a small state machine that owns the step
  counter and history. It is wired with callbacks — `publish_history=self._add_to_history`,
  `publish_function_result=self._store_function_result_for_context`,
  `on_step_change=lambda step: setattr(self,"step_count",step)`. The runtime is the source of truth
  for "what step are we on" (`peek_next_step`, `claim_step`).
- **System prompt selection by scaffold** (`:230–241`): continualharness → CONTINUAL_HARNESS prompt;
  simplest → SIMPLEST; simple/no-builtins → SIMPLE; else POKEAGENT.
- **`self.mcp_adapter = MCPToolAdapter(server_url)`** (`:244`) — the HTTP client (see §4.4).
- **`self.tools = self._create_tool_declarations()`** (`:248` → `build_tools_for_scaffold`,
  `:390`) then **`self.vlm = VLM(backend, model, tools, system_instruction)`** (`:249`).
- `self.llm_logger` (`:260`), and `self.executor = SubagentExecutor(...)` (`:263`) for running
  built-in/custom subagents.
- **Optimization wiring** (`:283–309`): if enabled and scaffold is `continualharness`, build a
  `HarnessEvolver` (and expose its inner `prompt_optimizer`); otherwise build a bare
  `PromptOptimizer`. Requires an initialized run_data_manager or it raises.

### 4.2 The outer loop — `run` (`agents/PokeAgent.py:2997`)
`while True` (`:3032`):
1. Stop if `max_steps` reached.
2. `next_step = self.runtime.peek_next_step()` (`:3038`).
3. `game_state_result = self._execute_function_call_by_name("get_game_state", {})` (`:3047`) and
   parse out `screenshot_base64`.
4. Build the prompt: `_build_optimized_prompt` if optimization is on, else `_build_structured_prompt`
   (`:3057`). These assemble system prompt + memory/skills/subagent context + trajectory window +
   current state.
5. `success, output = self.run_step(prompt, screenshot_b64, next_step)` (`:3063`).
6. `update_server_metrics`, then POST `/checkpoint` and `/save_agent_history` (`:3072–3097`).
7. `sleep(1)` and repeat.

### 4.3 The inner step — `run_step` (`agents/PokeAgent.py:1643`)
This is the heart. In order:
1. **Capture `pre_state`** — snapshot current game state for trajectory logging (`:1683–1700`).
2. **Call the VLM** (`:1719–1824`): if a screenshot exists, `self.vlm.get_query(image, prompt, …)`;
   else `self.vlm.get_text_query(prompt, …)`. Wrapped in a `ThreadPoolExecutor` with a **600s
   timeout and up to 3 retries**. Before calling, `runtime.claim_step(...)` fixes the active step.
   A **black frame short-circuits** to `return True, "WAIT"` (`:1742`) — likely a screen transition.
3. **Execute tool calls** — `_handle_vlm_function_calls(response, …)` (`:1899`, defined at `:3117`)
   parses the model's function calls and runs each via `_execute_function_call` /
   `_execute_function_call_by_name`. Results are collected into `tool_calls_made`.
4. **Post-action bookkeeping** (`:1903–2025`): extract reasoning + action details, wait for
   `press_buttons`/`navigate_to` to drain, read end coordinates, then:
   - `runtime.publish_function_result(...)` → feeds next step's context,
   - `llm_logger.add_step_tool_calls(...)`,
   - `runtime.publish_history(...)` → appends to conversation history.
5. **Trajectory logging** — `_log_trajectory_for_step(...)` (`:2028`) writes the step
   (pre_state, prompt, reasoning, tool_calls, response) to the run's trajectory JSONL.
6. **Evolution trigger** (`:2042–2067`, mirrored for text-only responses at `:2103`): if
   `optimization_enabled` and `harness_evolver.should_evolve(active_step, window)`, call
   `harness_evolver.evolve(...)` and `_inject_evolution_summary(results)`. If only a bare
   `prompt_optimizer` exists, call `optimize_prompt(...)` instead.
7. Return `(True, full_response)`.

### 4.4 Tool dispatch — `MCPToolAdapter` + `_execute_function_call_by_name`
- `_execute_function_call_by_name` (`agents/PokeAgent.py:396`) routes a tool call:
  - **Local subagent tools** (`is_local_subagent_tool`) → `getattr(self, spec.handler_method)` runs
    a built-in subagent in-process (battler, reflect, verify, summarize, gym/red puzzle, planner).
  - **`run_skill` / `run_code`** → executed locally with tool access (`_execute_run_skill` `:421`,
    `_execute_run_code` `:542`); results stored for context.
  - **`evolve_harness`** → `_execute_evolve_harness` (`:521`) lets the agent self-trigger evolution.
  - **Everything else** → `self.mcp_adapter.call_tool(name, args)` (`:105`), which maps the tool
    name to a `/mcp/*` endpoint (`endpoint_map`, `:109–133`) and does an HTTP POST to the server.

So: **game-affecting tools cross the process boundary over HTTP; reasoning/subagent/skill tools run
inside the agent process.**

---

## 5. Entrypoint B — `run_cli.py` (external CLI agent in Docker)

`main()` at `run_cli.py:897`. Instead of importing an agent class, it drives an off-the-shelf CLI
coding agent (`--backend claude|gemini|codex|hermes`).

1. **Preflight** (`preflight_cli`, `run_cli.py:98`): verify the chosen CLI is installed/authed
   (`_preflight_claude` etc.). `--build` builds the container image (`_build_container_image`, `:256`).
2. **Start services** (`_start_services`, `run_cli.py:558`) → a `Services` bundle:
   - the game server (`start_server`, `:294`), the frame server (`:376`), and the **MCP SSE proxy**
     (`start_mcp_sse_server`, `:392`) which bridges the container's MCP stdio/SSE to the server's
     `/mcp/*` HTTP endpoints. Default `mcp_sse_port = port + 2`.
3. **Agent loop** (`_run_agent_loop`, `run_cli.py:705`):
   - Start a `termination_monitor` daemon thread (`:731`) polling `/termination_condition`
     (e.g. `gym_badge_count >= threshold`) and setting a `threading.Event`.
   - Loop while not terminated (`:771`): each iteration opens a session JSONL log and calls
     `launch_cli_agent(...)` (`:635`) which runs the CLI inside Docker, wired to
     `host.docker.internal:<mcp_sse_port>`, mounting a scratch working dir and an agent-memory dir.
     Sessions are **resumable** via a saved `last_session_id` (`_load_last_session_id`, `:514`);
     checkpoints are taken periodically; JSONL steps are de-duplicated across restarts.
4. **Cleanup** (`_cleanup_services`, `:589`) tears down container + subprocesses.

Contrast with `run.py`: same server, but the "brain" is an external process reached only through
MCP tools, and there is no in-repo Refiner — persistence/learning is whatever the CLI writes to its
mounted memory dir.

---

## 6. Cross-cutting subsystems

### 6.1 Runtime (`agents/subagents/utils/runtime.py`, `PokeAgentRuntime`)
Owns the step counter and history publication. `peek_next_step` / `claim_step` give a stable "active
step" even across retries; `publish_history` / `publish_function_result` fan out to the agent's
callbacks. Treat it as the agent's little event bus for steps.

### 6.2 Stores (`utils/stores/`)
Three JSON-backed stores subclassing `base_store.py` (generic CRUD + `importance` +
`mutation_history` + `get_tree_overview`): `memory.py`, `skills.py`, `subagents.py`. They are the
**shared learned state** — mutated three ways: (a) by the agent via `/mcp/process_*` tools, (b) by
the Refiner during evolution, (c) seeded at startup by `bootstrap.py`. `get_*_store()` accessors
return process-local singletons.

### 6.3 Harness evolution (`agents/utils/harness_evolver.py`)
Triggered from `run_step` (§4.3 step 6). `should_evolve` uses an adaptive schedule (warmup 25, then
every 25 steps until step 200, then every 100). `evolve` runs four independent passes — prompt,
subagents, skills, memory — each try/except-wrapped, and appends to `evolution_log.jsonl`. Full
details in `.claude/docs/harness-evolution.md`.

### 6.4 Data persistence (`utils/data_persistence/`)
`run_data_manager.py` defines the run_id and directory layout; `get_cache_path/get_cache_directory`
resolve `.pokeagent_cache/{run_id}/...` (checkpoint, stores, `evolution_log.jsonl`, `bootstrap/`).
`backup_manager.py` does backup/restore zips; `llm_logger.py` centralizes token/cost accounting.
`run_data/{run_id}/` holds `agent_logs/`, `end_state/` (incl. videos), `prompt_evolution/`.

### 6.5 LLM backends (`utils/agent_infrastructure/`)
`vlm_backends.py` exposes the `VLM` facade over OpenAI/Anthropic/Gemini/Vertex/OpenRouter, handling
per-provider tool schemas and the `get_query`/`get_text_query` methods the agent calls.
`cli_agent_backends.py` wraps the external CLIs used by `run_cli.py`.

---

## 7. A full step, traced (run.py + continualharness)

```
run.py:main
 └─ start_server ──▶ server/app.py: emulator up, game_loop spinning, uvicorn serving
 └─ start_custom_agent ──▶ PokeAgent.__init__ (VLM, tools, runtime, HarnessEvolver)
     └─ PokeAgent.run()  [loop]
         1. runtime.peek_next_step()                         → step N
         2. get_game_state  ──HTTP──▶ /mcp/get_game_state    → text + screenshot
         3. _build_optimized_prompt(state, N)                → prompt (sys+ctx+state)
         4. run_step(prompt, screenshot, N)
             a. snapshot pre_state
             b. vlm.get_query(image, prompt)  [600s, 3 retries] → model response w/ tool calls
             c. _handle_vlm_function_calls
                  • press_buttons ──HTTP──▶ /mcp/press_buttons → ENQUEUE into action_queue
                       (game_loop holds/releases buttons over frames, increments step_count)
                  • process_memory/skill ──HTTP──▶ /mcp/process_* → mutate JSON stores
                  • run_skill/run_code/subagent_* → executed IN-PROCESS
             d. publish_function_result / publish_history / _log_trajectory_for_step
             e. if should_evolve(N): harness_evolver.evolve() → rewrite prompt/subagents/skills/memory
         5. POST /checkpoint + /save_agent_history ; sleep 1s
         └─ back to 1
```

---

## 8. Suggested reading order (to build the model yourself)

1. `run.py` `main` → `start_server` → `start_custom_agent`. Understand process spawning + env vars.
2. `server/app.py`: `__main__` block (~`:4638`), then `game_loop` (`:769`) and `step_environment`.
   Internalize the async action queue.
3. `agents/PokeAgent.py`: `__init__` (`:180`), then `run` (`:2997`), then `run_step` (`:1643`).
   Then `MCPToolAdapter` (`:99`) and `_execute_function_call_by_name` (`:396`).
4. `agents/tools/registry.py` — see how scaffolds gate tools.
5. `agents/utils/harness_evolver.py` + `agents/utils/prompt_optimizer.py` — the learning loop.
6. `utils/stores/base_store.py` then `memory.py`/`skills.py`/`subagents.py` — the learned state.
7. `run_cli.py`: `main` → `_start_services` → `_run_agent_loop` — the external-agent variant.
8. Skim `utils/data_persistence/run_data_manager.py` to know where artifacts land.

---

## 9. Where to look for X

| I want to… | Look at |
|---|---|
| Change how the agent loops / prompts | `agents/PokeAgent.py` `run` / `_build_*_prompt` |
| Add or gate a tool | `agents/tools/registry.py`; server side under `server/app.py` `/mcp/*` |
| Change what happens on a button press | `server/app.py` `mcp_press_buttons` (`:3116`) + `game_loop` (`:769`) |
| Change the learning/evolution behavior | `agents/utils/harness_evolver.py`, `prompt_optimizer.py` |
| Change persistent memory/skills/subagents format | `utils/stores/base_store.py` + concrete stores |
| Change run directory / checkpoint layout | `utils/data_persistence/run_data_manager.py` |
| Add an LLM provider | `utils/agent_infrastructure/vlm_backends.py` |
| Run an external CLI agent | `run_cli.py` + `server/cli/pokemon_mcp_server.py` |
| Change objectives / task sequence | `agents/objectives/` (`all_obj_categorized*.py`, `direct_objectives.py`) |
| Change emulator/state reading | `pokemon_env/` (Emerald), `pokemon_red_env/` (Red) |

See also: `.claude/docs/architecture.md` (component reference),
`.claude/docs/harness-evolution.md` (the Refiner), and
`.claude/docs/adapting-to-coding-tasks.md` (porting to coding tasks).
