# Week 03 — Networking Fundamentals and Debugging

## Overview
This week develops practical SRE judgment around tcp connection lifecycle. The exercise connects software behavior to production symptoms and asks you to follow evidence from observation through diagnosis and verification.

## Learning Objectives
By the end of the week, you should be able to:

- Explain TCP connection lifecycle, DNS, ports/sockets, HTTP/TLS, timeout vs reset, retransmission and name resolution and describe their operational consequences.
- Form a testable hypothesis from system or service evidence.
- Distinguish a symptom, a contributing condition, and a verified cause.
- Measure the result of a change and state the limits of the experiment.

## Prerequisites
Use the service, operational notes, and evidence from Weeks 01–2 where useful; avoid assuming an earlier exercise is complete.

## Learning Resources
[Linux ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html), [curl man page](https://curl.se/docs/manpage.html), [Node.js net](https://nodejs.org/api/net.html), [Cloudflare DNS learning](https://www.cloudflare.com/learning/dns/what-is-dns/)

Start with the relevant sections, record the tool/runtime versions you use, and consult official documentation for platform-specific behavior.

## Key Concepts
TCP connection lifecycle, DNS, ports/sockets, HTTP/TLS, timeout vs reset, retransmission and name resolution. Reliability work depends on understanding the boundary between application behavior and the operating environment. Prefer explicit timeouts, bounded resource use, clear health semantics, and observable failure modes. A successful mitigation may restore service without removing the root cause; record them separately.

## Hands-on Assignment
Implement a local TCP client/server and reproduce delayed responses, refused connections, resets, and name-resolution failures.

### Functional Requirements
- State the normal behavior and failure hypothesis before changing the system.
- Build or configure only the smallest local component needed to test the hypothesis.
- Capture reproducible setup, trigger, observation, and recovery steps.
- Verify both the expected path and at least one boundary or failure path.
- Record actual evidence and explain what it does and does not prove.

### Technical Constraints
- Primary application runtime: a currently supported Node.js LTS release with TypeScript for typed application/tooling work.
- Use open-source, local-first tools. Docker, Compose, kind, PostgreSQL, Redis, Prometheus, Grafana, OpenTelemetry, Alertmanager, and k6 are introduced only when needed.
- Linux-specific behavior must be run in a Linux container or VM when using macOS; do not assume host tools are equivalent.
- Never target third-party or production systems. Use synthetic data, local credentials, and an isolated disposable environment.
- Do not commit secrets, generated data dumps, memory profiles, or large artifacts.

### Suggested Project Structure
Adapt this structure to the task; add only what you need.

```text
week-03-networking/
├── README.md
├── app/                 # add when the exercise needs application code
├── tests/               # add when writing automated checks
├── config/              # local-only service configuration
└── results/             # small, reviewed evidence and notes
```

## Failure Scenarios
Bind only to loopback or an isolated container network; capture only your own traffic and clean up processes after each scenario.

Before running a disruptive scenario, write down its target, bounds, stop condition, and cleanup procedure. Keep the scenario isolated and reversible.

## Testing and Verification
- Follow the assignment's acceptance criteria and verify normal, boundary, and failure behavior.
- Capture the initial condition, exact trigger, observations, and final recovered state.
- Confirm any fix by repeating the same bounded scenario under equivalent conditions.
- Include the command or procedure used and report only checks actually performed.

## Metrics and Measurements
Connect/error counts, connect and request timeout, retry count, socket states, response latency.

Define units, time window, workload, environment, and collection method. Keep observed values separate from interpretation; do not fabricate results.

## Definition of Done
- [ ] Assignment behavior and safe setup/cleanup instructions are documented.
- [ ] At least one failure or troubleshooting scenario was executed in isolation.
- [ ] Evidence supports the diagnosis and verification; mitigation and root cause are distinguished.
- [ ] Measurements include environment, workload, units, and limitations where relevant.
- [ ] Trade-offs and a prevention or follow-up action are recorded.
- [ ] Notes below are completed by the learner.

**Acceptance focus:** Implement a local TCP client/server and reproduce delayed responses, refused connections, resets, and name-resolution failures.

## Stretch Challenges
- Add a second failure mode and compare how quickly it can be detected from available evidence.
- Automate a repeatable check or recovery step and test its failure behavior.
- Evaluate a different design choice under the same workload and report the trade-off.

## Reflection Questions
1. What evidence most strongly supports your diagnosis, and what alternative hypothesis remains?
2. Which action mitigates impact, and which action addresses the verified cause?
3. How could this failure cascade or expand its blast radius at higher load?
4. What reliability or operational trade-off would you explain in an SRE design review?

## Notes and Results

### Observations
<!-- Add your own notes. -->

### Measurements
<!-- Add actual measurements with environment and workload. -->

### Incident or Debugging Timeline
<!-- Add timestamps, evidence, hypotheses, actions, and outcomes when applicable. -->

### Decisions and Lessons
<!-- Record what changed, what remains uncertain, and follow-up work. -->
