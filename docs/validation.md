# Validation and Verification

The template is validated through automated project generation,
application tests, infrastructure checks, container smoke tests
and template update compatibility checks.

Direct cloud verification and reference implementation evidence
are distinguished from automated validation.

## Automated Validation

The Template CI workflow covers all twelve combinations of task type,
project tier and cloud provider.

| Task type | API / GCP | API / AWS | Deployment / GCP | Deployment / AWS | End-to-End / GCP | End-to-End / AWS |
|---|---|---|---|---|---|---|
| Classification | Passed | Passed | Passed | Passed | Passed | Passed |
| Forecasting | Passed | Passed | Passed | Passed | Passed | Passed |

### Validation Coverage

| Area | Validation |
|---|---|
| Generation | Copier rendering and tier/provider scope checks |
| Dependencies | Fresh dependency resolution |
| Code quality | Ruff |
| Application behavior | Unit and integration tests |
| AWS compatibility | Tests with optional AWS dependencies |
| Infrastructure | Terraform initialization and validation |
| Containers | Compose validation, image builds and API smoke tests |
| Security | Dependency auditing and Trivy scans with documented exceptions |
| Updates | Standard and customized project update compatibility |

Current workflow results:

- [Template CI](https://github.com/SL14-SL/mlops-project-template/actions/workflows/template-ci.yml)
- [Security](https://github.com/SL14-SL/mlops-project-template/actions/workflows/security.yml)

### Container Model Smoke Tests

Generated projects include an isolated container smoke test using
a deterministic MLflow model and serving release.

The test verifies:

- API startup and model readiness;
- active serving-release loading;
- authenticated predictions, expected values and row ordering;
- API-key enforcement and invalid input rejection;
- multiple horizons and negative targets for forecasting.

It validates the shared serving infrastructure independently of
business-model accuracy.

### Template Updates

Automated update checks cover standard and customized classification
and forecasting projects.

Compatible template changes are tested against supported project-owned
implementations.

Custom edits to template-owned files can still require manual conflict
resolution. See the [stability policy](../STABILITY.md).

## AWS Cloud Verification

Isolated Fargate training was verified on AWS on November 17, 2026,
using a generated forecasting project and synthetic data.

The verification exercised the generated training infrastructure,
not the accuracy of a business-specific forecasting model.

| Capability | Result |
|---|---|
| Generated training container | Successfully executed |
| ECS execution and task roles | Verified |
| S3 input transport and KMS-backed storage | Verified |
| Job-local MLflow tracking | Verified |
| Model and evaluation artifact export | Verified |
| Completion inventory and artifact checksums | Verified |
| Model reload and prediction consistency | Verified |
| Container exit code | 0 |

All eleven uploaded files were verified against the completion
inventory and candidate metadata.

![Completed AWS Fargate training task](images/aws-template-training-task.png)

![Candidate artifact verification and model reload](images/aws-template-training-verification.png)

The complete shared registry, promotion and serving lifecycle
of the current template was not exercised by this verification.

### Cleanup

All 45 Terraform-managed resources were destroyed and Terraform
state was confirmed to be empty.

The KMS key and Secrets Manager resource were scheduled for
deletion according to their recovery windows.

## Reference Implementations

| Project | Demonstrated capabilities |
|---|---|
| [Classification & Decisioning](https://github.com/SL14-SL/mlops-churn-prediction) | Decision policies, delayed-label monitoring, controlled retraining and GCP deployment |
| [Time Series Forecasting](https://github.com/SL14-SL/mlops-sales-forecasting) | Forecasting, drift adaptation, persistent model lifecycle and AWS/GCP deployment |

These projects provide independent evidence for their implemented
business logic, operational workflows and cloud configurations.

Their verification does not establish production readiness for
every newly generated project.

## Reproduce Automated Validation

From the template repository:

```bash
uv sync --locked

uv run python scripts/verify_cloud_matrix.py --tests
```

The script generates disposable projects below `generated/cloud-matrix`,
resolves dependencies and runs project checks.

It does not apply Terraform or provision paid cloud resources.

GitHub Actions additionally validates infrastructure, container builds,
isolated model serving, update compatibility and security.

## Verification Boundaries

| Capability | Verification |
|---|---|
| All twelve generation variants | Automated CI |
| Local model serving | Automated tests and container smoke tests |
| Generated Terraform modules | Automated validation |
| Compatible template updates | Automated CI |
| Isolated AWS forecasting training | Live cloud verification |
| Generated AWS classification training | Automated local and container tests |
| SageMaker configuration and request generation | Automated tests |
| SageMaker cloud execution | Not verified |
| Complete generated AWS deployment and lifecycle | Not separately verified end to end |
| Complete generated GCP deployment | Not separately verified end to end |
| Live GCS pointer concurrency | Not separately verified |
| Business-model quality | Project-specific validation required |

Every generated project requires individual validation of its model
adapters, data handling, permissions, networking, security, persistence,
operational readiness and costs before production use.