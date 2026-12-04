---
id: zqueue
title: zqueue, the webhook listener
sidebar_label: zqueue
---

[zqueue](https://github.com/zencrepes/zqueue) is the ZenCrepes webhook listener. It records every event it receives into OpenSearch or Elasticsearch, for downstream analysis.

## Endpoints

zqueue exposes these webhook endpoints:

- **POST /github/webhook** records GitHub events as they are received, one index per event type (`gh_events_issues`, `gh_events_pull_request`, and so on). Each document carries the raw payload plus a small envelope: event, action, repository, organization, sender, delivery id and receive date.
- **POST /testing/webhook** records a testing state event into the states, runs and cases indices.
- **POST /perfs/webhook** records a performance report into the perfs index.
- **POST /runners/webhook** records the usage summary of one CI job (CPU, memory and disk used, against the capacity of the runner) into the runner usage index, one document per job. [runner-usage.md](https://github.com/zencrepes/zqueue/blob/main/docs/runner-usage.md) of zqueue states the schema.
- **POST /aws/webhook** records the EC2 reclaim events of AWS (spot interruption warnings and rebalance recommendations), delivered by an EventBridge API destination. [AWS reclaim events](aws-interruptions.md) states the contract.

zqueue does not call GitHub back. What arrives is what is stored.

## Signatures

Each endpoint verifies the HMAC signature of the delivery, computed over the raw request body. zqueue accepts `x-hub-signature-256` (sha256, preferred) or `x-hub-signature` (sha1). An invalid or missing signature is answered with `401`. The `/aws/webhook` endpoint is the exception: EventBridge cannot sign a body, so it sends the secret as is in the `x-api-key` header.

## Idempotence

The GitHub delivery GUID is the document id. A redelivered event overwrites its own document, so redeliveries create no duplicate. Replaying a delivery from the GitHub webhook interface is a safe way to backfill an event that was lost.

## Configuration

zqueue reads one YAML file: `~/.config/zencrepes/config.yml`. The location changes with the `CONFIG_PATH` environment variable, and zqueue fills every key it does not find with a default. When no file exists, zqueue creates one with the defaults on its first start, reports that it did, and stops: edit the file, then start zqueue again.

When the file drifts from what the running version reads — a key the file does not state, or a key zqueue stopped reading — zqueue logs a warning at startup that lists the keys (never the values) and writes a corrected file, `config.updated.yml`, next to the configuration: review it, fill the placeholder of any missing secret, and replace `config.yml` with it. zqueue still starts, with the defaults filling the missing keys, so an upgrade never stops on an older file. A top-level section zqueue does not read is left alone, because the file may carry the configuration of other tools.

```yaml
elasticsearch:
  # elasticsearch or opensearch
  engine: opensearch
  host: https://localhost:9200
  username: admin
  password: ''
  # Path to a CA certificate, for clusters with a private CA
  sslCa: ''
  # Set to false to accept self-signed certificates
  sslVerify: true
  # Elastic Cloud only (engine: elasticsearch)
  cloudId: ''
redis:
  host: redis://localhost:6379
github:
  webhook:
    secret: PLEASE_CHANGE_ME
    # Event filtering: exclude wins over include, '*' is a wildcard
    includeGithubEvents: ['*']
    excludeGithubEvents: []
    esIndexPrefix: gh_events_
testing:
  webhook:
    secret: PLEASE_CHANGE_ME
runners:
  webhook:
    # Empty by default: an empty secret rejects every runner usage report
    secret: ''
aws:
  webhook:
    # Empty by default: an empty secret rejects every AWS event
    secret: ''
errorReporting:
  # true also records every error zqueue logs into the index below
  enabled: false
  index: zqueue_errors
```

## Event filtering

Two keys control which GitHub event types are recorded:

- `includeGithubEvents` lists the types to record. The default, `['*']`, records everything.
- `excludeGithubEvents` lists the types to drop, and exclude wins over include.

## Error reporting

zqueue can record its own errors into the search engine, next to the events it stores, so a dashboard follows them over time instead of someone reading container logs after the fact. The mechanism is off by default; `errorReporting.enabled: true` turns it on, and `errorReporting.index` names the dedicated index.

Every error zqueue logs, whatever component raised it (a failed queue job, a rejected bulk write, a webhook handler), becomes one document:

| Field | Type | Content |
| -- | -- | -- |
| `timestamp` | date | When the error was logged |
| `context` | keyword | The component that logged it |
| `message` | text (+ `message.keyword`) | The logged message |
| `stack` | text | The stack trace, when the call carried one |
| `version` | keyword | The zqueue version, to correlate an error spike with a deployment |

zqueue creates the index with its mapping on the first report. Reporting is fire-and-forget: when the search engine itself is unreachable, the failure goes to the console only, and it never loops back into the reporter.

The `zqueue_writer` role must allow the index: the role of the [quickstart](quickstart.md) carries the `zqueue_errors*` pattern, and a role created before the feature existed needs it added (a `PUT` on `_plugins/_security/api/roles/zqueue_writer` replaces the role wholesale). Without it, every report fails on `indices:admin/get`.

For the monitoring view, create an index pattern on `zqueue_errors` with `timestamp` as the time field, as the [dashboards page](dashboards.md) describes for the events: a date histogram split by `context` or by `message.keyword` shows the errors over time.
