# OpenTelemetry | Architecture, installation and deployment guide

**Recommendation** — Start with Docker Compose for a local trial. Use a native service on traditional servers and Helm in an existing Kubernetes cluster. For a mixed data center, use local Collectors and shared gateways.

**Scope** — The three installation paths are alternatives. Each sets up a Collector for testing. Section 5 explains how to forward data to storage. The examples assume Bash and use synthetic data. Version 0.167.0 is a reproducible example for Linux and Docker. Check release notes before adopting it in production.

## 1. What is OpenTelemetry?

**OpenTelemetry (OTel)** is an open-source framework for collecting, processing and exporting observability data. It gives applications a common way to describe what happened and send that information to monitoring systems.

| Signal | Question it answers | Example |
|---|---|---|
| Metrics | How often does this happen? | 8% of payments take longer than 5 seconds |
| Traces | Where did this request spend time? | A database call took 8 of the 10 seconds |
| Logs | What happened during that operation? | The database client recorded a retry |

A **trace** follows one request. Each timed operation within it is a **span**. If applications propagate trace context and include trace IDs in logs, an operator can move from a slow request to the exact log entries for that request.

## 2. OpenTelemetry architecture

```mermaid
flowchart TD
    A["Java, .NET, Python and Node.js"] -->|OTLP| C[OpenTelemetry Collector]
    B[Host and container data] -->|Configured receivers| C
    C -->|Metrics| D[Prometheus]
    C -->|Logs| E[Loki]
    C -->|Traces| F[Tempo or Jaeger]
    G[Grafana] -->|Queries| D
    G -->|Queries| E
    G -->|Queries| F
```

| Component | Responsibility |
|---|---|
| SDK or auto-instrumentation agent | Creates telemetry within an application |
| OpenTelemetry Protocol (OTLP) | Transports telemetry over gRPC or HTTP |
| Collector receiver | Accepts incoming data or reads a configured source |
| Processor | Batches, filters, samples or modifies data |
| Exporter | Sends processed data to a destination |
| Backend | Stores, indexes and queries telemetry |
| Grafana | Displays dashboards and helps investigate incidents |

**Installing the Collector alone does not instrument applications.** Configure each application using its language-specific agent or SDK. Host metrics and container logs also need their own receivers. The example architecture shows logical data flow. Prometheus can scrape a Collector endpoint or receive data through a compatible ingestion endpoint.

## 3. On-premises vs Docker vs Kubernetes

**On-premises** describes where the infrastructure runs. A server in your own data center can run the Collector as a native service, a Docker container or a Kubernetes workload.

| Feature | Native VM or physical server | Docker Compose | Kubernetes |
|---|---|---|---|
| Setup | Install an OS package | Run a container with mounted YAML | Install Helm chart in a cluster |
| Maintenance | OS tools or configuration management | Update image and recreate service | Helm upgrades and rolling updates |
| Scaling | Provision instances | Add instances and route traffic | Scale replicas or schedule per node |
| Recovery | Service manager | Container restart policy | Pod replacement and rescheduling |
| High availability | Separate hosts and load balancing | Multiple hosts and external routing | Replicas spread across nodes or zones |
| Host access | Direct, subject to permissions | Requires selected mounts and permissions | Requires node access and appropriate RBAC |
| Operational overhead | Low for existing VM teams | Low on a single host | Higher if a new cluster is required |
| Best fit | Traditional enterprise servers | Labs and small container environments | Existing Kubernetes platforms |

A restart policy helps with a process failure. Surviving a host failure requires capacity on another host. Kubernetes also needs appropriate replica placement and a resilient storage backend.

## 4. Installation methods

Choose **A**, **B** or **C**. Then run the verification in **D**. Use separate test environments or stop the previous example before reusing ports.

### Option A — Native Linux service

