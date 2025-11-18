# Social Service

Microservice for social features and sharing in the Netflix platform.

## Features
- Social features and sharing

## Endpoints
- `GET /` - Health check
- `GET /health` - Detailed health status

## Environment Variables
- `KAFKA_BOOTSTRAP_SERVERS` - Kafka broker address (default: localhost:9092)

## Running
```bash
pip install -r requirements.txt
python app.py
```

Service runs on port 9033
