# Nicholas Moriarty

Building practical backend tools in Python. My focus is HTTP APIs, SQL, testing,
and services that keep working when data, networks, or dependencies fail.

## Projects

| Project | What it does | Engineering focus |
| --- | --- | --- |
| [Uptime Monitor](https://github.com/nickmori05/uptime-monitor) | Check HTTP endpoints, track incidents, and send alerts | Bounded concurrency, per-target thresholds and webhook routing, uptime ranges and error budgets, safe history pruning, watcher heartbeat and health probe, fault-injection tests |

Each project has a quick start, an automated test suite that runs in GitHub
Actions, and notes on its design and current limits. Features land through
pull requests.

**Tools:** Python, SQL and SQLite, FastAPI, Docker, AWS (Lambda, DynamoDB,
CloudFront, CDK), GitHub Actions

**Currently learning:** per-user authorization, worker leases and crash
recovery, and at-least-once delivery.
