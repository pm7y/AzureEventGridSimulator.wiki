This guide explains how to use .NET Aspire for local development of AzureEventGridSimulator.

## Prerequisites

- .NET 10.0 SDK
- Docker Desktop (Windows/macOS) or Docker Engine (Linux)
- Visual Studio 2022 17.14+ or VS Code with C# DevKit

## Getting Started

### 1. Start the Aspire AppHost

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

### 2. Open the Aspire Dashboard

The dashboard URL will be displayed in the console output (`https://localhost:17156` with the default `https` profile in `src/AzureEventGridSimulator.AppHost/Properties/launchSettings.json`).

The dashboard provides:

- **Resources**: View status of all running services
- **Console Logs**: Real-time logs from all services
- **Structured Logs**: Searchable structured log entries
- **Traces**: Distributed traces showing request flows
- **Metrics**: Performance metrics

### 3. Publish Events

The Event Grid Simulator will be available at the configured topic ports (e.g., `https://localhost:60101`).

Use the existing [Postman collection](Schema-Support#using-postman) or curl:

```bash
curl -k -X POST https://localhost:60101/api/events \
  -H "Content-Type: application/json" \
  -H "aeg-sas-key: TheLocal+DevelopmentKey=" \
  -d '[{"id":"1","eventType":"test","subject":"test","eventTime":"2025-01-01T00:00:00Z","data":{},"dataVersion":"1.0"}]'
```

The key must match the one `simulator-config.json` sets for the topic; a different key gets `401 Unauthorized`. The `-k` flag tells curl not to verify the local HTTPS certificate.

### 4. View Traces in Dashboard

After publishing events, open the **Traces** tab in the Aspire dashboard to see:

- Incoming HTTP request
- Event parsing and validation
- Subscriber delivery attempts
- Retry operations (if any)

## Alternative: Docker Compose

If you prefer Docker Compose over Aspire, the existing setup still works:

```bash
cd docker
docker compose up --build
```

Both methods provide the same Azure emulator services. The difference is:

- **Aspire**: Integrated dashboard, automatic service discovery, OpenTelemetry traces
- **Docker Compose**: Traditional approach, requires manual Seq setup for logging

## Configuration

### Topic Configuration

Under Aspire, topics and subscribers come from `src/AzureEventGridSimulator.AppHost/simulator-config.json`, which `AppHost.cs` passes to the simulator with `--ConfigFile`. As with any config file, it's loaded on top of the simulator's own `appsettings.json`, and environment variables override it (see [Command Line Configuration](Configuration#command-line-configuration)).

The AppHost injects the emulators' connection strings as environment variables:

- `AEGS_topics__0__subscribers__storageQueue__0__connectionString`
- `AEGS_topics__0__subscribers__serviceBus__0__connectionString`
- `AEGS_topics__0__subscribers__eventHub__0__connectionString`

That's why the storage queue, Service Bus and Event Hub subscribers in `simulator-config.json` have no connection string of their own.

### Port Configuration

When running under Aspire, the simulator's ports are managed by the AppHost. To customize:

```csharp
// In AppHost.cs
builder
    .AddProject<AzureEventGridSimulator>("simulator", launchProfileName: null)
    .WithHttpsEndpoint(60101, name: "default", isProxied: false);
```

The simulator listens on multiple ports (one per topic), so `isProxied: false` is used to bypass Aspire's reverse proxy. Topic ports themselves are configured via the simulator's own config file (`--ConfigFile`), not additional `WithHttpsEndpoint` calls.

## Troubleshooting

### Service Bus Emulator Crashes

If using Docker 4.33.0+ on ARM macOS, the Service Bus Emulator may crash due to azure-sql-edge compatibility. Workaround:

- Use an earlier Docker version, or
- Run on x64 architecture

### Multi-Port Issues

If only one topic port works, ensure `isProxied: false` is set for all endpoints, or configure ports via Kestrel in appsettings.json.

### Dashboard Not Loading

Check that the dashboard port (17156 by default) is not in use by another application.

## Deployment

Aspire is **only for local development**. Production deployments continue using:

- Docker image: `pmcilreavy/azureeventgridsimulator:latest`
- .NET Tool: `dotnet tool install -g AzureEventGridSimulator`

Aspire components (AppHost, ServiceDefaults) are not included in production deployments.

## Related Topics

- [Configuration](Configuration) - Complete configuration reference
- [Docker](Docker) - Alternative Docker Compose deployment
- [DotNet Tool](DotNet-Tool) - .NET tool installation
- [Troubleshooting](Troubleshooting) - Common issues and solutions
