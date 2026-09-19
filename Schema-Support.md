The simulator supports both the Azure Event Grid schema and the CloudEvents v1.0 schema.

## Using the Simulator

Once configured and running, requests are POSTed to a topic endpoint. The endpoint format is:

```
https://localhost:<configured-port>/api/events?api-version=2018-01-01
```

## Event Grid Schema

### cURL Example

```bash
curl -k -H "Content-Type: application/json" -H "aeg-sas-key: TheLocal+DevelopmentKey=" -X POST "https://localhost:60101/api/events?api-version=2018-01-01" -d @Data.json
```

### Data.json

```json
[
  {
    "id": "8727823",
    "subject": "/example/subject",
    "data": {
      "MyProperty": "This is my awesome data!"
    },
    "eventType": "Example.DataType",
    "eventTime": "2019-01-01T00:00:00.000Z",
    "dataVersion": "1"
  }
]
```

### Event Grid Schema Validation

| Field           | Description                                               |
|-----------------|-----------------------------------------------------------|
| Id              | Must be a string. Not null or whitespace.                 |
| Subject         | Must be a string. Not null or whitespace.                 |
| EventType       | Must be a string. Not null or whitespace.                 |
| EventTime       | Must be a valid date/time.                                |
| MetadataVersion | Must be null or `1`.                                      |
| Topic           | Leave null or empty. Event Grid will populate this field. |
| DataVersion     | _Optional_. e.g. `1`.                                     |
| Data            | _Optional_. Any custom object.                            |

## CloudEvents Schema

The simulator supports CloudEvents in three modes: structured, batch, and binary.

### Structured Mode

In structured mode, the entire CloudEvent is sent as the request body.

#### cURL Example

```bash
curl -k -H "Content-Type: application/cloudevents+json" -H "aeg-sas-key: TheLocal+DevelopmentKey=" -X POST "https://localhost:60101/api/events?api-version=2018-01-01" -d @CloudEvent.json
```

#### CloudEvent.json

```json
{
  "specversion": "1.0",
  "type": "com.example.someevent",
  "source": "/mycontext/subcontext",
  "id": "A234-1234-1234",
  "time": "2025-01-15T10:30:00Z",
  "subject": "/example/subject",
  "datacontenttype": "application/json",
  "data": {
    "MyProperty": "This is my awesome data!"
  }
}
```

### Batch Mode

In batch mode, multiple CloudEvents are sent as a JSON array:

#### cURL Example

```bash
curl -k -H "Content-Type: application/cloudevents-batch+json" -H "aeg-sas-key: TheLocal+DevelopmentKey=" -X POST "https://localhost:60101/api/events?api-version=2018-01-01" -d @CloudEventsBatch.json
```

#### CloudEventsBatch.json

```json
[
  {
    "specversion": "1.0",
    "type": "com.example.event1",
    "source": "/mycontext",
    "id": "event-1",
    "data": { "message": "First event" }
  },
  {
    "specversion": "1.0",
    "type": "com.example.event2",
    "source": "/mycontext",
    "id": "event-2",
    "data": { "message": "Second event" }
  }
]
```

### Binary Mode

In binary mode, CloudEvents attributes are passed as HTTP headers:

```bash
curl -k \
  -H "Content-Type: application/json" \
  -H "aeg-sas-key: TheLocal+DevelopmentKey=" \
  -H "ce-specversion: 1.0" \
  -H "ce-type: com.example.someevent" \
  -H "ce-source: /mycontext/subcontext" \
  -H "ce-id: A234-1234-1234" \
  -H "ce-time: 2025-01-15T10:30:00Z" \
  -H "ce-subject: /example/subject" \
  -X POST "https://localhost:60101/api/events?api-version=2018-01-01" \
  -d '{"MyProperty": "This is my awesome data!"}'
```

### CloudEvents Schema Validation

| Field           | Description                                                         |
|-----------------|---------------------------------------------------------------------|
| specversion     | Required as the `ce-specversion` header in binary mode. In structured/batch mode any value is accepted (not validated). |
| type            | Must be a string. Not null or whitespace.                           |
| source          | _Optional_ in structured/batch mode. Required as the `ce-source` header in binary mode. |
| id              | Must be a string. Not null or whitespace.                           |
| time            | _Optional_. Must be a parseable date/time if provided (timezone recommended but not required). |
| subject         | _Optional_.                                                         |
| datacontenttype | _Optional_.                                                         |
| dataschema      | _Optional_. Must be a valid URI if provided.                        |
| data            | _Optional_.                                                         |
| data_base64     | _Optional_. Base64-encoded binary data. (`data` and `data_base64` are not mutually exclusive — the simulator, like Azure, does not enforce this.) |

### Extension Attributes

