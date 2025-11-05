# Project Context

## Purpose
The primary goal of the `howto-cli` project is to create an **AI-powered command-line interface (CLI) assistant** that instantly translates natural language requests into precise, executable shell commands. This tool aims to enhance developer and sysadmin productivity by providing immediate, context-aware command suggestions, replacing the need for time-consuming web searches.

The core commands are:

1.  **`how to <task>`:** Generate and execute a command based on the task.

2.  **`how setup`:** Configure AI provider keys and model preferences.

## Tech Stack
-   **Language:** Python 3.10+

-   **CLI Framework:** **Typer** (for command structure and clean argument handling)

-   **Data Validation:** **Pydantic** (Crucial for structured output validation and parsing from LLMs)

-   **AI Integration:** Native LLM SDKs (e.g., `google-genai`, `openai`, `groq`)

-   **Configuration Management:** Python's standard library for handling configuration files (e.g., INI/YAML or secure storage for API keys).

## Project Conventions

### Code Style
-   **Formatting:** Adherence to **PEP 8** standards. Use **Black** for automated code formatting.

-   **Linting:** Use **Flake8** or **Ruff** for linting.

-   **Naming Conventions:**

    -   Functions and variables: `snake_case`

    -   Classes: `PascalCase`

    -   Typer commands: Hyphenated names are acceptable for CLI, but underlying Python functions should use `snake_case`.

### Architecture Patterns
-   **Three-Layer Architecture (Separation of Concerns):**

    1.  **CLI Layer (Typer):** Handles argument parsing and user I/O.

    2.  **Core Logic Layer:** Manages configuration, OS detection, and dynamic prompt assembly.

    3.  **AI Gateway Layer:** Abstracts communication with LLM SDKs, manages structured output parsing (Pydantic), and implements Tool Use.

-   **Dependency Injection:** Use simple dependency injection (passing objects) to make the AI Gateway swappable (allowing easy switching between Gemini, OpenAI, etc.).

### Testing Strategy
-   **Unit Tests:** Mandatory coverage for all Core Logic components (e.g., configuration parsing, OS detection, prompt generation).

-   **Integration Tests:** Critical tests for the AI Gateway Layer to ensure successful communication with at least one mock LLM provider and reliable parsing of the structured Pydantic output.

-   **Functional Tests (CLI End-to-End):** Verify the `how setup` and `how to` commands work correctly in an end-to-end scenario (including the safety confirmation prompt).

### Git Workflow
-   **Branching Strategy:** **GitHub Flow** or **Feature Branch Workflow**.

    -   `main` branch is always stable (production ready).

    -   All development occurs on feature branches (e.g., `feat/add-gemini-support`).

-   **Commit Conventions:** Use **Conventional Commits** (e.g., `feat:`, `fix:`, `docs:`) for clear history and automatic changelog generation.

## Domain Context
-   **Shell Agnostic:** The tool must generate commands compatible with various shell environments (Bash, Zsh, Fish) and detect the target OS (Linux, macOS, Windows PowerShell) to avoid syntax errors.

-   **Safety First:** Commands involving destructive operations (e.g., `rm -rf`, permission changes) require explicit flagging in the System Prompt to emphasize caution and utilize the mandatory safety confirmation step.

-   **Task Complexity:** The solution must be capable of generating complex, piped commands (`command1 | command2 > file`) or multi-step logical commands (`command1 && command2`).

## Important Constraints
-   **Execution Safety:** The interactive confirmation prompt (`Execute? [y/N/e]`) is **mandatory** for all generated commands. Direct execution without user confirmation is strictly forbidden.

-   **Structured Output:** All LLM responses used to generate the final command **must** adhere to the defined Pydantic `ShellCommand` schema. Failures to parse the schema must trigger an automatic retry or a user-friendly error message.

-   **API Key Security:** API keys must not be stored in plain text configuration files. They should be retrieved primarily from secure environment variables.

## External Dependencies
-   **LLM Providers:** Google Gemini API, OpenAI API, Groq API (at minimum).

-   **Python Libraries:** `typer`, `pydantic`, `requests` (for potential internal service health checks).

-   **System Dependencies:** Standard operating system utilities for OS and shell detection (e.g., `platform` module, environment variables).
