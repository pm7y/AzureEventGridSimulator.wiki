Welcome to the Azure Event Grid Simulator documentation. This wiki provides comprehensive documentation for configuring and using the simulator.

## Quick Navigation

### Getting Started

- [Configuration](Configuration) - How to configure topics and subscribers
- [Topics](Topics) - Topic settings and schema support
- [Schema Support](Schema-Support) - EventGrid and CloudEvents schemas

### Subscriber Types

- [HTTP Subscribers](HTTP-Subscribers) - Webhook configuration
- [Service Bus Subscribers](Service-Bus-Subscribers) - Azure Service Bus queues and topics
- [Storage Queue Subscribers](Storage-Queue-Subscribers) - Azure Storage Queues
- [Event Hub Subscribers](Event-Hub-Subscribers) - Azure Event Hubs

### Advanced Features

- [Filtering](Filtering) - Event filtering and advanced filters
- [Retry and Dead-Letter](Retry-and-Dead-Letter) - Retry policies and dead-lettering
- [Dashboard](Dashboard) - Web-based monitoring UI

### Deployment

- [DotNet Tool](DotNet-Tool) - Installation and usage as .NET tool
- [Docker](Docker) - Docker and Docker Compose deployment
- [Aspire](Aspire) - Add the simulator to an Aspire AppHost, or develop it with one

### Help & Reference

- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Known Limitations](Known-Limitations) - Differences from Azure Event Grid

### For Contributors

- [Architecture](Architecture) - System design, component diagrams, and event flow
- [Contributing](Contributing) - Development setup and guidelines

## About This Simulator

A simulator that provides endpoints to mimic the functionality of [Azure Event Grid](https://azure.microsoft.com/en-au/services/event-grid/) topics and subscribers. Compatible with the `Azure.Messaging.EventGrid` SDK (and the legacy `Microsoft.Azure.EventGrid` client) and supports both the EventGrid schema and CloudEvents v1.0 schema.

### Why This Simulator?

Azure Event Grid only accepts HTTPS, so the official client libraries are used against HTTPS endpoints. Most existing simulators don't support HTTPS or use query URIs to distinguish between topics, which isn't compatible with the official client library.

This simulator:
- Supports HTTPS on each topic port
- Uses port-based topic routing (compatible with the official client)
- Supports both EventGrid and CloudEvents schemas
- Provides a dashboard for monitoring and debugging

## Getting Help

- [Troubleshooting](Troubleshooting) - Solutions to common problems
- [GitHub Issues](https://github.com/pm7y/AzureEventGridSimulator/issues) - Report bugs or request features
- [GitHub Releases](https://github.com/pm7y/AzureEventGridSimulator/releases) - Download the latest version

## Development

See the [Contributing](Contributing) page for development setup and guidelines.

This project uses [CSharpier](https://csharpier.com/) for code formatting. CSharpier runs automatically on every build.
