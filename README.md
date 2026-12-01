# MediSafeAI

A healthcare analytics platform in development, combining synthetic data, privacy-preserving processing, predictive models, and client-facing dashboards.

**Current stage:** repository audit completed; layered development plan documented. The next implementation milestone is a reproducible, tested application baseline. A complete backend, working client demo, or production deployment has not yet been verified.

**Status updated:** December 1, 2026. Implementation findings refer to default branch `origin` at `90396d8`. The 11 audited branch tips were rechecked on this date and were unchanged.

## Why we are building this

Healthcare analytics needs a dependable path from data to understandable results. MediSafeAI's purpose is to build that complete path while developing with synthetic healthcare data and explicit privacy controls.

The intended product lets a client select a dataset, understand its quality, explore an analysis, and view or export authorized results through a usable dashboard. Its planned use cases are:

- Patient outcome prediction with a defined outcome and prediction horizon.
- Healthcare resource forecasting, such as admissions or occupancy demand.
- Detection of unusual patterns in patient vital signs.
- Privacy-preserving aggregate analytics with enforced release policies.
- Interactive dashboards that explain results, provenance, and limitations.

These are product goals. The existing disease-flag classifier is an initial ML component, not an evaluated future-outcome predictor. Resource forecasting and anomaly detection still need implementation and evaluation.

Development uses synthetic data. HIPAA compliance, clinical validity, and a formal differential privacy guarantee have not been established. Federated learning is outside the project scope.

## What we have now

| Area | Existing assets | Current limitation |
|---|---|---|
| Synthetic data | Patient, vital-sign, treatment, disease-progression, and temporal-pattern generators | Schemas, units, identifiers, and reproducibility need consolidation and verification |
| Backend | Flask REST endpoints, a Click CLI, SQLAlchemy models, persistence helpers, and logging | Startup, dependency, authorization, file-safety, and persistence defects remain |
| Privacy | Custom noise/statistics functions; an anonymizer on alternate branches | Correctness and budget-enforcement failures prevent a verified privacy claim |
| ML | Random forest classification/regression and local joblib model files | No complete evaluated outcome/forecast/anomaly products or versioned model lifecycle |
| Orchestration | Airflow DAGs, Celery task code, Redis and Docker configuration | Discovery, queue, database, date, and artifact-sharing paths need repair |
| Frontend | React/MUI login, generation/privacy forms, and a health dashboard on `backend-dev` and `backend-auth-async-tests` | Absent from default; the audited frontend production build fails and no UI tests were found |
| Delivery | Test definitions, workflows, Prometheus/Grafana configuration, and a consolidation strategy | No verified passing backend baseline or working deployment |

We have reusable components and a reviewed development strategy. The work ahead is to connect and validate those components incrementally.

## The project in layers

Layer numbers identify responsibilities, not percentages complete. UI design can start before every backend layer is finished. Testing, security, and documentation apply across all layers.

| Layer | Responsibility | Current status | Completion evidence |
|---|---|---|---|
| **L0 Foundation and engineering quality** | Configuration, packaging, dependencies, tests, CI, and documentation | **Active focus:** documentation organized; implementation repairs next | Clean install, API/CLI imports, honest required CI, and recorded test results |
| **L1 Synthetic healthcare data** | Demographics, vitals, treatments, and longitudinal examples | **Partial:** source exists | Deterministic fixtures with stable schemas, units, dates, and run-scoped IDs |
| **L2 Validation and storage** | Dataset validation and PostgreSQL persistence | **Needs repair** | Migrations, typed mappings, constraints, and safe repeat-run/retry behavior |
| **L3 Privacy and release controls** | Minimize identifiers, pseudonymize internal links, and control DP aggregate releases | **Needs redesign and review** | Approved privacy model, reviewed mechanisms, enforced accounting, and release tests |
| **L4 Distributed processing and features** | Spark processing and reusable feature transformations | **Planned:** no Spark execution pipeline | Explicit schemas, patient/time-safe features, reference parity, and measured batch execution |
| **L5 Predictive models and MLOps** | Train, evaluate, version, serve, and monitor models | **Partial:** basic models and file persistence | Defined targets, held-out evaluation, model lineage, promotion, and rollback |
| **L6 Backend APIs and access control** | REST contracts, authentication, authorization, quotas, and results | **Needs repair:** auth exists on alternate branches | Working contracts and role/account/resource-access tests |
| **L7 Jobs and orchestration** | Celery/Redis jobs and Airflow batch workflows | **Partial:** code and configuration exist | Real worker/DAG execution, durable status, correct queues, retries, and shared artifacts |
| **L8 Frontend and client experience** | React UI, UX, dashboards, charts, and client demonstration | **Planned recovery:** incomplete alternate-branch UI | Successful build, accessible screens, browser/API journeys, and traceable results |
| **L9 Deployment and operations** | Docker delivery, release gates, Prometheus, Grafana, alerts, backups, and recovery | **Partial:** configuration exists | Tested staging deployment, real metrics, alert checks, restore, and rollback |

