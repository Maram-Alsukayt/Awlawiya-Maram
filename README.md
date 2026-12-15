# Awlawiya | ِAwlawiya API


## What this service does

This API helps sort support tickets. It reads three values: how long the ticket is open (`hours_open`), how many follow-ups it has (`followups`), and if the service is down (`service_interrupted`). Then it says if the priority is `normal` or `high`. The data is not real, so it is only for practice.



## How to reproduce

1. Open [your notebook after merge](PASTE_NOTEBOOK_LINK) to see the three checkpoints.
2. Open the [green Stage 3 Actions run](PASTE_RUN_LINK) and download/extract `awlawiya-stage-3`.
3. From the extracted artifact directory, with Docker Compose available, run:

```sh
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

If you do not have Docker locally, use the linked hosted run as your execution record.

## API 

| Method and route | Meaning |
|---|---|
| `GET /health` | The API process is running. |
| `GET /ready` | The model is loaded; otherwise returns `503`. |
| `POST /v1/predict` | Validate and score a ticket. Invalid input returns `422`. |

Example request: `{"hours_open":2,"followups":0,"service_interrupted":false}`



**My test:** I ran the Day 1 test cell in Colab. It sends the example request above, and I got `200` with `normal`, score `0.004084`, and model `synthetic-lr-v1`. It also showed `422` for a wrong `followups`, and `503` from `/ready` when the model was missing. I also added a test: `followups` = `0.5` returns `422`. Now 8 tests pass.

Day 2 test: I packaged the API in Docker and ran it with Compose in GitHub Actions ([run link](https://github.com/Maram-Alsukayt/Awlawiya-Maram/actions/runs/49251640247), commit `54187e7`). 13 tests passed. The smoke check inside the container returned `normal`, `high`, and `422` for an invalid request. The API runs on host port `127.0.0.1:8081` (container port `8000`), and the image title is `Maram Awlawiya`.

## Architecture and evidence

See [ARCHITECTURE.md](ARCHITECTURE.md). Add your reviewed PR, red regression run, repaired run, Compose verification run (Day 2 or Stage 3), tagged release, staging run, and exact image digest. In the Compose run, point to the HTTP smoke result, live host port, and image title. Identify the final commit SHA. [Write one design decision and one limitation. For example, fixed test examples do not measure model performance on unseen requests.]
