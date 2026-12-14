# Architecture | Awlawiya

## Repository source of truth

```text
Awlawiya-Maram/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya.ipynb
├── tools/materialize.py
└── .github/workflows/workshop.yml
```

The notebook is the source. GitHub Actions creates the project files from it.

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

```mermaid
flowchart LR
  Client["Client"] --> API["FastAPI: validate input"]
  API --> UseCase["Prediction use case: label rule"]
  UseCase --> Model["Model adapter: score"]
  Config["Settings: MODEL_PATH"] --> Model
  Weights["JSON model and version"] --> Model
  UseCase --> API
  API --> Response["Priority, score, model version"]
```

## Runtime (Day 2)

```mermaid
flowchart LR
  Host["Host: 127.0.0.1:8081"] --> API["api container: Uvicorn on port 8000"]
  Smoke["smoke container"] -->|"http://api:8000"| API
```

- The host port is `8081`. The container port stays `8000`.
- The smoke container starts only after `/ready` passes.
- Both containers use the image `awlawiya:workshop`.

## Delivery flow (Day 3)

```text
Colab GitHub save → workshop branch commit → Actions verification → artifact
            → reviewed PR to own main → new release tag → GHCR image digest
            → fresh staging job pulls that digest and checks HTTP
```

## Explain your decisions

- **Separation:** The priority rule is in `domain.py`, not in the API. So I can test it with a fake model (0.499 → normal, 0.5 → high) without FastAPI or Docker.
- **Failure behavior:** If the model file is missing, the app is still alive, so `/health` returns `200`. But it is not ready, so `/ready` returns `503` instead of giving a fake priority.
- **Reproducibility:** (Day 3) [commit, artifact, model version, and image digest]
- **Limit:** The tests use a few fixed synthetic tickets. They do not prove the model is accurate or fair on real tickets.
