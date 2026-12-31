# CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Production monitoring](https://github.com/Bmowville/civicops-ml/actions/workflows/monitoring.yml/badge.svg)](https://github.com/Bmowville/civicops-ml/actions/workflows/monitoring.yml)
[![GitHub release](https://img.shields.io/github/v/release/Bmowville/civicops-ml)](https://github.com/Bmowville/civicops-ml/releases)
[![License](https://img.shields.io/github/license/Bmowville/civicops-ml)](LICENSE)

When a 311 request comes in, can we tell if it will take more than a week to close? I used [New York City's public 311 records](https://data.cityofnewyork.us/d/erm2-nwe9) to test that. The model only sees information available when the request comes in.

## What the model caught

In the first six months of 2026, 26,679 of the 136,083 requests in the test took longer than a week. The model put 10,602 of those delays in the top 10% of its list. That left 16,077 outside it.

[Read the monthly results](docs/results.md) or [see how the model works](MODEL_CARD.md). Both are public.

The [review console](https://civicops-ml.vercel.app/) and interactive API documentation require a Microsoft Entra account with a CivicOps role. You can [check the service](https://civicops-ml.vercel.app/healthz) without signing in.

## Project status

The service runs on Vercel and saves its review history in Neon PostgreSQL. The score is meant to help a reviewer decide which requests to look at first. Only a person can make that decision. The service checks the model file before using it, limits requests and protects signed-in forms. The database has versioned migrations.

I checked 9,106,406 requests from January 2024 through June 2026. I sampled 641,232 across that period and used separate time periods to train, tune and test the model. The checks cover changes over time, differences between groups and whether the predicted rates match the actual rates.

The current model uses logistic regression without ZIP code, borough or community board. Average precision on the test set was 0.749. I kept the original scores because adjusting them across the whole sample or by agency didn't improve the validation results enough to justify the change.

The figures above come from historical data. A separate check runs every six hours and waits for at least 100 predictions before reporting a change in the live data.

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
