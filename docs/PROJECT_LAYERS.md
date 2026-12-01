# MediSafeAI project layers

The ten logical layers organize existing assets and planned work. They do not require a rewrite or ten independent services. Findings refer to the November 30, 2026 audit of default `origin` at `90396d8` and ten alternate branches. Tips were rechecked unchanged on December 1.

## Status conventions

| Status | Meaning |
|---|---|
| Planned | Required behavior is not implemented |
| Partial | Useful source/configuration exists; the complete path is unverified |
| Needs repair | Known defects prevent acceptance |
| In progress | A named implementation task is actively changing |
| Verified | Acceptance criteria pass in a documented environment |
| Released | The verified version passed the agreed deployment gate |

Analysis and documentation can be complete while an application layer remains partial. No application layer is currently designated verified or released.

## L0 Foundation and engineering quality

**Purpose:** make the project installable, testable, understandable, and safe to change incrementally.

**Scope:** package layout, supported dependency/runtime sets, shared configuration, tests, CI, documentation, and quality gates across all layers.

**Current assets:** setup.py, requirements.txt, pytest configuration, test definitions, settings, workflows, and the audit strategy. Schema imports and dependency combinations need repair; CI does not establish a trustworthy passing baseline.

**Next work:** repair narrow Pydantic/dependency failures, validate a wheel outside the checkout, correct workflow branch filters and failure propagation, and record actual tests. Preserve default's current routes and ML schemas when recovering alternate-branch fixes.

**Exit gate:** clean installation, native imports, API/CLI smoke, required unit tests, and honest CI pass in a documented supported environment. Installation or syntax parsing alone does not meet this gate.

## L1 Synthetic healthcare data

**Purpose:** generate reproducible development data without using real patient information.

**Scope:** demographics and conditions, vitals, synthetic treatments, visits/progression, and temporal patterns in `src/data_generator`.

**Current assets:** modules for these categories and historical master-script/CSV examples on alternate branches. Reuse the corrected default interfaces.

**Next work:** define canonical fields/units, a fixed reference date, independent RNGs, run-scoped identifiers, and labeled anomaly fixtures. Group temporal operations by patient. Treatment examples remain simulation, not validated medication guidance.

**Exit gate:** seeded fixtures reproduce; schemas, dates, units, and IDs agree with downstream contracts; empty/invalid cases and cross-patient isolation are tested.

## L2 Validation and storage

**Purpose:** give datasets an explicit schema, identity, provenance, and reliable persistence path.

**Scope:** validation and quality checks, PostgreSQL models/migrations, transactions, run/dataset metadata, and artifact references.

**Current assets:** request schemas, limited DAG checks, ORM models, and overlapping loaders. Repeated IDs, date handling, swallowed errors, and missing migration revisions remain gaps.

**Next work:** normalize dates/units, preserve measurement time, validate required fields and referential integrity before publication, consolidate helpers, and implement approved run identity and retry semantics.

**Exit gate:** real PostgreSQL tests prove migrations, constraints, typed mappings, rollback, and repeat-run/idempotency behavior. Failed writes produce failed/retryable work rather than unqualified success. Major data-model changes require approval.

## L3 Privacy and release controls

**Purpose:** govern what crosses a trust boundary and what privacy guarantee is actually supported.

**Scope:** identifier minimization, keyed pseudonyms where linkage is needed, bounded aggregate queries, reviewed DP mechanisms, atomic accounting, authorized releases, and release provenance.

**Current assets:** custom noise/statistics functions and an alternate-branch anonymizer. The audit identified unchanged identifiers, unjustified sensitivity, incorrect statistics/randomization, weak anonymization, and absent enforced composition.

**Next work:** approve the protected entity, neighboring-dataset relation, public bounds, contribution limits, queries, and budget policy. Select reviewed mechanisms, separate privacy randomness from generation seeds, and reserve composed costs before release with concurrency/retry handling.

**Exit gate:** independent mathematical review supports the declared mechanism; forbidden fields cannot escape; budget exhaustion and release/retry semantics are tested. A CSV called private or a logged epsilon is insufficient.

Pseudonymization, internal authorized processing, and formal DP are different controls. Patient-level predictions or non-DP models do not inherit a guarantee from private aggregates. Major privacy architecture changes require approval.

## L4 Distributed processing and feature engineering

**Purpose:** transform validated data into reproducible features and execute larger batches through Spark when justified.

**Scope:** explicit schemas, subject/time-safe joins, deduplication, partitioned artifacts, feature definitions, and training/serving transformation parity.

**Current assets:** Spark settings/optional dependency and raw numeric feature selection. No distributed Spark processing stage is implemented.

**Next work:** establish a reference feature contract, then add Spark behind it with a supported Spark/Java combination. Define partitioning, memory limits, retry/backfill behavior, and avoid collecting full datasets into driver memory.

**Exit gate:** versioned features pass leakage checks; reference and distributed results agree on fixtures; retries do not duplicate output; representative synthetic workloads have measured resource/throughput results. Major execution architecture changes require approval.

## L5 Predictive models and MLOps

