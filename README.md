# Reusable MLOps Project Template

[![Template CI](https://github.com/SL14-SL/mlops-project-template/actions/workflows/template-ci.yml/badge.svg?branch=main)](https://github.com/SL14-SL/mlops-project-template/actions/workflows/template-ci.yml)
[![Security](https://github.com/SL14-SL/mlops-project-template/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/SL14-SL/mlops-project-template/actions/workflows/security.yml)
[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED)](https://docs.docker.com/compose/)

A reusable, configurable MLOps foundation for production-oriented
classification and time series forecasting systems.

Generate projects with different implementation scopes and cloud providers
while maintaining consistent model serving, deployment, monitoring and
lifecycle management.

## Business Value

| Benefit | Practical value |
|---|---|
| Faster project delivery | Reuse tested infrastructure instead of rebuilding common components. |
| Flexible implementation scope | Start with a model API and extend it into an end-to-end MLOps system. |
| Controlled model releases | Publish validated artifacts and switch between consistent model versions. |
| Maintainable systems | Apply versioned template improvements while preserving custom implementations. |
| Cloud flexibility | Generate AWS or Google Cloud infrastructure with local development support. |

## Project Configuration

Three independent configuration choices define the generated project.

| Configuration | Options |
|---|---|
| Task type | Classification, time series forecasting |
| Project tier | API, deployment, end-to-end |
| Cloud provider | Google Cloud, AWS |

All twelve combinations are covered by automated template CI.

### Project Types

Both task types share the same operational architecture.

| Classification | Time Series Forecasting |
|---|---|
| Classification-specific request and response contracts | Domain-independent forecasting contracts |
| Classification serving bundles | Forecasting serving bundles |
| Probability and decision threshold handling | Configurable forecasting horizons |
| Classification evaluation interfaces | Forecasting evaluation interfaces |

Forecasting supports arbitrary numeric targets without prescribing a
particular domain, entity structure or data frequency.

### Project Tiers

Each tier extends the previous one.

| Capability | API | Deployment | End-to-End |
|---|:---:|:---:|:---:|
| FastAPI model serving | Yes | Yes | Yes |
| Authentication and health checks | Yes | Yes | Yes |
| Serving releases and model management | Yes | Yes | Yes |
| Operational metrics and prediction logging | Yes | Yes | Yes |
| Docker and automated tests | Yes | Yes | Yes |
| Cloud infrastructure and deployment workflows | — | Yes | Yes |
| Monitoring stack and deployment rollback | — | Yes | Yes |
| Training and evaluation interfaces | — | — | Yes |
| Prefect orchestration | — | — | Yes |
| MLflow tracking and registry lifecycle | — | — | Yes |
| Quality-gated model promotion | — | — | Yes |
| Evidence-driven retraining | — | — | Yes |

The API tier remains local. The deployment tier serves existing models
without requiring a training pipeline. The end-to-end tier adds reusable
model lifecycle components and project-specific extension interfaces.

## Features

### Model Serving and Release Management

- Task-specific prediction contracts and API-key authentication.
- Separate liveness and model readiness endpoints.
- MLflow model loading and thread-safe model management.
- Immutable serving releases with checksum-validated artifacts.
- Active-release pointers, controlled reloads and release rollback.
- Local atomic pointer updates and conditional cloud pointer updates.
- Portable model publication.

Self-contained MLflow models can be served without a running tracking server.

### Monitoring and Reliability

- Prometheus-compatible API and prediction metrics.
- Privacy-safe technical prediction event logging.
- Grafana dashboards and Alertmanager in cloud-enabled tiers.
- Availability, latency, error-rate and SLO monitoring.
- Delayed-label performance monitoring and drift extension interfaces.

### Model Lifecycle

The end-to-end tier provides:

- Training and evaluation contracts.
- Prefect orchestration and MLflow experiment tracking.
- Registry integration and configurable promotion policies.
- Challenger and Champion model management.
- Evidence-driven retraining with freshness, cooldown and duplicate guards.
- Structured lifecycle events and optional webhook notifications.

### Engineering and Security

- Environment-specific configuration and storage abstraction.
- Docker, dependency management and automated application tests.
- Isolated model-serving container smoke tests.
- GitHub Actions, dependency auditing and Trivy security scans.
- Versioned Copier releases and update compatibility checks.

## Architecture

```mermaid
flowchart TD
    T[MLOps Project Template] --> C[Copier Configuration]

    C --> M[Classification or Forecasting]
    C --> S[API / Deployment / End-to-End]
    C --> P[AWS or GCP]

    M --> G[Generated Project]
    S --> G
    P --> G

    G --> R[Reusable MLOps Components]
    G --> A[Project-Specific Implementation]

    R --> V[Integrated ML System]
    A --> V
    V --> Q[Testing and Deployment]

    T --> U[Versioned Template Updates]
    U --> G

    classDef infrastructure fill:#E8F0ED,stroke:#8BA99E,color:#123B35
    classDef automation fill:#D8F3E8,stroke:#00866E,color:#123B35
    classDef success fill:#00866E,stroke:#006B58,color:#FFFFFF
    classDef pending fill:#FFF2D6,stroke:#C9A04A,color:#70591E

    class T,M,S,P,R infrastructure
    class C,G,U,Q automation
    class A pending
    class V success

    linkStyle default stroke:#8BA99E,stroke-width:1.5px
```

Copier renders source code, configuration, dependencies, tests,
infrastructure and technical documentation for the selected project scope.

Generated projects are independent repositories.

## Cloud Providers

Deployment and end-to-end projects include infrastructure for the
selected provider.

| Capability | Google Cloud | AWS |
|---|---|---|
| Model serving | Cloud Run | ECS/Fargate |
| Object storage | Google Cloud Storage | Amazon S3 |
| Container registry | Artifact Registry | Amazon ECR |
| Secrets | Secret Manager | AWS Secrets Manager |
| GitHub authentication | Workload Identity Federation | OpenID Connect |
| Infrastructure | Terraform | Terraform |
| Application rollback | Cloud Run revisions | API image rollback |
| Model management | Portable serving releases | Portable serving releases |

The AWS end-to-end tier additionally supports Fargate lifecycle execution,
registry promotion, API service refresh, optional managed MLflow with
RDS PostgreSQL and S3, and isolated training utilities.

SageMaker request generation is supported; cloud execution remains unverified.

The generated GCP infrastructure does not provision managed tracking,
central orchestration or cloud training services.

## Technology Stack

| Area | Technologies |
|---|---|
| Generation | Copier, Jinja |
| Language and dependencies | Python 3.12, uv |
| API | FastAPI, Uvicorn, Pydantic |
| Data and storage | pandas, PyArrow, fsspec, gcsfs, optional boto3 and s3fs |
| Model serving and tracking | MLflow |
| Orchestration | Prefect |
| Monitoring | Prometheus, Grafana, Alertmanager |
| Containers | Docker, Docker Compose |
| Infrastructure | Terraform, Google Cloud, AWS |
| CI/CD | GitHub Actions |
| Testing and security | pytest, Ruff, pip-audit, Trivy, Dependabot |

Generated components depend on the selected project tier and provider.

## Quick Start

Requirements: Python 3.12, uv, GNU Make, Docker and Docker Compose.

### 1. Generate a Project

Use a reviewed template release:

```bash
uvx --from "copier>=9,<10" copier copy \
    --vcs-ref v1.2.1 \
    https://github.com/SL14-SL/mlops-project-template.git \
    my-mlops-project
```

Copier prompts for the project name, slug, description, task type,
tier, cloud provider, Python version and author information.

Alternatively, provide configuration values directly:

```bash
uvx --from "copier>=9,<10" copier copy \
    --defaults \
    --vcs-ref v1.2.1 \
    --data project_name="Example Forecasting Project" \
    --data project_slug=example-forecasting \
    --data task_type=forecasting \
    --data project_tier=end_to_end \
    --data cloud_provider=aws \
    https://github.com/SL14-SL/mlops-project-template.git \
    example-forecasting
```

Use tagged releases for real projects. The `main` branch may contain
changes intended for the next release.

### 2. Initialize the Project

```bash
cd my-mlops-project

cp .env.example .env

make sync
make check
```

Review the local environment configuration and API key.

The initial synchronization creates `uv.lock`. Commit the generated
lock file before running CI or building production images.

### 3. Start the API

```bash
make api-config
make api-rebuild
make api-ps

curl --fail --show-error --retry 30 --retry-delay 2 \
    --retry-connrefused http://localhost:8000/livez
```

| Endpoint | Purpose |
|---|---|
| `/docs` | Interactive API documentation |
| `/livez` | Application health |
| `/readyz` | Model readiness |
| `/metrics` | Operational metrics |

Liveness returns HTTP 200 when the API is running.
Readiness returns HTTP 503 until a valid serving release is available.

Configure another `API_PORT` in `.env` if port 8000 is occupied.

Stop the local API:

```bash
make api-down
```

### 4. Verify Model Serving

```bash
make smoke-test
```

The isolated smoke test prepares a deterministic MLflow model and
serving release, then verifies container startup, model readiness,
authenticated predictions, ordering and invalid input handling.

No business-specific model or external MLflow and Prefect servers
are required.

## Validation Results

All twelve task/tier/provider combinations are covered by successful
automated validation, including project generation, application tests,
Terraform validation, container builds, security scans and template
update compatibility.

Isolated Fargate training has also been verified on AWS using a
generated forecasting project.

![AWS Fargate training verification](docs/images/aws-template-training-task.png)

Complete generated AWS and GCP deployments require separate live
verification. The reference implementations provide additional,
independent cloud deployment evidence.

See [Validation and Verification](docs/validation.md) for detailed
coverage, cloud evidence and verification boundaries.

## Repository Structure

| Location | Purpose |
|---|---|
| `copier.yml` | Configuration and conditional project generation |
| `template/` | Generated source code, infrastructure, tests and documentation |
| `scripts/` | Template validation and compatibility tools |
| `.github/workflows/` | Template CI and security workflows |
| `docs/` | Verification evidence |

Template CI validates the generation matrix and shared foundation.
Generated project CI validates the individual application.

## Template Development

```bash
git clone https://github.com/SL14-SL/mlops-project-template.git

cd mlops-project-template

uv sync --locked
```

Generate a local test project from the committed template:

```bash
uv run --locked copier copy \
    --defaults \
    --vcs-ref HEAD \
    --data project_name="Classification Template Test" \
    --data project_slug=classification-template-test \
    --data task_type=classification \
    --data project_tier=api \
    --data cloud_provider=gcp \
    . \
    generated/classification-template-test
```

Initialize the generated project using the Quick Start procedure.

Validate the complete provider/tier matrix:

```bash
uv run python scripts/verify_cloud_matrix.py --tests
```

Generated test projects under `generated/` are disposable and must
not be committed.

## Template Updates

Generated projects retain their template configuration and version
in `.copier-answers.yml`.

Apply updates on a dedicated branch:

```bash
git switch -c chore/template-update

uvx --from "copier>=9,<10" copier update --vcs-ref vX.Y.Z
```

Replace `vX.Y.Z` with the intended reviewed release.

Resolve conflicts, review dependency changes and run project validation
before merging.

Tier changes, task changes and cloud-provider switches require deliberate
migration. Template updates do not directly deploy infrastructure.

See the [template update guide](template/docs/template-updates.md.jinja)
and [stability policy](STABILITY.md).

## Documentation

### Template Documentation

| Document | Content |
|---|---|
| [Validation and Verification](docs/validation.md) | Automated checks, cloud evidence and limitations |
| [Stability and Compatibility](STABILITY.md) | Stable contracts and migration expectations |
| [Changelog](CHANGELOG.md) | Release history |

### Generated Documentation

| Document | Availability |
|---|---|
| [Template Updates](template/docs/template-updates.md.jinja) | All projects |
| [Forecasting Contract](template/docs/forecasting-contract.md) | Forecasting |
| [AWS Deployment](template/docs/aws-deployment.md.jinja) | AWS deployment and end-to-end |
| [AWS Teardown](template/docs/aws-teardown.md.jinja) | AWS deployment and end-to-end |
| [AWS Model Lifecycle](template/docs/aws-lifecycle.md.jinja) | AWS end-to-end |
| [Google Cloud Deployment](template/docs/gcp-deployment.md.jinja) | GCP deployment and end-to-end |
| [Google Cloud Teardown](template/docs/gcp-teardown.md.jinja) | GCP deployment and end-to-end |
| [Operations Runbook](template/docs/operations-runbook.md.jinja) | Deployment and end-to-end |

Copier renders the applicable template sources into project documentation.

## Scope and Limitations

The template provides reusable engineering components, not a trained
business model.

Each project requires its own data ingestion, feature engineering,
model adapters, evaluation criteria and business logic.

Cloud deployment additionally requires account-specific permissions,
networking, security, cost and operational validation.

AWS Terraform deployment remains experimental under the current
stability policy.

Project generation does not provision cloud infrastructure or certify
the resulting application for production use.

## Related Projects

| Project | Focus |
|---|---|
| [Time Series Forecasting MLOps Blueprint](https://github.com/SL14-SL/mlops-sales-forecasting) | Forecasting, drift monitoring, controlled adaptation and AWS/GCP deployment |
| [Classification & Decisioning MLOps Blueprint](https://github.com/SL14-SL/mlops-churn-prediction) | Classification, decision policies, delayed-label monitoring and controlled retraining |

Both reference implementations contain domain-specific models,
operational workflows and separate validation evidence.

## Usage

This repository is provided for portfolio, demonstration
and evaluation purposes.

Local execution for technical evaluation is permitted.

Commercial use, redistribution and incorporation into
third-party products require prior written permission,
except where otherwise permitted by applicable law
or existing license rights.
