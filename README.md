# VectraGuard

A FastAPI service for predicting whether a credit card transaction is fraudulent. The service loads the saved model from `model/fraud_pipeline.pkl` and accepts transaction features `V1` through `V28` and `Amount`.

## Requirements

- Python 3.11 or newer (as specified in `pyproject.toml`)
- [uv](https://docs.astral.sh/uv/)

## Run locally

From the repository root, install the project dependencies and start the API:

```bash
uv sync
uv run uvicorn app.main:app --reload
```

Keep the working directory at the repository root so the application can find `model/fraud_pipeline.pkl`. The API is available at <http://127.0.0.1:8000>. Interactive API documentation is at <http://127.0.0.1:8000/docs>.

## API

- `GET /` — returns a message indicating that the API is running.
- `GET /health` — returns the service health status.
- `POST /predict` — accepts a JSON transaction containing numeric values for `V1` through `V28` and `Amount`. `Amount` must be greater than zero.

A successful prediction returns `fraud_prediction` (`0` or `1`) and `fraud_probability`. The request schema and its example are available in the interactive documentation at `/docs`.

## Project files

- `app/main.py` — FastAPI routes.
- `app/schema.py` — request validation schema.
- `app/predictor.py` — loads the model and produces predictions.
- `model/fraud_pipeline.pkl` — model artifact used by the API.
- `pyproject.toml` and `uv.lock` — project metadata and locked dependencies.
- `requirements.txt` — pip dependency list.
- `notebook/` — project notebook directory.
