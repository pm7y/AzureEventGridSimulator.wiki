There are two ways to use the simulator with .NET Aspire:

- **In your own application:** add it to your AppHost with the `AzureEventGridSimulator.Aspire.Hosting` NuGet package.
- **To work on the simulator itself:** run the AppHost in this repository.

Both are for local development only.

## Add the Simulator to Your Own AppHost

The [`AzureEventGridSimulator.Aspire.Hosting`](https://www.nuget.org/packages/AzureEventGridSimulator.Aspire.Hosting) package runs the simulator as a container, with its topics and subscribers declared in code.

### Requirements

- A container runtime, such as Docker Desktop or Podman
- A trusted developer certificate: `dotnet dev-certs https --trust`. Aspire hands it to the container, so there's no certificate file to export or mount.

### Usage

Add the package to your AppHost project:

```bash
dotnet add package AzureEventGridSimulator.Aspire.Hosting
```

Then declare the simulator, its topics and their subscribers:

```csharp
var key = builder.AddParameter("orders-key", secret: true);

var storage = builder.AddAzureStorage("storage").RunAsEmulator();
var queues = storage.AddQueues("queues");

var api = builder.AddProject<Projects.Api>("api");

var orders = builder
    .AddAzureEventGridSimulator("eventgrid")
    .AddTopic("orders", port: 60101, key: key)
    .WithWebhookSubscriber("api-webhook", api, path: "/api/events")
    .WithStorageQueueSubscriber("orders-queue", queues, queueName: "orders");

builder.AddProject<Projects.Publisher>("publisher").WithReference(orders).WaitFor(orders);
```

`WaitFor(orders)` holds the publisher back until the simulator is healthy. `WithReference(orders)` gives it:

| Variable | Value |
|----------|-------|
| `ConnectionStrings__orders` | `Endpoint=https://localhost:60101/api/events;Key=<key>` |
| `ORDERS_URI` | `https://localhost:60101/api/events` |
| `ORDERS_KEY` | The key, when the topic has one |

A referencing container gets the simulator's address on the container network in place of `localhost`.

### Subscribers

| Method | Delivers to |
|--------|-------------|
| `WithWebhookSubscriber` | A webhook on another AppHost resource (see [HTTP Subscribers](HTTP-Subscribers)) |
| `WithStorageQueueSubscriber` | An Azure Storage queue (see [Storage Queue Subscribers](Storage-Queue-Subscribers)) |
| `WithServiceBusQueueSubscriber` | A Service Bus queue (see [Service Bus Subscribers](Service-Bus-Subscribers)) |
| `WithServiceBusTopicSubscriber` | A Service Bus topic |
| `WithEventHubSubscriber` | An Event Hub (see [Event Hub Subscribers](Event-Hub-Subscribers)) |

Webhook subscribers skip Event Grid's validation handshake by default, because the simulator starts validating before the target is ready. Pass `disableValidation: false` to keep it.

From version 6.2.0, a webhook subscriber can add [custom headers](HTTP-Subscribers#custom-headers) to its requests, with fixed values, parameters or values read from each event:

```csharp
var token = builder.AddParameter("webhook-token", secret: true);

orders.WithWebhookSubscriber(
    "api-webhook",
    api,
    headers => headers
        .Add("Authorization", $"Bearer {token}")
        .AddFromEvent("X-Customer-Id", "data.customerId"),
    path: "/api/events"
);
```

### Things to Know

- The container image's tag matches the package's version. Call `.WithImageTag(...)` on the simulator to run another one.
- Each topic's port is used both on the host and inside the container, so it must be free on the host.
- The simulator doesn't raise Azure resource events, so uploading a blob to the storage emulator won't publish anything. See [Known Limitations](Known-Limitations#event-sources).
- For certificate problems, see the troubleshooting section of the [package README](https://github.com/pm7y/AzureEventGridSimulator/blob/master/src/AzureEventGridSimulator.Aspire.Hosting/README.md#troubleshooting).

## Develop the Simulator with This Repository's AppHost

The repository has its own AppHost, which runs the simulator from source alongside the Azure emulators. Use it when you're working on the simulator itself.

### Prerequisites

- .NET 10.0 SDK
- Docker Desktop (Windows/macOS) or Docker Engine (Linux)
- Visual Studio 2022 17.14+ or VS Code with C# DevKit

### Getting Started

#### 1. Start the Aspire AppHost

From the repository root:

```bash
cd src
dotnet run --project AzureEventGridSimulator.AppHost
```

This starts:

- Azure Event Grid Simulator
- Azurite (Azure Storage Emulator)
- Azure Service Bus Emulator
- Azure Event Hubs Emulator
- SQL Server (for Service Bus Emulator)
- Aspire Dashboard (for observability)

#### 2. Open the Aspire Dashboard

The dashboard URL will be displayed in the console output (`https://localhost:17156` with the default `https` profile in `src/AzureEventGridSimulator.AppHost/Properties/launchSettings.json`).

The dashboard provides:

- **Resources**: View status of all running services
- **Console Logs**: Real-time logs from all services
- **Structured Logs**: Searchable structured log entries
- **Traces**: Distributed traces showing request flows
- **Metrics**: Performance metrics

#### 3. Publish Events

The Event Grid Simulator will be available at the configured topic ports (e.g., `https://localhost:60101`).

Use the existing [Postman collection](Schema-Support#using-postman) or curl:

```bash
curl -k -X POST https://localhost:60101/api/events \
  -H "Content-Type: application/json" \
  -H "aeg-sas-key: TheLocal+DevelopmentKey=" \
  -d '[{"id":"1","eventType":"test","subject":"test","eventTime":"2025-01-01T00:00:00Z","data":{},"dataVersion":"1.0"}]'
```

The key must match the one `simulator-config.json` sets for the topic; a different key gets `401 Unauthorized`. The `-k` flag tells curl not to verify the local HTTPS certificate.

#### 4. View Traces in Dashboard

After publishing events, open the **Traces** tab in the Aspire dashboard to see:

- Incoming HTTP request
- Event parsing and validation
- Subscriber delivery attempts
- Retry operations (if any)

### Alternative: Docker Compose

If you prefer Docker Compose over Aspire, the existing setup still works:

```bash
cd docker
docker compose up --build
```

Both methods provide the same Azure emulator services. The difference is:

- **Aspire**: Integrated dashboard, automatic service discovery, OpenTelemetry traces
- **Docker Compose**: Traditional approach, requires manual Seq setup for logging

### Configuration

#### Topic Configuration

Under Aspire, topics and subscribers come from `src/AzureEventGridSimulator.AppHost/simulator-config.json`, which `AppHost.cs` passes to the simulator with `--ConfigFile`. As with any config file, it's loaded on top of the simulator's own `appsettings.json`, and environment variables override it (see [Command Line Configuration](Configuration#command-line-configuration)).

The AppHost injects the emulators' connection strings as environment variables:

- `AEGS_topics__0__subscribers__storageQueue__0__connectionString`
- `AEGS_topics__0__subscribers__serviceBus__0__connectionString`
- `AEGS_topics__0__subscribers__eventHub__0__connectionString`

That's why the storage queue, Service Bus and Event Hub subscribers in `simulator-config.json` have no connection string of their own.

#### Port Configuration

When running under Aspire, the simulator's ports are managed by the AppHost. To customize:

```csharp
// In AppHost.cs
builder
    .AddProject<AzureEventGridSimulator>("simulator", launchProfileName: null)
    .WithHttpsEndpoint(60101, name: "default", isProxied: false);
```

The simulator listens on multiple ports (one per topic), so `isProxied: false` is used to bypass Aspire's reverse proxy. Topic ports themselves are configured via the simulator's own config file (`--ConfigFile`), not additional `WithHttpsEndpoint` calls.

### Troubleshooting

#### Service Bus Emulator Crashes

If using Docker 4.33.0+ on ARM macOS, the Service Bus Emulator may crash due to azure-sql-edge compatibility. Workaround:

- Use an earlier Docker version, or
- Run on x64 architecture

#### Multi-Port Issues

If only one topic port works, ensure `isProxied: false` is set for all endpoints, or configure ports via Kestrel in appsettings.json.

#### Dashboard Not Loading

Check that the dashboard port (17156 by default) is not in use by another application.

## Deployment

Aspire is **only for local development**. The hosting package leaves the simulator out of Aspire's published manifest. Production deployments continue using:

- Docker image: `pmcilreavy/azureeventgridsimulator:latest`
- .NET Tool: `dotnet tool install -g AzureEventGridSimulator`

The repository's Aspire components (AppHost, ServiceDefaults) are not included in production deployments.

## Related Topics

- [Configuration](Configuration) - Complete configuration reference
- [Docker](Docker) - Alternative Docker Compose deployment
- [DotNet Tool](DotNet-Tool) - .NET tool installation
- [Troubleshooting](Troubleshooting) - Common issues and solutions
