# CLAUDE.md

Guidance for Claude Code when working in the **continual-harness** repository.

## What this project is

**Continual Harness** (Karten et al., 2026) is a **reset-free framework that automatically
refines an agentic harness through online in-context learning**. An agent plays Pokémon
(Emerald via mGBA, Red via PyBoy) end-to-end, and — in the flagship `continualharness`
scaffold — a background **Refiner** periodically rewrites the agent's own harness mid-episode:
its system prompt, sub-agents, skills, and long-term memory. There are no resets; learning is
continual.

The Pokémon game is just the substrate. The **reusable, portable idea** is the
harness-evolution loop (see `.claude/docs/harness-evolution.md`), which is what you would carry
over when adapting this to coding tasks such as the `codebase_adaptation` task in
`/home/skowshik/cl/continual-learning-bench` (see `.claude/docs/adapting-to-coding-tasks.md`).

## Repository map

| Path | Purpose |
|------|---------|
| `run.py` | Entry point: in-repo VLM agent + game server (multiprocess) |
| `run_cli.py` | Entry point: external CLI agents (Claude Code / Gemini CLI / Codex / Hermes) in Docker via MCP |
| `server/app.py` | FastAPI game server: emulator I/O, `/state`, `/action`, `/mcp/*` tools, WebSocket frames |
| `server/cli/pokemon_mcp_server.py` | MCP stdio↔HTTP proxy for containerized CLI agents |
| `agents/PokeAgent.py` | Main VLM agent loop (state → LLM → tool calls) |
| `agents/vision_only_agent.py` | Vision-only variant (no map/pathfinding) |
| `agents/utils/harness_evolver.py` | **Core: reset-free evolution of prompt/subagents/skills/memory** |
| `agents/utils/prompt_optimizer.py` | Prompt-only evolution (composed by HarnessEvolver) |
| `agents/subagents/` | Local reasoning subagents (battler, planner, reflect, verify, summarize, puzzle) |
| `agents/tools/registry.py` | Per-scaffold tool declarations (`build_tools_for_scaffold`) |
| `agents/objectives/` | Objective definitions (Emerald/Red story + battling) |
| `agents/prompts/` | Markdown prompts; `paths.py` resolves game-specific paths via `GAME_TYPE` |
| `utils/stores/` | Persistent stores: `memory.py`, `skills.py`, `subagents.py`, `base_store.py` (generic CRUD+JSON) |
| `utils/data_persistence/` | Run dirs, checkpoints, backups, LLM/cost logging |
| `utils/agent_infrastructure/` | VLM backends (OpenAI/Anthropic/Gemini/Vertex/OpenRouter) + CLI agent backends |
| `utils/mapping/` | A* pathfinding, porymap/ASCII map loading, state formatting |
| `pokemon_env/` | `EmeraldEmulator` (mGBA) + memory reader |
| `pokemon_red_env/` | `RedEmulator` (PyBoy) + memory/map readers |
| `tests/` | Pytest suite (+ `run_tests.py`); `scripts/test_scaffolds_*.sh` smoke tests |
| `System-Design/` | Architecture docs |

Runtime output lands in `.pokeagent_cache/{run_id}/` (checkpoint, memory/skills/subagents JSON,
`evolution_log.jsonl`, `bootstrap/`) and `run_data/{run_id}/` (logs, videos, prompt evolution).

## Scaffolds (agent capability tiers)

Selected via `--scaffold`. Tools available per scaffold are defined in `agents/tools/registry.py`.

- `pokeagent` — hand-engineered expert: all subagents, A* `navigate_to`, walkthrough, wiki.
- `simple` — minimal; no built-in subagents.
- `simplest` — bare minimum: only `press_buttons` + `process_memory`.
- `continualharness` — starts minimal (no walkthrough/wiki/navigate), and with
  `--enable-prompt-optimization` gains the reset-free Refiner + CRUD over subagents/skills/memory.
- `vision_only` — screenshots only.

## Running (common commands)

```bash
# In-repo VLM agent, expert scaffold, Emerald
python run.py --game emerald --backend gemini --model-name gemini-2.5-flash \
  --scaffold pokeagent --direct-objectives categorized_full_game --port 8000 --agent-auto

# Flagship reset-free evolution
python run.py --game emerald --backend gemini --model-name gemini-2.5-flash \
  --scaffold continualharness --enable-prompt-optimization \
  --optimization-window-length 50 --port 8000 --agent-auto

# External CLI agent (Claude Code) in Docker via MCP (add --build first time)
python run_cli.py --game red --backend claude --port 8000 \
  --directive agents/prompts/cli-agent-directives/pokemon_directive.md

# Resume / carry knowledge across runs
python run.py ... --load-checkpoint                       # resume same run
python run.py ... --bootstrap-from run_data/<id>/end_state/game_state/bootstrap
```

Web UI (live view): `http://localhost:<port>/stream`.
Key `run.py` flags: `--game {emerald,red}`, `--backend`, `--model-name`, `--scaffold`,
`--enable-prompt-optimization`, `--optimization-window-length`, `--direct-objectives`,
`--load-state`, `--load-checkpoint`, `--bootstrap-from`, `--record`, `--agent-auto`/`--manual`.

## Dev workflow

```bash
# Environment (uv is the source of truth: uv.lock). Python 3.10 (>=3.10,<3.12).
uv sync                       # or: pip install -r requirements.txt

# Tests
python tests/run_tests.py     # or: pytest tests/ -v
pytest tests/test_skills.py -v
bash scripts/test_scaffolds_emerald.sh   # scaffold smoke test

# Lint / type-check (config in pyproject.toml)
ruff check .                  # line-length 120; E501/B008/W191 ignored
mypy .                        # python_version 3.10
```

## Conventions & guardrails

- First-party packages: `agents`, `pokemon_env`, `utils`, `server` (see ruff isort config).
- Prompts live as **Markdown** under `agents/prompts/` and are edited to steer behavior — treat
  them as code. Game-specific paths resolve through `agents/prompts/paths.py` (`GAME_TYPE` env).
- Stores subclass the generic `utils/stores/base_store.py` (JSON-backed CRUD with
  `importance`, `mutation_history`, tree overview). Add a new store by following that pattern.
- Evolution passes in `harness_evolver.py` are independently try/wrapped — one failing pass must
  not block others; the evolution log is always written. Preserve this isolation.
- LLM/cost accounting flows through `utils/data_persistence/llm_logger.py`; keep new model calls
  routed through the `VLMBackend` facade so metrics are captured.
- This repo runs emulators, servers, and Docker. Prefer editing prompts/stores/registry over the
  emulator internals unless the task truly requires it. Read a file before changing it.

## Deeper reference

- `docs/claude/code_flow.md` — **end-to-end code flow & mental models**: process/thread topology,
  both entrypoints traced function-by-function, a full-step trace, and a suggested reading order.
  Start here to understand *how* the system executes.
- `.claude/docs/architecture.md` — client/server flow, MCP tools, run lifecycle, data persistence.
- `.claude/docs/harness-evolution.md` — the reset-free Refiner mechanism, in detail (portable core).
- `.claude/docs/adapting-to-coding-tasks.md` — mapping this harness onto `continual-learning-bench`'s
  `codebase_adaptation` (and other coding tasks).
