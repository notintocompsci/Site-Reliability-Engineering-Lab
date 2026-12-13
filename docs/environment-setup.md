# Environment Setup

Install Git, a supported Node.js LTS release, and Docker Desktop or another local Docker-compatible runtime. Add tools such as kind, kubectl, Prometheus, Grafana, and k6 only in the weeks that require them. Follow each tool's official installation documentation for your operating system.

Run Linux process, `/proc`, `ss`, and traffic-control exercises in a disposable Linux container or VM. Keep port bindings on loopback or an isolated container network. Use synthetic data and local-only credentials. Each exercise must document cleanup before any failure or load scenario is run.
