# Contributing to NexusAgent

> Thank you for contributing! This guide covers everything you need to know.

---

## Current contribution gate (1 December 2026)

**Licensing is unresolved.** The README and package metadata previously declared MIT, but the repository has no root `LICENSE` file. See [LICENSING_STATUS.md](LICENSING_STATUS.md). Until the project owner publishes an approved root licence and aligns package metadata, this guide is informational only: please do not submit code, documentation, assets, datasets, or other materials on the assumption that they will be accepted or redistributed under MIT. Issue reports and independently authored architecture feedback are welcome.

**AI-assisted work must be disclosed.** For any future contribution after licensing is resolved, identify the tools/models used, the parts they assisted with, the checks performed by the human contributor, and the exact tests/builds run. Contributors remain responsible for provenance, correctness, security, dependency rights, and every submitted line. Do not submit unreviewed bulk-generated changes or fabricated validation evidence.

**Repository readiness is not release qualification.** A green workflow on one commit/platform is evidence for that workflow only. Include exact commit IDs, environment details, test commands, results, known limitations, and any skipped tests in a contribution.

---

## Getting Started

### Prerequisites

- **Python 3.10+** (3.12 recommended)
- **Git**
- A working GGUF model or cloud API keys for testing

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/shreyashjagtap157/nexus-agent.git
cd nexus-agent

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\Activate.ps1  # Windows

# Install in editable mode with all extras
pip install -e ".[all]"

# Verify installation
nexus --version
nexus hardware
```

### Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run specific test file
python -m pytest tests/test_memory.py -v

# Run with coverage
python -m pytest tests/ --cov=src/nexus_agent --cov-report=html
```

---

## Project Structure

```
src/nexus_agent/       # Python runtime, agent core, tools, teams, research and services
nexus-rs/              # Native Rust CLI/TUI client
nexus-desktop/         # Native egui desktop client
tests/                 # Python regression and integration tests
docs/                  # Architecture, operations and contributor documentation
config/                # Default configuration
scripts/               # Versioning and release utilities
```

**Key rules:**
- Python runtime code lives under `src/nexus_agent/`.
- Native client code lives under `nexus-rs/` and `nexus-desktop/`.
- Tests live under `tests/` and should cover the public behavior they exercise.
- Cross-surface behavior must remain coherent: CLI, web, team runtime and native clients consume the shared protocol/runtime rather than introducing divergent implementations.
- Provider credentials must never be committed to repository configuration.
- Changes to public APIs, persistence formats, provider configuration, tool contracts or team protocol require corresponding documentation and tests.

---

## Code Style

We use `ruff` for linting and formatting. Configuration is in `pyproject.toml`.

```bash
# Check code
python -m ruff check src/

# Format code
python -m ruff format src/
```

**Style rules:**
- Line length: 100 characters
- Target Python: 3.10+
- Lint rules: `E, F, I, N, W, UP` (ruff)
- Type checking: `mypy src/nexus_agent/` (strict mode)
- **No bare `except Exception`** — always catch specific exceptions
- **No `shell=True`** in subprocess calls
- Docstrings for all public classes and functions

---

## Type Annotations

NexusAgent uses strict type checking with mypy. All new code must include type annotations.

```python
def process_files(paths: list[str], verbose: bool = False) -> dict[str, bool]:
    """Process a list of files.
    
    Args:
        paths: List of file paths to process.
        verbose: If True, print progress to stdout.
    
    Returns:
        Dict mapping file path to success boolean.
    """
    ...
```

---

## Adding a New LLM Provider

1. Create `src/nexus_agent/llm/providers/myprovider_provider.py`
2. Extend `LLMProvider` from `llm/base.py`
3. Implement `name`, `get_capabilities()`, and `chat_completion()`
4. Add tests in `tests/nexus_agent/llm/test_providers.py`
5. Register in `llm/providers/__init__.py` and `llm/providers/factory.py`
6. Update docs (`docs/API.md`, `docs/CONTEXT.md`)

Example skeleton:

```python
from nexus_agent.llm.base import LLMProvider, Message, Role, ToolDefinition

class MyProvider(LLMProvider):
    def __init__(self, config: dict[str, Any]):
        self._config = config
        self._api_key = config.get("api_key") or os.environ.get("MY_API_KEY")
    
    @property
    def name(self) -> str:
        return "myprovider"
    
    def get_capabilities(self) -> ProviderCapabilities:
        return ProviderCapabilities(
            supports_tool_calling=True,
            supports_streaming=True,
            supports_vision=False,
        )
    
    def chat_completion(
        self,
        messages: list[Message],
        tools: list[ToolDefinition] | None = None,
        **kwargs
    ) -> LLMResponse:
        # Implementation
        ...
```

---

## Adding a New Tool

1. Create a class in `src/nexus_agent/tools/` extending `Tool`
2. Register in the appropriate tool list in `core/agent.py`
3. Add tests

