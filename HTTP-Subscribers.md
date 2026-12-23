HTTP subscribers deliver events to webhook endpoints via HTTP POST requests.

## Settings

| Setting             | Description                                                                                                                                                            |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`              | The name of the subscriber. It can only contain letters, numbers, and dashes.                                                                                          |
| `endpoint`          | The subscription endpoint URL. Events received by topic will be sent to this address.                                                                                  |
| `disabled`          | (Optional) Set to `true` to disable this subscriber. Events will not be delivered to disabled subscribers.                                                             |
| `disableValidation` | (Optional) Set to `true` to disable subscription validation. Default is `false`, which means subscription validation will be attempted each time the simulator starts.  |
| `deliverySchema`    | (Optional) Override the delivery schema for this specific subscriber. Values: `EventGridSchema` or `CloudEventV1_0`. Takes precedence over the topic's `outputSchema`. |
| `properties`        | (Optional) Custom headers to add to each request. See [Custom Headers](#custom-headers).                                                                               |
| `filter`            | (Optional) Event filtering configuration. See [Filtering](Filtering).                                                                                                  |
| `retryPolicy`       | (Optional) Retry policy settings. See [Retry and Dead-Letter](Retry-and-Dead-Letter).                                                                                  |
| `deadLetter`        | (Optional) Dead-letter settings. See [Retry and Dead-Letter](Retry-and-Dead-Letter).                                                                                   |

## Basic Example

```json
{
  "subscribers": {
    "http": [
      {
        "name": "MyWebhook",
        "endpoint": "https://myapp.com/webhooks/events",
        "disableValidation": true
      }
    ]
  }
}
```

## Subscription Validation

When a subscription is added to Azure Event Grid, it first sends a validation event to the subscription endpoint. The validation event contains a `validationCode` which the subscription endpoint must echo back. If this does not occur, Azure Event Grid will not enable the subscription.

More information about subscription validation can be found at [Azure Event Grid webhook event delivery](https://docs.microsoft.com/en-us/azure/event-grid/webhook-event-delivery).

The simulator mimics this validation behavior at startup, but it can be disabled using the `disableValidation` setting.

What happens next depends on how the endpoint answers:

- **HTTP 200 with the validation code**: the subscriber is validated and starts receiving events.
- **HTTP 200 without the code**: the simulator logs a manual validation URL (containing a code derived from a hash of the endpoint URL) and waits for someone to open it.
- **Anything else**, including other success codes such as 202, a timeout (60 seconds) or no connection: the simulator tries again every 5 seconds, so a subscriber can start after the simulator. The manual validation URL works in the meantime.

A subscriber that isn't validated within 10 minutes of startup is marked as failed and receives no events until the simulator is restarted. Events published before a subscriber is validated aren't sent to it.

## Custom Headers

From version 6.2.0, you can add up to 10 custom headers to each request, like Azure's [custom delivery properties](https://learn.microsoft.com/azure/event-grid/delivery-properties):

```json
{
  "name": "MyWebhook",
  "endpoint": "https://myapp.com/webhooks/events",
  "properties": {
    "Authorization": { "type": "static", "value": "Bearer my-token" },
    "X-Customer-Id": { "type": "dynamic", "value": "data.customerId" }
  }
}
```

- **Static**: the `value` is sent as it is.
- **Dynamic**: the `value` is a path into the event: `Id`, `Subject`, `EventType`, `EventTime`, `DataVersion`, `Source`, `Topic`, or `data.propertyName` / `data.nested.property`. Only strings, numbers and booleans are sent. The header is left out if the event doesn't have the property.

The simulator won't start if:

- a subscriber has more than 10 headers, or the same header twice.
- a name starts with `aeg-`, is a content header such as `Content-Type`, or is `Connection`, `Expect`, `Host` or `Transfer-Encoding`. These are the simulator's rules, and Azure's may differ.
- a static value is longer than 4,096 bytes, or contains a line break or anything else that isn't printable ASCII.

When a dynamic value breaks those rules, the event is still delivered, without that header, and the simulator logs a warning. The same goes for a value that isn't in the format a well-known header needs, such as an `Authorization` value of `abc==` with no scheme. Azure [drops those too](https://learn.microsoft.com/azure/event-grid/delivery-properties).

The validation event has the headers as well. Dynamic values are read from the validation event itself, so most are left out. Azure doesn't document what it does with those.

Most shells can't `export` a variable with a hyphen in its name, such as `AEGS_topics__0__subscribers__http__0__properties__X-Api-Key__value`. Set those headers in a config file, or with `docker run -e` or Docker Compose.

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
            "name": "OrdersWebhook",
            "endpoint": "https://myapp.com/webhooks/orders",
            "disableValidation": true,
            "filter": {
              "includedEventTypes": ["Order.Created", "Order.Updated"]
            },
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

## Legacy Format

For backwards compatibility, HTTP subscribers can also be configured as a flat array:

```json
{
  "subscribers": [
    {
      "name": "MyWebhook",
      "endpoint": "https://myapp.com/webhooks/events",
      "disableValidation": true
    }
  ]
}
```

## Related Topics

- [Configuration](Configuration) - Complete configuration reference
- [Filtering](Filtering) - Event filtering options
- [Retry and Dead-Letter](Retry-and-Dead-Letter) - Retry policies and dead-lettering
- [Schema Support](Schema-Support) - Delivery schema options
