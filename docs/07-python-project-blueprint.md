# P7 — AI-Native Python Project Blueprint (Per-Repo Architecture)

> **Beginner-to-Senior Mental Model:** In **P6**, we installed global Rust CLI tools (`uv`, `ruff`, `ty`, `prek`) once on the workstation. In **P7**, we define the exact folder structure, runtime contracts, and verification libraries installed *inside every individual Python project* so AI agents (`Claude Code`, `OpenCode`) generate safe, deterministic, production-grade code on the first attempt.

---

## Step 1: Scaffold a Clean `src/` Layout with `uv_build`
* **What:** Initialize every new repository as a packaged `src/` project backed by Astral's Rust [`uv_build` backend](https://docs.astral.sh/uv/concepts/build-backend/) and pin Python `3.13`.
* **Why:** A flat root layout allows Python to accidentally import unbuilt local scripts instead of the installed package inside `.venv/`. Using `--package` with `src/` enforces clean imports and prevents circular dependencies when AI agents add new files.
* **How:**
```bash
uv init --package --build-backend uv_build my-service && cd my-service
uv python pin 3.13
mkdir -p src/my_service/{domain,ports,adapters,entrypoints} tests/{unit,integration}
touch src/my_service/{config.py,logging.py}
```
* **Directory Responsibilities (Beginner Guide):**
```text
my-service/
├── pyproject.toml          # Single source of truth (PEP 621, PEP 735, uv, ruff, ty, deptry, pytest)
├── uv.lock                 # Exact deterministic dependency lockfile (always commit to Git)
├── .python-version         # Pinned CPython version (3.13)
├── prek.toml               # Local Rust Git hooks executed before every commit
├── AGENTS.md               # Concise imperative instructions for AI coding agents
├── src/
│   └── my_service/
│       ├── config.py       # Typed Pydantic BaseSettings (reads .env safely; zero raw os.environ)
│       ├── logging.py      # Structured JSON logging via structlog + correlation IDs
│       ├── domain/         # Pure business rules & strict Pydantic models (ZERO database/HTTP I/O)
│       ├── ports/          # Abstract Protocol interfaces defining how domain talks to outside world
│       ├── adapters/       # Concrete database, HTTP, filesystem, and LLM API clients
│       └── entrypoints/    # CLI commands, FastAPI routers, or MCP server handlers
└── tests/
    ├── unit/               # Fast offline unit tests & Hypothesis property-based tests
    └── integration/        # Real database/API contract tests
```
* **Verify:** `uv run python -c "import my_service; print(my_service.__file__)"` confirms Python imports from `src/my_service/__init__.py` inside the isolated `.venv/`.

---

