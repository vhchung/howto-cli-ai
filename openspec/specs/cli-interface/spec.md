# cli-interface Specification

## Purpose
TBD - created by archiving change create-cli-assistant. Update Purpose after archive.
## Requirements
### Requirement: CLI Command Structure
The system SHALL provide a command-line interface using Typer framework with two primary commands.

#### Scenario: Help command discovery
- **WHEN** user runs `how --help`
- **THEN** system displays available commands: `setup` and `to`

#### Scenario: Setup command availability
- **WHEN** user runs `how setup`
- **THEN** system enters configuration mode for API keys and model preferences

#### Scenario: Command generation
- **WHEN** user runs `how to <natural language task>`
- **THEN** system generates and proposes a shell command for the task

### Requirement: Configuration Management
The system SHALL allow users to configure AI provider settings through a dedicated setup command.

#### Scenario: Initial configuration
- **WHEN** user runs `how setup`
- **THEN** system prompts for API keys and default model selection
- **AND** stores configuration securely in environment variables

#### Scenario: Provider selection
- **WHEN** configuring multiple providers
- **THEN** system allows users to set default provider and per-model preferences
- **AND** validates API key connectivity during setup

### Requirement: Safety Confirmation Dialog
The system SHALL require explicit user confirmation before executing any generated command.

#### Scenario: Destructive command confirmation
- **WHEN** generated command contains destructive operations (rm -rf, chmod, etc.)
- **THEN** system prominently displays safety warnings
- **AND** requires explicit "y" confirmation with highlighted risks

#### Scenario: Simple command confirmation
- **WHEN** generated command is non-destructive
- **THEN** system displays command and explanation
- **AND** prompts with "Execute? [y/N/e]" where 'e' shows explanation

### Requirement: Command Output Formatting
The system SHALL format generated commands and explanations clearly for user review.

#### Scenario: Command preview
- **WHEN** system generates a command
- **THEN** command is displayed in a distinct format (code block or highlighted)
- **AND** includes brief explanation of what the command does

#### Scenario: Error formatting
- **WHEN** an error occurs during generation or execution
- **THEN** error message is user-friendly and actionable
- **AND** includes suggestions for resolution

