# Deployment instructions

## Deploy

Apply the Kubernetes resources:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/hpa.yml
kubectl apply -f .infrastructure/nodeport.yml
```

Verify the deployment:

```bash
kubectl get deployment,pods,hpa,service -n mateapp
```

## Configuration

- **Resources:** Each pod requests `100m` CPU and `128Mi` memory. The limits are `500m` CPU and `256Mi` memory. Requests reserve predictable capacity; limits prevent a pod from consuming all node resources.
- **HPA:** The HPA keeps 2–5 replicas and scales when average CPU or memory utilization exceeds 70%. Two replicas preserve availability, while five replicas cap scale-out.
- **RollingUpdate:** The deployment starts with 2 replicas, allows one extra pod during updates, and sets `maxUnavailable` to `0`. This keeps the application available and adds only limited rollout capacity.

## Access

The app is exposed through a NodePort service on port `30080`:

```bash
minikube service todoapp -n mateapp
```

For a cluster with an external node IP, open `http://<node-ip>:30080`. For Minikube, run `minikube ip` and open `http://<minikube-ip>:30080`.