## Step 2: Install Mandatory Project Libraries (`Runtime` vs `Dev`)
* **What:** Add production libraries to `[project.dependencies]` and testing/architecture tools to PEP 735 `[dependency-groups] dev` via [`uv` Dependencies](https://docs.astral.sh/uv/concepts/projects/dependencies/).
* **Why:** Separating `runtime` from `dev` keeps production containers minimal while giving AI agents automated guardrails during development.
* **How:**
```bash
uv add pydantic pydantic-settings structlog
uv add --dev pytest pytest-cov hypothesis import-linter deptry
```

| Layer | Package | Official Reference | What It Does & How It Protects Against AI Mistakes |
| :--- | :--- | :--- | :--- |
| **Runtime** | `pydantic` | [Pydantic Strict Mode](https://pydantic.dev/docs/validation/dev/concepts/strict_mode/) | Enforces `strict=True`, `extra="forbid"`, and `frozen=True` so malformed LLM/API JSON fails loudly instead of silently coercing `"123"` into `123` or accepting hallucinated fields. |
| **Runtime** | `pydantic-settings` | [Pydantic Settings](https://pydantic.dev/docs/validation/latest/concepts/pydantic_settings/) | Validates `.env` and environment variables at startup with strict types and `SecretStr` redaction so secrets never leak in logs. |
| **Runtime** | `structlog` | [Structlog Best Practices](https://www.structlog.org/en/stable/logging-best-practices.html) | Outputs machine-readable JSON logs with `correlation_id` so AI agents parse stack traces and execution states reliably. |
| **Dev** | `pytest` + `pytest-cov` | [Pytest Docs](https://docs.pytest.org/en/stable/) | Runs unit/integration suites and enforces `--cov-branch --cov-fail-under=85` so untested edge branches fail CI. |
| **Dev** | `hypothesis` | [Hypothesis Repository](https://github.com/HypothesisWorks/hypothesis) | Generates hundreds of adversarial inputs (`None`, Unicode edge cases, extreme numbers) to catch boundary bugs that AI-written example tests miss. |
| **Dev** | `import-linter` | [Import Linter Layers](https://import-linter.readthedocs.io/en/v2.9/contract_types/layers/) | Enforces unidirectional layer imports (`entrypoints -> adapters -> ports -> domain`) with `exhaustiveness = true` so agents cannot invent unapproved modules. |
| **Dev** | `deptry` | [Deptry Usage](https://deptry.com/usage/) | Audits AST imports against `pyproject.toml` (`DEP001`–`DEP004`) to catch hallucinated, unused, or undeclared transitive packages. |
* **Verify:** `uv tree --depth 1` lists the three runtime packages and five dev packages cleanly separated.

---

## Step 3: Production-Safe Code Patterns (`config.py`, `logging.py`, `domain/`)
* **What & Why:** Copy these three minimal reference patterns into every new repository so AI agents inherit strict boundary validation, secret redaction, and machine-parseable JSON logging from line one.

### 3.1 Strict Domain Models (`src/my_service/domain/models.py`)
```python
from pydantic import BaseModel, ConfigDict, Field

class JobPayload(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)
    job_id: str = Field(min_length=1, max_length=64)
    retries: int = Field(ge=0, le=5)
```

### 3.2 Typed Settings & Secret Protection (`src/my_service/config.py`)
```python
from functools import lru_cache
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_nested_delimiter="__",
        extra="forbid",
    )
    app_env: str = "dev"
    api_key: SecretStr

@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

### 3.3 Machine-Parseable Logging (`src/my_service/logging.py`)

* **What:** Configure dual-mode structured logging that outputs human-readable console logs in interactive terminals (`isatty()`) and single-line JSON events in non-interactive production environments.
* **Why:** The shortcut processor `structlog.processors.dict_tracebacks` enables `show_locals=True` by default, which dumps local frame variables (including tokens or secrets) into JSON tracebacks ([structlog Exceptions Docs](https://www.structlog.org/en/stable/exceptions.html)). Explicitly passing `show_locals=False` to `ExceptionDictTransformer` inside `ExceptionRenderer` prevents secret leakage while preserving structured stack traces.

```python
import sys
import structlog
from structlog.tracebacks import ExceptionDictTransformer

def configure_logging() -> None:
    shared = [
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso", utc=True),
    ]
    renderer = (
        structlog.dev.ConsoleRenderer()
        if sys.stderr.isatty()
        else structlog.processors.JSONRenderer()
    )
    structlog.configure(
        processors=[
            *shared,
            structlog.processors.ExceptionRenderer(
                ExceptionDictTransformer(show_locals=False)
            ),
            renderer,
        ],
    )
```

---

## Step 4: Unified Quality & Tooling Configuration (`pyproject.toml`)

* **What:** Centralize linting, formatting, type-checking, and test runner rules inside `pyproject.toml` instead of maintaining separate dot-config files.
* **Why:** A single source of truth ensures local CLI runs, editor integrations, and CI pipelines enforce identical rules for [Ruff](https://docs.astral.sh/ruff/configuration/), [ty](https://docs.astral.sh/ty/), and `pytest`.

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.ruff.format]
quote-style = "double"
docstring-code-format = true

[tool.ty.environment]
root = ["./src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra -q"
```

* **Verify:** Run the full quality gate locally to confirm all tools read `pyproject.toml` with zero errors:

```bash
uv run ruff check . && uv run ruff format --check . && uv run ty check && uv run pytest
```

---

## Step 5: Deterministic Test Suite (`tests/`)

* **What:** Write fast, offline unit tests in `tests/test_config.py` using `pytest` and `monkeypatch` to verify settings validation, secret masking, and strict domain invariants.
* **Why:** Isolating environment variables via [pytest monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) guarantees deterministic CI runs without touching `.env` files, real API keys, or external networks.

```python
import pytest
from pydantic import SecretStr, ValidationError
from my_service.config import Settings

def test_settings_masks_secrets_and_rejects_unknown_keys(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setenv("API_KEY", "super-secret-token")
    cfg = Settings(_env_file=None)
    assert isinstance(cfg.api_key, SecretStr)
    assert str(cfg.api_key) == "**********"

    with pytest.raises(ValidationError):
        Settings(_env_file=None, unknown_flag="invalid")  # type: ignore[call-arg]
```

* **Verify:** Execute `pytest` via `uv run` and confirm all unit tests pass:

```bash
uv run pytest -v
```
