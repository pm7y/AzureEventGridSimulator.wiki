Topics are the core concept in Azure Event Grid. Each topic listens on a unique HTTPS port and can have multiple subscribers.

## Topic Configuration

See [Configuration](Configuration) for the complete list of topic settings.

### Disabling Topics

You can disable a topic by setting `disabled: true`. Disabled topics are not started and cannot receive events:

```json
{
  "topics": [
    {
      "name": "DisabledTopic",
      "port": 60102,
      "disabled": true
    }
  ]
}
```

## HTTPS Requirements

Azure Event Grid only accepts connections over HTTPS, so the simulator only supports HTTPS too.

The simulator will attempt to use the dotnet development certificate to secure each topic port. You can ensure that this certificate is installed and trusted by running:

```bash
dotnet dev-certs https --trust
```

You can also generate a certificate file (suitable for using with a Docker container):

```bash
dotnet dev-certs https --export-path ./docker/azureEventGridSimulator.pfx --password Y0urSup3rCrypt1cPa55w0rd!
```

## Subscribers

A topic can have 0 to _n_ subscribers. When a request is received for a topic, the events will be forwarded to each of the subscribers with the addition of an `aeg-event-type: Notification` header (an application property on Service Bus and Event Hub messages; Storage Queue messages carry no `aeg-*` metadata).

If the message contains multiple events, they will be sent to each subscriber one at a time inline with the Azure Event Grid behaviour. For HTTP subscribers, each event is delivered in a JSON array with a single element. For Service Bus subscribers, each event is delivered as a single JSON object (not wrapped in an array), matching Azure's actual Service Bus delivery behavior.

See the subscriber type pages for configuration details:
- [HTTP Subscribers](HTTP-Subscribers)
- [Service Bus Subscribers](Service-Bus-Subscribers)
- [Storage Queue Subscribers](Storage-Queue-Subscribers)
- [Event Hub Subscribers](Event-Hub-Subscribers)

## Key Validation

The simulator supports multiple authentication methods:

### Using aeg-sas-key (Simple)

Just set the value of the `aeg-sas-key` header to the same `key` value configured for the topic.

```bash
curl -H "aeg-sas-key: TheLocal+DevelopmentKey=" ...
```

### Using aeg-sas-token (More Secure)

Using an `aeg-sas-token` is more secure as the key is hashed and includes expiration. More information on SAS tokens can be found in the [Azure documentation](https://docs.microsoft.com/en-us/azure/event-grid/security-authentication#sas-tokens). Tokens from the Azure SDK (`EventGridSasBuilder`) and from the samples in Microsoft's documentation work. An expiry without a time zone is read as UTC.

```bash
curl -H "aeg-sas-token: r=https://...&e=2024-01-01T00:00:00Z&s=..." ...
```

### Using Authorization Header

The standard `Authorization` header with `SharedAccessSignature` scheme is also supported:

```bash
curl -H "Authorization: SharedAccessSignature r=https://...&e=2024-01-01T00:00:00Z&s=..." ...
```

### Validation Behavior

If a `key` is configured, every publish request (`POST /api/events`) must carry a valid `aeg-sas-key`, `aeg-sas-token` or `Authorization: SharedAccessSignature` header. A missing or invalid one gets a 401, and an empty `aeg-sas-key` gets a 400. Health checks, subscription validation (`/validate`), `OPTIONS` preflight and dashboard requests don't need a key.

If you want to skip validation, set the `key` to `null` in `appsettings.json`.

## Size Validation

Azure Event Grid imposes certain size limits. The simulator enforces the following defaults (matching observed Azure behavior):

- Overall message body: <= 1,536,000 bytes (~1.5 MB)
- Each individual event: <= 1,049,600 bytes (~1 MB)

Requests over either limit are rejected with `413`. You can change the limits with the root-level `eventValidationLimits.maximumOverallMessageSizeInBytes` and `eventValidationLimits.maximumEventSizeInBytes` settings; see [App Settings](Configuration#app-settings).

## Schema Support

Topics support two event schemas. See [Schema Support](Schema-Support) for details on:
- EventGrid Schema
- CloudEvents v1.0 Schema

### Input Schema

The `inputSchema` setting specifies the expected event schema for incoming requests:
- `EventGridSchema` - Azure Event Grid native schema
- `CloudEventV1_0` - CloudEvents v1.0 specification

If not specified, the schema is auto-detected from the request headers, never the payload: CloudEvents when the `Content-Type` contains `application/cloudevents+json` or `application/cloudevents-batch+json`, or when any of `ce-specversion`, `ce-id`, `ce-source` or `ce-type` is present; otherwise EventGrid schema.

### Output Schema

The `outputSchema` setting specifies how events are delivered to subscribers:
- `EventGridSchema` - Deliver in Azure Event Grid format
- `CloudEventV1_0` - Deliver in CloudEvents format

If not specified, events are delivered in the same schema they were received in.

## API Endpoints

Each topic exposes the following endpoints:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/events?api-version=2018-01-01` | POST | Publish events to the topic |
| `/api/health` | GET | Health check endpoint (returns "OK") |
| `/validate?id={code}` | GET | Subscription validation endpoint |
| `/dashboard` | GET | Dashboard UI (if enabled) |

### Health Check

The health check endpoint can be used for container orchestration and load balancer health probes:

```bash
curl -k https://localhost:60101/api/health
# Returns: OK
```

## Related Topics

- [Configuration](Configuration) - Complete configuration reference
- [Schema Support](Schema-Support) - Schema validation details
- [Filtering](Filtering) - Event filtering
