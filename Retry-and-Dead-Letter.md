The simulator supports Azure Event Grid-compatible retry and dead-letter behavior. When delivery to a subscriber fails, the event is automatically retried with exponential backoff. Events that cannot be delivered after all retry attempts are written to a dead-letter folder as JSON files, but only for subscribers that have a `deadLetter` object configured. For every other subscriber they're dropped.

**Retry is enabled by default** (matching Azure Event Grid behavior). **Dead-lettering is not**: it only happens when the subscriber has a `deadLetter` object (see [Dead-Letter Settings](#dead-letter-settings)).

## Retry Schedule

The retry schedule follows Azure Event Grid's exponential backoff:

| Attempt | Delay    |
|---------|----------|
| 1       | 10 sec   |
| 2       | 30 sec   |
| 3       | 1 min    |
| 4       | 5 min    |
| 5       | 10 min   |
| 6       | 30 min   |
| 7       | 1 hour   |
| 8       | 3 hours  |
| 9       | 6 hours  |
| 10+     | 12 hours |

After attempt 10, retries continue every 12 hours until the event TTL expires (default 24 hours).

## HTTP Status Code Handling

| Status Code   | Behavior                                  |
|---------------|-------------------------------------------|
| 200-204       | Success - delivery complete               |
| 400, 401, 403 | Immediate dead-letter (no retry)          |
| 413           | Immediate dead-letter (payload too large) |
| 404           | Retry with minimum 5 minute delay         |
| 408           | Retry with minimum 2 minute delay         |
| 503           | Retry with minimum 30 second delay        |
| Other errors  | Retry with standard exponential backoff   |

## Retry Policy Settings

Configure retry behavior per subscriber:

```json
{
  "retryPolicy": {
    "enabled": true,
    "maxDeliveryAttempts": 30,
    "eventTimeToLiveInMinutes": 1440
  }
}
```

| Setting                    | Description                                           | Default |
|----------------------------|-------------------------------------------------------|---------|
| `enabled`                  | Enable or disable retry for this subscriber           | `true`  |
| `maxDeliveryAttempts`      | Maximum delivery attempts (1-30)                      | `30`    |
| `eventTimeToLiveInMinutes` | Time-to-live in minutes before event expires (1-1440) | `1440`  |

## Dead-Letter Settings

Configure dead-letter behavior per subscriber:

```json
{
  "deadLetter": {
    "enabled": true,
    "folderPath": "./dead-letters"
  }
}
```

> **Note:** Dead-lettering only happens when a `deadLetter` object with at least one setting is configured on the subscriber, e.g. `"deadLetter": { "enabled": true }`. Configuration binding ignores an empty `"deadLetter": {}`. `enabled: true` and `folderPath: ./dead-letters` are the defaults inside that object. Without it, an event that would be dead-lettered (its retries or time-to-live run out, its delivery fails with retry disabled, or the subscriber returns 400, 401, 403 or 413) is dropped. The Warning-level log line saying why delivery gave up is still written, and the dashboard still shows the delivery as Dead Lettered, but no file is created. Only a Debug-level log line says the event was dropped.

| Setting      | Description                            | Default          |
|--------------|----------------------------------------|------------------|
| `enabled`    | Enable or disable dead-lettering       | `true`           |
| `folderPath` | Folder path for dead-letter JSON files | `./dead-letters` |

## Dead-Letter File Format

Failed events are written to: `{folderPath}/{topicName}/{subscriberName}/{timestamp}_{eventId}.json`

The `{timestamp}` is when the event was received, in UTC to the second (`yyyyMMdd_HHmmss`), and `{eventId}` is the event's id with characters that aren't allowed in file names removed, cut to 50 characters. If two events for the same subscriber end up with the same file name (the same id, or ids that match in those first 50 characters, received in the same second), the later one overwrites the earlier file and the simulator logs a Warning that the file already exists. On a case-insensitive file system, such as the macOS and Windows defaults, file names are also matched ignoring case, so `Order-1` and `order-1` collide too. The file then keeps the earlier event's name, so its case can differ from the file name in the log.

```json
{
  "deadLetterReason": "MaxDeliveryAttemptsExceeded",
  "deliveryAttempts": 10,
  "lastDeliveryOutcome": "HttpError",
  "lastHttpStatusCode": 503,
  "lastErrorMessage": "Service Unavailable",
  "publishTime": "2025-01-15T10:30:00Z",
  "lastDeliveryAttemptTime": "2025-01-15T11:30:00Z",
  "topicName": "OrdersTopic",
  "subscriberName": "MyWebhook",
  "subscriberType": "http",
  "event": { }
}
```

## Complete Example

```json
{
  "topics": [
    {
      "name": "OrdersTopic",
      "port": 60101,
      "key": "TheLocal+DevelopmentKey=",
      "subscribers": {
        "http": [
          {
            "name": "MyWebhook",
            "endpoint": "https://myapp.com/webhooks/orders",
            "disableValidation": true,
            "retryPolicy": {
              "enabled": true,
              "maxDeliveryAttempts": 10,
              "eventTimeToLiveInMinutes": 60
            },
            "deadLetter": {
              "enabled": true,
              "folderPath": "./dead-letters"
            }
          }
        ]
      }
    }
  ]
}
```

## Disabling Retry (Fire-and-Forget)

To restore the previous fire-and-forget behavior:

```json
{
  "retryPolicy": {
    "enabled": false
  }
}
```

## Related Topics

- [HTTP Subscribers](HTTP-Subscribers) - Configure retry on HTTP subscribers
- [Service Bus Subscribers](Service-Bus-Subscribers) - Configure retry on Service Bus subscribers
- [Storage Queue Subscribers](Storage-Queue-Subscribers) - Configure retry on Storage Queue subscribers
- [Event Hub Subscribers](Event-Hub-Subscribers) - Configure retry on Event Hub subscribers
- [Configuration](Configuration) - Complete configuration reference
