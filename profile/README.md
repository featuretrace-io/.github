<p align="center">
  <a href="https://featuretrace.io"><img src="banner.png" alt="featureTrace: Bugs, by feature." width="100%"></a>
</p>

<p align="center">
  <a href="https://featuretrace.io">Website</a> ·
  <a href="https://featuretrace.io/docs">Docs</a> ·
  <a href="https://featuretrace.io/blog">Blog</a> ·
  <a href="https://x.com/featuretrace">X</a> ·
  <a href="https://www.linkedin.com/company/featuretrace-io">LinkedIn</a> ·
  <a href="https://www.youtube.com/@featuretrace">YouTube</a>
</p>

---

**FeatureTrace** is an observability platform that indexes traces and logs by **product feature**, such as Checkout, instead of by service.

During an incident, the question is rarely "which service is unhealthy?" It is usually "is checkout broken, for whom, since when, and why?" Most tools leave you to map services back to features by hand. They also store every request and charge you for it, even though most of that volume is healthy traffic that nobody reads.

FeatureTrace takes a different approach:

- **Feature first.** `feature` is set on every record. Open Checkout and see the kept logs and traces from every service that request touched.
- **Keep what matters.** The decision to keep or drop a request is made after it ends. Errors, slow requests and the features you name are kept, and the rest is sampled. Every kept record says why it was kept.
- **Measure before you cut.** In dry run nothing is dropped: you see how much a policy would save (`bytes_saved_ratio`) before you turn it on.
- **OpenTelemetry in, no lock-in.** Anything with an OTel SDK works. The agent can also send the same kept data to Datadog, New Relic or Grafana Cloud, so you can compare.

## Repositories

| Repository | What it is |
| --- | --- |
| [**feature-trace-agent**](https://github.com/ayoubbouguettaya/feature-trace-agent) | The open-source collector (Go, Apache 2.0). It receives OTLP over HTTP and gRPC, plus logs from Docker containers and Kubernetes pods. It holds each trace until the request is over, applies your policy, and sends what it kept to FeatureTrace. Ships with a Helm chart and multi-arch images. |
| [**feature-trace-demo**](https://github.com/ayoubbouguettaya/feature-trace-demo) | *Northline Books*, a small online shop to try everything end to end. It runs on Docker Compose or a local Kubernetes cluster and includes scripts for traffic and incidents: payment outage, slow search, card declines and more. |

## Try it in a minute

Run the agent in dry run, point your OpenTelemetry SDK at it, and see how much it would cut:

```bash
docker run --rm -p 4317:4317 -p 4318:4318 \
  -e FEATURETRACE_AGENT_ENDPOINT=featuretrace-ingest:50051 \
  -e FEATURETRACE_AGENT_DRY_RUN=true \
  ghcr.io/ayoubbouguettaya/feature-trace-agent

curl -s localhost:4318/stats
# "bytes_saved_ratio": 0.82  → 82% less volume would reach the backend
```

A policy is an ordered list in which the first matching rule wins:

```yaml
policies:
  - { name: errors,   type: error }
  - { name: slow,     type: latency,   threshold: 1s }
  - { name: checkout, type: attribute, key: feature, values: ["checkout"] }
  - { name: rest,     type: sample,    rate: 0.05 }
```

To go further, read the [quick start](https://featuretrace.io/docs/start), the [agent docs](https://featuretrace.io/docs/agent) and [how tail decisions work](https://featuretrace.io/docs/tail-decisions).

## Where we're headed

FeatureTrace is in early development. On the roadmap:

- Spans and logs stored together in ClickHouse, with a single query model across signals
- Policies managed from the backend that adapt to error spikes and budgets
- An MCP server, so Claude, Cursor or any MCP client can ask "what broke checkout in the last hour?"
- Metrics and user journeys, linking checkout drop-offs to the errors that caused them

## Get in touch

Questions, feedback or design-partner interest: **[hello@featuretrace.io](mailto:hello@featuretrace.io)**
