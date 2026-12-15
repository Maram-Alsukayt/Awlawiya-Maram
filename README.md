# Awlawiya | Ticket Priority API

## What this service does
Awlawiya is a small API that suggests a priority (`normal` or `high`) for a synthetic support ticket.
It receives 3 fields: `hours_open`, `followups`, and `service_interrupted`, and returns `priority`, `score`, and `model_version`.
The score is not calibrated confidence, and the service never changes real tickets.

## How to reproduce
1. Open the notebook: [notebooks/Awlawiya.ipynb](notebooks/Awlawiya.ipynb)
2. Run all cells in Colab. The tests, Ruff, and mypy should pass.
3. Save the notebook to GitHub on the workshop branch. GitHub Actions builds the project from the notebook, runs the tests, and starts it with Docker Compose.

## API
| Method | Path | Result |
|---|---|---|
| GET | `/health` | 200 `{"status": "alive"}` |
| GET | `/ready` | 200 when the model is loaded, 503 when not |
| POST | `/v1/predict` | 200 with the prediction, 422 for invalid input, 503 if the model is not ready |

## Day 1: API and tests
- I added a test: `followups = 0.5` is rejected with 422.
- Result: 8 tests passed.
- Example: `200 {"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}`

## Day 2: Docker and Compose
- Run: https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49251640247 (commit `54187e7`)
- 13 tests passed.
- Smoke: PASS normal, PASS high, PASS invalid request = 422
- Host port `127.0.0.1:8081` → container port `8000`
- Image title label: `Maram Awlawiya`

## Day 3: Review and release
- Pull request: https://github.com/Maram-Alsukayt/Awlawiya-Maram/pull/1
- Red run (threshold changed to `>`, the boundary test failed): https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49494572294 (commit `65a7aba`)
- Repair run (`>=` restored, all tests pass, review still pending): https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49496183915 (commit `55c00a1`)
- Final green run after review: https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49504193227 (commit `6324ec3`)
- Green run on main after merge: https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49507383084 (commit `1f46ba1`)
- First release `v1.0.0` → `1f46ba1`: publishing was blocked with `error from registry: denied`: https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49511739730
- I did not move the failed tag. New release `v1.0.1` → `1f46ba1`: https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49514374049
- Image digest: `ghcr.io/maram-alsukayt/awlawiya-maram@sha256:e54dfa61ef75e9c14c9f51c2e030fc8eb4f84a643225b59f614cecf04675967a`
- Temporary staging: HTTP PASS for readiness (`/ready` 200), normal, high, model version `synthetic-lr-v1`, and invalid request = 422
- Release: https://github.com/Maram-Alsukayt/Awlawiya-Maram/releases/tag/v1.0.1

## Architecture
See [ARCHITECTURE.md](ARCHITECTURE.md).

## Limit
The tests use synthetic tickets, so they do not prove the model is accurate on real tickets.

## Training-program attribution

This project was completed for the **Software Engineering Practices for AI Systems** program, delivered by **SDAIA Academy** as a three-day, on-site, 18-hour program. Session: **December 13–15, 2026**.

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).
