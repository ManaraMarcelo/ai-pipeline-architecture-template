# AI Pipeline Architecture Template

![cover](cover.svg)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20Pipeline-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM%20%2F%20Engine-D71F00)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI-412991)
![Gemini](https://img.shields.io/badge/LLM-Gemini-4285F4)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white)
![openpyxl](https://img.shields.io/badge/Excel-openpyxl-217346)
![colorama](https://img.shields.io/badge/CLI-colorama-FFD700)

> **Engineering Standard** — reusable Python architectural template for AI automation projects, enforcing separation between pipeline orchestration, business logic, external integrations, and shared utilities.

---

## Overview

Starting new AI automation projects from scratch produces inconsistent structures: logging is done differently in each project, database connections are initialized in varying places, AI provider clients are scattered, and there is no standard for how to separate the orchestration layer from business logic.

This template solves that by providing a canonical project skeleton that all new AI automation projects copy from. It enforces a clear layer separation from the first commit, standardizes shared utilities (logging, configuration, connection management), and includes both a production pipeline and a test/staging pipeline for validation before real execution.

The technical value lies in three pillars:

- **Architectural consistency across projects** — teams and developers working on different automation projects start from the same structural foundation, reducing onboarding time and maintenance cognitive load
- **Separation of concerns from commit one** — business logic, external integrations, shared utilities, and pipeline orchestration live in distinct directories, preventing the entanglement that accumulates in ad-hoc scripts
- **Dual pipeline model** — a production runner and a test runner are both included, establishing the practice of validating logic in staging before executing against real systems

---

## Architecture

```mermaid
flowchart TD
    A[src/pipeline.py — Production Runner] --> B[Business Logic — src/main/]
    A --> C[External Integrations — src/modules/]
    A --> D[Shared Utilities — src/core/]

    E[src/pipeline-teste.py — Staging Runner] --> B
    E --> C
    E --> D

    B --> F[Domain Rules]
    B --> G[Data Processing]
    C --> H[Database — SQLAlchemy + PostgreSQL]
    C --> I[AI Providers — OpenAI / Gemini]
    C --> J[HTTP / External APIs — requests]
    C --> K[File Processing — openpyxl / PyMuPDF]
    D --> L[Logging — colorama]
    D --> M[Configuration — dotenv]
    D --> N[Cleanup Utilities]
```

### Architectural Blocks

- **Pipeline orchestrators** — `pipeline.py` and `pipeline-teste.py` are thin entry points that initialize dependencies and drive execution; they contain no business logic, only sequencing
- **Business logic layer (`src/main/`)** — domain rules, data transformation, and processing logic specific to each project; this is where new projects add their unique implementation
- **Integrations layer (`src/modules/`)** — wrappers around external dependencies (database, AI providers, HTTP clients, file parsers); each integration is isolated so it can be swapped or mocked independently
- **Core utilities (`src/core/`)** — shared functions for logging with color output, configuration loading, connection management, and file cleanup; used consistently across all pipeline stages

---

## Key Technical Challenges

### 1. Preventing structural drift across multiple projects
Without a template, each new project develops its own conventions for directory layout, logging, and dependency initialization. Over time, maintaining multiple projects becomes increasingly costly.

**How I solved it:**
- The template defines the canonical structure that all projects start from
- Shared utilities are in `src/core/` with stable interfaces; projects use them without reimplementing them
- The README includes a "new project checklist" to guide what to replace vs. what to keep unchanged

### 2. Standardizing logging across projects without a logging framework dependency
Different projects using different logging approaches (print, logging module, third-party libraries) make operational monitoring inconsistent.

**How I solved it:**
- A colorama-based logging utility in `src/core/` provides consistent colored terminal output with level indicators
- All pipeline stages use the same log function, producing uniform output format across all projects
- The utility is thin enough to replace with a structured logging library in projects that need it

### 3. Making the test pipeline genuinely different from production
A test pipeline that simply runs against a different database still processes real data volumes. The test runner needs to be safe for development use without requiring infrastructure isolation.

**How I solved it:**
- `pipeline-teste.py` supports configurable limits (row counts, batch sizes) that constrain execution scope
- Test runs log clearly distinguishable output so it's impossible to confuse a test run with a production run
- Configuration separates test and production credentials at the environment variable level

### 4. Keeping the template generic without losing utility
A template that is too abstract provides no real guidance. A template that encodes too many assumptions limits its applicability.

**How I solved it:**
- The template includes concrete examples of each layer (a sample business rule, a sample module, a sample log call) that demonstrate the pattern without implementing any real domain logic
- Directory names and module interfaces are chosen to be meaningful in the AI automation context without tying the template to a specific use case

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Core language | Python 3.11+ | Standard choice for AI automation projects in this ecosystem |
| Database ORM | SQLAlchemy | Consistent connection and query interface across all projects |
| Database | PostgreSQL | Primary data store for operational and analytical data |
| AI providers | OpenAI + Gemini | Multi-provider setup pre-wired for easy switching |
| Data processing | pandas | Standard for tabular data manipulation in this context |
| Excel I/O | openpyxl | Common input/output format in operational workflows |
| CLI output | colorama | Colored logs without a logging framework dependency |
| Configuration | python-dotenv | Environment-based credentials, portable across environments |
| Security | cryptography | Available for credential and sensitive field handling |
| HTTP client | requests | Standard for external API integration |

---

## Architecture Decisions

**Copy-on-use over library import** — the template is designed to be copied into new projects, not installed as a dependency. This means each project can evolve its copy independently without breaking others.

**Thin orchestrators over fat pipelines** — keeping `pipeline.py` free of business logic means the orchestrator can be read in minutes and its sequencing understood without domain knowledge.

**Dual runners over environment flags** — having two separate pipeline files (`pipeline.py` and `pipeline-teste.py`) is more explicit and safer than a single file with a `--test` flag that could accidentally trigger production writes.

**Core utilities over per-project reimplementation** — investing in shared logging, configuration, and cleanup utilities pays off immediately across the first two or three projects that use the template.

---

## Results

- **Faster project initialization** — new AI automation projects reach their first working pipeline faster because infrastructure boilerplate is already in place
- **Consistent structure across the portfolio** — all projects using this template share the same directory layout, making it easy to navigate any project after working on one
- **Reduced duplication** — shared utilities in `src/core/` are written once and reused, rather than being copied and diverging across projects
- **Established staging practice** — the presence of `pipeline-teste.py` in every project normalizes the habit of validating logic before production execution

---

## What I'd Do Differently

1. **Add a project generator script** — instead of manually copying and editing the template, a CLI script that creates a new project from the template with the correct name substitutions would reduce setup friction
2. **Include contract test stubs** — pre-wired test files that validate the module interfaces would encourage test coverage from the first commit
3. **Add a Docker Compose for local dependencies** — pre-configured PostgreSQL container for local development would eliminate the "set up a database" step when starting a new project
4. **Version the template** — when the template evolves, projects should be able to see what version they started from and what has changed since then
5. **Extend to async pipelines** — the current template assumes synchronous execution; an async variant would serve projects that require higher throughput

---

## Running Locally

```bash
pip install -r requirements.txt
python src/pipeline-teste.py  # validate first
python src/pipeline.py        # production run
```

> Environment variables, database credentials, and integration details have been intentionally omitted for this public portfolio version.

---

## Author

**Marcelo Manara** — Software Engineer | AI Systems · Cloud · Python · AWS

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marcelo--manara-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/marcelo-manara)
[![GitHub](https://img.shields.io/badge/GitHub-ManaraMarcelo-181717?logo=github&logoColor=white)](https://github.com/ManaraMarcelo)
[![Portfolio](https://img.shields.io/badge/Portfolio-portifolio--peach--beta.vercel.app-000000?logo=vercel&logoColor=white)](https://portifolio-peach-beta.vercel.app)
