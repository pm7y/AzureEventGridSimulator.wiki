This page explains how the Azure Event Grid Simulator works internally. It's intended for contributors and anyone interested in understanding the system design.

## System Context

The simulator acts as a local replacement for Azure Event Grid, receiving events via HTTPS and delivering them to configured subscribers.

```mermaid
flowchart LR
    Publisher["Event Publisher"]
    Developer["Developer"]

    subgraph Simulator["Azure Event Grid Simulator"]
        API["POST /api/events"]
        Dashboard["Dashboard UI"]
    end

    HTTP["HTTP Webhook"]
    SB["Azure Service Bus"]
    SQ["Azure Storage Queue"]
    EH["Azure Event Hub"]

    Publisher -->|HTTPS| API
    API -->|HTTP/HTTPS| HTTP
    API -->|AMQP| SB
    API -->|HTTPS| SQ
    API -->|AMQP| EH
    Developer -->|HTTPS| Dashboard
```

## Component Overview

The simulator is built with ASP.NET Core and follows a layered architecture:

**Controllers Layer**
- `NotificationController` - Receives event POST requests and dispatches commands
- `SubscriptionValidationController` - Handles webhook validation handshakes
- `HealthController` - Serves the `/api/health` endpoint

(The monitoring dashboard is served by `DashboardMiddleware`/`DashboardEndpoints` in the Infrastructure layer, not by a controller.)

**Middleware Layer**
- `EventGridMiddleware` - Entry point for every topic request. Asks `RequestRouter` what kind of request it is, checks SAS key authentication itself (via `SasKeyValidator`), then hands the body to `EventValidationOrchestrator` and passes the parsed events on to the controller

