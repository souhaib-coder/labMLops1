# MLOps Lab 01

This repository demonstrates a reproducible churn-model pipeline and a small FastAPI inference service.

## Run the API locally

Install the project dependencies in a Python environment, then start the service with:

    python -m uvicorn src.api:app --reload

The interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## Run the pipeline

Run the data generation, preparation, training, and evaluation stages with DVC after initializing the project:

    dvc repro

Generated datasets and model artifacts are managed by the pipeline rather than committed directly to Git.

## CI/CD workflow experiment
Feature branch workflow validation.
