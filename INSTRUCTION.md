# Deploying the ToDo app to Kubernetes

## 1. Deploy

Install metrics-server. The HPA needs it to read CPU and memory usage:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

On a local cluster (Docker Desktop, kind) also run:

```bash
kubectl patch deployment metrics-server -n kube-system --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

Apply the manifests. The namespace goes first because the other resources live in it:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
kubectl apply -f .infrastructure/hpa.yml
```

Check the result:

```bash
kubectl get pods,svc,hpa -n mateapp
```

## 2. Resource requests and limits

| | CPU | Memory |
|---|---|---|
| requests | 250m | 128Mi |
| limits | 500m | 256Mi |

- An idle pod uses about 62Mi of memory and 9m of CPU (`kubectl top pods -n mateapp`).
- With a 64Mi memory request, idle usage was 97%, above the 70% target, so the HPA scaled to 5 pods without any load.
- With 160Mi, idle usage is about 39%. This is low enough for the HPA to scale back to 2 pods after a load spike: 3 × 39 / 70 = 1.7, rounded up to 2.
- Limits are higher than requests. This leaves room for load spikes and stops one pod from using all the resources of the node.

## 3. HPA configuration

- `minReplicas: 2`: the app stays available if one pod fails.
- `maxReplicas: 5`: limits how many resources the app can take.
- CPU and memory target 70%: leaves a reserve while new pods are starting.
- The HPA calculates the number of pods for each metric and uses the larger one.

## 4. Update strategy

`RollingUpdate` with `maxUnavailable: 1` and `maxSurge: 0`.

- Pods are replaced one by one, so with 2 replicas at least 1 pod keeps serving requests.
- No extra pod is created, so the update needs no additional resources.
- Trade-off: capacity is lower during the update.

## 5. Access the app

Open http://localhost:30080 (NodePort service, Docker Desktop).

If the port is not reachable, use port forwarding and open http://localhost:8080:

```bash
kubectl port-forward service/todoapp 8080:80 -n mateapp
```