# Voice Agent

Voice Agent is a Python voice-assistant starter built with LiveKit Agents. It
uses an inference LLM and includes a configurable conversational assistant,
room session handling, and optional AI acoustics integration.

## Requirements

- Python 3.10-3.14
- [uv](https://docs.astral.sh/uv/) (recommended)
- LiveKit credentials and environment configuration

## Setup

```bash
uv sync
```

Create `.env.local` in the repository root and configure the required LiveKit
and model-provider settings.
Review `agent.py` for the selected model and provider assumptions.

## Run

Use the LiveKit Agents CLI from the repository root:

```bash
uv run agent.py dev
```

For other supported modes, consult the LiveKit Agents CLI help:

```bash
uv run agent.py --help
```

## Project structure

- `agent.py` - assistant definition and LiveKit session entry point
- `src/` - additional Python source package
- `pyproject.toml` - dependencies and project configuration

## Development

```bash
uv run pytest
uv run ruff check .
```

## License

No license is currently specified.