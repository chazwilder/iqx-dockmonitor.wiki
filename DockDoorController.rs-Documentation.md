# DockDoorController

```mermaid
classDiagram
    class DockDoorController {
        +settings: Arc<Settings>
        +plc_service: Arc<PlcService>
        +state_manager: Arc<DockDoorStateManager>
        +event_handler: Arc<EventHandler>
        +db_service: Arc<Mutex<DatabaseService>>
        +new(settings: Settings, plc_service: PlcService, state_manager: Arc<DockDoorStateManager>, event_handler: Arc<EventHandler>, db_service: DatabaseService) : Self
        +run_polling_cycle() : DockManagerResult<()>
        +update_wms_events() : DockManagerResult<()>
        +update_wms_door_status() : DockManagerResult<()>
        +handle_wms_event(event: WmsEvent) : DockManagerResult<DbInsert>
    }
    class Settings
    class PlcService
    class DockDoorStateManager
    class EventHandler
    class DatabaseService
    class DockManagerResult
    class WmsEvent
    class DbInsert

    DockDoorController --> Settings : uses
    DockDoorController --> PlcService : uses
    DockDoorController --> DockDoorStateManager : uses
    DockDoorController --> EventHandler : uses
    DockDoorController --> DatabaseService : uses
    DockDoorController ..> DockManagerResult : returns
    DockDoorController ..> WmsEvent : handles
    DockDoorController ..> DbInsert : creates

```

## Overview

The `DockDoorController` is a central component in the IQX Dock Monitor system. It manages the interactions between various subsystems, including PLCs (Programmable Logic Controllers), the Warehouse Management System (WMS), and the database. This controller orchestrates the flow of data and events through the system, ensuring that dock door states are consistently updated and monitored.

## Key Components

The `DockDoorController` holds references to several crucial parts of the system:

1. `settings`: Application settings (thread-safe reference)
2. `plc_service`: Service for PLC communication (thread-safe reference)
3. `state_manager`: Manages the state of dock doors (thread-safe reference)
4. `event_handler`: Processes dock door events (thread-safe reference)
5. `db_service`: Handles database operations (thread-safe, mutex-protected reference)

## Main Functions

### new(settings, plc_service, state_manager, event_handler, db_service)

Constructor for the `DockDoorController`. It initializes the controller with the provided components and logs an informational message.

### run_polling_cycle()

Executes a single polling cycle, which involves:
1. Polling sensors using the PLC service
2. Updating the state manager with new sensor values
3. Processing generated events through the event handler
4. Inserting resulting database events

This method is crucial for maintaining up-to-date information about the dock doors' status.

### update_wms_events()

Updates WMS events for doors with assigned shipments:
1. Retrieves all doors from the state manager
2. Filters doors with assigned shipments
3. Fetches WMS events for these doors concurrently
4. Processes the events and generates database insert events
5. Inserts the events into the database

This method ensures that the system is synchronized with the latest WMS information.

### update_wms_door_status()

Updates the WMS door status for all configured plants:
1. Iterates through all plants
2. Fetches WMS data for each plant
3. Updates the state manager with the fetched data
4. Processes resulting events and inserts them into the database

This method keeps the system's door status in sync with the WMS.

### handle_wms_event(event: WmsEvent)

Handles a single WMS event and creates a corresponding database insert event:
1. Extracts the user ID from the event's message notes (if applicable)
2. Constructs a `DbInsert` object representing the event
3. Returns the `DbInsert` object for database insertion

This method is used for processing individual WMS events.

## Error Handling

All main functions return a `DockManagerResult<T>`, which is an alias for `Result<T, DockManagerError>`. This allows for proper error propagation and handling throughout the system.

## Concurrency and Thread Safety

The controller uses `Arc` (Atomic Reference Counting) for sharing components across threads safely. The `db_service` is additionally protected by a `Mutex` to ensure thread-safe access to the database.

## Developer Notes

- When modifying this controller, ensure that all operations maintain thread safety.
- Consider the performance implications of database operations, especially in the polling cycle.
- Logging is used extensively for debugging and monitoring purposes. Maintain and extend this logging as needed.
- The controller is designed to be run in an asynchronous environment (using Tokio). Ensure that any added operations are compatible with this asynchronous model.

## Future Improvements

1. Implement more granular error handling and recovery mechanisms.
2. Consider adding a caching layer for frequently accessed data to reduce database load.
3. Implement a more sophisticated event prioritization system in the polling cycle.
4. Add telemetry or metrics collection to monitor the performance of various operations.

By understanding and extending this controller, developers can enhance the IQX Dock Monitor system's capabilities while maintaining its core architecture and reliability.