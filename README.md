# MOSIP AI Platform

An independent add-on that brings AI assistance to the people who run a [MOSIP](https://docs.mosip.io/) installation, without changing MOSIP code or putting AI in the path of registration or authentication.

> **Status: early development.** The foundation is built. The five capabilities below are designed but not built yet, and nothing here is ready for production.
>
> This is an independent project. It is not an official MOSIP project and is not endorsed by MOSIP.

## Why

MOSIP, the Modular Open Source Identity Platform, helps countries build national identity systems. Running one is demanding:

- **Faults are hard to trace.** When registrations get stuck, the evidence is spread across metrics, logs, message queues and Kubernetes.
- **Knowledge is scattered.** Answers sit in documentation, runbooks and past incident reports.
- **Problems are found late.** Unusual activity, unusable scans and capacity limits often surface only after they have caused harm.

AI can help with this work, but identity data needs strict protection. This platform is designed around that limit first.

## What

| Capability | What it will do | What people decide |
| --- | --- | --- |
| **Operations assistant** | Investigate faults and explain the probable cause with evidence | Whether to act |
| **Knowledge assistant** | Answer questions from approved documents and cite the sources | Which documents are approved |
| **Fraud intelligence** | Flag unusual patterns by centre, device, operator or authentication partner | Whether a case is real |
| **Document quality** | Flag scans that are blurred, cropped, too dark or of the wrong type | Whether to rescan |
| **Capacity prediction** | Estimate when a resource will reach its limit | Whether to add capacity |

The design covers registration processing and ID Authentication (IDA). Document quality applies to registration only.

### What it will never do

- Approve or reject a registration, or change an identity or an authentication result.
- Score residents, or replace biometric deduplication and adjudication.
- Read MOSIP databases directly.
- Send UINs or other national ID numbers, names, biometrics or registration packets to a language model.
- Carry out a fix by itself. It suggests, and a person decides.

## How

A small add-on runs beside MOSIP. It reads approved data with read-only accounts, removes personal data, and sends messages to the platform, which runs on its own infrastructure.

```mermaid
flowchart LR
  subgraph site["MOSIP site"]
    mosip["MOSIP and its monitoring tools"]
    addon["Add-on: read, clean, send"]
    mosip -->|"read-only"| addon
  end
  subgraph platform["AI platform, separate infrastructure"]
    broker["Message broker: Kafka or ActiveMQ"]
    services["Capability services"]
    gateway["Gateway: login, roles, audit, kill switches"]
    models["Self-hosted models"]
    broker <--> services
    gateway --> services
    services --> models
  end
  addon <-->|"cleaned messages, connection opened from the MOSIP side"| broker
  people["Operators and analysts"] --> gateway
```

1. **Collect.** The add-on reads metrics, warnings and errors, queue positions and workload health. It never reads the content of MOSIP's Kafka messages.
2. **Clean.** Personal data is removed at the MOSIP site. Scanned documents are checked there in memory and never leave.
3. **Analyse.** Fixed code collects evidence and does the calculations. Language models are used only to understand questions and explain findings, and claims without evidence are rejected.
4. **Decide.** A person reviews the result. Requests and decisions are kept in an audit trail.

### Design principles

- **MOSIP never waits for the platform.** If the platform stops, registration and authentication continue.
- **Plug in, unplug.** An installation is connected by configuration and read-only accounts. Removing the add-on removes the integration.
- **Not tied to one country or MOSIP version.** Differences go into configuration, not into the core.
- **Off by default.** Every capability has a kill switch. Fraud and document checks also need a recorded approver, purpose and end date.
- **Some personal data remains, under control.** Registration IDs, and staff IDs for fraud checks, are treated as restricted: named roles, limited retention and audited access.

## Repositories

Each service has its own repository, database and release. The code repositories are private for now.

| Repository | Purpose | State |
| --- | --- | --- |
| `aip-contracts` | Message and API definitions | Foundation built |
| `aip-java-libs` | Shared technical libraries, such as messaging and security | Foundation built |
| `aip-gateway` | Entry point: login, roles, limits, audit, kill switches | Foundation built |
| `aip-deployment` | Docker Compose, Helm charts, installation and security documents | Foundation built |
| `aip-system-tests` | Tests across running services | Foundation built |
| `aip-collector` | Add-on that reads, cleans and sends operational data | Planned |
| `aip-mosip-profiles` | Configuration for MOSIP modules | Planned |
| `aip-operations` | Operations assistant | Planned |
| `aip-knowledge` | Knowledge assistant | Planned |
| `aip-capacity` | Capacity prediction | Planned |
| `aip-risk` | Fraud intelligence | Planned |
| `aip-document` | Document quality checks and results | Planned |
| `aip-models` | Model training, model cards and evaluation sets | Planned |
| `aip-console` | Web console | Planned |

**Technology:** Java 21, Spring Boot, PostgreSQL, Kafka or ActiveMQ, Keycloak, Docker, Kubernetes and Helm. Spring AI, LangGraph4j and pgvector are planned for the assistants.

## Roadmap

1. **Foundation and messaging** (built)
2. Collector and MOSIP profiles (next)
3. Operations assistant
4. Knowledge assistant
5. Capacity prediction
6. Fraud intelligence
7. Document quality
8. Hardening and trial

**If you have access to the code**, start with the README of `aip-deployment`, which runs the foundation on one computer with Docker Compose.
