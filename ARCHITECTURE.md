# Architecture

## Request flow
```mermaid
flowchart LR
    C[Client] --> M[main.py<br/>HTTP + validation]
    M --> D[domain.py<br/>priority rule: score >= 0.5 is high]
    D --> A[model_adapter.py<br/>score from JSON weights]
    S[settings.py<br/>MODEL_PATH] --> A
    A --> J[model/priority.json]
```

## Runtime (Day 2)
```mermaid
flowchart LR
    H[My computer<br/>127.0.0.1:8081] --> API[api container<br/>port 8000]
    SM[smoke container] -->|http://api:8000| API
```
- The port is bound to `127.0.0.1`, so only my computer can open it.
- The container runs as a non-root user (`USER 10001`).
- The smoke container waits until `/ready` is healthy.

## Delivery flow (Day 3)
```mermaid
flowchart LR
    N[Colab notebook] --> B[workshop/Maram commit]
    B --> CI[Actions: tests, Ruff, mypy, Compose]
    CI --> PR[Pull request + review]
    PR --> MAIN[main]
    MAIN --> T[tag v1.0.1]
    T --> P[Publish image to GHCR]
    P --> ST[Temporary staging check by digest]
```

## Decisions
-
