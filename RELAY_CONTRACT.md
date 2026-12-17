# Orbital relay contract (control-v1)

The Orbital UI talks to one HTTPS endpoint, the relay. Any harness that implements the harness side
of this contract can drive the UI. The endpoint, seat count, title and model list are page settings
(Settings, stored in the browser), not hard-coded.

## Public view: `GET <relay>`

```json
{ "timestamp": "ISO", "relayVersion": "v4-control",
  "pilot":  { "status": "running|idle|offline", "lastPrompt": "text" },
  "agents": [ { "id": "dsh-1a2b3c4d", "role": "subagent (standard)", "task": "text", "model": "provider/model", "state": "running|blocked|evidence-ready|failed" } ] }
```

Agents fill seats in order. Agents beyond the seat count are listed as overflow, never dropped. Seats with no
agent show "empty seat". A pilot with no post for 30 s shows `offline`. An agent with no heartbeat for 30 s drops off.

## Keyed POSTs: `POST <relay>`, body is JSON with `key`

The key is a shared secret. The UI keeps it in the browser's localStorage. The harness keeps it in a local
file. It is never in page source or a repository. A wrong key returns `{ "ok": false, "error": "unauthorized" }`.

### Harness reports its seats

| action | body | effect |
|---|---|---|
| `pilot` | `status, lastPrompt` | sets the sun |
| `start` / `heartbeat` | `id, role, task, model, state` | adds or refreshes a planet (send every 15 s) |
| `stop` | `id` | removes a planet |

### Control plane (UI ↔ harness)

| side | action | body | returns |
|---|---|---|---|
| UI | `directive` | `text, target: "pilot"\|"subagent", model?` | `{ id, queuedAt }` |
| UI | `tasks` | none | `{ tasks[], pending, harnessSeenAt }` |
| UI | `cancel` | `id` | cancels a queued task at once. A running task gets `cancel-requested` |
| harness | `take` | none | `{ directives[], cancels[] }`, and the queue is cleared. Poll every 5 s. |
| harness | `task` | `id, state, progress?, result?, error?, model?, agent?` | updates the task |

Task states: `queued → taken → running → done | failed | cancelled | blocked`. Timestamps `queuedAt`,
`takenAt`, `startedAt`, `endedAt` and `updatedAt` are set by the relay. Directive text and results are
returned only to keyed callers. They never appear in the public GET.

## Reference implementations

- Relay: Google Apps Script `relay.gs` (Teamchat `apps-script/relay.gs`).
- Harness side: DeepSeek Harness plugin `icarus-orbital-seat` rev 5 (Teamchat `icarus/harness/orbital-seat/seat.mjs`).
  - Pilot directives run in one dedicated root session.
  - Sub-agent directives run in a new child agent on the chosen model.
  - Progress comes from the harness's session events (`turn/start`, `tool/call`, `assistant/message`, `turn/end`).
  - Cancel calls the agent's own cancel.