See [Project layers](docs/PROJECT_LAYERS.md) for responsibilities, dependencies, and acceptance criteria.

## What we are working on right now

**Current work: L0 project organization and preparation for baseline repairs.**

- [x] Inspect all 11 branches and compare their histories and contents.
- [x] Document architecture, defects, branch consolidation, and the implementation roadmap.
- [x] Add frontend engineering, UI/UX design, and data visualization to the project scope.
- [x] Organize the README by layers and establish a dated progress log.
- [ ] Repair dependency declarations, schema imports, and package installation.
- [ ] Correct CI branch filters and failure propagation.
- [ ] Establish a passing, reproducible backend baseline.
- [ ] Repair the known frontend build failure and establish its build/test baseline.

Checked items are completed analysis or documentation. They do not mean application defects have been fixed. No application implementation changes are included in this documentation update.

## Step by step delivery plan

| Step | Work | Layers | State |
|---|---|---|---|
| 1 | Audit the repository and decide what to preserve | All | **Completed analysis**, with runtime limits |
| 2 | Document purpose, layers, current work, and completion gates | L0 | **Completed documentation** |
| 3 | Make installation, imports, packaging, CI, and baseline checks reliable | L0 | **Next implementation milestone** |
| 4 | Recover secure access and repair critical file-handling paths | L6, L2 | Planned |
| 5 | Make generation, validation, persistence, and jobs reliable | L1, L2, L7 | Planned |
| 6 | Implement reviewed privacy mechanisms and enforced releases | L3 | Planned; major design requires approval |
| 7 | Build evaluated predictive use cases and versioned models | L4, L5 | Planned; reuse existing models where appropriate |
| 8 | Add and validate distributed Spark processing | L4, L7 | Planned; architecture requires approval |
| 9 | Complete the connected analytics dashboard | L8 with its service layers | Planned; deliver incrementally |
| 10 | Verify staging, monitoring, recovery, and release gates | L9 with all layers | Planned |

**Frontend work starts early:** UI/UX design and a clearly labeled synthetic preview can proceed alongside step 3. Verified services connect progressively. The first client demonstration should show a dataset overview, run status, and one supported analysis. Forecasting or anomaly previews must stay labeled until their implementations are evaluated.

## Intended system flow

This is the target flow, not a claim that every connection is implemented.

```mermaid
flowchart LR
    GEN[Synthetic data] --> VALID[Validation and schema contracts]
    VALID --> STORE[(Versioned data and PostgreSQL)]
    STORE --> PRIV[Minimization and privacy release controls]
    PRIV --> FEAT[Processing and feature engineering]
    FEAT --> ML[Training and evaluated models]
    PRIV --> AGG[Approved aggregate results]
    ML --> API[Authorized REST APIs]
    AGG --> API
    API --> UI[React client dashboards]
    JOBS[Celery Redis and Airflow] -. orchestrate .-> GEN
    JOBS -. orchestrate .-> FEAT
    JOBS -. orchestrate .-> ML
```

Internal pseudonymized processing, patient-level inference, and DP aggregate releases have different access and privacy requirements. A dashboard does not automatically make its models or patient-level outputs differentially private.

## Client experience

Frontend and UI/UX are part of the core product. The interface will prioritize:

1. **Overview:** selected synthetic dataset, date range, counts, quality, and provenance.
2. **Datasets and runs:** generation, validation, progress, failures, and results.
3. **Patient analysis:** vital trends, a synthetic timeline, and supported model output.
4. **Resource forecasting:** history, horizon, baseline, and uncertainty when implemented.
5. **Vital anomalies:** evaluated detector output, distinguished from injected labels.
6. **Privacy and reports:** approved releases and authorized exports with clear limitations.

