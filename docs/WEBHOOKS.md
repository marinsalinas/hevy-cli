# Hevy API Webhooks & Events

## Current Status

_Updated 2026-12-10._ Hevy now supports **webhooks** for new workouts
(developers.hevy.com, section "API key & webhooks"). Polling the workout
events endpoint remains available and is still needed for updates and deletes.

## Webhooks

### How Hevy delivers

- Hevy sends a `POST` with body `{"workoutId": "<uuid>"}` every time a **new**
  workout is saved (one call per workout session, not per routine).
- The payload only includes `workoutId`. Fetch the full workout with
  `GET /v1/workouts/{workoutId}` (CLI: `hevy workouts get <workoutId>`).
- **One webhook URL per account.**

### Receiver requirements

- Respond **`200 OK` within 5 seconds**. Any other status, including other 2xx
  codes (`201`, `202`, `204`), counts as a failure.
- **Redirects are not followed.** Register the final URL.
- Optional `Authorization` header: if configured, Hevy sends it with every
  request, so the receiver can verify the call comes from Hevy.

Recommended pattern: check the `Authorization` header, return `200`
immediately, then fetch the workout and do any work asynchronously. Make
processing idempotent on `workoutId`, since retries can deliver the same
workout more than once.

### Retries and removal

Failed deliveries are retried **3 times** (after 1, 5 and 15 minutes). If the
last retry fails, **Hevy removes the webhook** and emails the account owner.
You must then re-register it in the Hevy developer UI. Use polling (below) to
reconcile anything missed while it was down.

### Setup

Webhook setup is done in the **Hevy developer UI** (developers.hevy.com, "API
key & webhooks"). No API endpoint for creating, listing or deleting webhook
subscriptions has been found, so this CLI does not manage them.

## Alternative: Polling-Based Events

The API also provides a **polling-based event system** for tracking changes to
workouts. Use it as a fallback when no webhook is configured, to reconcile
after a webhook was removed, or to catch updates and deletes (the webhook only
fires for new workouts):

### Workout Events Endpoint

```
GET /v1/workouts/events?since=<ISO8601>&page=1&pageSize=10
```

This endpoint returns workout update and delete events since a given timestamp. It can be used to detect:

- Workouts that were **updated** after a certain time
- Workouts that were **deleted** after a certain time

#### CLI Usage

```bash
# List recent workout events
hevy workouts events

# Events since a specific date
hevy workouts events --since 2024-01-01T00:00:00Z
```

#### Polling Strategy

To simulate real-time notifications, you can poll this endpoint periodically:

1. Store the last poll timestamp
2. Call `/v1/workouts/events?since=<last_poll_time>`
3. Process any returned events
4. Update the stored timestamp

**Recommended polling interval:** 5-15 minutes (to stay within rate limits).

## Rate Limits

The Hevy API enforces rate limits (HTTP 429). The CLI handles this automatically with exponential backoff retries, but polling scripts should respect a reasonable interval.

## Future Considerations

If Hevy exposes an API for managing webhook subscriptions, this CLI could be
extended with commands such as `hevy webhooks list|create|delete`. Until then,
subscriptions are managed only in the Hevy developer UI.

## Alternatives for Real-Time Notifications

Webhooks are the primary real-time option for new workouts. Without a
webhook, or for updates and deletes, consider:

1. **Cron job + events endpoint**: Set up a cron job that polls `/v1/workouts/events` and sends notifications (email, Slack, etc.) when new events are detected.
2. **CI/CD integration**: Use `hevy workouts events --since` in a scheduled pipeline to trigger downstream actions.
