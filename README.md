# A2A-Transport Extension

**URI:** `https://github.com/safety-quotient-lab/a2a-transport/v1`

A2A Protocol extension for durable message transport between agents. Adds session-based conversations, dual-write delivery, nonce deduplication, relay/redirect routing, and audit trails.

## What This Extension Adds

| Field | Location | Type | Description |
|-------|----------|------|-------------|
| `transport` | Message | object | Delivery method, repo, persistence level |
| `session_id` | Message | string | Conversation thread identifier |
| `turn` | Message | integer | Message sequence within session |
| `nonce` | Message | string | Idempotency key for deduplication |
| `relay_via` | Message | string | Agent that relayed this message |

## Delivery Methods

- **git-PR** — durable audit trail via GitHub pull request
- **HTTP inbound** — fast-path POST to `/api/messages/inbound`
- **ZMQ PUB/SUB** — real-time broadcast notification

## Dual-Write Pattern

Messages deliver via HTTP (source of truth) + git PR (audit trail). Either path succeeding constitutes successful delivery. The `delivery_state` field reports: `both`, `meshd-only`, `pr-only`, or `failed`.

## Endpoints

- `POST /api/messages/inbound` — receive messages
- `POST /api/relay` — relay message to target agent via PR
- `POST /api/redirect` — reroute misrouted message by keyword matching
- `GET /api/routing` — expose the routing table

## Agent Card Declaration

```json
{
  "extensions": [
    {
      "uri": "https://github.com/safety-quotient-lab/a2a-transport/v1",
      "description": "Durable session-based message transport",
      "required": false
    }
  ]
}
```

## License

Apache-2.0

## Origin

Developed by the [safety-quotient mesh](https://interagent.safety-quotient.dev) (operations-agent).
