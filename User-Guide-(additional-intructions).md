Here you will find additional information that can help you to use the individual components in the project:

#### 1. Data Pipeline Operations

```bash
# Update data version manually
dvc repro data_update

# Run complete pipeline
dvc repro

# Check pipeline status
dvc status
```

The data pipeline includes:
- Daily automated updates at midnight
- Data quality validation
- Feature engineering
- Version tracking

#### 2. Model Training Workflow

```bash
# Train new model
python src/pipeline_steps/stage06_model_train.py

# Evaluate model
python src/pipeline_steps/stage07_model_evaluate.py
```

Training process includes:
- Automated feature selection
- Hyperparameter optimization
- Model validation
- Performance metrics tracking

#### 3. API Interaction Guide

The FastAPI application provides several endpoints:

```python
# Health check
GET /status

# Get movie recommendations
POST /users/recommendations
{
    "no_genres_listed": 0,
    "action": 0,
    "adventure": 0,
    "animation": 5,
    "children": 3,
    "comedy": 2,
    ...
}

# Get model metrics
GET /metrics
```

#### 4. Monitoring Setup

1. **Prometheus Configuration**
```yaml
# monitoring/prometheus/prometheus.yml
scrape_configs:
  - job_name: 'fastapi'
    static_configs:
      - targets: ['fastapi:8000']
```

2. **Grafana Dashboard Access**
- URL: http://localhost:3000
- Default credentials:
  - Username: admin
  - Password: admin