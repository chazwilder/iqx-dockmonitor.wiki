# IQX Dock Monitor - main.rs Documentation

`
classDiagram
    class Main {
        -init_logger()
        +run()
        +main()
    }
    class AppContext {
        +settings: Arc<Settings>
        +plc_service: PlcService
        +alert_manager: Arc<AlertManager>
        +db_service: DatabaseService
        +state_manager: Arc<DockDoorStateManager>
        +event_handler: Arc<EventHandler>
        +dock_door_controller: Arc<DockDoorController>
        +monitoring_worker: MonitoringWorker
    }
    class DockDoorController {
        +run_polling_cycle()
        +update_wms_events()
        +update_wms_door_status()
    }
    class DatabaseService {
        +fetch_empty_rack_count()
    }
    class AlertManager {
        +handle_alert()
    }
    class EventHandler {
        +run()
    }
    class MonitoringWorker {
        +run()
    }

    Main --> AppContext : uses
    AppContext --> DockDoorController : contains
    AppContext --> DatabaseService : contains
    AppContext --> AlertManager : contains
    AppContext --> EventHandler : contains
    AppContext --> MonitoringWorker : contains
`

Certainly! I'll create a detailed class diagram for the `main.rs` file and provide a wiki-style explanation for another developer to understand and continue development. Let's start with the class diagram.



First, let's create a class diagram for `main.rs`:

```mermaid
classDiagram
    class Main {
        -init_logger()
        +run()
        +main()
    }
    class AppContext {
        +settings: Arc<Settings>
        +plc_service: PlcService
        +alert_manager: Arc<AlertManager>
        +db_service: DatabaseService
        +state_manager: Arc<DockDoorStateManager>
        +event_handler: Arc<EventHandler>
        +dock_door_controller: Arc<DockDoorController>
        +monitoring_worker: MonitoringWorker
    }
    class DockDoorController {
        +run_polling_cycle()
        +update_wms_events()
        +update_wms_door_status()
    }
    class DatabaseService {
        +fetch_empty_rack_count()
    }
    class AlertManager {
        +handle_alert()
    }
    class EventHandler {
        +run()
    }
    class MonitoringWorker {
        +run()
    }

    Main --> AppContext : uses
    AppContext --> DockDoorController : contains
    AppContext --> DatabaseService : contains
    AppContext --> AlertManager : contains
    AppContext --> EventHandler : contains
    AppContext --> MonitoringWorker : contains

```

## Overview

The `main.rs` file serves as the entry point for the IQX Dock Monitor application. It initializes the application context, sets up various background tasks, and manages the main application lifecycle.

## Key Components

### AppContext

The `AppContext` struct encapsulates all the major components of the application, including:

- Settings
- PLC Service
- Alert Manager
- Database Service
- State Manager
- Event Handler
- Dock Door Controller
- Monitoring Worker

### Main Function

The `main` function is the entry point of the application. It performs the following tasks:

1. Initializes the logger
2. Calls the `run` function to start the application
3. Handles any errors that occur during execution

### Run Function

The `run` function is responsible for:

1. Initializing the application context
2. Spawning background tasks for various monitoring and polling operations
3. Waiting for a shutdown signal

## Background Tasks

The application spawns several background tasks:

1. **PLC Polling**: Polls PLC sensors every 20 seconds
2. **WMS Event Polling**: Polls for WMS events every 60 seconds
3. **WMS Door Status Polling**: Polls for WMS door status updates every 25 seconds
4. **Rack Space Utilization Check**: Checks rack space utilization hourly
5. **Event Handler**: Processes events continuously
6. **Monitoring Worker**: Runs the monitoring worker continuously

## Shutdown Process

The application listens for a Ctrl+C signal to initiate a graceful shutdown.

## Error Handling

Errors are logged using the `log` crate. Critical errors that occur during initialization or in the main loop will cause the application to exit with a non-zero status code.

## Configuration

The application uses a configuration file located at `src/config/log4rs.yaml` for logging settings, `src/config/default.yaml` for struct and application settings, and `src/config/rules.json` for modular rule settings.

## Developer Notes

- When adding new background tasks, ensure they are properly spawned and handled in the `run` function.
- The `AppContext` is shared across multiple tasks using `Arc` for thread-safe reference counting.
- Consider implementing a more robust shutdown mechanism that gracefully stops all background tasks.
- Monitor the performance of polling intervals and adjust as necessary based on system load and requirements.
- Ensure proper error handling and logging in all spawned tasks to maintain system stability and diagnostics.

## Future Improvements

1. Implement a more configurable polling mechanism, possibly using a configuration file for intervals.
2. Add health checks for each background task to ensure they're running correctly.
3. Implement a more sophisticated shutdown mechanism that ensures all tasks are properly closed before exiting.
4. Consider adding telemetry or metrics collection to monitor the performance of various components.
