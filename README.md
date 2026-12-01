# Shop model
Predicts whether an item in the shop will sell, from its price.
## Requirements
Python 3.12 with the venv module. On Ubuntu:
```bash
sudo apt install python3 python3-venv
```
## Install
Run these from this folder, the one with pyproject.toml:
```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 -m pip install -e ".[dev]"
cp env.example .env
```
## Test
```bash
pytest
```
## Train
```bash
shop-train
```
The model is saved to models/model.joblib. Shared settings are in
config/config.yaml; settings for your machine go in .env.

## Starting the API
```bash
uvicorn shop-model.api:app --port 8888
```

## Using the API
```bash
curl localhost:8888/health
curl -X POST localhost:8888/predict -H "Content-Type: application/json" -d '{"price": PRICE}'
```
Where PRICE is the price of the item you want to predict. The response will be a JSON object with the prediction.

## Build Docker Image
```bash
docker build -t shop-model:0.1 .
```

## Run Docker Image
```bash
docker run -d --name shop-api -p 8888:8888 shop-model:0.1
docker ps
curl localhost:8888/health
```

## Test Prediction
```bash
curl -X POST localhost:8888/predict -H "Content-Type: application/json" -d '{"price": PRICE}'
```
Where PRICE is the price of the item you want to predict.

## Get Docker Logs
```bash
docker logs shop-api # Get logs from the container
docker logs -f shop-api # Follow live logs from the container
```

## Start Services
```bash
docker compose up -d --build
```

## Check Services
```bash
docker compose ps
```

