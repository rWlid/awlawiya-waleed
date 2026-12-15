# Architecture | Awlawiya-Waleed

## Repository source of truth

The GitHub repository is the source of truth for the project's notebook, documentation, and workflow configuration.

```text
awlawiya-waleed/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya_Waleed.ipynb
├── tools/materialize.py
└── .github/workflows/workshop.yml
```

The notebook contains the development and learning process. The workflow and supporting tool materialize the application files used for testing and packaging.

## Generated Stage 3 artifact

The generated artifact contains the application and deployment files produced from the notebook.

```text
awlawiya-stage-3/
├── app/                  # API, domain rule, model adapter, settings
├── model/priority.json   # Synthetic model parameters and version
├── tests/                # Unit, HTTP integration, and model behavior
├── scripts/smoke.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── compose.yaml
├── pyproject.toml
└── REVIEW.md
```

The generated artifact is kept separate from the notebook source. This makes it possible to review, test, and package the application independently.

## Request flow

The client sends a ticket to the API through the host port `8081`.

Docker forwards the request to port `8000` inside the container. FastAPI validates the input before passing it to the prediction logic.

The model adapter calculates a score using the versioned JSON model. The prediction logic rounds the score to six decimal places and classifies the ticket:

- `high` when the rounded score is greater than or equal to `0.5`.
- `normal` when the rounded score is below `0.5`.

The API returns the priority, score, and model version as JSON.

```mermaid
flowchart TD
    Client["Client / Your computer"]
    Host["Host port: 127.0.0.1:8081"]
    Docker["Docker port mapping"]
    Container["Container port: 8000"]
    API["FastAPI: validate input"]
    UseCase["Prediction logic"]
    Model["Model adapter: load model and calculate score"]
    Response["JSON response: priority, score, model version"]

    Client --> Host
    Host --> Docker
    Docker --> Container
    Container --> API
    API --> UseCase
    UseCase --> Model
    Model --> UseCase
    UseCase --> API
    API --> Response
```

## Delivery flow

```text
Colab GitHub save → workshop branch commit → Actions verification → artifact
            → reviewed PR to own main → release tag v1.0.0 → GHCR image digest
            → fresh staging job pulls that digest and checks HTTP
```

The release workflow builds and publishes the container image to GitHub Container Registry (GHCR).

The staging job pulls the published image using its immutable digest and performs an HTTP acceptance check.

Verified image digest:

```text
sha256:6ad36b852b956b43f046f47f855a0a26e8e3540069217e9fbc4b358e152d1262
```

## Explain the decisions

- **Separation:** Prediction logic is independent of FastAPI and Docker. A unit test can check the priority decision rule directly without starting a web server or building a container. This makes failures easier to identify and fixes easier to verify.

- **Failure behavior:** `/health` checks whether the application is alive, while `/ready` checks whether it is ready to accept requests. A process can be running but not ready if a required resource, such as the model file, cannot be loaded.

- **Reproducibility:** The source commit identifies the code, the generated artifact contains the packaged application files, the model version identifies the model configuration, and the image digest identifies the exact published container. Together, these give a reviewer a traceable path from source to staging verification.

- **Limit:** The model uses synthetic educational examples. Passing tests and staging checks demonstrate expected software behavior, but they do not prove real-world prediction accuracy, calibrated confidence, or production readiness.
