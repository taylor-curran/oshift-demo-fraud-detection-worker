# Fraud Detection Worker

## Artifact Design Thinking

**Platform**: Kubernetes/Helm | **Complexity**: Medium-High

ML-powered background worker for real-time fraud detection demonstrating modern data science workloads:

- **Python ML stack** - Containerized with Paketo buildpacks for data science workloads
- **Message queue processing** - RabbitMQ for async transaction analysis
- **ML model management** - versioned artifacts and feature stores
- **Kubernetes native** - Full K8s manifests and Helm chart for cloud-native deployment
- **Multi-database pattern** - Postgres analytics + Redis model cache
- **Windsurf compliant** - Follows enterprise security and operational standards

### Key Features
- ML model deployment and versioning
- Queue-based event processing and model caching
- Fraud analytics with compliance requirements
- Kubernetes-native deployment with Helm packaging
- Enterprise security context and resource management

## Quick Start

### Prerequisites
- Python 3.11+, pip
- Docker (for containerization)
- Kubernetes cluster
- Helm 3.x

### Local Development
```bash
# Setup environment
python3 -m venv venv && source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest test_fraud_worker.py

# Run worker (requires RabbitMQ, PostgreSQL, Redis)
python src/fraud_worker.py
```

## Kubernetes Deployment

### Using kubectl (Raw Manifests)
```bash
# Apply all Kubernetes manifests
kubectl apply -f k8s/

# Check deployment status
kubectl get pods -l app.kubernetes.io/name=fraud-detection-worker

# View logs
kubectl logs -f deployment/pe-eng-fraud-detection-worker-dev
```

### Using Helm Chart
```bash
# Install the Helm chart
helm install fraud-worker ./helm/fraud-detection-worker

# Upgrade the deployment
helm upgrade fraud-worker ./helm/fraud-detection-worker

# Uninstall
helm uninstall fraud-worker
```

### Configuration

The application supports the following service dependencies that need to be configured:

#### Required Services
- **PostgreSQL** (`fraud-postgres`): Analytics database for fraud detection data
- **RabbitMQ** (`fraud-rabbitmq`): Message queue for transaction processing
- **Redis** (`model-cache-redis`): Cache for ML model artifacts and results

#### Environment Variables
Key configuration options available in `values.yaml`:

```yaml
env:
  modelPath: "/models/fraud-detection-v2.1.3.pkl"
  modelThreshold: "0.75"
  batchSize: "100"
  logLevel: "INFO"
  # ... see values.yaml for complete list
```

#### Resource Requirements
The ML worker requires significant memory for model loading:
- **Requests**: 2GB memory, 500m CPU
- **Limits**: 3GB memory, 2000m CPU

### Monitoring
- **Metrics**: Prometheus metrics exposed on port 9090
- **Health Checks**: Liveness and readiness probes on `/health` endpoint
- **Logging**: Structured logging with configurable levels

### Security
Follows Windsurf compliance standards:
- **Pod Security**: runAsNonRoot, seccomp RuntimeDefault profile
- **Container Security**: readOnlyRootFilesystem, dropped capabilities
- **Image Security**: Uses internal registry with pinned tags
- **Resource Limits**: Enforced CPU and memory limits

⚠️ **IMPORTANT:** This demo contains only skeletal business logic; it exists solely to demonstrate infrastructure-migration artifacts.
**Don't assume external services work or need to work right now** - S3, Redis, PostgreSQL in config ≠ real connections      