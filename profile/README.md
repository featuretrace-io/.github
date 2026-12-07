# FeatureTrace

**Bugs, by feature.** FeatureTrace is an observability platform that indexes traces and logs by **product feature**, such as Checkout, instead of by service. It decides what to keep after each request ends: errors, slow requests and the features you name are stored, and the quiet rest is sampled.

[Website](https://featuretrace.io) · [Docs](https://featuretrace.io/docs) · [Blog](https://featuretrace.io/blog) · [X](https://x.com/featuretrace) · [LinkedIn](https://www.linkedin.com/company/featuretrace-io) · [YouTube](https://www.youtube.com/@featuretrace)

## Repositories

| Repository | What it is |
| --- | --- |
| [**ft-agent**](https://github.com/featuretrace-io/ft-agent) | The collector (Go, Apache 2.0). It receives OTLP over HTTP and gRPC, and logs from Docker containers and Kubernetes pods. It holds each trace until the request is over, applies your keep policy and sends what it kept to FeatureTrace. Ships with a Helm chart and multi-arch images. |
| [**demos**](https://github.com/featuretrace-io/demos) | *Northline Books*, a small online shop for trying FeatureTrace end to end. It runs on Docker Compose or a local Kubernetes cluster and includes traffic and incident scripts: payment outage, slow search, card declines and more. |
| [**sdk-go**](https://github.com/featuretrace-io/sdk-go) | Instrumentation for Go HTTP services. HTTP middleware opens a trace per request, tags it with a feature, and writes OpenTelemetry log records to stdout. It also propagates the trace to downstream calls. |
| [**sdk-nodejs**](https://github.com/featuretrace-io/sdk-nodejs) | Instrumentation for NestJS. It provides a JSON logger, trace propagation and a `@Feature()` decorator that tags every log line a route writes. |

## Get started quickly

### 1. See it working with the demo

```bash
git clone https://github.com/featuretrace-io/demos && cd demos
docker compose up --build -d
```

Open the shop at http://localhost:8080 and the FeatureTrace dashboard at http://localhost:3009. Place an order, then filter the dashboard on `checkout`. Next, break the payment processor from the shop and watch the failed checkouts arrive.

### 2. Measure the cut on your own traffic

In dry run, the agent exports everything and only counts what it would drop:

```bash
docker run --rm -p 4317:4317 -p 4318:4318 \
  -e FEATURETRACE_AGENT_ENDPOINT=<your-ingest-endpoint>:50051 \
  -e FEATURETRACE_AGENT_DRY_RUN=true \
  ghcr.io/featuretrace-io/ft-agent

# point your OpenTelemetry SDK at :4317 (gRPC) or :4318 (HTTP), then:
curl -s localhost:4318/stats
# "bytes_saved_ratio": 0.82  → 82% less volume would reach the backend
```

### 3. Tell it what to keep

A policy is an ordered list in which the first matching rule wins. Every kept record carries the reason and the rule that kept it.

```yaml
policies:
  - { name: errors,   type: error }
  - { name: slow,     type: latency,   threshold: 1s }
  - { name: checkout, type: attribute, key: feature, values: ["checkout"] }
  - { name: rest,     type: sample,    rate: 0.05 }
```

### 4. Name your features

**Go**

```go
log := sdk.NewLogger("orders-api")
mux.Handle("/checkout", sdk.Feature("checkout", checkoutHandler))
http.ListenAndServe(":8080", log.Middleware(mux))
```

**NestJS**

```ts
@Feature('checkout')
@Post('checkout')
placeOrder() { /* every log line here is tagged feature=checkout */ }
```

Services without an SDK still work. Label a container `featuretrace.io/enabled=true`, or annotate a pod, and the agent collects its logs.

Read on in the [quick start](https://featuretrace.io/docs/start), the [agent docs](https://featuretrace.io/docs/agent) and [how tail decisions work](https://featuretrace.io/docs/tail-decisions).

## Why FeatureTrace

- **Feature first.** During an incident, the question is "is checkout broken, for whom, and why?", not "which pod is unhealthy?". Open a feature and see the kept logs and traces from every service it touched.
- **Keep what matters.** Whole traces are judged after they finish, so you stop paying to store healthy, repetitive traffic.
- **Measure before you cut.** Dry run shows the saving before anything is dropped.
- **OpenTelemetry in, no lock-in.** Anything with an OTel SDK works. The agent can also send the same kept data to Datadog, New Relic or Grafana Cloud, so you can compare.

## Where we're headed

FeatureTrace is in early development. On the roadmap:

- Spans and logs stored together, with a single query model across signals
- Keep policies managed from the backend that adapt to error spikes and budgets
- An MCP server, so Claude, Cursor or any MCP client can ask "what broke checkout in the last hour?"
- Metrics and user journeys, linking checkout drop-offs to the errors that caused them

## Get in touch

Questions, feedback or interest in becoming a design partner: **[hello@featuretrace.io](mailto:hello@featuretrace.io)**
