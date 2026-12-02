<div align="center">

# 🐙 OctoWatch

### See everything your systems are telling you.

**An AI-powered, cloud-native observability platform that collects, processes and analyzes telemetry across distributed applications.**

![Status](https://img.shields.io/badge/status-early%20development-orange)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-OTLP-425CC7?logo=opentelemetry&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?logo=springboot&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[Getting Started](Getting-Started) · [Architecture](Architecture) · [Roadmap](Roadmap) · [Decisions](Decisions) · [Development Guide](Development-Guide)

</div>

---

## ✨ What is OctoWatch?

Modern systems are spread across many services, and each one produces its own logs, metrics and traces. OctoWatch gives them **one place to send telemetry** and **one pipeline to make sense of it**.

It is built around the **MELT** model:

| | Signal | What it tells you |
|---|---|---|
| 📊 | **M**etrics | How much, how fast, how healthy |
| 📣 | **E**vents | What changed and when |
| 📜 | **L**ogs | What happened, in detail |
| 🧵 | **T**races | Where a request went and where it slowed down |

Applications speak a single open protocol, **OTLP**. Everything else (batching, limits, routing, backends) lives behind it, so your application code never depends on a specific vendor.

---

## 🧭 How it fits together

```mermaid
flowchart LR
    A["Your applications<br/>(OpenTelemetry SDK)"] -->|"OTLP<br/>gRPC 4317 / HTTP 4318"| B["OpenTelemetry<br/>Collector"]
    B -.-> C["Ingestor<br/>(Spring Boot)"]
    C -.-> D[("Apache Kafka")]
    D -.-> E["Apache Flink<br/>stream processing"]
    E -.-> F[("Storage")]
    F -.-> G["AI analysis"]

    classDef external fill:#e0e7ff,stroke:#6366f1,color:#312e81;
    classDef wip fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef planned fill:#f3f4f6,stroke:#9ca3af,color:#374151,stroke-dasharray: 4 3;
    class A external;
    class B,C wip;
    class D,E,F,G planned;
```

> Blue is your own code, amber is in progress, grey with a dashed border is planned. The solid arrow is configured today. Dashed arrows are planned, and the Collector does not forward to the ingestor yet. Details are on the [Architecture](Architecture) page.

---

## 🚦 Where things stand

| Component | Status | Notes |
|---|---|---|
| **OpenTelemetry Collector** | 🚧 In progress | OTLP intake (gRPC and HTTP), `memory_limiter`, `batch` and a health check are configured. Image pinning and a smoke test are still to do. |
| **Ingestor** | 🚧 Skeleton | Spring Boot 4.2 on Java 21. Exposes `/actuator/health` only. |
| **Kafka** | 🗓️ Planned | Asynchronous transport between services. |
| **Flink** | 🗓️ Planned | Stream processing of telemetry. |
| **Storage backends** | 🗓️ Undecided | To be chosen in a follow-up decision record. |
| **AI analysis** | 🗓️ Planned | Built on top of the processed telemetry. |

The full plan is on the [Roadmap](Roadmap).

---

## 🚀 Quick start

You need **Java 21** and **Docker** (Docker Desktop or Colima).

**1. Start the Collector**

```bash
docker compose -f deploy/docker/docker-compose.yml up -d
```

| Port | Purpose |
|---|---|
| `4317` | OTLP over gRPC |
| `4318` | OTLP over HTTP |
| `13133` | Health check |

**2. Run the ingestor**

```bash
cd services/ingestor
./gradlew bootRun
```

Check it is up:

```bash
curl http://localhost:8080/actuator/health
```

More detail is on [Getting Started](Getting-Started).

---

## 🧱 Design principles

- **Vendor neutral.** One open protocol in, any backend out.
- **Applications stay simple.** Retries, batching and limits belong to the platform, not to your code.
- **Runs on a laptop.** The local setup uses a single small container.
- **Decisions are written down.** Every significant choice gets a record, see [Decisions](Decisions).

---

## 📚 Explore the wiki

| Page | Read this to... |
|---|---|
| [Getting Started](Getting-Started) | Run OctoWatch locally |
| [Architecture](Architecture) | Understand the data flow and components |
| [Decisions](Decisions) | See why things are built the way they are |
| [Roadmap](Roadmap) | See what is done and what comes next |
| [Development Guide](Development-Guide) | Build, test and contribute |

---

<div align="center">

Made with ❤️ by [Likhith Raju P](https://github.com/likhithrajudev) · Released under the [MIT License](https://github.com/likhithrajudev/octowatch/blob/main/LICENSE)

</div>
