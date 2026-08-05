# Lern Service

**Sunbird Lern** is an open-source microservices platform for tracking learning journeys, managing users and organizations, and enabling collaboration among learners. It powers [DIKSHA](https://diksha.gov.in/), India's national school education platform, and is part of the broader [Sunbird](https://sunbird.org/) ecosystem.

> Full product documentation: [lern.sunbird.org](https://lern.sunbird.org/)

---

## What This Repository Contains

This repository hosts the backend service implementations for Sunbird Lern. It supports building a unified merged service or deploying each component independently.

| Service | Description |
|---------|-------------|
| **Lern (Merged)** | Single deployable combining LMS, UserOrg, and Notification |
| **LMS Service** | Course batches, progress tracking, certificates |
| **UserOrg Service** | Users, organizations, roles, and SSO |
| **Notification Service** | System alerts and event-driven notifications |

---

## Architecture

Lern is built as an event-driven, actor-based microservices platform.

```
                        ┌────────────────────────────────────┐
                        │           API Layer                 │
                        │       (Play Framework 3.x)          │
                        └─────────────┬──────────────────────┘
                                      │
              ┌───────────────────────┼────────────────────────┐
              │                       │                        │
     ┌────────▼──────┐     ┌──────────▼──────┐     ┌──────────▼──────┐
     │  UserOrg      │     │   LMS Service   │     │  Notification   │
     │  Service      │     │  (Batches +     │     │  Service        │
     │               │     │   Certificates) │     │                 │
     └───────────────┘     └─────────────────┘     └─────────────────┘
              │                       │                        │
              └───────────────────────┼────────────────────────┘
                                      │
              ┌───────────────────────┼────────────────────────┐
              │            Data & Messaging Layer               │
              │                                                 │
     ┌────────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐  ┌──▼──────┐
     │   Cassandra   │  │    Redis    │  │Elasticsearch│  │  Kafka  │
     └───────────────┘  └─────────────┘  └─────────────┘  └─────────┘
```

- **Actor System**: Apache Pekko for concurrent, fault-tolerant request handling
- **Event Streaming**: Kafka for asynchronous inter-service communication and Flink job triggers
- **Multi-Cloud Storage**: Azure, AWS, GCP, or OCI — selected at build time via CSP profiles

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Java 11 |
| Framework | Play Framework 3.0.5 |
| Actor System | Apache Pekko 1.0.3 |
| Build Tool | Maven 3.6+ |
| Primary Database | Apache Cassandra |
| Search | Elasticsearch |
| Cache | Redis |
| Messaging | Apache Kafka 3.7.1 |
| Serialization | Jackson 2.18.6 |
| Cloud Storage | Azure / AWS / GCP / OCI |
| Containerization | Docker (multi-stage, eclipse-temurin:11-jre-alpine) |

---

## Project Structure

```
lern-service/
├── core/                         # Shared utilities (Cassandra, ES, Redis, Pekko, notifications)
├── modules/
│   ├── lern/service/             # Merged service (LMS + UserOrg + Notification)
│   ├── lms/                      # LMS service and middleware
│   ├── userorg/                  # UserOrg service
│   └── notification/             # Notification service and SDK
├── build/                        # Dockerfiles for each service
├── scripts/                      # Build and Docker scripts
│   ├── build-local.sh            # Local Maven build (all services)
│   └── docker-build.sh           # Docker image build and push
├── lern-jacoco-report/           # Aggregated code coverage
└── pom.xml                       # Root Maven POM (multi-module)
```

---

## Building and Deployment

See [scripts/README.md](scripts/README.md) for full instructions on:

- Building service artifacts locally (`build-local.sh`)
- Building and pushing Docker images (`docker-build.sh`)
- Cloud Storage Provider (CSP) selection (Azure, AWS, GCP, OCI)

---

## CI/CD

| Workflow | Trigger | Description |
|----------|---------|-------------|
| `pr-checks.yml` | Pull request | Parallel builds, JaCoCo coverage, SonarQube analysis |
| `deploy.yml` | Tag push | Docker image build and push to GHCR |

Images are published to GitHub Container Registry (GHCR) and tagged as `<version>_<short-sha>_<run-number>`.

The CSP for deployed images is controlled by the `CLOUD_STORAGE_PROVIDER` repository variable (defaults to `azure`).

---

## Key Capabilities

- **User & Org Management** — Account creation, SSO, RBAC, role assignment, location administration
- **Course Batches** — Cohort-based course delivery, progress tracking, assessment review
- **Certificates** — Rule-based certificate issuance integrated with course completion
- **Groups** — Collaborative learning groups with shared materials and progress tracking
- **Notifications** — Event-driven alerts for deadlines, completions, and account activity

---

## Related Services

Sunbird Lern integrates with the following external systems:

| System | Role |
|--------|------|
| [Keycloak](https://www.keycloak.org/) | Identity and SSO |
| [NodeBB](https://nodebb.org/) | Discussion forums |
| [Flink](https://flink.apache.org/) | Async background job processing |
| [Apache Spark](https://spark.apache.org/) | Batch metrics computation |

---

## Contributing

Contributions are welcome. Please follow the PR template in `.github/PULL_REQUEST_TEMPLATE.md` and ensure all CI checks pass before requesting a review.

Refer to the [Sunbird contribution guidelines](https://lern.sunbird.org/) for community standards.

---

## License

This project is licensed under the [MIT License](LICENSE).