**Best for VMware, bare metal and traditional Linux applications.** This example assumes a new Ubuntu or Debian AMD64 server with systemd, wget and sudo. For other architectures or RPM-based systems, select the matching [release package](https://github.com/open-telemetry/opentelemetry-collector-releases/releases).

#### Step 1 — Download and install

```bash
dpkg --print-architecture
version=0.167.0
package="otelcol_${version}_linux_amd64.deb"
wget "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v${version}/${package}"
sudo dpkg -i "./${package}"
```

Verify the downloaded package against the published release checksums before installation. This example uses the core distribution. Choose **otelcol-contrib** for additional receivers and integrations, and adjust the package, binary, service and configuration paths accordingly.

#### Step 2 — Configure the service

Back up the packaged configuration. Paste the Collector YAML from Option B into the editor, replacing both occurrences of `0.0.0.0` with `127.0.0.1` for a local-only Linux test.

```bash
sudo cp -n /etc/otelcol/config.yaml /etc/otelcol/config.yaml.original
sudo nano /etc/otelcol/config.yaml
```

#### Step 3 — Validate, restart and inspect

```bash
sudo otelcol validate --config=/etc/otelcol/config.yaml &&
  sudo systemctl enable otelcol &&
  sudo systemctl restart otelcol
sudo systemctl status otelcol --no-pager
sudo journalctl -u otelcol -n 30 --no-pager
```

For Windows servers, use the [Windows installation guide](https://opentelemetry.io/docs/collector/install/binary/windows/) and manage the Collector as a Windows service.

### Option B — Docker Compose

**Best for a first deployment.** Install Docker Engine and the Compose plugin. Create the following two files in the same directory.

#### Step 1 — Create `otel-collector-config.yaml`

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: {}

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

#### Step 2 — Create `docker-compose.yml`

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector:0.167.0
    restart: unless-stopped
    volumes:
      - ./otel-collector-config.yaml:/etc/otelcol/config.yaml:ro
    ports:
      - "127.0.0.1:4317:4317"
      - "127.0.0.1:4318:4318"
```

The receiver listens on container interfaces. Docker publishes the ports on host loopback only. Containers on the same Compose network can reach the Collector using its service name. Use a trusted network for this unauthenticated lab.

#### Step 3 — Launch and verify

```bash
docker compose config --quiet && docker compose up -d
docker compose ps
docker compose logs --tail=30 otel-collector
```

After editing the Collector YAML, run `docker compose restart otel-collector`. Remove the lab containers and Compose network with `docker compose down` when finished.

### Option C — Kubernetes with Helm

**Best for an existing cluster.** You need Helm, kubectl, a working cluster context and permissions to create the chart resources. Use a test namespace.

#### Step 1 — Check the target cluster and add the repository

```bash
kubectl config current-context
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm search repo open-telemetry/opentelemetry-collector --versions | head
```

#### Step 2 — Install a gateway Deployment

```bash
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  --namespace observability --create-namespace \
  --set fullnameOverride=otel-collector \
  --set image.repository=otel/opentelemetry-collector-k8s \
  --set mode=deployment --wait
```

This lab uses the chart's default image version and debug pipelines. Record the chart version using `helm list -n observability`. For repeatable deployments, add `--version` with a tested chart version and keep the Helm values in version control.

#### Step 3 — Verify and open a temporary local connection

```bash
kubectl get pods,svc -n observability
kubectl rollout status deployment/otel-collector -n observability
kubectl port-forward -n observability svc/otel-collector 4318:4318
```

Leave port forwarding running and use another terminal for Section 4D. For in-cluster clients, use `http://otel-collector.observability.svc:4318` in the test environment. Stop the port forward with Ctrl+C. To remove this lab release, run `helm uninstall otel-collector -n observability`.

| Deployment mode | Purpose | When to use it |
|---|---|---|
| DaemonSet | One Pod per eligible node | Node metrics and local container logs |
| Deployment | Central pool of replicas | Application telemetry and gateway processing |
| StatefulSet | Stable Pod identity and optional persistent volumes | Workloads that need stable identity or dedicated storage |
| Sidecar | Collector in an application Pod | Workload isolation, with added per-Pod overhead |

The chart supports the first three modes. Sidecars can be configured separately through the OpenTelemetry Operator. For node data, deploy a separate DaemonSet release and enable the required presets, such as `logsCollection` and `hostMetrics`. Avoid collecting the same files twice or feeding Collector debug output back into its own log pipeline.

### D. Verify data flow and connect an application

Send a synthetic log through OTLP/HTTP using curl. Run this on the Linux host, Docker host or workstation running kubectl port forwarding.

```bash
curl -i http://127.0.0.1:4318/v1/logs \
  -H 'Content-Type: application/json' \
  --data '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"severityText":"INFO","body":{"stringValue":"otel-smoke-test"}}]}]}]}'
```

Expect HTTP 200 with no rejected records. After a few seconds, check the relevant output for a nonzero log record count. Basic debug output may omit the message text.

| Target | Check |
|---|---|
| Linux | `sudo journalctl -u otelcol -n 30 --no-pager` |
| Docker | `docker compose logs --tail=30 otel-collector` |
| Kubernetes | `kubectl logs -n observability deployment/otel-collector --tail=30` |

For an instrumented application supporting OTLP environment variables, set these in its startup environment and restart the application.

```bash
export OTEL_SERVICE_NAME=payments-api
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
```

Use the correct service address if the application runs in another container or Pod. Install the [language-specific instrumentation](https://opentelemetry.io/docs/zero-code/) first. Exercise an application endpoint and inspect the resulting spans. Verify metrics and logs separately according to SDK support.

| Common port | Protocol | Purpose |
|---|---|---|
| 4317 | OTLP/gRPC | Application or agent telemetry |
| 4318 | OTLP/HTTP | Signal paths include `/v1/traces`, `/v1/metrics` and `/v1/logs` |
| 8888 | HTTP | Collector internal metrics when configured |
| 13133 | HTTP | Health extension when enabled |

The Docker example publishes only the first two ports. A successful smoke test proves receipt by the Collector. Verify persistence separately by querying the backend.

## 5. Recommended enterprise architecture

For a mixed environment, use the **agent + gateway** pattern. Local Collectors read host-specific data. Shared gateways apply common processing and routing policies.

```mermaid
flowchart TD
    subgraph V[Virtual machines]
        A[Applications] --> B[Local Collector]
    end
    subgraph K[Kubernetes]
        C[Node logs and metrics] --> D[Collector DaemonSet]
        E[Instrumented services]
    end
    B --> L[Internal load balancer]
    D --> L
    E --> L
    L --> G1[Gateway 1]
    L --> G2[Gateway 2]
    G1 --> S[Telemetry backends]
    G2 --> S
    F[Grafana] -->|Queries| S
```

This design centralizes authentication, filtering and routing. Teams can change storage destinations without reconfiguring every application. For a small environment, a single local Collector can export directly to the backend.

### Forward data to a gateway

For a Collector using the core example in Section 4, replace the top-level `exporters` block with the following example. Supply your gateway's real DNS name and mount the CA certificate at the indicated path. The gateway must have an OTLP/gRPC receiver configured for TLS.

```yaml
exporters:
  otlp/gateway:
    endpoint: otel-gateway.example.internal:4317
    tls:
      ca_file: /etc/otel/certs/ca.pem
```

Change each pipeline's exporter list to `exporters: [otlp/gateway]`. Validate and restart. This example verifies the server certificate. For mutual TLS, configure a client certificate and key and require trusted client certificates at the gateway.

On the gateway, configure each pipeline to export to the corresponding backend. Confirm which protocols, paths, credentials and tenant headers each backend requires. Never route a gateway's output back to its own receiver.

### Production checklist

- [ ] Restrict receiver access to approved clients. Use TLS and client authentication for remote traffic.
- [ ] Store credentials in a secret manager and limit access to mounted keys.
- [ ] Remove sensitive fields before export and disable unnecessary debug output.
- [ ] Spread gateway replicas across failure domains and test loss of one replica.
- [ ] Configure memory limits, batching, retries and bounded sending queues. Consider persistent queues for outage recovery.
- [ ] Monitor refused records, failed exports, queue utilization, memory and restarts.
- [ ] Route spans for the same trace to the same decision point when using tail sampling.
- [ ] Test backend availability, retention, access controls and restoration procedures.
- [ ] Confirm that a known request appears in the backend with the expected service name and trace ID.

## 6. Which installation is better?

| Existing environment | Recommended approach | Main reason |
|---|---|---|
| Learning or proof of concept | Docker Compose | Fast setup and removal |
| Small number of Linux VMs | Native service | Fits existing OS administration |
| VMware estate | Native agents and central gateways | Local host access with shared policies |
| Java or .NET services on VMs | Runtime instrumentation and native Collectors | Application spans and host data |
| Existing Kubernetes cluster | Helm Deployment | Central endpoint for application telemetry |
| Large Kubernetes platform | DaemonSet and gateway Deployment | Independent node collection and gateway scaling |
| Mixed VM and container estate | Hybrid agent + gateway | Common routing across platforms |
| Fully on-premises enterprise | Existing compute platform and self-hosted storage | Local control of data and retention |
| Air-gapped network | Native packages or existing cluster with internal mirrors | Controlled distribution of artifacts and dependencies |

**Decision rule** — Use the platform your team already operates reliably. Building a new Kubernetes cluster solely for OpenTelemetry usually adds more work than a VM-based deployment needs.

## 7. Recommended open-source monitoring stack

| Technology | Responsibility |
|---|---|
| OpenTelemetry Collector | Receive, process and export telemetry |
| Prometheus | Collect, store and query metrics |
| Grafana Loki | Store and query logs |
| Grafana Tempo | Store and query distributed traces |
| Jaeger | Alternative trace backend and UI |
| Grafana | Dashboards and investigation |
| Alertmanager | Group, route and silence alerts |
| Grafana Mimir | Optional scalable metrics backend |

**LGTM** stands for Loki, Grafana, Tempo and Mimir. A smaller installation can start with Prometheus for metrics. Budget for compute, storage, backups, networking, upgrades and operational support.

| Signal | Example connection | Acceptance check |
|---|---|---|
| Metrics | Prometheus scrapes a configured Collector Prometheus exporter | Query a known application metric |
| Logs | OTLP/HTTP exporter sends to Loki's supported OTLP endpoint | Search for a unique test message |
| Traces | OTLP exporter sends to Tempo or Jaeger | Find a request by trace ID |

Select a Collector distribution containing every required exporter. Add the corresponding data sources in Grafana. The installation examples in Section 4 cover the Collector only.

## 8. Implementation roadmap

### Phase 1 — Proof of concept

1. Deploy the Docker example and send the synthetic log.
2. Instrument one application and generate representative traffic.
3. Connect the selected backends and configure Grafana.
4. Trace a slow request, find its related logs and check the service latency metric.

### Phase 2 — Production deployment

1. Choose native agents or Kubernetes workloads based on Section 6.
2. Deploy redundant gateways where availability requires them.
3. Enforce authentication, encryption, redaction and least privilege.
4. Define retention, dashboards, alerts and a rollback procedure.
5. Simulate a backend outage and verify queue behavior and recovery.

### Phase 3 — Enterprise scaling

1. Measure peak throughput, memory usage and export latency under load.
2. Tune sampling and limit high-cardinality metric labels such as user IDs.
3. Test failover, backup restoration and disaster recovery.
4. Review storage costs and retention with application owners.

### Capacity planning worksheet

| Input | Record before sizing |
|---|---|
| Platform | VMware, physical servers, Docker, Kubernetes or OpenShift |
| Inventory | Hosts, nodes, Pods, applications and expected growth |
| Workloads | Languages, databases, request rates and peak traffic |
| Existing tools | Zabbix, Prometheus, Grafana, SolarWinds, Dynatrace, Splunk or others |
| Connectivity | On-premises only, air-gapped or approved cloud endpoints |
| Volume | Log bytes per second, spans per second and active metric series |
| Retention | Days per signal, such as 7, 30 or 90 |
| Resilience | Acceptable data loss, outage duration and recovery target |

**Example** — An average 2 MB/s of logs generates 172.8 GB per day, or 5.184 TB over 30 days in decimal units. This is raw input volume. Measure compression, indexing, replication and free-space requirements before allocating disks. Size Collector CPU and RAM using peak-load tests with the actual processors enabled.

## 9. Troubleshooting

| Symptom | First check |
|---|---|
| Connection refused | Confirm the listener, port mapping and client network namespace |
| HTTP 404 or protocol error | Check the OTLP protocol, port and signal path |
| Collector exits immediately | Validate YAML and confirm the distribution includes all configured components |
| Collector starts but receives nothing | Check application instrumentation, endpoint and enabled pipelines |
| Debug output appears but dashboards are empty | Confirm a storage exporter is active and Grafana points to the correct backend and time range |
| Duplicate container logs | Check for overlapping file readers and duplicate node agents |
| Queue grows continuously | Check backend availability, throttling and export throughput |
| TLS handshake fails | Verify the CA chain, certificate hostname, expiry and client identity |

## 10. Official documentation

- [OpenTelemetry overview](https://opentelemetry.io/docs/what-is-opentelemetry/)
- [Application instrumentation](https://opentelemetry.io/docs/languages/)
- [Collector configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Linux installation](https://opentelemetry.io/docs/collector/install/binary/linux/)
- [Docker installation](https://opentelemetry.io/docs/collector/install/docker/)
- [Kubernetes Collector Helm chart](https://opentelemetry.io/docs/platforms/kubernetes/helm/collector/)
- [Collector deployment patterns](https://opentelemetry.io/docs/collector/deployment/)
- [Collector security guidance](https://opentelemetry.io/docs/security/)
- [Collector releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases)
