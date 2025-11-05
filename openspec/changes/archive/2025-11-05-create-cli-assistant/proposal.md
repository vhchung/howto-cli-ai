## Why
Create an AI-powered CLI assistant that instantly translates natural language requests into precise, executable shell commands, enhancing developer and sysadmin productivity by replacing time-consuming web searches with immediate, context-aware command suggestions.

## What Changes
- **Initial CLI Implementation**: Complete new codebase with `how to` and `how setup` commands
- **AI Integration Framework**: Abstraction layer supporting multiple LLM providers (Gemini, OpenAI, Groq)
- **Safety-First Execution**: Mandatory confirmation prompts for all generated commands
- **Structured Output Parsing**: Pydantic-based validation for LLM responses
- **Configuration Management**: Secure API key storage and model preferences
- **Shell-Aware Command Generation**: OS and shell detection for cross-platform compatibility

## Impact
- **New capabilities**: CLI interface, AI integration, command generation, safety mechanisms
- **Code structure**: Three-layer architecture (CLI, Core Logic, AI Gateway) 
- **Testing requirements**: Unit tests for core logic, integration tests for AI Gateway, functional tests for CLI
- **Dependencies**: New dependencies on Typer, Pydantic, and LLM SDKs
- **User workflow**: Enables natural language to shell command translation with safety guarantees