CloudEvents supports [extension context attributes](https://github.com/cloudevents/spec/blob/v1.0/spec.md#extension-context-attributes) — custom top-level attributes beyond the standard ones listed above. The simulator preserves any such attributes through ingestion and re-emits them unchanged when delivering to subscribers, matching Azure Event Grid's pass-through behaviour.

- **Structured and batch modes:** any unrecognised top-level JSON attribute is preserved.
- **Binary mode:** any unrecognised `ce-*` HTTP header is preserved (the `ce-` prefix is stripped, e.g. `ce-claimcheckurl` becomes the `claimcheckurl` attribute).

Like Azure, the simulator is lenient and does not validate extension attribute names.

#### Example (structured mode)

```json
{
  "specversion": "1.0",
  "type": "com.example.someevent",
  "source": "/mycontext/subcontext",
  "id": "A234-1234-1234",
  "claimcheckurl": "https://localhost/payloads/A234-1234-1234.json",
  "data": null
}
```

The `claimcheckurl` attribute is delivered to subscribers exactly as received.

> **Note:** Extension attributes are preserved on delivery but cannot currently be used as [advanced-filter](Filtering) keys, and are dropped when converting a CloudEvent to the Event Grid schema (which has no equivalent concept).

## Using Postman

The repository includes a [Postman](https://www.postman.com/) collection, [`src/postman/Azure Event Grid Simulator.postman_collection.json`](https://github.com/pm7y/AzureEventGridSimulator/blob/master/src/postman/Azure%20Event%20Grid%20Simulator.postman_collection.json), that works as a parity test suite. It's designed to run against both real Azure Event Grid and the simulator, so you can check that the two behave the same. Its folders cover the Event Grid schema, the CloudEvents schema (structured, batch and binary modes), authentication, HTTP errors, subscription validation, the health check and API versions.

To use it in Postman:

1. Import the collection and one environment from [`src/postman/environments/`](https://github.com/pm7y/AzureEventGridSimulator/tree/master/src/postman/environments):
   - **Event Grid - Sim - EventGrid Schema** and **Event Grid - Sim - CloudEvents Schema** point at the simulator's default topics from `appsettings.json` (`https://127.0.0.1:60101` and `https://127.0.0.1:60102`).
   - **Event Grid - Real - EventGrid Schema** and **Event Grid - Real - CloudEvents Schema** are templates for your own Azure topics: fill in `baseUrl` and `sasKey`.
2. Select the environment. It sets the `schema` variable (`EventGrid` or `CloudEvents`), which the collection needs to decide which schema folder to run, so don't run the collection without an environment.
3. Turn off **SSL certificate verification** in Postman's settings, because the simulator uses a self-signed development certificate.

To run it from the command line with [newman](https://www.npmjs.com/package/newman), start the simulator and run this from the repository root, once per environment:

```bash
npx newman run "src/postman/Azure Event Grid Simulator.postman_collection.json" \
  -e "src/postman/environments/Event Grid - Sim - EventGrid Schema.postman_environment.json" \
  --insecure
```

`--insecure` is newman's equivalent of turning off SSL certificate verification.

## Using Azure.Messaging.EventGrid SDK

```csharp
var client = new EventGridPublisherClient(
    new Uri("https://localhost:60101/api/events"),
    new AzureKeyCredential("TheLocal+DevelopmentKey="));

await client.SendEventAsync(new EventGridEvent(
    subject: "/example/subject",
    eventType: "Example.EventType",
    dataVersion: "1.0",
    data: new { Message = "Hello" }));
```

### Legacy SDK (Microsoft.Azure.EventGrid)

The older `EventGridClient` is still supported but deprecated:

```csharp
var client = new EventGridClient(new TopicCredentials("TheLocal+DevelopmentKey="));
await client.PublishEventsWithHttpMessagesAsync(
    topicHostname: "localhost:60101",
    events: new List<EventGridEvent> { <your event> });
```

## Schema Conversion

The simulator can convert between schemas. Use these topic settings:

- `inputSchema`: The expected schema for incoming events (`EventGridSchema` or `CloudEventV1_0`)
- `outputSchema`: The schema to use when delivering to subscribers

If not specified, the input schema is auto-detected and events are delivered in the same schema they were received in.

Individual subscribers can also override the delivery schema using the `deliverySchema` setting.

Conversion notes:

- When a CloudEvent carrying `data_base64` is converted to the Event Grid schema, the base64 string is delivered as the `data` field (the Event Grid schema has no separate binary payload field).
- Event Grid schema deliveries omit absent fields (e.g. a null `data`) rather than emitting them as `null`, matching Azure's delivery format.
- A CloudEvent `dataschema` URI is mapped to the Event Grid `dataVersion` (the trailing `v...` segment is extracted when present), and an Event Grid `dataVersion` is mapped back to a `#/schema/{dataVersion}` URI.

## Related Topics

- [Topics](Topics) - Input and output schema configuration
- [Configuration](Configuration) - Complete configuration reference
