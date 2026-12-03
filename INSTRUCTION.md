# Deployment Instructions

## Prerequisites

- [kind](https://kind.sigs.k8s.io/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- Docker running

## Deploy to Kubernetes

1. Create the cluster:
```bash
kind create cluster --config cluster.yml
```

2. Install metrics-server (required for HPA to collect CPU and memory metrics):
```bash
kubectl apply -f .infrastructure/metricsServer.yml
```

Wait until metrics-server is ready:
```bash
kubectl wait --for=condition=ready pod -l k8s-app=metrics-server -n kube-system --timeout=90s
```

Verify that resource metrics are available before applying HPA:
```bash
kubectl top nodes
```

3. Apply manifests in order:
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
kubectl apply -f .infrastructure/hpa.yml
```

3. Verify pods are running:
```bash
kubectl get pods -n mateapp
kubectl get deployments -n mateapp
kubectl get hpa -n mateapp
```

## Access the App

Use port-forward to access the app locally:
```bash
kubectl port-forward -n mateapp service/todoapp 8080:80
```

Then open: http://localhost:8080

## Resource Requests and Limits

```
requests: cpu=100m, memory=64Mi
limits:   cpu=250m, memory=128Mi
```

The app is a lightweight Django app in idle state. `100m` CPU and `64Mi` memory are enough for normal operation. Limits are set to 2.5x requests to allow for traffic spikes without starving other pods.

## HPA Configuration

```
minReplicas: 2
maxReplicas: 5
CPU threshold:    70%
Memory threshold: 70%
```

Minimum 2 replicas ensures high availability — if one pod crashes, the app stays up. Maximum 5 is enough headroom for load spikes without over-provisioning. 70% threshold gives Kubernetes time to spin up new pods before resources are exhausted.

## RollingUpdate Strategy

```
maxUnavailable: 1
maxSurge: 1
```

`maxUnavailable: 1` means at most 1 pod can be down during a rollout — with 2 replicas the app stays available. `maxSurge: 1` allows 1 extra pod to be created during the update, so new pods start before old ones are terminated, minimizing downtime.
