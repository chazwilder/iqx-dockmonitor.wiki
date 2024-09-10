# DockDoorStateManager

```mermaid
classDiagram
    class DockDoorStateManager {
        +door_repository: Arc<DoorStateRepository>
        +command_processor: Arc<Mutex<CommandProcessor>>
        +sensor_processor: Arc<SensorDataProcessor>
        +wms_processor: Arc<WmsDataProcessor>
        +db_event_manager: Arc<DatabaseEventManager>
        +event_dispatcher: Arc<EventDispatcher>
        +lifecycle: Arc<StateManagerLifecycle>
        +new(settings: &Settings, db_service: Arc<DatabaseService>) : (Self, Receiver<DockDoorEvent>)
        +run()
        -shutdown()
        +update_sensors(sensor_values: Vec<PlcVal>) : DockManagerResult<Vec<DockDoorEvent>>
        +update_from_wms(wms_data: Vec<WmsDoorStatus>) : DockManagerResult<Vec<DockDoorEvent>>
        +process_wms_events(wms_events: Vec<WmsEvent>) : DockManagerResult<Vec<DockDoorEvent>>
        +dispatch_event(event: DockDoorEvent) : DockManagerResult<()>
        +dispatch_events(events: Vec<DockDoorEvent>) : DockManagerResult<()>
        +trigger_shutdown()
        +add_db_event(event: DbInsert) : DockManagerResult<()>
        +flush_db_events() : DockManagerResult<()>
        +get_door(plant_id: &str, door_name: &str) : Option<DockDoor>
        +update_door(plant_id: &str, door: DockDoor) : Result<(), DockManagerError>
        +insert_db_event(event: DbInsert) : Result<(), DockManagerError>
        +get_door_repository() : Arc<DoorStateRepository>
    }
    class DoorStateRepository
    class CommandProcessor
    class SensorDataProcessor
    class WmsDataProcessor
    class DatabaseEventManager
    class EventDispatcher
    class StateManagerLifecycle
    class Settings
    class DatabaseService
    class DockDoorEvent
    class PlcVal
    class WmsDoorStatus
    class WmsEvent
    class DbInsert
    class DockDoor
    class DockManagerResult
    class DockManagerError

    DockDoorStateManager --> DoorStateRepository : uses
    DockDoorStateManager --> CommandProcessor : uses
    DockDoorStateManager --> SensorDataProcessor : uses
    DockDoorStateManager --> WmsDataProcessor : uses
    DockDoorStateManager --> DatabaseEventManager : uses
    DockDoorStateManager --> EventDispatcher : uses
    DockDoorStateManager --> StateManagerLifecycle : uses
    DockDoorStateManager ..> Settings : uses in constructor
    DockDoorStateManager ..> DatabaseService : uses in constructor
    DockDoorStateManager ..> DockDoorEvent : handles
    DockDoorStateManager ..> PlcVal : processes
    DockDoorStateManager ..> WmsDoorStatus : processes
    DockDoorStateManager ..> WmsEvent : processes
    DockDoorStateManager ..> DbInsert : handles
    DockDoorStateManager ..> DockDoor : manages
    DockDoorStateManager ..> DockManagerResult : returns
    DockDoorStateManager ..> DockManagerError : handles

```

## Overview

The `DockDoorStateManager` is a central component in the IQX Dock Monitor system. It orchestrates the overall state management of dock doors, handling various aspects such as sensor updates, WMS data processing, event dispatching, and database operations. This manager acts as a coordinator between different subsystems, ensuring coherent state management across the application.

## Key Components

The `DockDoorStateManager` contains several crucial components:

1. `door_repository`: Manages the state of individual dock doors
2. `command_processor`: Processes commands in the system
3. `sensor_processor`: Handles sensor data updates
4. `wms_processor`: Processes Warehouse Management System (WMS) data
5. `db_event_manager`: Manages database events
6. `event_dispatcher`: Dispatches events to appropriate handlers
7. `lifecycle`: Manages the lifecycle of the state manager

## Main Functions

### new(settings: &Settings, db_service: Arc<DatabaseService>)

Constructor for the `DockDoorStateManager`. It initializes all components and returns a tuple containing the manager instance and a receiver for `DockDoorEvent`s.

### run()

The main loop of the state manager. It processes commands and handles shutdown signals.

### update_sensors(sensor_values: Vec<PlcVal>)

Updates sensor values and generates corresponding events.

### update_from_wms(wms_data: Vec<WmsDoorStatus>)

Updates the state based on WMS data and generates corresponding events.

### process_wms_events(wms_events: Vec<WmsEvent>)

Processes WMS events and generates database insert events.

### dispatch_event(event: DockDoorEvent) and dispatch_events(events: Vec<DockDoorEvent>)

Dispatches single or multiple events to appropriate handlers.

### trigger_shutdown()

Initiates the shutdown process for the state manager.

### add_db_event(event: DbInsert) and flush_db_events()

Adds a database event to be processed or flushes all pending database events.

### get_door(plant_id: &str, door_name: &str)

Retrieves the state of a specific dock door.

### update_door(plant_id: &str, door: DockDoor)

Updates the state of a specific dock door.

### insert_db_event(event: DbInsert)

Inserts a database event directly.

### get_door_repository()

Returns a reference to the door repository.

## Error Handling

Most functions return a `DockManagerResult<T>` or `Result<T, DockManagerError>`, allowing for proper error propagation and handling throughout the system.

## Concurrency and Thread Safety

The manager uses `Arc` (Atomic Reference Counting) for sharing components across threads safely. The `command_processor` is additionally protected by a `Mutex` to ensure thread-safe access.

## Lifecycle Management

The `StateManagerLifecycle` component handles the startup and shutdown processes, ensuring proper initialization and cleanup of resources.

## Developer Notes

- When extending this manager, ensure that all new operations maintain thread safety.
- The manager is designed to work in an asynchronous environment. Any new functionality should be compatible with this model.
- Consider the performance implications of database and WMS operations, especially in high-frequency update scenarios.
- Logging is used for debugging and monitoring. Maintain and extend this logging as needed.

## Future Improvements

1. Implement a more sophisticated command queue system for better prioritization of operations.
2. Add support for distributed state management for multi-node deployments.
3. Implement a caching layer for frequently accessed door states to reduce database load.
4. Add comprehensive metrics and telemetry for better system monitoring and performance optimization.
5. Implement a more robust error recovery mechanism for critical components.
