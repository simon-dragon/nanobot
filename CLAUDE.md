# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**nanobot** is an ultra-lightweight personal AI assistant framework for Python, inspired by OpenClaw. It delivers core agent functionality with 99% fewer lines of code while maintaining essential features.

- **Language**: Python ≥ 3.11
- **Build System**: Hatch
- **Package Manager**: pip / uv
- **Version**: 0.1.4.post6

## Common Commands

### Installation

```bash
# Development install from source
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .

# Stable install from PyPI
pip install nanobot-ai

# Fast install with uv
uv tool install nanobot-ai
```

### Development

```bash
# Run tests
pytest

# Run tests with coverage
pytest --cov=nanobot --cov-report=html

# Lint code
ruff check nanobot/ tests/

# Format code
ruff format nanobot/ tests/
```

### CLI Usage

```bash
# Initialize configuration
nanobot onboard
nanobot onboard --wizard  # Interactive setup

# Chat with agent
nanobot agent                    # Interactive mode
nanobot agent -m "Hello"        # Single message

# Start services
nanobot gateway                  # Connect to chat channels
nanobot serve                    # OpenAI-compatible API server

# Status and auth
nanobot status                   # Show nanobot status
nanobot channels login <name>    # Authenticate with channel
nanobot provider login <name>    # OAuth login for providers
```

### Docker

```bash
# Docker Compose
docker compose run --rm nanobot-cli onboard
docker compose up -d nanobot-gateway
docker compose run --rm nanobot-cli agent -m "Hello!"
docker compose logs -f nanobot-gateway

# Docker
docker build -t nanobot .
docker run -v ~/.nanobot:/root/.nanobot --rm nanobot onboard
docker run -v ~/.nanobot:/root/.nanobot -p 18790:18790 nanobot gateway
```

## Architecture

### Core Components

```
nanobot/
├── agent/              # Core agent logic
│   ├── loop.py         # Agent loop (LLM ↔ tool execution)
│   ├── context.py      # Prompt builder
│   ├── memory.py       # Persistent memory
│   ├── skills.py       # Skills loader
│   ├── subagent.py     # Background task execution
│   └── tools/          # Built-in tools
├── channels/           # Chat platform integrations (14+ platforms)
├── bus/                # Message routing system
├── cron/               # Scheduled tasks service
├── heartbeat/          # Proactive wake-up mechanism
├── providers/          # LLM provider integrations (20+ providers)
├── session/            # Conversation session management
├── config/             # Configuration schema (Pydantic)
├── cli/                # Command-line interface (Typer)
├── api/                # OpenAI-compatible API server
├── security/           # Security controls
├── command/            # Command routing
├── skills/             # Bundled skills
├── templates/          # Workspace templates
└── utils/              # Utility functions
```

### Key Architectural Patterns

1. **Message Bus**: Central communication system for channels and agent
2. **Agent Loop**: Core processing engine managing LLM interactions and tool execution
3. **Session Manager**: Conversation history and isolation
4. **Tool Registry**: Extensible system for registering and using tools
5. **Provider Registry**: Pluggable LLM provider system with auto-detection
6. **Channel Registry**: Plugin-based chat platform integration

### Configuration

- Config file: `~/.nanobot/config.json`
- Workspace: `~/.nanobot/workspace/`
- Runtime data: `~/.nanobot/` (cron, media, etc.)

## Key Files

| File | Purpose |
|------|---------|
| `pyproject.toml` | Project metadata, dependencies, and tool configuration |
| `nanobot/cli/commands.py` | Main CLI entry point with all commands |
| `nanobot/nanobot.py` | High-level programmatic API facade |
| `nanobot/agent/loop.py` | Core agent loop with LLM and tool execution |
| `nanobot/providers/registry.py` | LLM provider registry with 20+ providers |
| `nanobot/channels/registry.py` | Channel discovery and registration |
| `nanobot/config/schema.py` | Configuration schema using Pydantic |
| `nanobot/bus/queue.py` | Message bus for inter-component communication |
| `nanobot/session/manager.py` | Conversation session management |

## Development Notes

### Adding a New LLM Provider

1. Add a `ProviderSpec` entry to `PROVIDERS` in `nanobot/providers/registry.py`
2. Add a field to `ProvidersConfig` in `nanobot/config/schema.py`

### Branch Strategy

- `main`: Stable releases — bug fixes and minor improvements
- `nightly`: Experimental features — new features and breaking changes

### Important Recent Changes

- **v0.1.4.post6**: Removed `litellm` dependency due to supply chain issue, replaced with native `openai` + `anthropic` SDKs
- Architecture decoupling with agent runner extraction
- End-to-end streaming support
- Unified lifecycle hooks

## Python SDK

```python
from nanobot import Nanobot

bot = Nanobot.from_config()
result = await bot.run("Summarize the README")
print(result.content)

# Session isolation
await bot.run("hi", session_key="user-alice")
```

## Security

- Set `"restrictToWorkspace": true` in config to sandbox the agent
- Empty `allowFrom` denies all access by default (use `["*"]` to allow everyone)
- Shell execution can be disabled with `"tools.exec.enable": false`
