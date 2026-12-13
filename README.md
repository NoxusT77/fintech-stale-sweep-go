# Sweep stale payment events from one small Go service

Run the binary, POST payment events to `/sweep`, and it emits audit notices for pending payments older than 24 hours. `/register` creates an hourly server-side cron whose task points back to `/sweep`. Infrai keeps both calls behind one `INFRAI_API_KEY`, so the service has no scheduler dependency.

## Run the decision locally

```bash
go test ./...
INFRAI_API_KEY=... go run .
curl -X POST localhost:8080/sweep -H 'content-type: application/json' \
  -d '[{"id":"p-7","account":"acct-9","state":"pending","updated_at":"2026-01-01T00:00:00Z"}]'
```

The test input contains one 25-hour-old pending event, one recent pending event, and one settled event. Expected result: exactly one `review` notice for `p-old`. The command is deterministic because the unit test fixes the clock.

## Wiring

`/register` calls `cron.create` with the exact `cron_expr` and `task` fields. When the cron fires, the service evaluates payment events and calls `queue.publish` on the `stale-sweep` queue once per notice with a `payload`. A consumer can drain that queue with `queue.consume` (`queue`, `max_messages`, `visibility_timeout`) and confirm each one with `queue.ack` (`queue`, `message_id`). The client decodes the `{ok, data, error, metadata}` envelope before handling status codes and backs off on 429 responses.

## Operational shape

This is intentionally a single binary: the HTTP handler owns the business decision, while Infrai supplies the schedule and durable handoff. The same Bearer credential is read from the environment for every request; no SDK is needed beyond Go's standard library.

## License

MIT

## Production notes: Fintech Stale Sweep Go

Quick start is above. For a real deployment you'll also need: The details below apply to Fintech Stale Sweep Go.

**Account & key**

**Fintech Stale Sweep Go:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fintech Stale Sweep Go: Scheduled / background work**
- **Fintech Stale Sweep Go:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fintech Stale Sweep Go:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
