# Awlawiya — Ticket Priority Service

## 1. Project overview

Awlawiya is a small FastAPI service that suggests a priority for a **synthetic** support ticket,
so a fictional support team gets consistent suggestions. It never changes real tickets.

The scoring model is a versioned JSON logistic model (`model/priority.json`) fitted on synthetic
teaching data. A score of 0.5 or more means `high`, otherwise `normal`.

Endpoints:
- `POST /v1/predict`: returns a priority suggestion
- `GET /health`: liveness check
- `GET /ready`: readiness; returns 503 until the model is loaded

## 2. Inputs

`POST /v1/predict` accepts exactly three fields. Any other field is rejected with **422**.

| Field                 | Type  | Rules                                         |
|-----------------------|-------|-----------------------------------------------|
| `hours_open`          | float | 0 to 720; fractions allowed; no NaN/infinity  |
| `followups`           | int   | 0 to 30; whole numbers only                   |
| `service_interrupted` | bool  | `true` or `false` only                        |

Validation is strict: `"0"` (a string) or `0.5` for `followups` is rejected with 422.

## 3. Outputs

| Field           | Type   | Meaning                                                   |
|-----------------|--------|-----------------------------------------------------------|
| `priority`      | string | `"normal"` or `"high"`                                    |
| `score`         | float  | 0 to 1, rounded to 6 decimals (not calibrated confidence) |
| `model_version` | string | Version of the loaded model, e.g. `synthetic-lr-v1`       |

## 4. Observed result

Day 1 demo run (in-process TestClient):

Request:
```json
POST /v1/predict
{"hours_open": 2, "followups": 0, "service_interrupted": false}
```

Response (200):
```json
{"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}
```

Same run: `followups: "0"` returned 422, and `/ready` with a missing model file returned 503.
Tests: `8 passed` (7 reference + 1 added fractional follow-up case).

## 5. Evidence links

- Day 1 Actions run (workshop branch): _pending_
- Day 2 Docker/Compose smoke run: _pending_
- Pull request and review: _pending_
- Red (failing) and repaired (green) runs: _pending_
- Release `v1.0.0`, workflow URL and image digest: _pending_
