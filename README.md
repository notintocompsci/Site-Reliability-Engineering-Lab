# Site Reliability Engineering Lab

A practical, local-first 24-week engineering laboratory for building, debugging, and operating reliable distributed systems. It is designed for experienced software engineers moving toward SRE, Production Engineering, and Infrastructure roles.

## Technologies

Node.js, TypeScript, Linux, Docker, Docker Compose, PostgreSQL, Redis, Kubernetes, kind, Prometheus, Grafana, OpenTelemetry, Alertmanager, and k6. Exercises run locally where practical; Linux-specific work can use a Linux container or VM.

## 24-week curriculum

All weeks begin incomplete. Progress is maintained manually.

| Week | Topic | Hands-on Assignment | Status |
|---:|---|---|:---:|
| 01 | [Linux Processes and Signals](01-linux-networking-containers/week-01-linux-processes/README.md) | Build a Node.js program that manages worker processes, handles SIGINT/SIGTERM, and compares graceful with forced termination. | [ ] |
| 02 | [CPU, Memory, and Resource Troubleshooting](01-linux-networking-containers/week-02-resource-troubleshooting/README.md) | Create controlled CPU and memory workloads, capture a memory-growth issue, diagnose with Linux and Node profiling tools, then verify the fix. | [ ] |
| 03 | [Networking Fundamentals and Debugging](01-linux-networking-containers/week-03-networking/README.md) | Implement a local TCP client/server and reproduce delayed responses, refused connections, resets, and name-resolution failures. | [ ] |
| 04 | [Containers and Service Lifecycle](01-linux-networking-containers/week-04-containers/README.md) | Containerize a Node.js REST service and PostgreSQL with Compose; define startup, readiness, health, and shutdown behavior. | [ ] |
| 05 | [Monitoring Fundamentals](02-observability-monitoring/week-05-monitoring-fundamentals/README.md) | Instrument a Node.js API with request, error, and latency metrics; expose a metrics endpoint and generate local traffic. | [ ] |
| 06 | [Prometheus and PromQL](02-observability-monitoring/week-06-prometheus/README.md) | Configure Prometheus to scrape the API; add counters, gauges, and histograms and write queries for rates and latency. | [ ] |
| 07 | [Grafana Dashboards](02-observability-monitoring/week-07-grafana/README.md) | Build a provisioned Grafana dashboard for RED and resource signals; validate it under traffic spikes and failures. | [ ] |
| 08 | [Distributed Tracing](02-observability-monitoring/week-08-distributed-tracing/README.md) | Instrument a two-service Node.js request path with OpenTelemetry and inspect a deliberately slow dependency call. | [ ] |
| 09 | [Service Level Indicators and Objectives](03-reliability-engineering/week-09-sli-slo/README.md) | Define availability and latency SLIs for the API, set reasoned SLO targets, and calculate compliance from synthetic traffic. | [ ] |
| 10 | [Error Budgets](03-reliability-engineering/week-10-error-budgets/README.md) | Write a TypeScript error-budget calculator and simulate request-volume and multi-window burn scenarios. | [ ] |
| 11 | [Alerting Engineering](03-reliability-engineering/week-11-alerting/README.md) | Configure Prometheus rules and Alertmanager to notify a local webhook receiver; test warning, critical, firing, and resolved states. | [ ] |
| 12 | [Incident Response and Postmortems](03-reliability-engineering/week-12-incident-response/README.md) | Simulate a local service outage, follow a runbook, record a timeline, recover, and write your own blameless postmortem. | [ ] |
| 13 | [Kubernetes Fundamentals](04-kubernetes-operations/week-13-kubernetes/README.md) | Deploy the API into a local kind cluster; configure Deployment, Service, config, and startup/readiness/liveness probes. | [ ] |
| 14 | [Kubernetes Troubleshooting](04-kubernetes-operations/week-14-kubernetes-troubleshooting/README.md) | Create several intentionally broken local workloads and diagnose them with kubectl events, logs, describe, and resource data. | [ ] |
| 15 | [Load Testing and Performance Analysis](04-kubernetes-operations/week-15-load-testing/README.md) | Use k6 against a local Node.js API, find a bottleneck, apply one optimization, and compare equivalent runs. | [ ] |
| 16 | [Capacity Planning and Autoscaling](04-kubernetes-operations/week-16-capacity-planning/README.md) | Set resource requests/limits, enable horizontal scaling in kind, and study behavior as local traffic increases. | [ ] |
| 17 | [Fault Injection and Chaos Engineering](05-failure-engineering/week-17-fault-injection/README.md) | Inject bounded dependency delay, timeout, and network impairment in a disposable multi-service environment; map failure propagation. | [ ] |
| 18 | [Resilience Patterns](05-failure-engineering/week-18-resilience-patterns/README.md) | Add and test timeouts, bounded retries with backoff/jitter, a circuit breaker, and load shedding around an unreliable local dependency. | [ ] |
| 19 | [Database Reliability](05-failure-engineering/week-19-database-reliability/README.md) | Create local PostgreSQL slow-query and connection-pressure scenarios; diagnose them, then validate a backup and restore. | [ ] |
| 20 | [High Availability and Recovery](05-failure-engineering/week-20-high-availability/README.md) | Design redundancy, simulate a local instance failure, execute recovery, and test backup restore and rollback. | [ ] |
| 21 | [Production Readiness Review](06-production-readiness/week-21-readiness-review/README.md) | Review the lab service for operational gaps and implement selected improvements with evidence for each checklist item. | [ ] |
| 22 | [Incident Simulation](06-production-readiness/week-22-incident-simulation/README.md) | Design and run a timed local incident drill against a failing distributed app; investigate and recover without a prewritten fix. | [ ] |
| 23 | [Reliability Benchmarking](06-production-readiness/week-23-reliability-benchmarking/README.md) | Combine bounded k6 load and local dependency failure injection; evaluate the system against a previously stated SLO and baseline. | [ ] |
| 24 | [SRE Capstone: Production-Oriented Distributed Application](06-production-readiness/week-24-capstone/README.md) | Design, implement, and validate a local distributed application with containers, Kubernetes, observability, SLOs, alerts, resilience, incident response, and recovery. | [ ] |

## Main learning resources

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) · [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) · [SRE resources](https://sre.google/)
- [Linux man-pages](https://man7.org/linux/man-pages/) · [Node.js Learn](https://nodejs.org/en/learn) · [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [Docker](https://docs.docker.com/) · [Kubernetes](https://kubernetes.io/docs/) · [kind](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Prometheus](https://prometheus.io/docs/) · [Grafana](https://grafana.com/docs/grafana/latest/) · [OpenTelemetry](https://opentelemetry.io/docs/) · [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana k6](https://grafana.com/docs/k6/latest/) · [PostgreSQL](https://www.postgresql.org/docs/)

## Engineering outcomes

Practice Linux and network troubleshooting, production observability, SLI/SLO and error-budget reasoning, alerting, incident response, Kubernetes operations, bounded load and fault testing, resilience patterns, database recovery, capacity planning, and evidence-based reliability decisions. All failure and load experiments are scoped to isolated local systems you own; results and incident evidence come from your own runs.
