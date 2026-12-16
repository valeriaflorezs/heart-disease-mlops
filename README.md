# Heart Disease MLOps

**English** · [Español](README.es.md)

End-to-end MLOps project that predicts heart disease from clinical data: a leakage-safe scikit-learn pipeline, a FastAPI prediction service in Docker, a local Kubernetes deployment, CI with GitHub Actions and data-drift monitoring with Evidently.

## Stages

| Stage | What it covers | Where |
|---|---|---|
| 1. Data leakage | Compares a wrong workflow (scaling before splitting) with a correct one (scikit-learn `Pipeline`) | `notebooks/1_model_leakage_demo.ipynb` |
| 2. Modeling | Model comparison with cross-validation inside a pipeline; K-Nearest Neighbors selected and exported to `model.joblib` | `notebooks/2_model_pipeline_cv.ipynb` |
| 3. API + Docker | FastAPI service with `GET /`, `GET /health` and `POST /predict` (returns the class and the probability of heart disease) | `app/api.py`, `docker/` |
| 4. Kubernetes | Minikube deployment with 2 replicas, exposed as a `NodePort` service on port 30080 | `k8s/` |
| 5. CI | GitHub Actions runs flake8 and pytest on every push | `.github/workflows/ci.yml` |
| 6. Drift monitoring | Evidently report comparing reference and new data | `generate_drift_report.py`, `drift_report.html` |

The documentation is also built as a Jupyter Book and deployed to GitHub Pages (`.github/workflows/deploy.yml`).

## Architecture

```mermaid
flowchart LR
    N["Notebooks<br/>pipeline + CV"] --> M["model.joblib"]
    M --> A["FastAPI<br/>/predict"]
    A --> D["Docker image"]
    D --> K["Kubernetes<br/>2 replicas · NodePort"]
    R["New data"] --> E["Evidently<br/>drift report"]
```

## Tech stack

Python · pandas · scikit-learn · FastAPI · Pydantic · Docker · Kubernetes (Minikube) · GitHub Actions · pytest · flake8 · Evidently · Jupyter Book

## Getting started

```bash
# Run the API with Docker
docker build -t heart-disease-api -f docker/Dockerfile .
docker run -p 8000:8000 heart-disease-api
# Swagger UI: http://localhost:8000/docs

# Or deploy to Minikube
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml

# Tests
pip install -r requirements-dev.txt
pytest -v
```

`POST /predict` expects: `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `Oldpeak`, `ST_Slope`.

## Data

[Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (Kaggle), stored as `notebooks/heart.csv`.

## Project structure

```
notebooks/          # leakage demo and modeling
app/                # FastAPI service
docker/             # Dockerfile and runtime requirements
k8s/                # Kubernetes manifests
tests/              # API tests
docs/               # stage write-ups (Spanish)
model.joblib        # trained pipeline
drift_report.html   # Evidently report
```

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
