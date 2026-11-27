# CLAUDE.md

## Project
Agent Reach — Python CLI + library that installs, configures and health-checks the upstream tools AI agents use to read/search 16 internet platforms.
Positioning: installer + doctor + config tool. NOT a wrapper — Agent Reach itself does not read or search; after install, agents call upstream tools directly (commands live in `agent_reach/skill/`).
Repo: github.com/Panniantong/Agent-Reach | License: MIT | Version: 1.5.0

## Commands
- `pip install -c constraints.txt -e .[dev]` — Dev install (same as CI)
- `pytest tests/ -v` — All tests
- `pytest tests/test_cli.py -v` — CLI tests only
- `bash test.sh` — Full integration test (creates venv, installs, runs doctor + channel tests)
- `python -m agent_reach.cli doctor` — Run diagnostics (`--json` for machine-readable output)
- `python -m agent_reach.cli install --env=auto` — Auto-configure (safe mode by default; `--system` to actually install, `--dry-run` to preview, `--channels=...` for optional channels)
- `python -m agent_reach.integrations.mcp_server` — MCP server (needs the `mcp` package; it is in the `all` extra)

CLI subcommands: `setup`, `install`, `configure`, `doctor`, `uninstall`, `skill`, `format`, `transcribe`, `check-update`, `watch`, `version`.

## Structure
- `agent_reach/cli.py` — CLI entry point (argparse) and all per-platform installers
- `agent_reach/core.py` — Thin `AgentReach` class: `doctor()` and `doctor_report()` only
- `agent_reach/config.py` — Config management (`~/.agent-reach/config.yaml`, env var fallback, atomic owner-only writes, read-only mode)
- `agent_reach/doctor.py` — Diagnostics engine: runs every channel's `check()` and formats the report
- `agent_reach/probe.py` — `probe_command()`: really executes an upstream CLI to tell missing / broken / timeout apart
- `agent_reach/channels/` — One file per platform (twitter.py, reddit.py, youtube.py, etc.), registered in `channels/__init__.py` (`ALL_CHANNELS`, 16 entries)
- `agent_reach/channels/base.py` — `Channel` base class (all channels inherit from this)
- `agent_reach/channels/_opencli_site.py` — Shared base for OpenCLI-only platforms (Facebook, Instagram)
- `agent_reach/backends/opencli.py` — OpenCLI (browser bridge) status probing, shared across channels
- `agent_reach/cookie_extract.py` — Cookie extraction from a local browser, one explicitly requested platform at a time (`configure --from-browser`)
- `agent_reach/transcribe.py` — Audio/video transcription (Whisper via Groq/OpenAI)
- `agent_reach/integrations/mcp_server.py` — MCP server exposing one tool, `get_status` (the doctor report)
- `agent_reach/skill/` — Agent skill files (`SKILL.md`, `SKILL_en.md`, `references/*.md`) — the per-platform read/search commands and retry chains agents follow
- `agent_reach/guides/` — Setup guides (Exa, Groq, Reddit, Twitter, XiaoHongShu)
- `agent_reach/utils/` — Path, process, text (credential scrubbing) and URL helpers
- `tests/` — pytest tests
- `config/mcporter.json` — MCP tool config

## Conventions
- Python 3.10+ with type hints
- Each channel is a single file in `channels/`, inherits from `Channel`, and is added to `ALL_CHANNELS`
- Channel contract (enforced by `tests/test_channel_contracts.py`):
  - Class attributes: `name`, `description`, `backends` (ordered list, `backends[0]` = preferred), `tier` (0 = zero-config, 1 = needs free key/login, 2 = needs setup)
  - `can_handle(url)` — does this URL belong to the platform?
  - `check(config)` — returns `(status, message)` with status `ok` / `warn` / `off` / `error`, and sets `self.active_backend` (None when nothing usable)
  - No `read()` / `search()` in the contract. `WebChannel.read()` (Jina Reader) is the only reader in the package.
- `check()` must really probe external backends (`probe_command`), not just `shutil.which()`, and must stay side-effect free: no browser-cookie reads, no remote writes. When a live probe would have side effects, report `warn` with `active_backend = None` instead.
- Users can force a backend with config key `<channel>_backend` / env var `<CHANNEL>_BACKEND` (`ordered_backends()` applies it)
- Use `loguru` for logging, `rich` for CLI output
- Commit format: `type(scope): message` (one commit = one thing)
- All upstream tool calls go through public API/CLI, never hack internals

## Rules
- NEVER modify upstream open source projects' source code
- Agent Reach is a "glue layer" — only install, check and route; don't reimagine
- Version must match in `pyproject.toml` and `agent_reach/__init__.py` (and the Version line above). `tests/test_cli.py` has no version assertion, only update-check fixtures.
- Always new branch for changes, PR to main, never push to main directly
- Run `pytest tests/ -v` before committing — all tests must pass
- Cookie-based auth (Twitter, XHS): use Cookie-Editor export method only, no QR scan
- XHS login: Cookie-Editor browser export only (QR will hang)