**Purpose:** produce evaluated predictions and manage model artifacts reliably.

**Scope:** targets/horizons, baselines, preprocessing, training, held-out evaluation, trusted artifacts, model versions, promotion, rollback, and drift monitoring.

**Current assets:** random forest classification/regression and mutable joblib files; reviewed evaluation/listing concepts on the feature branch. Current disease classification is not yet future-outcome prediction, vitals regression is not resource forecasting, and injected spikes are not detector output.

**Next work:** define targets and time-available features, add patient/time-separated evaluation, handle class/missing-feature edge cases, and version artifacts with dataset/code/dependency metadata. Start resource forecasting and anomaly detection with explicit datasets and simple evaluated baselines.

**Exit gate:** reproducible baseline comparisons, appropriate metrics, training/inference feature parity, artifact provenance/access checks, and reviewed promotion/rollback. Synthetic results establish engineering evidence, not clinical validity.

## L6 Backend APIs and access control

**Purpose:** expose stable, authorized application contracts.

**Scope:** Flask/OpenAPI, request/response validation, authentication, server-controlled roles, account state, ownership, quotas, safe file/results handling, and client-safe errors.

**Current assets:** generation/privacy/simulation/export/ML routes on default and user/JWT scaffolding on alternate branches. Public routes, privileged self-registration, and refresh/account/file-path gaps need repair.

**Next work:** port useful auth logic with security repairs, reconcile contracts, use dataset/job/model IDs instead of client-controlled server paths, enforce ownership and account state, and provide authorized downloads.

**Exit gate:** exact API and negative-access tests pass; registration cannot elevate roles; deactivation takes effect; paths remain contained; dependency failures are reported honestly. Browser route guards do not replace backend checks.

## L7 Jobs and orchestration

**Purpose:** make long work and scheduled pipelines observable, retryable, and reliable.

**Scope:** Redis transport, explicitly registered Celery tasks/consumers, durable jobs, Airflow dependencies/scheduling, retries, and shared artifacts.

**Current assets:** task modules, configuration, and two DAGs. Default vitals work is a stub; job lifecycle and queue/beat wiring are incomplete; Airflow credentials/imports/dates/artifact contracts need repair.

**Next work:** connect real workers to submission/status/results, choose one owner per schedule, make retries idempotent, and repair the Airflow image/database/import roots and validation ordering. Pass artifact references through XCom.

**Exit gate:** live broker/worker and DAG tests prove registration, routing, completion/failure, retries, validation gates, and shared results. Eager mode alone does not validate a distributed queue.

## L8 Frontend and client experience

**Purpose:** make results understandable and usable for a client demonstration and the eventual product.

**Scope:** React components, UI/UX, navigation/state/forms, auth integration, dataset/run views, patient trends, evaluated forecasts/anomalies, accessible charts, and authorized reports/downloads.

**Current assets:** React/MUI/router/charting source on backend branches. The health/navigation dashboard has a known build syntax error, no matching UI tests, and no default-branch integration.

**Next work:** review the client journey and overview/results wireframes, repair the build, and recover components selectively. Develop a labeled synthetic preview alongside L0, then connect verified services and reconcile refresh/dataset/download contracts.

**Exit gate:** production build and browser journeys pass; screens are responsive and keyboard-usable; charts show units/provenance; loading/error/empty/permission states work. Live failures never silently substitute mock successes.

The first demo covers dataset overview, run status, and one supported analysis. Planned forecasts/detectors stay labeled as previews. Frontend framework/toolchain replacement needs a justified design decision.

## L9 Deployment and operations

**Purpose:** release verified application artifacts and recover them when something fails.

**Scope:** Docker images/profiles, staging/production delivery, release gates, secrets, readiness, exporters, Grafana dashboards, alerts, retention, backups, and rollback.

**Current assets:** ten-service Compose, Dockerfiles, monitoring configuration, and workflows. Credentials, dependencies, scraping, frontend hosting, and actual deployment steps need repair.

**Next work:** build tested pinned images with appropriate identities, run explicit migrations, expose intended services only, implement real metrics/dashboards/alerts, and demonstrate staging plus restore/rollback. Do not add infrastructure without an operational reason.

**Exit gate:** agreed staging/client journeys, readiness, alert, restore, and rollback checks pass with immutable artifacts. Preserve privacy spending/release records during rollback. Public publication and production deployment are separate release decisions.

## Rules across layers

- L0 quality and security apply everywhere; validate data before publishing it downstream.
- L3 controls released analytics and requires an analysis of any exposed sensitive-data-derived model or result.
- L4/L5 share versioned dataset/feature contracts; L6 exposes authorized application behavior.
- L7 orchestrates shared services instead of duplicating their business logic.
- L8 design can start early; live claims depend on underlying service evidence.
- L9 release checks grow incrementally; production status waits for the agreed gates.

Use small changes on the existing codebase, preserve branches and working behavior, develop with synthetic data, and request approval before major architecture changes. Exclude federated learning.

Return to the [README](../README.md) or [Development progress](DEVELOPMENT_PROGRESS.md).
