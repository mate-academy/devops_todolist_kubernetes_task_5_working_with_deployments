
# Kubernetes Deployment Instructions

## 1. Deployment

Make sure the `mateapp` namespace exists:

```bash
kubectl create namespace mateapp
```

Deploy the application and HPA:

```bash
kubectl apply -f deployment.yml
kubectl apply -f hpa.yml
```

Check the resources:

```bash
kubectl get pods -n mateapp
kubectl get deployment -n mateapp
kubectl get hpa -n mateapp
```

## 2. Resource Requests and Limits

The container resources are configured as follows:

- CPU request: 100m
- Memory request: 128Mi
- CPU limit: 500m
- Memory limit: 512Mi

These values provide sufficient initial resources for a small Django application while limiting resource consumption.

## 3. HPA Configuration

The Horizontal Pod Autoscaler scales the application based on CPU and memory utilization.

- Minimum replicas: 2
- Maximum replicas: 5
- CPU target: 70%
- Memory target: 70%

Two Pods run under normal conditions, while additional Pods are created when resource utilization increases.

## 4. RollingUpdate Strategy

The Deployment uses the RollingUpdate strategy:

- `maxUnavailable: 0` ensures no existing available Pods are intentionally taken down during an update.
- `maxSurge: 1` allows one additional Pod during the update.

This helps maintain application availability during deployments.

## 5. Accessing the Application

To access the application locally, use port forwarding:

```bash
kubectl port-forward deployment/todoapp 8000:8080 -n mateapp
```

Open the application at:

http://localhost:8000
