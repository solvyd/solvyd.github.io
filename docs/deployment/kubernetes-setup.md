# Kubernetes Setup Guide for Solvyd

This guide covers setting up Solvyd on local Kubernetes clusters (minikube, kind, Docker Desktop).

## Prerequisites

### Required Tools

1. **kubectl** - Kubernetes CLI
   ```bash
   # macOS
   brew install kubectl
   
   # Linux
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x kubectl
   sudo mv kubectl /usr/local/bin/
   ```

2. **Docker** - Container runtime
   - [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Kubernetes)
   - OR Docker Engine on Linux

3. **Local Kubernetes Cluster** - Choose one:

   **Option A: minikube**
   ```bash
   # macOS
   brew install minikube
   
   # Linux
   curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   sudo install minikube-linux-amd64 /usr/local/bin/minikube
   
   # Start cluster
   minikube start --cpus=4 --memory=8192 --disk-size=50g
   ```

   **Option B: kind**
   ```bash
   # macOS
   brew install kind
   
   # Linux
   curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
   chmod +x ./kind
   sudo mv ./kind /usr/local/bin/kind
   
   # Create cluster
   kind create cluster --name solvyd --config - <<EOF
   kind: Cluster
   apiVersion: kind.x-k8s.io/v1alpha4
   nodes:
   - role: control-plane
     extraPortMappings:
     - containerPort: 30000
       hostPort: 30000
     - containerPort: 30080
       hostPort: 30080
   EOF
   ```

   **Option C: Docker Desktop**
   - Enable Kubernetes in Docker Desktop preferences
   - Ensure 4+ CPUs and 8GB+ memory allocated

### Optional Tools

**Skaffold** - For development with hot-reload
```bash
# macOS
brew install skaffold

# Linux
curl -Lo skaffold https://storage.googleapis.com/skaffold/releases/latest/skaffold-linux-amd64
chmod +x skaffold
sudo mv skaffold /usr/local/bin
```

**k9s** - Terminal UI for Kubernetes
```bash
# macOS
brew install k9s

# Linux
curl -sS https://webinstall.dev/k9s | bash
```

## Quick Start

### 1. Verify Cluster

```bash
# Check cluster is running
kubectl cluster-info

# Check nodes
kubectl get nodes

# Expected output: At least one node in Ready state
```

### 2. Deploy Solvyd

```bash
# Clone repository
git clone https://github.com/solvyd/solvyd.git
cd solvyd

# Run setup script (builds images, deploys everything)
make dev
```

The setup script will:
1. Create `solvyd` namespace
2. Deploy infrastructure (PostgreSQL, Redis, MinIO, Prometheus, Grafana)
3. Build Docker images for API server, worker, and web UI
4. Load images into the cluster
5. Deploy application components
6. Initialize database schema and seed data

### 3. Access Services

**Web UI**: http://localhost:30000
**API Server**: http://localhost:30080

**Port-forward additional services**:
```bash
# Grafana (metrics dashboard)
kubectl port-forward -n solvyd svc/grafana 3001:3000
# Access at http://localhost:3001 (admin/admin)

# MinIO Console (artifact storage)
kubectl port-forward -n solvyd svc/minio 9001:9001
# Access at http://localhost:9001 (solvyd/solvyd123)

# Prometheus
kubectl port-forward -n solvyd svc/prometheus 9090:9090
# Access at http://localhost:9090
```

## Development Workflow

### Option 1: Skaffold (Recommended)

Skaffold watches for file changes and automatically rebuilds/redeploys:

```bash
make dev-skaffold
```

Edit code → Skaffold auto-detects → Rebuilds image → Redeploys → Pod restarts

Press `Ctrl+C` to stop and clean up.

### Option 2: Manual Development

```bash
# Make code changes
# Rebuild specific component
docker build -t solvyd/api-server:latest ./api-server

# Load to cluster
minikube image load solvyd/api-server:latest  # For minikube
# OR
kind load docker-image solvyd/api-server:latest --name solvyd  # For kind

# Restart deployment
kubectl rollout restart deployment/api-server -n solvyd

# Watch rollout
kubectl rollout status deployment/api-server -n solvyd
```

## Managing the Cluster

### View Resources

```bash
# All resources in solvyd namespace
kubectl get all -n solvyd

# Pods with status
kubectl get pods -n solvyd

# Services and endpoints
kubectl get svc -n solvyd

# Persistent volumes
kubectl get pvc -n solvyd
```

### View Logs

```bash
# API server logs
kubectl logs -f deployment/api-server -n solvyd

# Worker agent logs
kubectl logs -f deployment/worker-agent -n solvyd

# All containers in a pod
kubectl logs -f <pod-name> -n solvyd --all-containers

# Previous instance (if crashed)
kubectl logs --previous <pod-name> -n solvyd
```

### Debugging

