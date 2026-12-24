# ToDo App Kubernetes Deployment with HPA

## Prerequisites
- Kubernetes cluster with metrics-server installed (required for HPA)
- `kubectl` configured

## Apply Manifests

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/hpa.yml
```

## Verify Deployment and HPA

```bash
kubectl get deployment -n mateapp
kubectl get pods -n mateapp
kubectl get hpa -n mateapp
```

Expected: 2 replicas running in idle state, HPA targets CPU and memory.

## Access the Application

Port-forward the Deployment (or Service) to local port 8080:

```bash
kubectl port-forward -n mateapp deployment/todoapp 8080:8000
```

Then open your browser at:

[http://localhost:8080](http://localhost:8080)

## Resource Requests and Limits Choice

- **CPU request `100m`**: idle Django app uses very little CPU; 100m (0.1 core) is enough to schedule 2 replicas on small nodes.
- **CPU limit `500m`**: allows short bursts during startup or request spikes without starving other workloads.
- **Memory request `128Mi`**: measured idle memory of the Django container is around 80–120Mi, so 128Mi guarantees scheduling.
- **Memory limit `512Mi`**: protects the node from runaway memory usage while leaving headroom for migrations and request handling.

With 2 replicas in idle state, total reserved resources are 200m CPU and 256Mi memory, which fits comfortably on typical local clusters (Kind/minikube).

## HPA Configuration Choice

- **minReplicas: 2** — matches the required idle state of 2 pods and ensures high availability.
- **maxReplicas: 5** — caps scaling to protect cluster resources on small nodes.
- **CPU target 60%** — leaves headroom before CPU saturation; the app scales when average CPU utilization exceeds 60% of requests.
- **Memory target 70%** — memory grows with concurrent requests; scaling at 70% prevents OOM kills before reaching the limit.
- Using both CPU and memory ensures the autoscaler reacts to either compute or memory pressure.

## RollingUpdate Strategy Choice

- **maxUnavailable: 1** — during an update, at most one pod is unavailable, so capacity never drops below one healthy replica.
- **maxSurge: 1** — at most one extra pod is created during the update, keeping resource usage predictable.
- This combination provides zero-downtime updates for a 2-replica deployment while staying within the resource budget.
