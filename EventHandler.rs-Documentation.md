# EventHandler

```mermaid
classDiagram
    class EventHandler {
        -event_queue: Arc<Mutex<mpsc::Receiver<DockDoorEvent>>>
        -door_repository: Arc<DoorStateRepository>
        -context_analyzer: Arc<ContextAnalyzer>
        -alert_manager: Arc<AlertManager>
        -monitoring_queue: Arc<MonitoringQueue>
        -consolidated_event_sender: mpsc::Sender<ConsolidatedDockEvent>
        +new(event_queue, door_repository, context_analyzer, alert_manager, monitoring_queue, db_service) : Self
        +run() : DockManagerResult<()>
        +process_event(event: DockDoorEvent) : DockManagerResult<Vec<DbInsert>>
        -insert_db_events(db_events: &[DbInsert]) : DockManagerResult<()>
        -create_alert(alert_type: context_analyzer::AlertType, door: &DockDoor) : Alert
        -add_to_monitoring_queue(alert_type: context_analyzer::AlertType, door: &DockDoor)
        -process_consolidated_events(receiver: mpsc::Receiver<ConsolidatedDockEvent>, db_service: Arc<DatabaseService>)
    }
    class DoorStateRepository
    class ContextAnalyzer
    class AlertManager
    class MonitoringQueue
    class DatabaseService
    class DockDoorEvent
    class DbInsert
    class DockDoor
    class Alert
    class ConsolidatedDockEvent
    class DockManagerResult
    class DockManagerError

    EventHandler --> DoorStateRepository : uses
    EventHandler --> ContextAnalyzer : uses
    EventHandler --> AlertManager : uses
    EventHandler --> MonitoringQueue : uses
    EventHandler --> DatabaseService : uses
    EventHandler ..> DockDoorEvent : processes
    EventHandler ..> DbInsert : generates
    EventHandler ..> DockDoor : interacts with
    EventHandler ..> Alert : creates
    EventHandler ..> ConsolidatedDockEvent : sends
    EventHandler ..> DockManagerResult : returns
    EventHandler ..> DockManagerError : handles

```


## Overview

The `EventHandler` is a critical component in the IQX Dock Monitor system, responsible for processing events related to dock doors. It acts as a central hub for event processing, coordinating between various subsystems such as state management, context analysis, alerting, and monitoring.

## Key Components

1. `event_queue`: A thread-safe queue for receiving `DockDoorEvent`s.
2. `door_repository`: Manages the state of individual dock doors.
3. `context_analyzer`: Analyzes events to generate insights and determine necessary actions.
4. `alert_manager`: Handles the creation and dispatch of alerts.
5. `monitoring_queue`: Manages items for continuous monitoring.
6. `consolidated_event_sender`: Sends consolidated events for database insertion.

## Main Functions

### new(event_queue, door_repository, context_analyzer, alert_manager, monitoring_queue, db_service)

Constructor for the `EventHandler`. It initializes all components and spawns a task to handle consolidated events.

### run()

The main loop of the event handler. It continuously processes events from the queue until the queue is closed or an error occurs.

### process_event(event: DockDoorEvent)

Processes a single dock door event. This method:
1. Retrieves the associated dock door state.
2. Analyzes the event using the `ContextAnalyzer`.
3. Handles resulting state transitions, alerts, or logs.
4. Updates the door's state.
5. Inserts any generated `DbInsert` events into the database.

### insert_db_events(db_events: &[DbInsert])

Inserts a batch of database events into the repository.

### create_alert(alert_type: context_analyzer::AlertType, door: &DockDoor)

Creates an `Alert` based on the given `AlertType` and `DockDoor` information.

### add_to_monitoring_queue(alert_type: context_analyzer::AlertType, door: &DockDoor)

Adds appropriate `MonitoringItem`s to the monitoring queue based on the alert type.

### process_consolidated_events(receiver: mpsc::Receiver<ConsolidatedDockEvent>, db_service: Arc<DatabaseService>)

Asynchronously processes consolidated events, inserting them into the database.

## Error Handling

The `EventHandler` uses `DockManagerResult` for error handling, which allows for proper error propagation throughout the system. Errors are logged for debugging and monitoring purposes.

## Concurrency and Thread Safety

The handler uses `Arc` (Atomic Reference Counting) and `Mutex` for thread-safe access to shared resources. It's designed to work in an asynchronous environment, leveraging Tokio for task management.

## Event Flow

1. Events are received through the `event_queue`.
2. Each event is processed by `process_event`:
   - The event is analyzed by the `context_analyzer`.
   - Resulting actions (state transitions, alerts, logs) are handled.
   - Database events are generated and inserted.
3. Alerts are created and dispatched via the `alert_manager`.
4. Monitoring items are added to the `monitoring_queue` for continuous tracking.
5. Consolidated events are sent for asynchronous database insertion.

## Developer Notes

- When extending the `EventHandler`, ensure that new event types are properly handled in `process_event`.
- Consider the performance implications of database operations, especially for high-frequency events.
- Maintain and extend logging for effective debugging and system monitoring.
- The handler is designed for asynchronous operation. Ensure any new functionality is compatible with this model.

## Future Improvements

1. Implement a more sophisticated event prioritization system.
2. Add support for batch processing of events for improved efficiency.
3. Implement a caching mechanism for frequently accessed door states.
4. Add more comprehensive metrics and telemetry for system performance monitoring.
5. Implement a more robust error recovery mechanism for critical failures.
