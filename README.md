# CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Production monitoring](https://github.com/Bmowville/civicops-ml/actions/workflows/monitoring.yml/badge.svg)](https://github.com/Bmowville/civicops-ml/actions/workflows/monitoring.yml)
[![GitHub release](https://img.shields.io/github/v/release/Bmowville/civicops-ml)](https://github.com/Bmowville/civicops-ml/releases)
[![License](https://img.shields.io/github/license/Bmowville/civicops-ml)](LICENSE)

CivicOps ML is a reproducible machine-learning system that estimates whether an NYC 311 service request will remain unresolved beyond seven calendar days. Predictions are made from information available when the request is created, with explicit controls for target leakage, temporal drift, calibration, and subgroup performance.

**Hosted access:** [Open CivicOps ML](https://civicops-ml.vercel.app/) | [Service health](https://civicops-ml.vercel.app/healthz) | [Public results](docs/results.md) | [Model card](MODEL_CARD.md). The review console and interactive API documentation require Microsoft Entra sign-in and an assigned CivicOps application role. Visitors do not need a cloud-hosting account.

## Check the model without signing in

[See the six monthly results](docs/results.md). In the 2026 test sample, 77.9% of the highest-scoring tenth of requests took longer than a week. That group contained 39.7% of all delays.

## Project status

The current version runs the authenticated review system on Vercel with durable Neon PostgreSQL audit storage, shared rate limits, explicit migrations, and an external six-hour monitoring schedule. Microsoft Entra supplies single-tenant identity and application roles. The FastAPI service and operations console retain required human review, CSRF protection, and model-integrity checks.

The data contract, source audit, chronological evaluation, explainability analysis, drift checks, and calibration experiment are complete. Monitoring evaluates a bounded production window and suppresses drift conclusions below 100 predictions. The source audit covers 9,106,406 requests created from January 2024 through June 2026. Modeling uses a reproducible 641,232-row, time-stratified extract with separate training, validation, and 2026 test periods.

The provisional candidate is a regularized logistic model without ZIP code, borough, or community-board inputs. On the held-out sample it reached 0.749 average precision. Its highest-risk 10% contained 39.7% of delayed requests at 77.9% precision. Validation did not support adding global or agency-aware probability scaling, so the raw score was retained. These are retrospective sample results, not production-performance claims.

## Data source

- [NYC Open Data: 311 Service Requests from 2020 to Present](https://data.cityofnewyork.us/d/erm2-nwe9)
- Dataset identifier: `erm2-nwe9`
- Published update frequency: daily
- Customer-identifying information is not included in the public dataset

## Prediction contract

- **Prediction moment:** immediately after a service request is created
- **Target:** `1` when the request is still open after 168 hours; otherwise `0`
- **Eligible records:** requests old enough for the seven-day outcome to be observed
- **Evaluation:** chronological holdout, precision-recall, calibration, recall at a fixed review capacity, and performance by agency and borough
- **Intended use:** decision support for workload review, not automated denial, closure, or deprioritization of public services

The [model card](MODEL_CARD.md), [serving architecture](docs/serving.md), [model specification](docs/model-spec.md), [data audit](docs/data-audit.md), [baseline results](docs/baseline-results.md), [monitoring reference](reports/monitoring_baseline.json), and [changelog](CHANGELOG.md) document the system and its evidence.

## Application runtime

Runtime configuration is read from environment variables or an ignored `.env.local` file. The committed [`.env.example`](.env.example) contains placeholders only. Entra credentials, the session signing key, and database credentials are never committed.

The release includes the two verified serving artifacts. After installing the locked dependencies and configuring an Entra app registration and database, start the API and operator console on localhost:

```bash
python -m civicops_ml.api
```

Open `http://localhost:8000` for the review console. Entra sign-in and an assigned `CivicOps.Operator` or `CivicOps.Administrator` role are required. The authenticated OpenAPI document is available at `/docs`.

The service fails closed when the model digest differs from the diagnostic report, PostgreSQL is unavailable outside development or test, identity configuration is incomplete, or an Entra token fails tenant, audience, issuer, expiration, or role validation. It rejects post-outcome fields, fine-grained location inputs, timestamps without a UTC offset, timestamps outside the supported cohort, and unexpected request properties.

Every prediction and review records the Entra subject, display name, application role, model digest, and UTC event time. Operators can score and review. Administrators additionally have access to aggregate audit counts and production-monitoring status. Monitoring selects only creation-time categories, scores, model digests, and review-completion flags; it never selects actor identities or review rationales. Mutating requests require a session-bound CSRF token.

The hosted release uses the fail-closed `app.py` entrypoint, Python 3.12, and pinned dependencies. Serverless startup requires PostgreSQL, shared rate limits, scheduled monitoring, and disabled automatic migrations. Its monitoring workflow runs independently of the web process and returns aggregate findings only. See [serving and deployment configuration](docs/serving.md) for the hosting requirements, including Vercel's large-functions beta.

The project also includes a non-root container with only the verified candidate and calibrator artifacts, plus Azure infrastructure built from pinned Azure Verified Modules. Runtime database credentials permit audit reads and inserts but not audit updates, deletion, or schema changes. Shared throttling state has separate update/delete permissions. Schema migrations run explicitly before an application deployment.

The container build is reproducible from pinned Python, build-tool, application dependency, and GitHub Action versions:

```bash
docker build -t civicops-ml .
```

The subscription-scope infrastructure compiles from `infra/main.bicep`. Secret values and account-specific deployment parameters remain outside the repository.

## Validation

The saved model was trained on scikit-learn 1.9.0. Keep the serving version matched to the model until a replacement has been trained and evaluated. When updating Azure Monitor, resolve the exporter and related packages together.

Create an isolated environment and install the locked dependencies:

```bash
python -m venv .venv
python -m pip install -r requirements-lock.txt
python -m pip install -e . --no-deps
```

Run the validation suite without downloading data:

```bash
python -m unittest discover -s tests -v
```

Compile the Azure infrastructure before a release:

```bash
az bicep build --file infra/main.bicep
```

The standard local test suite uses isolated SQLite databases and skips PostgreSQL integration tests unless `CIVICOPS_TEST_DATABASE_URL` is configured. CI runs a dedicated PostgreSQL 17 service and requires migration, audit round-trip, and concurrent cross-instance throttling tests before publishing a container.

Generate a privacy-safe aggregate report from the configured audit store:

```bash
civicops-monitor --window-days 30 --fail-on-critical
```

The command queries a bounded time window and writes aggregate findings only. It suppresses drift conclusions below the configured minimum sample size, while any model-hash mismatch remains critical.

Rebuild the ignored modeling extract and baseline report:

```bash
python -m civicops_ml.dataset
python -m civicops_ml.modeling
python -m civicops_ml.diagnostics
python -m civicops_ml.monitoring
```

The extraction manifest records the sampling seed, source counts, and SHA-256 digest used for each report. The diagnostic report also records the exact candidate-model and modeling-extract digests.
