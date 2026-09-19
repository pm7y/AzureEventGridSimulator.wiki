The simulator includes an optional web-based dashboard for monitoring events and debugging issues.

## Configuration

The dashboard is enabled by default. To disable it, add `dashboardEnabled: false` to your `appsettings.json`:

```json
{
  "dashboardEnabled": false,
  "topics": [
    ...
  ]
}
```

You can optionally configure a dedicated port for the dashboard:

```json
{
  "dashboardPort": 5000,
  "topics": [
    ...
  ]
}
```

## Accessing the Dashboard

The dashboard is available at `/dashboard` on any topic port. For example, if you have a topic configured on port 60101:

```
https://localhost:60101/dashboard
```

If you've configured a `dashboardPort`, the dashboard is also available on that port (it stays available on every topic port too).

## Features

- **Event History**: View events received by the simulator (in-memory, up to 100 events per topic)
- **Delivery Status**: Track delivery attempts to each subscriber (Delivered, Failed, Pending, Retrying)
- **Rejected Events**: View events that failed validation with error details and the raw request body
- **Topic Filtering**: Filter events by topic name
- **Auto-refresh**: Dashboard automatically refreshes every 3 seconds (can be toggled off)
- **Clear History**: Reset all event history and statistics

## Dashboard Statistics

The dashboard displays real-time statistics:

| Stat | Description |
|------|-------------|
| Total Received | Total events received since startup |
| In History | Events currently in the history buffer (max 100 per topic) |
| Delivered | Subscriber deliveries currently in history with status Delivered |
| Failed | Subscriber deliveries currently in history that failed or were dead-lettered |
| Pending | Subscriber deliveries currently in history that are pending, in progress or retrying |
| Rejected | Requests rejected since startup because they failed validation or parsing (400, 401, 413 or 415). Requests that fail SAS key or token authentication aren't counted |
| Active Topics | Number of enabled (non-disabled) topics |

An event gets one delivery for each subscriber it's sent to, so Delivered, Failed and Pending count those subscriber deliveries, not events. Retries don't add to them.

## Dashboard API

The dashboard exposes REST API endpoints for programmatic access:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/dashboard/api/events` | GET | List recent events. Optional query param: `topic` to filter by topic name |
| `/dashboard/api/events/{id}` | GET | Get details of a specific event by ID |
| `/dashboard/api/stats` | GET | Get current statistics (totals, counts by status) |
| `/dashboard/api/rejections` | GET | List the 50 most recent rejected requests with error details |
| `/dashboard/api/clear` | DELETE | Clear all event history and rejection records |

## Technical Details

- **Event history is in-memory only** - Events are lost when the simulator restarts
- **Maximum 100 events per topic** are retained in history (oldest are removed when the per-topic limit is reached)
- **The 50 most recent rejected requests** are retained (oldest are removed first). The Rejected count isn't capped
- **Auto-refresh interval** is 3 seconds when enabled
- **Only Total Received and Rejected are running totals** since startup. Delivered, Failed, Pending and In History reflect only the events still in the history buffer, so they can drop as old events are evicted. Clear History resets all of them

## Security

The dashboard has no authentication, so anyone who can reach the simulator's ports can use it:

- The dashboard UI and every `/dashboard/api/*` endpoint are served on every enabled topic port, and on `dashboardPort` if you set one. The simulator listens on all network interfaces (`0.0.0.0`), not only `localhost`. A topic's `key` doesn't protect the dashboard.
- `/dashboard/api/events/{id}` returns each event's full payload and each subscriber's endpoint (the whole webhook URL for HTTP subscribers, including any key in its query string). `/dashboard/api/rejections` returns up to the first 4096 characters of each rejected request body.
- `DELETE /dashboard/api/clear` wipes the event history and rejection records.

On a shared or untrusted network, such as café or conference Wi-Fi, other machines can read your events and clear the history, as long as your firewall lets them reach the port. To limit this:

- Set `"dashboardEnabled": false` to turn the dashboard UI and API off. The topic endpoints keep working.
- Under Docker, publish ports on the host's loopback address only, for example `-p 127.0.0.1:60101:60101`, so they're reachable only from the host itself.

There's no setting to make the simulator listen on `localhost` only. The subscription validation URL it sends to HTTP subscribers deliberately uses a non-loopback address of this machine, so that subscribers can call it back. Whether other machines can actually reach the ports also depends on your firewall.

## Related Topics

- [Configuration](Configuration) - Dashboard configuration options
- [Retry and Dead-Letter](Retry-and-Dead-Letter) - Understanding delivery status
