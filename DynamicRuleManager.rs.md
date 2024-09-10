# DynamicRuleManager

```mermaid
classDiagram
    class DynamicRuleManager {
        -rule_factory: RuleFactory
        -config_path: PathBuf
        +new(config_path: PathBuf) : Self
        +load_rules() : Result<Vec<Arc<dyn AnalysisRule>>>
        +add_rule(rule_config: RuleConfig) : Result<()>
        -load_rule_configs() : Result<Vec<RuleConfig>>
        -save_rule_configs(configs: &[RuleConfig]) : Result<()>
    }
    class RuleFactory {
        +create_rule(rule_type: &str, config: &Value) : Result<Arc<dyn AnalysisRule>>
    }
    class RuleConfig {
        +rule_type: String
        +parameters: serde_json::Value
    }
    class AnalysisRule {
        <<interface>>
    }
    class PathBuf
    class File
    class BufReader

    DynamicRuleManager --> RuleFactory : uses
    DynamicRuleManager --> RuleConfig : manages
    DynamicRuleManager ..> AnalysisRule : creates
    DynamicRuleManager --> PathBuf : uses
    DynamicRuleManager ..> File : uses
    DynamicRuleManager ..> BufReader : uses

```

## Overview

The `DynamicRuleManager` is a crucial component in the IQX Dock Monitor system, responsible for dynamically loading, managing, and configuring analysis rules from a JSON configuration file. It works in conjunction with the `RuleFactory` to create instances of various analysis rules based on the configuration.

## Key Components

1. `rule_factory`: An instance of `RuleFactory` used to create rule instances.
2. `config_path`: A `PathBuf` representing the path to the JSON configuration file.

## Main Functions

### new(config_path: PathBuf) -> Self

Constructor for the `DynamicRuleManager`. It initializes the manager with the provided configuration file path.

### load_rules() -> Result<Vec<Arc<dyn AnalysisRule>>>

This is the core function of the `DynamicRuleManager`. It performs the following steps:
1. Opens and reads the JSON configuration file.
2. Parses the file content into a vector of `RuleConfig` structures.
3. Iterates through each `RuleConfig`, using the `RuleFactory` to create corresponding rule instances.
4. Returns a vector of thread-safe references to the created rules.

### add_rule(rule_config: RuleConfig) -> Result<()>

Adds a new rule configuration to the existing set of rules:
1. Loads the current rule configurations.
2. Adds the new configuration to the set.
3. Saves the updated configurations back to the file.

### load_rule_configs() -> Result<Vec<RuleConfig>>

A private method that loads and parses the rule configurations from the JSON file.

### save_rule_configs(configs: &[RuleConfig]) -> Result<()>

A private method that saves the provided rule configurations to the JSON file.

## Error Handling

The manager uses the `anyhow` crate for error handling, providing detailed context for any errors that occur during file operations or rule creation.

## Logging

The manager uses the `log` crate to provide informational logs about the rule loading process, which can be crucial for debugging and monitoring.

## Usage

The `DynamicRuleManager` is typically used during the initialization phase of the system to load and create all necessary analysis rules. It can also be used to dynamically add new rules at runtime.

## Developer Notes

- When modifying the configuration file format, ensure to update both the `RuleConfig` struct and the parsing logic in `load_rule_configs`.
- Consider the performance implications of frequently reloading rules, especially in a high-traffic system.
- Ensure that the JSON configuration file is properly secured, as it directly influences system behavior.

## Future Improvements

1. Implement a watch mechanism on the configuration file to automatically reload rules when changes are detected.
2. Add support for rule versioning to manage updates and rollbacks more effectively.
3. Implement a validation layer for rule configurations to catch errors early in the loading process.
4. Add support for rule dependencies and ordering in the configuration.
5. Implement a mechanism for dynamically unloading or disabling rules without system restart.