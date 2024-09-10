# MonitoringWorker

```mermaid
classDiagram
    class MonitoringWorker {
        -queue: Arc<MonitoringQueue>
        -door_repository: Arc<DoorStateRepository>
        -alert_manager: Arc<AlertManager>
        -settings: Arc<Settings>
        +new(queue, door_repository, alert_manager, settings) : Self
        +run()
        -process_item(item: MonitoringItem) : bool
        -process_suspended_shipment(plant_id, door_name, shipment_id, suspended_at, user) : bool
        -process_trailer_docked_not_started(plant_id, door_name, docked_at) : bool
        -process_shipment_started_load_not_ready(plant_id, door_name, shipment_id, started_at) : bool
        -process_trailer_hostage(plant_id, door_name, shipment_id, detected_at) : bool
        -should_alert(duration: Duration, repeat_interval: Duration) : bool
    }
    class MonitoringQueue {
        +len() : usize
        +iter() : Iterator
        +remove(item: &MonitoringItem)
    }
    class DoorStateRepository {
        +get_door_state(plant_id: &str, door_name: &str) : Option<DockDoor>
    }
    class AlertManager {
        +handle_alert(alert: Alert) : AlertResult<()>
    }
    class Settings {
        +monitoring: MonitoringSettings
    }
    class MonitoringItem {
        <<enumeration>>
        SuspendedShipment
        TrailerDockedNotStarted
        ShipmentStartedLoadNotReady
        TrailerHostage
    }
    class Alert
    class AlertType
    class DockDoor
    class LoadingStatus
    class TrailerState
    class ManualMode

    MonitoringWorker --> MonitoringQueue : uses
    MonitoringWorker --> DoorStateRepository : uses
    MonitoringWorker --> AlertManager : uses
    MonitoringWorker --> Settings : uses
    MonitoringWorker ..> MonitoringItem : processes
    MonitoringWorker ..> Alert : creates
    MonitoringWorker ..> AlertType : uses
    MonitoringWorker ..> DockDoor : interacts with
    MonitoringWorker ..> LoadingStatus : checks
    MonitoringWorker ..> TrailerState : checks
    MonitoringWorker ..> ManualMode : checks

```

## Overview

The `MonitoringWorker` is a crucial component in the IQX Dock Monitor system, responsible for continuously monitoring and processing items from a monitoring queue. It checks various conditions related to dock doors and shipments, generating alerts when specific criteria are met.

## Key Components

1. `queue`: An `Arc<MonitoringQueue>` containing items to be monitored.
2. `door_repository`: An `Arc<DoorStateRepository>` for retrieving current door states.
3. `alert_manager`: An `Arc<AlertManager>` for sending alerts when conditions are met.
4. `settings`: An `Arc<Settings>` containing configuration parameters.

## Main Functions

### new(queue, door_repository, alert_manager, settings) -> Self

Constructor for the `MonitoringWorker`. It initializes the worker with the provided components.

### run()

The main loop of the monitoring worker. It:
1. Runs at intervals specified in the settings.
2. Retrieves all items from the monitoring queue.
3. Processes each item using `process_item`.
4. Removes items from the queue if they no longer need monitoring.

### process_item(item: MonitoringItem) -> bool

Processes a single monitoring item based on its type. Returns `true` if the item should remain in the queue, `false` otherwise.

### process_suspended_shipment(plant_id, door_name, shipment_id, suspended_at, user) -> bool

Handles suspended shipment monitoring:
1. Checks if the door is still in a suspended state.
2. Calculates the duration of the suspension.
3. Sends an alert if the suspension duration exceeds the configured threshold.

### process_trailer_docked_not_started(plant_id, door_name, docked_at) -> bool

Monitors trailers that have docked but haven't started loading:
1. Verifies if the trailer is still at the door and loading hasn't started.
2. Sends an alert if the docked duration exceeds the configured threshold.

### process_shipment_started_load_not_ready(plant_id, door_name, shipment_id, started_at) -> bool

Monitors shipments that have started loading but the dock isn't ready:
1. Checks if the dock is still not ready for loading.
2. Sends an alert if the duration exceeds the configured threshold.

### process_trailer_hostage(plant_id, door_name, shipment_id, detected_at) -> bool

Monitors potential trailer hostage situations:
1. Verifies if the conditions for a hostage situation still exist.
2. Sends an alert if the duration exceeds the configured threshold.

### should_alert(duration: Duration, repeat_interval: Duration) -> bool

Determines if an alert should be sent based on the event duration and configured repeat interval.

## Error Handling

The worker uses extensive logging to report errors and important events. Errors during alert sending are logged but don't stop the monitoring process.

## Concurrency and Thread Safety

The worker uses `Arc` (Atomic Reference Counting) for sharing components across threads safely. It's designed to run as an asynchronous task.

## Developer Notes

- When adding new monitoring item types, ensure to update the `MonitoringItem` enum and add a corresponding processing method.
- Consider the performance implications of frequent door state retrievals and alert generations.
- The `should_alert` method can be adjusted to implement more sophisticated alert frequency control.

## Future Improvements

1. Implement a more sophisticated prioritization system for monitoring items.
2. Add support for dynamic configuration updates without worker restart.
3. Implement a mechanism for manual intervention or acknowledgment of ongoing issues.
4. Add more detailed metrics and telemetry for monitoring performance and effectiveness.
5. Consider implementing a caching mechanism for frequently accessed door states to reduce database load.
