# Configuration Management

## Purpose
Manage secure API key storage and provider selection for the howto-cli AI assistant.

## Requirements

### Requirement: Secure API Configuration
The system SHALL securely manage API keys for LLM providers.

#### Scenario: Environment variable storage
- **WHEN** user configures provider
- **THEN** API keys are stored securely as environment variables
- **AND** no sensitive data is logged or exposed
- **AND** system validates key formats before use

#### Scenario: Provider configuration validation
- **WHEN** selecting provider in setup
- **THEN** system validates API key availability from both file and environment
- **AND** provides clear feedback for missing or invalid keys
- **AND** prevents use of providers without proper credentials

#### Scenario: Persistent configuration storage
- **WHEN** user runs `how setup` command
- **THEN** configuration is saved to `$HOME/.howto-cli-ai/config.json`
- **AND** API keys are stored securely in the configuration file
- **AND** configuration persists across system reboots

#### Scenario: Environment variable fallback
- **WHEN** config file API key is not available
- **THEN** system falls back to environment variables
- **AND** environment variables take precedence over config file
- **AND** existing environment variable workflows continue to work

#### Scenario: Provider switching
- **WHEN** user selects different provider in setup
- **THEN** default provider is updated in configuration file
- **AND** update occurs regardless of whether API key is changed
- **AND** CLI uses the newly selected provider for subsequent commands

### Requirement: Multi-Provider Support
The system SHALL support configuration of multiple AI providers.

#### Scenario: Provider selection
- **WHEN** user runs `how setup` command
- **THEN** user can choose from supported providers (Gemini, OpenAI, Groq)
- **AND** each provider has appropriate API key validation
- **AND** provider switching updates default selection

#### Scenario: Configuration persistence
- **WHEN** user configures providers
- **THEN** default provider preference is maintained
- **AND** API keys remain available across sessions
- **AND** provider choice persists CLI restarts

#### Scenario: Enhanced persistence with config file
- **WHEN** user configures multiple providers
- **THEN** all provider settings are saved in persistent config file
- **AND** configuration survives system reboots
- **AND** user can switch between providers without re-entering keys

### Requirement: Configuration File Management
The system SHALL implement robust JSON-based configuration file management.

#### Scenario: Automatic directory creation
- **WHEN** configuration is first saved
- **THEN** system creates `$HOME/.howto-cli/` directory if it doesn't exist
- **AND** directory uses appropriate permissions (user read/write only)
- **AND** creation handles concurrent access safely

#### Scenario: Configuration loading with error handling
- **WHEN** configuration file is corrupted or missing
- **THEN** system falls back to default configuration
- **AND** user receives clear error message about configuration issues
- **AND** system continues to function with environment variables

### Requirement: Enhanced Setup Command
The system SHALL improve the setup experience with proper provider management.

#### Scenario: Setup command provider persistence
- **WHEN** user runs setup with existing environment API key
- **THEN** setup still updates default provider if user chooses different option
- **AND** user clearly understands what provider is being used as default
- **AND** setup provides confirmation of provider changes

### Requirement: CLI Provider Selection Fixes
The system SHALL correct CLI provider selection logic.

#### Scenario: Correct provider usage
- **WHEN** user generates commands with `how to`
- **THEN** system uses configured default provider
- **AND** provider selection is not affected by parameter issues
- **AND** mock provider is only used when no API keys are available
