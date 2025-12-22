# Retry and Dead-Letter

The simulator supports Azure Event Grid-compatible retry and dead-letter behavior. When delivery to a subscriber fails, the event is automatically retried with exponential backoff. Events that cannot be delivered after all retry attempts are written to a dead-letter folder as JSON files.

**Retry is enabled by default** (matching Azure Event Grid behavior).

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

| Setting      | Description                            | Default          |
|--------------|----------------------------------------|------------------|
| `enabled`    | Enable or disable dead-lettering       | `true`           |
| `folderPath` | Folder path for dead-letter JSON files | `./dead-letters` |

## Dead-Letter File Format

Failed events are written to: `{folderPath}/{topicName}/{subscriberName}/{timestamp}_{eventId}.json`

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
