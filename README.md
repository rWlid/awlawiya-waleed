# Awlawiya — AI-Powered Ticket Priority Service

[![CI](https://github.com/rWlid/awlawiya-waleed/actions/workflows/workshop.yml/badge.svg)](https://github.com/rWlid/awlawiya-waleed/actions/workflows/workshop.yml)

## 1. Project Overview

Capstone Project for SDAIA Academy training program. GitHub: [@SDAIAAcademy](https://github.com/SDAIAAcademy) 

Awlawiya is a machine-learning-powered REST API that predicts the priority of synthetic customer support tickets.

The service analyzes ticket information and returns a priority classification:

- **High:** The ticket has a model score of 0.5 or higher.
- **Normal:** The ticket has a model score below 0.5.

The project demonstrates how to build, test, package, review, and release a small machine-learning service using modern software engineering practices.

**Important:** This is an educational demonstration using synthetic data. It does not connect to or modify real customer support systems. Its scores are model outputs, not calibrated probabilities or guarantees.

## 2. Features

- Machine-learning-based ticket priority prediction.
- Versioned JSON model.
- Strict input validation.
- REST API built with FastAPI.
- Health and readiness endpoints.
- Automated testing and code-quality checks.
- Docker-based application packaging.
- CI/CD automation using GitHub Actions.
- Container image publication to GitHub Container Registry (GHCR).
- Staging acceptance check against the published image.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application language |
| FastAPI | REST API framework |
| Pydantic | Request validation |
| JSON | Model storage |
| Pytest | Automated testing |
| Ruff | Code quality checks |
| Docker | Application containerization |
| Docker Compose | Local service orchestration |
| GitHub Actions | CI/CD automation |
| GHCR | Container image registry |

## 4. API Documentation

Once the application is running, interactive API documentation is available at:

`http://localhost:8000/docs`

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/predict` | Predict ticket priority |
| GET | `/health` | Check whether the service is alive |
| GET | `/ready` | Check whether the service is ready to accept requests |

### Prediction Input

The prediction endpoint accepts exactly three fields:

| Field | Type | Valid range |
|---|---|---|
| `hours_open` | Number | 0–720 |
| `followups` | Integer | 0–30 |
| `service_interrupted` | Boolean | `true` or `false` |

Example request:

```json
{
  "hours_open": 2,
  "followups": 5,
  "service_interrupted": false
}
```

### Prediction Output

The response contains:

| Field | Description |
|---|---|
| `priority` | Predicted priority: `high` or `normal` |
| `score` | Model score between 0 and 1, rounded to six decimal places |
| `model_version` | Version of the loaded model |

Invalid requests are rejected with HTTP 422.

## 5. Running the Project

### Requirements

- Python 3.12 or compatible version.
- pip.
- Docker (optional, for container execution).

### Run Locally

Clone the repository:

```bash
git clone https://github.com/rWlid/awlawiya-waleed.git
cd awlawiya-waleed
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the API:

```bash
uvicorn app.main:app --reload
```

Open:

`http://localhost:8000/docs`

### Run with Docker Compose

```bash
docker compose up --build
```

The API should then be accessible at:

`http://localhost:8000/docs`

## 6. Testing and Code Quality

The project includes automated tests for application behavior, API validation, and important boundary conditions.

Run the test suite:

```bash
python -m pytest
```

Run Ruff:

```bash
python -m ruff check app tests scripts
```

The completed Day 3 regression suite passed **21 tests** locally.

### Regression: Protecting the Priority Threshold

An important regression was deliberately introduced during development to verify that the automated tests could detect a change in business behavior.

The original priority rule was:

```python
score >= 0.5
```

This means a score of exactly `0.5` must be classified as `high`.

We deliberately changed the comparison from `>=` to `>` as a failure experiment. This introduced a boundary bug: a score of exactly `0.5` would incorrectly be classified as `normal`.

The CI workflow detected the regression and produced a failing run.

**The repair:**

We restored the inclusive comparison:

```python
score >= 0.5
```

We also strengthened the regression tests to check:

- `0.499999` is classified as `normal`.
- `0.5` is classified as `high`.
- `0.500001` is classified as `high`.
- A score of `0.4999996`, which rounds to `0.5`, is classified as `high`.

This demonstrates how a deliberate failure, an automated test, and a verified repair can protect an important application rule from future regressions.

The CI workflow also runs automated verification and quality checks before changes are accepted.

## 7. Architecture

The application separates its responsibilities into distinct parts:

- **API layer:** Receives HTTP requests and returns responses.
- **Domain layer:** Applies the priority decision rule.
- **Model layer:** Loads the versioned model and calculates scores.
- **Tests:** Verify expected behavior and protect against regressions.
- **Deployment:** Packages the application in Docker and publishes a container image.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the detailed architecture, request flow, deployment process, and design decisions.

## 8. CI/CD and Release

The project uses GitHub Actions to automate verification and release workflows.

The completed workflow demonstrates:

1. Automated code verification.
2. Testing and quality checks.
3. Docker image building.
4. Publishing the image to GitHub Container Registry.
5. Pulling and running the published image in staging.
6. Checking the application's HTTP acceptance behavior.

### Release

The first completed release is:

**[v1.0.0](https://github.com/rWlid/awlawiya-waleed/releases/tag/v1.0.0)**

Published container image:

`ghcr.io/rwlid/awlawiya-waleed`

Verified image digest:

```text
sha256:6ad36b852b956b43f046f47f855a0a26e8e3540069217e9fbc4b358e152d1262
```

The staging workflow successfully tested the exact image by digest.

## 9. Engineering Evidence

The following links document the project's development and verification.

| Evidence | Link |
|---|---|
| Source repository | [GitHub](https://github.com/rWlid/awlawiya-waleed) |
| Reviewed pull request | [PR #1](https://github.com/rWlid/awlawiya-waleed/pull/1) |
| Deliberate regression test | [Red CI run](https://github.com/rWlid/awlawiya-waleed/actions/runs/49492205242/job/152361368824) |
| Repaired implementation | [Repair commit](https://github.com/rWlid/awlawiya-waleed/commit/f82bfd2937eff9251de7f3cc3b56fd37ee054c48) |
| Release | [v1.0.0](https://github.com/rWlid/awlawiya-waleed/releases/tag/v1.0.0) |
| Successful release workflow | [GitHub Actions](https://github.com/rWlid/awlawiya-waleed/actions/runs/49504322147) |
| Generated artifacts | [Download workflow artifact](https://github.com/rWlid/awlawiya-waleed/actions/runs/49504322147/artifacts/16861886802) |

## 10. Limitations

- The model was trained using synthetic educational data.
- Predictions should not be treated as operational decisions.
- Model scores are not calibrated confidence values.
- The service does not integrate with a real ticket-management platform.
- Successful tests and staging checks do not prove production readiness or real-world model accuracy.

## 11. Project Status

The initial engineering workshop milestone has been completed:

- [x] API implementation
- [x] Input validation
- [x] Automated tests
- [x] Regression protection
- [x] Code-quality checks
- [x] Docker packaging
- [x] Pull request review
- [x] CI verification
- [x] Versioned release
- [x] Container publication
- [x] Staging acceptance check

---

**Awlawiya — A practical demonstration of building and releasing a machine-learning API using sound software engineering practices.**
