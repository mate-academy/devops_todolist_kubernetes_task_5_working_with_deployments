# Deploying the ToDo app to Kubernetes

## Prerequisites
- A running cluster (e.g. `minikube start`) and `kubectl` configured.
- The Docker image `ikulyk404/todoapp:3.0.0` is available (it is referenced in `deployment.yml`).
- metrics-server is installed (required by HPA). For minikube: `minikube addons enable metrics-server`.

## Deploy
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/hpa.yml
kubectl apply -f .infrastructure/nodeport.yml
```

Check the result:
```bash
kubectl get deployment,pods,hpa,svc -n mateapp
```
In the idle state there must be 2 running pods.

## Accessing the app
Option 1: port-forward to the deployment:
```bash
kubectl port-forward -n mateapp deployment/todoapp 8000:8080
```
Then open http://localhost:8000/ (API: http://localhost:8000/api/).

Option 2: via the NodePort Service (minikube):
```bash
minikube service todoapp -n mateapp
```
Or open http://<minikube ip>:30080 (get the IP with `minikube ip`).

## Resource requests and limits
| | CPU | Memory |
|---|---|---|
| requests | 100m | 128Mi |
| limits | 250m | 256Mi |

- The Django app in idle state is lightweight, so 100m CPU / 128Mi RAM is enough to schedule and run it normally; small requests let 2 replicas fit on a small cluster.
- Limits are 2-2.5x the requests: enough headroom for traffic bursts, but one pod cannot starve its neighbours. Memory limit is a hard cap (OOMKill), so it is set with a safety margin over the typical usage.
- HPA utilization is calculated relative to requests, so they are also the baseline for autoscaling.

## HPA configuration
- `minReplicas: 2` - high availability: if one pod dies or is being updated, the other still serves traffic.
- `maxReplicas: 5` - caps resource consumption and cost while still allowing 2.5x scale-out.
- CPU target 70% - leaves a buffer so new pods have time to start before existing ones saturate.
- Memory target 80% - memory is not released as quickly as CPU, so a higher threshold avoids needless scaling; the pod still has room before hitting the limit.
- Scaling is triggered when either metric exceeds its target.

## Deployment strategy
`RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`:
- With 2 replicas, `maxUnavailable: 0` guarantees that both old pods keep serving until a new pod becomes Ready, so there is zero downtime.
- `maxSurge: 1` allows one extra pod (3 total) during the update: the minimum needed to roll forward without lowering capacity, and cheap in resources.
