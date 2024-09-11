# ContextAnalyzer and Related Structures

```mermaid
classDiagram
    class ContextAnalyzer {
        -rules: Vec<Arc<dyn AnalysisRule>>
        +new() : Self
        +add_rule(rule: Arc<dyn AnalysisRule>)
        +analyze(dock_door: &DockDoor, event: &DockDoorEvent) : Vec<AnalysisResult>
    }
    class AnalysisRule {
        <<interface>>
        +apply(dock_door: &DockDoor, event: &DockDoorEvent) : Vec<AnalysisResult>
    }
    class AnalysisResult {
        <<enumeration>>
        Alert(AlertType)
        StateTransition(DoorState)
        Log(LogEntry)
        DbInsert(DbInsert)
        ConsolidatedEvent(ConsolidatedDockEvent)
    }
    class AlertType {
        <<enumeration>>
        LongDockingTime(Duration)
        ManualIntervention
        TrailerHostage
        UnsafeDeparture
        ManualModeAlert
        NewShipmentPreviousTrailerPresent
        ManualInterventionTimeout
        SuspendedDoor
        LongLoadingStart
        ShipmentStartedLoadNotReady
        TrailerPatternIssue
        TrailerDockedNotStarted
        TrailerDocked
        DockReady
        TrailerUndocked
    }
    class LogEntry {
        <<enumeration>>
        DockingTime
        ManualModeActivated
        LoadingStatusChange
        ShipmentUnassigned
        ShipmentAssigned
        NewShipmentPreviousTrailerPresent
        ManualInterventionStarted
        ManualInterventionSuccess
        ManualInterventionFailure
        TrailerStateChange
        SuspendedDoor
        LongLoadingStart
        TrailerHostage
        ShipmentStartedLoadNotReady
        TrailerPatternIssue
        TrailerUndocked
        WmsEvent
    }

    ContextAnalyzer --> AnalysisRule : contains
    ContextAnalyzer ..> AnalysisResult : produces
    AnalysisResult --> AlertType : contains
    AnalysisResult --> LogEntry : contains

```
## Overview

The `ContextAnalyzer` is a central component in the IQX Dock Monitor system, responsible for analyzing dock door events using a set of configurable rules. It produces various types of results, including alerts, state transitions, log entries, and database inserts.

## Key Components

### ContextAnalyzer

The main class that orchestrates the analysis process.

- **Properties**:
  - `rules`: A vector of `Arc<dyn AnalysisRule>`, representing the set of rules to be applied.

- **Methods**:
  - `new()`: Creates a new `ContextAnalyzer` with no rules.
  - `add_rule(rule: Arc<dyn AnalysisRule>)`: Adds a new rule to the analyzer.
  - `analyze(dock_door: &DockDoor, event: &DockDoorEvent) -> Vec<AnalysisResult>`: Applies all rules to a given dock door and event, producing a vector of results.

### AnalysisRule Trait

An interface that all analysis rules must implement.

- **Methods**:
  - `apply(&self, dock_door: &DockDoor, event: &DockDoorEvent) -> Vec<AnalysisResult>`: Applies the rule to a dock door and event, producing results.

### AnalysisResult Enum

Represents the different types of results that can be produced by analysis rules.

- **Variants**:
  - `Alert(AlertType)`: An alert to be triggered.
  - `StateTransition(DoorState)`: A state transition for the dock door.
  - `Log(LogEntry)`: A log entry to be recorded.
  - `DbInsert(DbInsert)`: A database insert operation.
  - `ConsolidatedEvent(ConsolidatedDockEvent)`: A consolidated event.

### AlertType Enum

Represents different types of alerts that can be generated.

- **Key Variants**:
  - `LongDockingTime(Duration)`
  - `TrailerHostage`
  - `ManualModeAlert`
  - `SuspendedDoor`
  - `ShipmentStartedLoadNotReady`
  - `TrailerDockedNotStarted`

### LogEntry Enum

Represents different types of log entries that can be generated.

- **Key Variants**:
  - `DockingTime`
  - `ManualModeActivated`
  - `LoadingStatusChange`
  - `ShipmentAssigned`
  - `TrailerStateChange`
  - `SuspendedDoor`

## Usage

1. Create a `ContextAnalyzer` instance.
2. Add analysis rules using `add_rule()`.
3. Call `analyze()` with a `DockDoor` and `DockDoorEvent` to get analysis results.
4. Process the `AnalysisResult`s as needed (e.g., trigger alerts, log events, update database).

## Developer Notes

- When implementing new analysis rules, ensure they implement the `AnalysisRule` trait.
- Consider the performance implications of adding many rules, as all rules are applied to every event.
- The `AnalysisResult` enum allows for extensibility in handling different types of outcomes from rule applications.

## Future Improvements

1. Implement rule prioritization or ordering.
2. Add support for rule dependencies.
3. Implement a caching mechanism for frequent event patterns to improve performance.
4. Add a mechanism for dynamically loading/unloading rules at runtime.
5. Implement more sophisticated error handling and logging within rules.