**Domain Layer**
- `RequestRouter` - Classifies each request (publish, subscription validation, health, dashboard, OPTIONS, 404/405) and matches a `POST /api/events` to the enabled topic listening on the request's port
- `EventValidationOrchestrator` - Runs the validation pipeline for published events: size limits, schema selection, content type, parsing and event validation
- `RequestBodyValidator` - Enforces the overall request size and per-event size limits (~1.5 MB and ~1 MB by default, configurable via [`eventValidationLimits`](Configuration#app-settings))
- `ContentTypeValidator` - Checks the `Content-Type` of CloudEvents requests (structured, batch and binary modes)
- `EventSchemaDetector` - Picks EventGrid or CloudEvents schema from the request headers when the topic has no `inputSchema`
- Schema parsers and formatters for EventGrid/CloudEvents conversion
- `SendNotificationEventsToSubscriberCommand` - Filters events per subscriber and queues deliveries
- `InMemoryDeliveryQueue` (implements `IDeliveryQueue`) - In-memory queue holding pending deliveries
- `RetryDeliveryBackgroundService` - Background worker polling the queue every second
- Delivery services (`HttpEventDeliveryService`, `ServiceBusEventDeliveryService`, `StorageQueueEventDeliveryService`, `EventHubEventDeliveryService`) - Type-specific delivery logic
- `DeadLetterService` - Writes failed events to disk
- `EventHistoryStore` - Tracks events for dashboard display

**Infrastructure Layer**
- Settings classes for configuration binding

## Event Flow

When an event is published to the simulator, it flows through several stages:

```mermaid
sequenceDiagram
    participant P as Publisher
    participant M as Middleware
    participant RR as RequestRouter
    participant V as EventValidationOrchestrator
    participant C as Controller
    participant H as CommandHandler
    participant Q as InMemoryDeliveryQueue
    participant R as RetryService
    participant D as DeliveryService
    participant S as Subscriber

    P->>M: POST /api/events
    M->>RR: Route request
    RR-->>M: Notification for the topic on this port
    M->>M: Validate SAS key (if the topic has a key)
    M->>V: Validate request body
    V->>V: Check overall size (RequestBodyValidator)
    V->>V: Use inputSchema or detect schema from headers
    V->>V: Check Content-Type (ContentTypeValidator)
    V->>V: Parse events, check event sizes, validate events
    V-->>M: Parsed events
    M->>C: Forward parsed events
    C->>H: SendNotificationEventsToSubscriberCommand

    loop For each subscriber
        H->>H: Apply filters
        H->>Q: Enqueue delivery
    end

    Note over R: Background polling (1s interval)

    R->>Q: Get due deliveries
    R->>D: Attempt delivery
    D->>S: Send event

    alt Success
        S-->>D: 200 OK
        D-->>R: DeliveryResult.Success
        R->>Q: Remove from queue
    else Failure (retryable)
        S-->>D: 503 Error
        D-->>R: DeliveryResult.Failure
        R->>R: Calculate next retry
        R->>Q: Requeue with delay
    else Failure (non-retryable)
        S-->>D: 400 Bad Request
        D-->>R: DeliveryResult.Failure
        R->>R: Dead-letter event
    end
```

### Processing Stages

1. **Routing**: `RequestRouter` classifies the request and matches a `POST /api/events` to the enabled topic listening on the request's port. If no enabled topic uses that port, the request gets a 404.

2. **Authentication**: If the topic has a `key`, the middleware requires a valid `aeg-sas-key`, `aeg-sas-token` or `Authorization: SharedAccessSignature` header. A missing or invalid one gets a 401 (an empty `aeg-sas-key` gets a 400).

3. **Request Validation**: `EventValidationOrchestrator` has `RequestBodyValidator` check the overall body size (1,536,000 bytes by default) and rejects larger requests with a 413.

4. **Schema Selection**: If the topic's `inputSchema` is set, it's used and auto-detection is skipped. Otherwise `EventSchemaDetector` chooses CloudEvents when the `Content-Type` contains `application/cloudevents+json` or `application/cloudevents-batch+json`, or when any of the `ce-specversion`, `ce-id`, `ce-source` or `ce-type` headers is present (binary mode). Anything else is treated as EventGrid schema. The payload is never inspected. For CloudEvents, `ContentTypeValidator` then checks that the `Content-Type` is acceptable for the mode and rejects it with a 415 (or a 400 for conflicting binary and structured modes).

5. **Event Parsing**: Events are parsed, each event is checked against the per-event size limit (1,049,600 bytes by default), and the events are validated against schema requirements. An EventGrid-schema event whose `topic` field was set by the publisher is rejected here with a 401. Requests rejected in stages 3 to 5, including that 401, are recorded in the event history. SAS key and token failures from stage 2 (the 401 and the empty-key 400) aren't.

6. **Filtering**: Each subscriber's filter configuration is evaluated. Events that don't match are skipped for that subscriber.

7. **Queuing**: Matching events are wrapped in `PendingDelivery` objects and added to the in-memory queue.

8. **Delivery**: The background service polls the queue every second and attempts delivery for items whose scheduled time has passed.

9. **Retry/Dead-Letter**: Failed deliveries are either requeued with exponential backoff or dead-lettered based on the failure type.

## Subscriber Delivery

Each subscriber type has a dedicated delivery service implementing `IEventDeliveryService`. The `RetryDeliveryBackgroundService` routes deliveries to the appropriate service based on subscriber type:

| Subscriber Type | Delivery Service | Protocol |
|-----------------|------------------|----------|
| HTTP Webhook | `HttpEventDeliveryService` | HTTP/HTTPS POST |
| Service Bus | `ServiceBusEventDeliveryService` | AMQP |
| Storage Queue | `StorageQueueEventDeliveryService` | HTTPS REST |
| Event Hub | `EventHubEventDeliveryService` | AMQP |

All delivery services share common responsibilities:
- Format events according to the configured delivery schema
- Add Event Grid `aeg-*` metadata (`aeg-event-type`, `aeg-subscription-name`, `aeg-delivery-count`, etc.) where the transport supports it: as HTTP request headers for webhooks and as application properties on Service Bus and Event Hub messages. Storage Queue messages carry no `aeg-*` metadata.
- Handle connection pooling and client caching
- Return a `DeliveryResult` indicating success or failure

## Retry Mechanism

The retry system follows Azure Event Grid's exponential backoff schedule. When delivery fails, the response status code determines the retry behaviour:

**Immediate Dead-Letter (non-retryable)**: 400, 401, 403, 413

**Retry with Minimum Delay**:
- 404: Wait at least 5 minutes
- 408: Wait at least 2 minutes
- 503: Wait at least 30 seconds
- Other codes: Standard exponential backoff

**Backoff Schedule**:

| Attempt | Delay |
|---------|-------|
| 1 | 10 seconds |
| 2 | 30 seconds |
| 3 | 1 minute |
| 4 | 5 minutes |
| 5 | 10 minutes |
| 6 | 30 minutes |
| 7 | 1 hour |
| 8 | 3 hours |
| 9 | 6 hours |
| 10+ | 12 hours |

Delivery is dead-lettered when TTL expires or max attempts is reached.

## Schema Support

The simulator supports both EventGrid and CloudEvents schemas with automatic detection and optional conversion.

**Input Processing**: A topic's configured `inputSchema` replaces auto-detection. Otherwise `EventSchemaDetector` looks only at the request headers, never the payload: CloudEvents is chosen when the `Content-Type` contains `application/cloudevents+json` or `application/cloudevents-batch+json`, or when any of `ce-specversion`, `ce-id`, `ce-source` or `ce-type` is present. Anything else is treated as EventGrid schema.

**Internal Model**: Both schemas are parsed into `SimulatorEvent`, a unified internal representation that exposes common properties regardless of the original format.

**Output Formatting**: Each subscriber can specify a `deliverySchema` to receive events in either format, independent of the input schema. The appropriate formatter (`EventGridSchemaFormatter` or `CloudEventSchemaFormatter`) converts the internal model to the requested output format.

## Configuration Model

Topics and subscribers are configured via `appsettings.json` and parsed into a settings hierarchy:

- `SimulatorSettings` - Root configuration containing topics array and dashboard settings
- `TopicSettings` - Individual topic with name, port, key, input/output schema, and subscribers
- `SubscribersSettings` - Container with arrays for each subscriber type (Http, ServiceBus, StorageQueue, EventHub)
- `ISubscriberSettings` - Common interface for all subscriber types defining name, filter, delivery schema, retry policy, and dead-letter settings
- `SubscriberSettingsBase` / `NamespaceSubscriberSettingsBase` - Abstract bases holding the shared subscriber properties and validation helpers; Service Bus and Event Hub share the credential fallback (`EffectiveConnectionString`) through `NamespaceSubscriberSettingsBase`

## Design Patterns

| Pattern | Usage |
|---------|-------|
| **Mediator** | Decouples controllers from command handlers |
| **Factory** | Creates schema parsers and formatters based on detected schema |
| **Strategy** | Delivery services implement common interface with type-specific logic |
| **Background Service** | Async delivery processing without blocking requests |
| **Queue** | Decouples event receipt from delivery for reliability |

## Source Code Structure

```
src/
├── AzureEventGridSimulator/                  # The simulator (also packed as the .NET tool)
│   ├── Controllers/                          # HTTP endpoints
│   ├── Dashboard/                            # Embedded dashboard UI assets
│   ├── Domain/
│   │   ├── Commands/                         # Command handlers (mediator pattern)
│   │   ├── Entities/                         # Domain models (SimulatorEvent, PendingDelivery)
│   │   │   └── Dashboard/                    # Dashboard-specific entities
│   │   ├── Filtering/                        # Subscription filter evaluation (EventFilterEvaluator)
│   │   └── Services/
│   │       ├── Dashboard/                    # Event history tracking for dashboard
│   │       ├── Delivery/                     # Subscriber-specific delivery services
│   │       ├── Retry/                        # Retry scheduling, queue, dead-letter
│   │       ├── Routing/                      # Event routing logic
│   │       └── Validation/                   # Content-type and request-body validation
│   │   (Schema detection, parsing, and formatting live directly under Domain/Services/)
│   ├── Infrastructure/
│   │   ├── Dashboard/                        # Dashboard middleware and endpoints
│   │   ├── Extensions/                       # Configuration, Kestrel and DI extensions
│   │   ├── JsonConverters/                   # Custom JSON serialization
│   │   ├── Mediator/                         # Custom mediator implementation
│   │   ├── Middleware/                       # Request validation and parsing
│   │   └── Settings/                         # Configuration models
│   │       └── Subscribers/                  # Subscriber-specific settings
│   └── Program.cs                            # Application entry point
├── AzureEventGridSimulator.AppHost/          # .NET Aspire orchestration for local development
├── AzureEventGridSimulator.Aspire.Hosting/   # Aspire hosting integration for other AppHosts (NuGet package)
├── AzureEventGridSimulator.ServiceDefaults/  # Aspire service defaults (OpenTelemetry, health checks)
├── AzureEventGridSimulator.Tests/
│   ├── UnitTests/                            # Unit tests, one folder per area (Dashboard/, Retry/, Routing/, ...)
│   │   └── Common/                           # Shared test helpers (TestHelpers, FakeTimeProvider)
│   ├── IntegrationTests/                     # In-process tests using WebApplicationFactory
│   └── ActualSimulatorTests/                 # Tests that launch the built simulator as a separate process
├── postman/                                  # Postman/newman parity collection and environments
├── Directory.Build.props                     # Shared MSBuild properties
└── Directory.Packages.props                  # Central Package Management
```

## Related Topics

- [Configuration](Configuration) - How to configure topics and subscribers
- [Retry and Dead-Letter](Retry-and-Dead-Letter) - Retry policy details
- [Filtering](Filtering) - Event filtering configuration
- [Schema Support](Schema-Support) - Schema detection and conversion

## References

Official Microsoft documentation for the Azure services and concepts this simulator emulates:

- [Azure Event Grid Overview](https://learn.microsoft.com/en-us/azure/event-grid/overview)
- [Azure Event Grid Event Schema](https://learn.microsoft.com/en-us/azure/event-grid/event-schema)
- [Azure Event Grid CloudEvents Schema](https://learn.microsoft.com/en-us/azure/event-grid/cloud-event-schema)
- [Azure Event Grid Delivery and Retry](https://learn.microsoft.com/en-us/azure/event-grid/delivery-and-retry)
- [Azure Event Grid Event Filtering](https://learn.microsoft.com/en-us/azure/event-grid/event-filtering)
- [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview)
- [Azure Storage Queues](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction)
- [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about)
