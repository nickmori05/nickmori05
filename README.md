# Nicholas Moriarty

Building practical backend tools in Python. My focus is HTTP APIs, SQL, testing,
and services that keep working when data, networks, or dependencies fail.

## Projects

| Project | What it does | Engineering focus |
| --- | --- | --- |
| [Status Probes](https://github.com/nickmori05/status-probes) | Multi-region uptime probes and a public status page on AWS | Lambda probes in three regions, quorum across regions, DynamoDB global tables, CloudFront status page, SNS alerts, CDK with OIDC deploys, cost estimates before deploy |
| [Ticket Backend](https://github.com/nickmori05/ticket-backend) | Track support tickets over HTTP or from the terminal | Scoped, rotatable, rate-limited API tokens, idempotency keys on every write, ETag/If-Match updates, audit log, transactional outbox with SMTP delivery, suppressions and one-click unsubscribe |
| [Uptime Monitor](https://github.com/nickmori05/uptime-monitor) | Check HTTP endpoints, track incidents, and send alerts | Bounded concurrency, per-target thresholds and webhook routing, uptime ranges and error budgets, safe history pruning, watcher heartbeat and health probe, fault-injection tests |
| [Datatrail](https://github.com/nickmori05/datatrail) | Compare CSV snapshots and trace each record to its source | Typed, rule-based, and range validation, per-record provenance, streamed diffs in bounded memory, byte-level import verification, comma, semicolon, tab, and pipe files |
| [ApplyTrack](https://github.com/nickmori05/applytrack) | Track job applications and follow-ups from the terminal | Dated status history with undo, searchable notes, stats by company and month, JSON backup and restore, schema migrations and integrity checks |

Each project has a quick start, an automated test suite that runs in GitHub
Actions, and notes on its design and current limits. Features land through
pull requests.

**Tools:** Python, SQL and SQLite, FastAPI, Docker, AWS (Lambda, DynamoDB,
CloudFront, CDK), GitHub Actions

**Currently learning:** per-user authorization, worker leases and crash
recovery, and at-least-once delivery.
