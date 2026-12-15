# Architecture | Awlawiya-Waleed

> Copy this as `ARCHITECTURE.md` in your repo. Adjust labels and descriptions to match your own project. Keep the generated artifact separate from the notebook sources.

## Repository source of truth

```text
awlawiya-waleed/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya_Waleed.ipynb
├── tools/materialize.py
└── .github/workflows/workshop.yml
```

## Generated Stage 3 artifact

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


## Request flow

The client sends a ticket to the API through the host port 8081.
Docker forwards the request to port 8000 inside the container.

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
            → reviewed PR to own main → new release tag → GHCR image digest
            → fresh staging job pulls that digest and checks HTTP
```

## Explain your decisions

- **Separation:** [Explain why a prediction unit test does not need FastAPI or Docker.]
- **Failure behavior:** [Explain the difference between alive and ready when a model file is missing.]
- **Reproducibility:** [Explain how the source commit, artifact, model version, and image digest let a reviewer trace the result.]
- **Limit:** [Explain what your synthetic examples do not prove about a real deployment.]
