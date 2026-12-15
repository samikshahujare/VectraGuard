# VectraGuard

**A machine-learning inference API for credit card fraud detection.** VectraGuard serves a saved classification pipeline through a small, typed HTTP interface built with FastAPI. Send a transaction's anonymized PCA components and amount; receive a binary fraud classification and the model's estimated probability for the fraud class.

> **Input note:** This API expects the already-prepared `V1`–`V28` feature values used by the model. It does not accept raw card data or calculate PCA components from raw transaction fields.

## What it provides

- **Transaction scoring** — runs the bundled `model/fraud_pipeline.pkl` artifact and returns a prediction plus fraud-class probability.
- **Validated requests** — requires numeric values for all 28 feature components and an `Amount` greater than zero.
- **Interactive API reference** — FastAPI generates Swagger UI and OpenAPI documentation from the request schema.
- **Lightweight service endpoints** — includes a root response and a health-status endpoint alongside prediction.
- **Reproducible Python dependencies** — project dependencies and a lockfile are managed with `uv`.

## How it works

1. A client submits a transaction as JSON to `POST /predict`.
2. The Pydantic schema validates the required fields and amount.
3. The service passes the feature row to the saved pipeline for classification and probability estimation.
4. The API returns the class (`0` or `1`) and probability for class `1`.

## Quick start

### Requirements

- Python **3.11 or newer**
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

### Install and run

Run these commands from the repository root. The model path is relative to that working directory.

```bash
uv sync
uv run uvicorn app.main:app --reload
```

The API is available at <http://127.0.0.1:8000>. Open <http://127.0.0.1:8000/docs> for interactive Swagger UI or <http://127.0.0.1:8000/redoc> for the ReDoc reference.

## API reference

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a message confirming the API is running. |
| `GET` | `/health` | Returns the service status (`{"status":"ok"}`). |
| `POST` | `/predict` | Validates and scores a transaction. |

### Predict a transaction

Every `V1` through `V28` field and `Amount` is required. `Amount` must be greater than zero. This example uses the request values included in the API schema:

```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H 'Content-Type: application/json' \
  -d '{
    "V1": -1.35, "V2": -0.07, "V3": 2.53, "V4": 1.37,
    "V5": -0.33, "V6": 0.46, "V7": 0.23, "V8": 0.09,
    "V9": 0.36, "V10": 0.09, "V11": -0.55, "V12": -0.61,
    "V13": -0.99, "V14": -0.31, "V15": 1.46, "V16": -0.47,
    "V17": 0.20, "V18": 0.02, "V19": 0.40, "V20": 0.25,
    "V21": -0.01, "V22": 0.27, "V23": -0.11, "V24": 0.06,
    "V25": 0.12, "V26": -0.18, "V27": 0.13, "V28": -0.02,
    "Amount": 149.62
  }'
```

A successful response has this shape:

```json
{
  "fraud_prediction": 0,
  "fraud_probability": 0.03
}
```

`fraud_prediction` is `0` for non-fraud and `1` for fraud. `fraud_probability` is the model's probability estimate for class `1`, between `0` and `1`. The numbers above illustrate the response format; actual values depend on the input and model artifact. Invalid or incomplete requests are rejected by FastAPI's request validation.

## Project structure

```text
.
├── app/
│   ├── main.py        # FastAPI routes
│   ├── schema.py      # Transaction request schema and example
│   └── predictor.py   # Loads the pipeline and generates predictions
├── model/
│   └── fraud_pipeline.pkl  # Serialized inference pipeline
├── notebook/
│   └── Credit_Card_Fraud_Detection.ipynb
├── pyproject.toml     # Project metadata and dependencies
├── requirements.txt   # Pip dependency list
└── uv.lock            # Locked dependency versions
```

## Technology

Python · FastAPI · Pydantic · pandas · scikit-learn · XGBoost · imbalanced-learn · joblib · uv

## Responsible use

VectraGuard provides a model output, not a definitive determination of fraud. Treat predictions as decision-support signals and evaluate the model, its input preprocessing, and its behavior on representative data before using it in a real payment or financial workflow. Do not send sensitive cardholder information to this API; its documented inputs are anonymized PCA components and transaction amount.
