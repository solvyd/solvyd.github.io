# Solvyd Kubernetes Quick Reference

## 🚀 Setup

```bash
# Complete setup (infrastructure + app)
make dev

# Development with hot-reload
make dev-skaffold
```

## 🌐 Access Services

| Service | URL | Credentials |
|---------|-----|-------------|
| **Web UI** | http://localhost:30000 | - |
| **API Server** | http://localhost:30080 | - |
| **Grafana** | `kubectl port-forward -n solvyd svc/grafana 3001:3000`<br/>http://localhost:3001 | admin/admin |
| **MinIO** | `kubectl port-forward -n solvyd svc/minio 9001:9001`<br/>http://localhost:9001 | solvyd/solvyd123 |
| **Prometheus** | `kubectl port-forward -n solvyd svc/prometheus 9090:9090`<br/>http://localhost:9090 | - |

## 📋 Common Commands

### View Resources
```bash
kubectl get all -n solvyd                # All resources
kubectl get pods -n solvyd               # Pods only
kubectl get svc -n solvyd                # Services
kubectl get pvc -n solvyd                # Storage
```

### Logs
```bash
make logs                                # API server logs
make logs-worker                         # Worker logs
kubectl logs -f deployment/postgres -n solvyd  # Database logs
```

### Debugging
```bash
kubectl describe pod <pod-name> -n solvyd     # Pod details
kubectl exec -it deployment/api-server -n solvyd -- sh  # Shell access
kubectl exec -it deployment/postgres -n solvyd -- psql -U solvyd -d solvyd  # Database access
```

### Scaling
```bash
kubectl scale deployment/worker-agent --replicas=5 -n solvyd  # Scale workers
kubectl scale deployment/api-server --replicas=3 -n solvyd    # Scale API servers
```

### Rebuild & Redeploy
```bash
# Rebuild image
docker build -t solvyd/api-server:latest ./api-server

# Load to cluster
minikube image load solvyd/api-server:latest    # For minikube
kind load docker-image solvyd/api-server:latest --name solvyd  # For kind

# Restart deployment
kubectl rollout restart deployment/api-server -n solvyd
kubectl rollout status deployment/api-server -n solvyd
```

## 🗑️ Cleanup

```bash
make clean                               # Delete all resources
kubectl delete namespace solvyd          # Manual cleanup
```

## 🔧 Cluster Management

### Minikube
```bash
minikube start --cpus=4 --memory=8192    # Start cluster
minikube stop                            # Stop cluster
minikube delete                          # Delete cluster
minikube dashboard                       # Open dashboard
minikube service list                    # List services
```

### kind
```bash
kind create cluster --name solvyd        # Create cluster
kind delete cluster --name solvyd        # Delete cluster
kind get clusters                        # List clusters
```

### Docker Desktop
- Enable Kubernetes in Docker Desktop settings
- Reset cluster: Settings → Kubernetes → Reset Kubernetes Cluster

## 📊 Database Operations

```bash
# Connect to database
kubectl exec -it deployment/postgres -n solvyd -- psql -U solvyd -d solvyd

# Run migration
kubectl exec -i deployment/postgres -n solvyd -- psql -U solvyd -d solvyd < database/schema.sql

# Backup
kubectl exec deployment/postgres -n solvyd -- pg_dump -U solvyd solvyd > backup.sql

# Restore
kubectl exec -i deployment/postgres -n solvyd -- psql -U solvyd -d solvyd < backup.sql
```

## 🐛 Troubleshooting

### Pods not starting?
```bash
kubectl get pods -n solvyd                   # Check status
kubectl describe pod <pod-name> -n solvyd    # Check events
kubectl logs <pod-name> -n solvyd            # Check logs
```

### ImagePullBackOff?
```bash
# Load image to cluster
minikube image load solvyd/api-server:latest
# OR
kind load docker-image solvyd/api-server:latest --name solvyd
```

### Can't access services?
```bash
kubectl get svc -n solvyd                    # Check services
kubectl get endpoints -n solvyd              # Check endpoints
```

### Database connection issues?
```bash
kubectl logs deployment/postgres -n solvyd   # Check database logs
kubectl exec -it deployment/api-server -n solvyd -- nc -zv postgres 5432  # Test connectivity
```

## 📚 Full Documentation

For detailed setup and configuration, see:
- [Kubernetes Setup Guide](kubernetes-setup.md)
- [Complete Documentation](https://solvyd.github.io)
