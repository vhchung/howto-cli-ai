## Context
This project aims to create a CLI assistant that bridges the gap between natural language and shell commands. The system must be safe, reliable, and work across different operating systems and shells while maintaining a clean separation of concerns.

## Goals / Non-Goals
- **Goals**: Instant natural language to shell command translation, safety-first execution, multi-LLM provider support, cross-platform compatibility
- **Non-Goals**: Command history storage, shell session management, complex multi-step workflows, custom shell integration

## Decisions
- **Decision**: Use Typer for CLI framework - provides clean command structure and automatic argument handling
- **Decision**: Pydantic for all structured data validation - ensures LLM responses match expected schema  
- **Decision**: Three-layer architecture (CLI/Logic/Gateway) - enables easy testing and provider switching
- **Decision**: Environment variables for API keys - most secure and industry standard approach
- **Algorithm**: Direct LLM calls with structured output - simpler and more reliable than RAG approaches

## Architecture Layers

### 1. CLI Layer (Typer)
- `how setup` - Configuration management command
- `how to <task>` - Main command generation functionality  
- Interactive prompts for safety confirmations
- Error presentation and user feedback

### 2. Core Logic Layer
- Configuration management with secure key storage
- OS and shell detection utilities
- Prompt assembly with context awareness
- Safety flagging for destructive operations

### 3. AI Gateway Layer  
- Abstract provider interface
- LLM SDK implementations (Gemini, OpenAI, Groq)
- Structured output parsing with Pydantic
- Error handling and retry logic

## Data Models

### ShellCommand Schema
```python
class ShellCommand(BaseModel):
    command: str
    explanation: str  
    safety_flags: List[str]
    requires_confirmation: bool = True
```

### Configuration Schema
```python
class Config(BaseModel):
    default_provider: str
    api_keys: Dict[str, str]  # Stored in env vars
    model_preferences: Dict[str, str]
```

## Security Considerations
- API keys retrieved only from environment variables, never stored in files
- All generated commands require explicit user confirmation  
- Destructive operations detected and flagged automatically
- No automatic execution without user approval

## Error Handling
- Schema parsing failures trigger retry with different prompt
- API errors handled gracefully with user-friendly messages  
- Network timeouts handled with exponential backoff
- Invalid commands are rejected before confirmation prompt

## Migration Plan
1. **Phase 1**: Core CLI structure with mock provider
2. **Phase 2**: Real LLM integration with one provider  
3. **Phase 3**: Multi-provider support and configuration
4. **Phase 4**: Safety features and comprehensive testing

## Open Questions
- Should we include shell history to improve command relevance?
- Could we integrate with specific tools (docker, kubectl) for better context?
- Should we cache commands to reduce API calls for repeated requests?