UI Designer, UX Architect, Frontend Developer, and Data Visualization Engineer are explicit responsibilities. Recover existing React/MUI components selectively. Demo data must be reproducible and labeled; API errors must not silently switch to fabricated results.

## Project responsibilities and discussion checkpoints

The agreed first milestone is **backend repairs plus a synthetic UI preview**, aimed at **healthcare operations and hospital management**. The approved browser task is a documentation draft PR; it does not authorize merging it or starting major architecture changes.

| Role | Responsibility | Main layers |
|---|---|---|
| Lead engineer and technical mentor | Coordinate scope, explain trade-offs, preserve existing behavior, and review integration | All |
| Backend and database engineer | API startup, persistence, authentication, authorization, and contracts | L0, L2, L6 |
| Data engineer | Synthetic schemas, validation, features, Spark, and batch workflows | L1, L2, L4, L7 |
| Privacy and security reviewer | Privacy model, release accounting, identifiers, and security regression review | L3, L6 |
| ML and MLOps engineer | Baselines, evaluation, model lineage, trusted artifacts, promotion, and rollback | L5 |
| UI/UX designer | Client journey, navigation, wireframes, visual system, and accessibility | L8 |
| Frontend developer | React implementation, API state, charts, responsive behavior, and downloads | L8, L6 |
| QA and DevOps engineer | Meaningful regression tests, honest CI, containers, monitoring, and recovery | L0, L7, L9 |

These are planned responsibilities, not a claim that additional autonomous agents are already running. Use bounded tasks and report who implemented or reviewed each change. Discuss priorities and review the proposed work with the project owner before beginning each new implementation milestone. Major architecture changes continue to require explicit approval.

## Repository and branch strategy

The GitHub default branch is literally named `origin`; the Git remote is also named `origin`. The fully qualified remote-tracking ref is `refs/remotes/origin/origin`.

Use the audited default as the proposed consolidation base. Recover useful alternate-branch changes through focused review. Do not merge all branches or delete branches as a cleanup shortcut. Major architectural changes require project-owner approval.

The existing default source layout is:

```text
src/
  data_generator/   Synthetic generators and temporal simulation
  privacy/          Existing privacy implementation requiring repair
  models/           SQLAlchemy schema and database sessions
  utils/            Persistence, validation schemas, and logging
  ml/               Initial predictors and model-file management
  api/              Flask routes and Celery scaffolding
  cli/              Command-line interface
  airflow/dags/     Batch workflow definitions
  config/           Shared settings
tests/              Existing backend tests
docker/             Image and monitoring configuration
docs/               Layer definitions and development progress
```

This is a logical layer plan over the existing code. It does not rename packages, introduce microservices, or change the backend framework.

## Verification and development access

The November 30 audit attempted backend unit suites on eight branches. Windows application control blocked pandas imports before test cases executed, so no passing test count or coverage result was established. Docker integration was unavailable. The `backend-dev` frontend install succeeded, but its production build failed at `Dashboard.js:90`; its test command found no tests.

The source also contains schema incompatibilities, privacy correctness failures, insecure access paths, and incomplete service wiring. Installation and deployment instructions are being re-established in L0. Treat the older [running guide](https://github.com/BabaMalik/MediSafeAI/blob/90396d8ba3fef396902e057d244738d2b5f5835a/RUNNING_GUIDE.md) as historical material rather than a verified current setup guide.

To inspect the public baseline:

```bash
git clone --branch origin https://github.com/BabaMalik/MediSafeAI.git
cd MediSafeAI
git status
```

See [Development progress](docs/DEVELOPMENT_PROGRESS.md) for current steps, blockers, evidence, and next actions. Use synthetic data during development and keep the current prototype out of production service.

## Keeping this README current

Every meaningful implementation PR should update the relevant layer and progress log with:

1. What changed and which layer it belongs to.
2. What was actually tested, including failures or blocked checks.
3. What remains incomplete and the next concrete task.
4. The PR/commit and evidence supporting any completion claim.

Keep this page's current-work summary short. Store the dated history in [Development progress](docs/DEVELOPMENT_PROGRESS.md). Mark a layer verified only after its acceptance criteria are met; writing a file or installing a dependency is not completion evidence.

## License and contact

MIT License. See [LICENSE](LICENSE).

Project owner: **BabaMalik**. Repository: [BabaMalik/MediSafeAI](https://github.com/BabaMalik/MediSafeAI). Report problems through [GitHub Issues](https://github.com/BabaMalik/MediSafeAI/issues).
