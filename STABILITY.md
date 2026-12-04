# Stability and Compatibility Policy

This policy applies to template releases starting with version 1.0.0.

## Supported Project Variants

| Configuration | Supported options |
|---|---|
| Task type | `classification`, `forecasting` |
| Project tier | `api`, `deployment`, `end_to_end` |
| Cloud provider | `gcp`, `aws` |

Explicit cloud-provider selection is available starting with version 1.2.0.

The selected tier defines the generated scope, not the implementation
of project-specific data handling, training or business logic.

## Stable Interfaces

Within version 1.x, compatibility is maintained for:

- Documented Copier answers, including `task_type`, `project_tier`,
  `cloud_provider`, `project_name`, `project_slug` and `package_name`.
- Documented classification and forecasting prediction contracts.
- API-key authentication through the `X-API-Key` header.
- Documented liveness and readiness endpoints.
- Serving-release manifest and active-pointer schema version 1.
- Relative, checksum-validated serving artifact references.
- Documented configuration keys and environment-variable meanings.
- `ModelTrainer` and `ModelEvaluator` protocols and their
  `TrainingResult` and `EvaluationResult` contracts in the end-to-end tier.
- The documented forecasting model-adapter contract.

Compatible minor releases may add optional fields and configuration
options. Existing supported inputs retain their documented meaning.

Private helpers, undocumented functions, dependency versions, log
messages, resource IDs and exact error messages are not stable interfaces.

## Versioning

The template follows Semantic Versioning.

| Release type | Compatibility |
|---|---|
| PATCH | Compatible fixes, security updates and documentation corrections |
| MINOR | Compatible functionality or deprecations |
| MAJOR | May introduce incompatible changes to stable interfaces |

Incompatible stable interface changes require a major release and
migration documentation.

Deprecation notices identify the affected interface and its replacement.
Deprecated stable interfaces remain available for the current major
version unless a documented security issue requires otherwise.

## Generated Projects and Updates

A generated project is owned by its user.

Copier updates are explicit source-code migrations, not automatic
application upgrades.

Before updating:

1. Commit existing project changes.
2. Create a dedicated update branch.
3. Apply the reviewed template release.
4. Review changes and resolve conflicts.
5. Regenerate the dependency lock when required.
6. Run project tests and container smoke tests.
7. Validate affected infrastructure before deployment.

Arbitrary modifications to template-owned files may require manual
conflict resolution.

Project-specific implementations using stable contracts should remain
functional across compatible updates.

Projects generated from pre-1.0 releases may require additional migration.

## Project Configuration Changes

Changing a project's task type, tier or cloud provider is a separate
migration rather than a normal compatible update.

| Change | Migration implications |
|---|---|
| Extend the tier | Additional components, dependencies and infrastructure |
| Reduce the tier | Generated files may be removed |
| Change the task type | Prediction contracts, model adapters and serving releases may change |
| Change the cloud provider | Separate infrastructure and data migration |

Preserve custom implementations, existing Terraform state and application
artifacts before changing the project configuration.

Copier does not migrate deployed resources, data, credentials or running
services between cloud providers.

## Experimental AWS Infrastructure

AWS Terraform deployment remains experimental within version 1.x.

Generated AWS infrastructure, storage integrations and containers
are covered by automated validation. Isolated Fargate training
has been verified using a generated forecasting project.

The complete generated AWS deployment and lifecycle have not been
separately verified end to end. SageMaker cloud execution remains unverified.

AWS Terraform resource layouts, deployment procedures and infrastructure
defaults may change within version 1.x, with migration requirements
documented in the changelog.

This exception does not remove the guarantees for stable configuration
and serving-release contracts.

See [Validation and Verification](docs/validation.md).

## Production Readiness

The template provides a production-oriented engineering foundation,
not production certification.

Model quality, data protection, application security, operational
readiness, costs and business behavior require project-specific validation.

Template generation and Copier updates do not directly deploy
infrastructure or modify running applications.