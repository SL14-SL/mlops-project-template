# Domain-Independent Forecasting Contract

The forecasting template supports any numeric target, including temperature,
energy, traffic, inventory and other time series.

It does not prescribe a domain, entity identifier, timestamp column,
data frequency or non-negative target.

## Request Contract

| Field | Meaning |
|---|---|
| `inputs` | Non-empty batch of model-specific feature records |
| `horizon` | Positive integer counting model steps |

A record can contain the recent history of a sensor or another model-specific
feature representation. Identifiers such as `sensor_id` or `series_id` are
optional unless required by the model.

The template does not infer entity grouping from rows or column names.

The horizon counts model steps, not necessarily days.

## Model Adapter Contract

The model adapter must support:

```python
predict(frame, params={"horizon": horizon})
```

It must return one finite numeric value per input record and horizon step,
flattened in row-major order.

For two records and a horizon of three, the output order is row 0 steps
1–3, followed by row 1 steps 1–3.

The API returns `row_index` and `horizon_step` to associate predictions
with their input records.

An MLflow pyfunc wrapper must declare the `horizon` inference parameter
in its model signature.

Training, feature engineering, recursive forecasting, history handling,
future covariates and inverse transformations belong to the project adapter.

Predictions must already be in target units. The generic service neither
exponentiates nor clips values.

Models and clients should enforce use-case-specific horizon and batch limits.

## Optional Serving Artifacts

Self-contained models require no extra serving artifacts:

```yaml
artifacts: {}
metadata: {}
```

Projects may attach arbitrary immutable files to a release. The loader
validates checksums and exposes paths through `bundle.artifact_uris`.

For example, declare a required calibration artifact:

```yaml
metadata:
  required_artifacts:
    - sensor_calibration
```

Required artifact names must be unique non-empty strings and exist in
the manifest's artifact mapping.

No calendar, entity metadata, history file or transformation label
is mandatory by default.

Project adapters explicitly consume optional artifacts; the generic
prediction service does not silently pass them to the model.

## Migration from Template v0.5.0

Earlier forecasting bundles required retail-oriented fields and eagerly
loaded dataframes and JSON state.

Custom code accessing those fields must use the corresponding
`artifact_uris` entry or package the required data inside the model.

Existing artifact names remain legal manifest keys and retain checksum
verification. A `target_transformation` label can remain descriptive
metadata; the template does not apply the transformation.

Preserve artifacts still required by existing models and resolve Copier
migration conflicts before deployment.

Classification feature schemas and decision threshold requirements
are unaffected.