```bash
# Describe pod (shows events, errors)
kubectl describe pod <pod-name> -n solvyd

# Get shell in running pod
kubectl exec -it deployment/api-server -n solvyd -- sh

# Run commands in pod
kubectl exec -it deployment/postgres -n solvyd -- psql -U solvyd -d solvyd

# Port forward to specific pod
kubectl port-forward <pod-name> 8080:8080 -n solvyd
```

### Scaling

```bash
# Scale worker agents
kubectl scale deployment/worker-agent --replicas=5 -n solvyd

# Scale API servers
kubectl scale deployment/api-server --replicas=3 -n solvyd

# Check autoscaling (if configured)
kubectl get hpa -n solvyd
```

### Database Operations

```bash
# Connect to database
kubectl exec -it deployment/postgres -n solvyd -- psql -U solvyd -d solvyd

# Run schema migration
kubectl exec -i deployment/postgres -n solvyd -- psql -U solvyd -d solvyd < database/schema.sql

# Backup database
kubectl exec deployment/postgres -n solvyd -- pg_dump -U solvyd solvyd > backup.sql

# Restore database
kubectl exec -i deployment/postgres -n solvyd -- psql -U solvyd -d solvyd < backup.sql
```

## Cleanup

```bash
# Delete all Solvyd resources
make clean

# OR manually
kubectl delete namespace solvyd

# Stop local cluster (optional)
minikube stop      # For minikube
kind delete cluster --name solvyd  # For kind
```

## Troubleshooting

### Pods Not Starting

```bash
# Check pod status
kubectl get pods -n solvyd

# Describe pod for events
kubectl describe pod <pod-name> -n solvyd

# Common issues:
# - ImagePullBackOff: Image not loaded to cluster
# - CrashLoopBackOff: Application error, check logs
# - Pending: Resource constraints or PVC issues
```

### Image Not Found

```bash
# For minikube
eval $(minikube docker-env)
docker images  # Check if image exists
minikube image load solvyd/api-server:latest

# For kind
kind load docker-image solvyd/api-server:latest --name solvyd

# For Docker Desktop
# Images built locally are automatically available
```

### Service Not Accessible

```bash
# Check service
kubectl get svc -n solvyd

# Check endpoints
kubectl get endpoints -n solvyd

# For NodePort services
kubectl get svc api-server -n solvyd
# Note the NodePort (30000-32767 range)

# Get node IP
kubectl get nodes -o wide

# Access via http://<NODE_IP>:<NODE_PORT>
```

### Database Connection Issues

```bash
# Check PostgreSQL pod
kubectl get pods -n solvyd | grep postgres

# Check logs
kubectl logs deployment/postgres -n solvyd

# Test connection from API server
kubectl exec -it deployment/api-server -n solvyd -- sh
nc -zv postgres 5432
```

### Persistent Volume Issues

```bash
# Check PVCs
kubectl get pvc -n solvyd

# Check PVs
kubectl get pv

# Delete and recreate if stuck
kubectl delete pvc <pvc-name> -n solvyd
kubectl apply -f k8s/postgres.yaml
```

## Advanced Configuration

### Using Kustomize

```bash
# Deploy with kustomize
kubectl apply -k k8s/

# Preview changes
kubectl diff -k k8s/

# Customize for different environments
# Create overlays: k8s/overlays/dev, k8s/overlays/prod
```

### Using Helm (Future)

```bash
# Install with Helm
helm install solvyd ./charts/solvyd -n solvyd --create-namespace

# Upgrade
helm upgrade solvyd ./charts/solvyd -n solvyd

# Custom values
helm install solvyd ./charts/solvyd -n solvyd -f values-custom.yaml
```

### Resource Limits

Edit deployment files to adjust resource requests/limits:

```yaml
resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "2Gi"
    cpu: "2000m"
```

### Ingress Setup

```bash
# Install nginx ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

# Apply Solvyd ingress
kubectl apply -f k8s/ingress.yaml

# Add to /etc/hosts
echo "127.0.0.1 solvyd.local grafana.solvyd.local minio.solvyd.local" | sudo tee -a /etc/hosts

# Access at http://solvyd.local
```

## Production Considerations

For production deployments:

1. **Use managed Kubernetes** (EKS, GKE, AKS)
2. **Configure persistent storage** with StorageClass
3. **Set up proper secrets management** (Vault, sealed-secrets)
4. **Enable TLS/SSL** for all endpoints
5. **Configure HPA** for auto-scaling
6. **Set up monitoring** and alerting
7. **Use Helm charts** for easier management
8. **Configure backup** strategies for database
9. **Implement network policies** for security
10. **Use dedicated node pools** for workers

## Next Steps

- [API Server Configuration](https://github.com/solvyd/solvyd/tree/main/api-server)
- [Worker Agent Configuration](https://github.com/solvyd/solvyd/tree/main/worker-agent)
- [Plugin Development](../plugins/introduction.md)
- [Complete Documentation](https://solvyd.github.io)
