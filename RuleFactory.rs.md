# RuleFactory

```mermaid
classDiagram
    class RuleFactory {
        +new() : Self
        +create_rule(rule_type: &str, config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_suspended_door_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_long_loading_start_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_trailer_hostage_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_shipment_started_load_not_ready_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_trailer_pattern_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_trailer_docking_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_new_shipment_previous_trailer_present_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_manual_intervention_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
        -create_trailer_undocking_rule(config: &Value) : Result<Arc<dyn AnalysisRule>>
    }
    class AnalysisRule {
        <<interface>>
    }
    class SuspendedDoorRule
    class LongLoadingStartRule
    class TrailerHostageRule
    class ShipmentStartedLoadNotReadyRule
    class TrailerPatternRule
    class TrailerDockingRule
    class NewShipmentPreviousTrailerPresentRule
    class ManualInterventionRule
    class TrailerUndockingRule
    class DockReadyRule
    class ConsolidatedDataRule
    class WmsEventsRule

    RuleFactory ..> AnalysisRule : creates
    RuleFactory ..> SuspendedDoorRule : creates
    RuleFactory ..> LongLoadingStartRule : creates
    RuleFactory ..> TrailerHostageRule : creates
    RuleFactory ..> ShipmentStartedLoadNotReadyRule : creates
    RuleFactory ..> TrailerPatternRule : creates
    RuleFactory ..> TrailerDockingRule : creates
    RuleFactory ..> NewShipmentPreviousTrailerPresentRule : creates
    RuleFactory ..> ManualInterventionRule : creates
    RuleFactory ..> TrailerUndockingRule : creates
    RuleFactory ..> DockReadyRule : creates
    RuleFactory ..> ConsolidatedDataRule : creates
    RuleFactory ..> WmsEventsRule : creates

```

## Overview

The `RuleFactory` is a crucial component in the IQX Dock Monitor system, responsible for creating and configuring various analysis rules. It follows the Factory Method pattern, allowing for dynamic creation of different rule types based on configuration parameters.

## Key Features

1. **Dynamic Rule Creation**: Creates different types of analysis rules based on a string identifier and configuration.
2. **Configuration Handling**: Passes configuration data to each rule type for customized initialization.
3. **Extensibility**: Easily extendable to support new rule types as the system evolves.
4. **Error Handling**: Uses Rust's `Result` type for robust error handling during rule creation.

## Main Function

### create_rule(rule_type: &str, config: &Value) -> Result<Arc<dyn AnalysisRule>>

This is the core function of the `RuleFactory`. It takes two parameters:
- `rule_type`: A string identifier for the type of rule to create.
- `config`: A JSON `Value` containing configuration data for the rule.

It returns a `Result` containing either an `Arc<dyn AnalysisRule>` (a thread-safe reference to the created rule) or an error.

## Supported Rule Types

The factory can create the following types of rules:

1. SuspendedDoorRule
2. LongLoadingStartRule
3. TrailerHostageRule
4. ShipmentStartedLoadNotReadyRule
5. TrailerPatternRule
6. TrailerDockingRule
7. NewShipmentPreviousTrailerPresentRule
8. ManualInterventionRule
9. TrailerUndockingRule
10. DockReadyRule
11. ConsolidatedDataRule
12. WmsEventsRule

Each rule type has a corresponding private method in the `RuleFactory` for its creation.

## Error Handling

If an unknown rule type is requested, the factory returns an `Err` with a descriptive error message.

## Usage

The `RuleFactory` is typically used in conjunction with a configuration system that specifies which rules to create and how to configure them. This allows for flexible and dynamic setup of the analysis system.

## Developer Notes

- When adding a new rule type, ensure to:
  1. Implement the new rule class.
  2. Add a new match arm in the `create_rule` method.
  3. Create a corresponding private method for rule creation.
  4. Update any documentation or type lists to include the new rule.
- Consider the performance implications of rule creation, especially if rules are created frequently.
- Ensure that rule configurations are properly validated to prevent runtime errors.

## Future Improvements

1. Implement a caching mechanism for frequently used rule configurations to improve performance.
2. Add support for rule composition, allowing complex rules to be built from simpler ones.
3. Implement a validation layer for rule configurations to catch errors early.
4. Consider adding a mechanism for hot-reloading of rule configurations without system restart.
5. Implement metrics collection for rule creation and usage to aid in system optimization.
