# AlertManager

```mermaid
classDiagram
    class AlertManager {
        -settings: Arc<AlertConfig>
        -client: Client
        -alert_cooldown: Arc<Mutex<HashMap<String, NaiveDateTime>>>
        -monitored_alert_types: HashSet<AlertType>
        -webhook_url: String
        +new(settings: Arc<AlertConfig>, webhook_url: String) : Self
        +handle_alert(alert: Alert) : AlertResult<()>
        -send_alert(alert: &Alert) : AlertResult<()>
        -check_cooldown(key: &str, repeat_interval: u64) : bool
        -update_cooldown(alert_key: String)
    }
    class AlertConfig {
        +suspended_door: AlertThresholds
        +trailer_pattern: AlertThresholds
        +long_loading_start: AlertThresholds
        +shipment_started_load_not_ready: AlertThresholds
        +trailer_hostage: AlertThresholds
        +trailer_docked: AlertThresholds
        +dock_ready: AlertThresholds
        +trailer_undocked: AlertThresholds
    }
    class AlertThresholds {
        +initial_threshold: u64
        +repeat_interval: u64
    }
    class Alert {
        +alert_type: AlertType
        +door_name: String
        +shipment_id: Option<String>
        +duration: Option<Duration>
        +additional_info: HashMap<String, String>
        +new(alert_type: AlertType, door_name: String) : AlertBuilder
    }
    class AlertBuilder {
        -alert: Alert
        +shipment_id(shipment_id: String) : Self
        +duration(duration: Duration) : Self
        +add_info(key: String, value: String) : Self
        +build() : Alert
    }
    class AlertType {
        <<enumeration>>
        SuspendedDoor
        TrailerPatternIssue
        LongLoadingStart
        ShipmentStartedLoadNotReady
        ManualModeAlert
        ManualInterventionTimeout
        NewShipmentPreviousTrailerPresent
        TrailerHostage
        TrailerDockedNotStarted
        TrailerDocked
        DockReady
        TrailerUndocked
        RackSpace
    }
    class AlertError {
        <<enumeration>>
        SendFailure
        InvalidConfig
    }

    AlertManager --> AlertConfig : uses
    AlertManager --> Alert : handles
    AlertManager --> AlertType : monitors
    AlertManager ..> AlertError : may return
    Alert --> AlertBuilder : created by
    Alert --> AlertType : has
    AlertConfig --> AlertThresholds : contains

```

## Overview

The `AlertManager` is a crucial component in the IQX Dock Monitor system, responsible for managing, creating, and sending alerts based on various events and conditions in the dock monitoring process. It handles alert cooldowns, repeated alerts, and sends notifications through a webhook.

## Key Components

1. `settings`: Configuration settings for different alert types and their thresholds.
2. `client`: HTTP client for sending webhook requests.
3. `alert_cooldown`: A thread-safe map to manage cooldown periods for alerts.
4. `monitored_alert_types`: A set of alert types that are always monitored (bypass cooldown).
5. `webhook_url`: The URL to which alert notifications are sent.

## Main Functions

### new(settings: Arc<AlertConfig>, webhook_url: String)

Constructor for the `AlertManager`. It initializes the manager with the provided settings and webhook URL.

### handle_alert(alert: Alert)

The main method for processing an incoming alert. It:
1. Determines the cooldown key and repeat interval for the alert.
2. Checks if the alert type is in the monitored set.
3. If monitored, sends the alert immediately.
4. If not monitored, checks the cooldown period before sending.
5. Updates the cooldown timestamp after sending.

### send_alert(alert: &Alert)

Sends an alert by posting a JSON payload to the configured webhook URL.

### check_cooldown(key: &str, repeat_interval: u64)

Checks if enough time has passed since the last alert of a specific type to send another one.

### update_cooldown(alert_key: String)

Updates the last sent timestamp for a specific alert type.

## Alert Types

The system supports various alert types, including:
- Suspended Door
- Trailer Pattern Issue
- Long Loading Start
- Shipment Started Load Not Ready
- Manual Mode Alert
- Manual Intervention Timeout
- New Shipment with Previous Trailer Present
- Trailer Hostage
- Trailer Docked Not Started
- Trailer Docked
- Dock Ready
- Trailer Undocked
- Rack Space

## Alert Configuration

Each alert type can have its own configuration, including:
- Initial threshold: The time that should pass before the first alert is sent.
- Repeat interval: The minimum time between repeated alerts of the same type.

## Error Handling

The `AlertManager` uses custom `AlertError` types for error handling:
- `SendFailure`: When an alert fails to send.
- `InvalidConfig`: When there's an issue with the alert configuration.

## Concurrency and Thread Safety

The manager uses `Arc` (Atomic Reference Counting) and `Mutex` for thread-safe access to shared resources like the cooldown map. It's designed to work in an asynchronous environment.

## Developer Notes

- When adding new alert types, ensure they are properly configured in the `AlertConfig`.
- Consider the performance implications of webhook calls, especially for high-frequency alerts.
- The `monitored_alert_types` set can be extended to include more critical alerts that should bypass the cooldown mechanism.
- Logging is used extensively for debugging and monitoring purposes. Maintain and extend this logging as needed.

## Future Improvements

1. Implement a more sophisticated alert prioritization system.
2. Add support for multiple notification channels (e.g., email, SMS).
3. Implement a user-configurable alert subscription system.
4. Add alert aggregation for high-frequency events to prevent alert fatigue.
5. Implement a mechanism for alert acknowledgment and resolution tracking.
