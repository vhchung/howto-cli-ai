## 1. Project Setup
- [x] 1.1 Initialize Python project structure with setup.py/pyproject.toml
- [x] 1.2 Configure development environment (Black, Flake8/Ruff, pytest)
- [x] 1.3 Set up dependency management for Typer, Pydantic, and LLM SDKs

## 2. Core Architecture
- [x] 2.1 Implement three-layer architecture scaffolding
- [x] 2.2 Create CLI layer with Typer command structure
- [x] 2.3 Implement Core Logic layer for configuration and OS detection
- [x] 2.4 Build AI Gateway abstraction layer

## 3. Configuration Management
- [x] 3.1 Implement secure API key storage (environment variables)
- [x] 3.2 Create configuration schema with Pydantic models
- [x] 3.3 Add model preference settings
- [x] 3.4 Implement `how setup` command for configuration

## 4. AI Integration
- [x] 4.1 Implement LLM provider SDK abstractions
- [x] 4.2 Add support for Google Gemini API
- [x] 4.3 Add support for OpenAI API  
- [x] 4.4 Add support for Groq API
- [x] 4.5 Implement structured output parsing with Pydantic

## 5. Command Generation
- [x] 5.1 Implement ShellCommand Pydantic schema
- [x] 5.2 Create OS and shell detection utilities
- [x] 5.3 Build prompt assembly logic with context awareness
- [x] 5.4 Add safety flagging for destructive operations
- [x] 5.5 Implement `how to` command functionality

## 6. Safety Features
- [x] 6.1 Implement mandatory confirmation dialog for execution
- [x] 6.2 Add destructive operation detection
- [x] 6.3 Create error handling for schema parsing failures
- [x] 6.4 Add retry mechanisms for LLM errors

## 7. Testing Suite
- [x] 7.1 Write unit tests for configuration and OS detection
- [x] 7.2 Create integration tests for AI Gateway with mock LLMs
- [x] 7.3 Implement functional tests for CLI commands
- [x] 7.4 Add tests for safety mechanisms and confirmation flows

## 8. Documentation & Validation
- [x] 8.1 Update project documentation with usage examples
- [x] 8.2 Validate all OpenSpec requirements with openspec validate --strict
- [x] 8.3 Create README with installation and usage instructions