```python
from nexus_agent.tools.base import Tool, ToolResult

class MyTool(Tool):
    @property
    def name(self) -> str:
        return "my_tool"
    
    @property
    def description(self) -> str:
        return "Does something useful"
    
    @property
    def parameters(self) -> dict:
        return {
            "type": "object",
            "properties": {
                "arg1": {"type": "string", "description": "The input"}
            },
            "required": ["arg1"]
        }
    
    def execute(self, arg1: str, **kwargs) -> ToolResult:
        # Implementation
        return ToolResult(success=True, output="result")
```

---

## Writing Tests

- Place tests in `tests/nexus_agent/<module>/test_<component>.py`
- Use `unittest.TestCase` or `pytest` fixtures
- Mock external services (HTTP calls, file system, etc.)
- Aim for >80% coverage on new code

```python
import unittest
from unittest.mock import MagicMock, patch
from nexus_agent.tools.my_tool import MyTool

class TestMyTool(unittest.TestCase):
    def test_execute_success(self):
        tool = MyTool()
        result = tool.execute(arg1="hello")
        self.assertTrue(result.success)
```

---

## Documentation

- Update `docs/CONTEXT.md` when adding new modules or changing architecture
- Update `docs/MEMORY.md` with implementation decisions
- Public APIs should have docstrings

---

## Git Workflow

### Branch Naming

```
feature/add-ollama-provider
fix/memory-leak-in-context
refactor/agent-loop-split
docs/api-reference-update
```

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(memory): add FTS5 full-text search to long-term memory
fix(sandbox): prevent command injection via unquoted variables
refactor(agent): extract _execute_tool into standalone method
docs: update CONTEXT.md with Phase C completion status
test(providers): add Google Gemini provider tests
```

### Pull Request Checklist

- [ ] Tests pass (`python -m pytest tests/`)
- [ ] Lint clean (`ruff check src/`)
- [ ] Type check clean (`mypy src/nexus_agent/`)
- [ ] New public APIs have docstrings
- [ ] `docs/CONTEXT.md` updated for new modules
- [ ] No secrets or keys in diff

---

## Reporting Issues

- Search existing issues before creating new ones
- Include `nexus --version` output and relevant logs
- For bugs: OS, Python version, GPU model, model file used
- For feature requests: describe the problem you want solved, not just the solution

---

## Code of Conduct

Be respectful. We follow the [Python Community Code of Conduct](https://www.python.org/psf/codeofconduct/).

## Multi-Agent Development

NexusAgent can generate reusable professional agents and assemble concurrent teams. When changing team behavior:

1. Preserve deterministic agent-profile scope precedence.
2. Keep team state, peer messages and lifecycle events persisted.
3. Maintain dependency-aware scheduling semantics.
4. Preserve per-agent provider/model routing and permission boundaries.
5. Exercise the affected CLI, web API and native-client contracts where applicable.
6. Update `docs/MULTI_AGENT_PLATFORM.md`, `docs/ORCHESTRATION.md` or related product documentation when behavior changes.

## Versioning

The repository-root `VERSION` file is canonical. Use the versioning utility rather than manually changing manifests:

```bash
python scripts/set_version.py 0.3.0-alpha.5 --dry-run
python scripts/set_version.py 0.3.0-alpha.5
python scripts/check_version.py
```

Do not reuse or rewrite an existing release tag. See `docs/VERSIONING.md` for the complete release contract.

## Security and Credentials

Use the credential lifecycle:

```bash
nexus auth login --provider <provider>
nexus auth list
nexus auth logout <provider>
```

Keep API keys out of YAML, Markdown agent profiles, source code, tests and Git history. The credential store may use the OS keychain when the security extra is installed.

## Native Validation

For Rust client changes:

```bash
cargo fmt --manifest-path nexus-rs/Cargo.toml -- --check
cargo check --manifest-path nexus-rs/Cargo.toml
cargo fmt --manifest-path nexus-desktop/Cargo.toml -- --check
cargo check --manifest-path nexus-desktop/Cargo.toml
```


## Product decisions and qualification gates (2026-10-13)

The authoritative target supports local/personal and authenticated multi-user operation from the initial architecture. Agents operate autonomously within configured permissions enforced by the runtime. User-authored and generated agent profiles, research modes, provider routing and shared web/CLI/native runtime contracts are product requirements; check the current architecture and platform specifications before proposing changes.

For each change:
1. Inspect the live source, relevant specifications, tests, workflow definitions and current GitHub state.
2. Identify whether a statement is an implemented fact, a target requirement or historical context.
3. Define acceptance criteria and tests before changing behavior.
4. Keep ownership, tenant isolation and tool authorization enforced server-side.
5. Run the focused tests and all relevant repository checks; validate the exact candidate commit in GitHub Actions.
6. Update existing specifications and user-facing documentation when decisions or behavior change.
7. Use a pull request and the repository's verified required checks. Do not assume branch protection is active because it is described in a Markdown file.
8. Do not call a gate complete until evidence is attached to the exact candidate commit and known limitations are documented.

The language decision is requirements-first: Python for the agent/orchestration/research core, TypeScript for the web frontend, and Rust for native or narrowly scoped system-sensitive components when justified. This decision does not mandate a wholesale rewrite; migrations require a documented benefit and compatibility tests.
