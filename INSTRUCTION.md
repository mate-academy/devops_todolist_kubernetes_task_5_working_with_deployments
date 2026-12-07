# Deploy the ToDo app to Kubernetes

## Prerequisites

- A Kubernetes cluster supporting `autoscaling/v2` (Kubernetes 1.23 or newer),
  with `kubectl` configured to use it.
- Metrics Server installed and working. On Minikube, enable it with
  `minikube addons enable metrics-server`. For other clusters, use your
  provider's Metrics Server installation instructions.
- Nodes able to pull `ikulyk404/todoapp:3.0.0` and enough capacity for the
  requested resources, including an extra pod during rolling updates.

Check the context and resource metrics before deploying:

```sh
kubectl config current-context
kubectl top nodes
```

## Deploy

Run these commands from the repository root:

```sh
kubectl create namespace mateapp --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f deployment.yml
kubectl apply -f hpa.yml
kubectl rollout status deployment/todoapp -n mateapp --timeout=180s
kubectl get pods -n mateapp -l app=todoapp
kubectl get hpa -n mateapp
```

The Deployment starts with two pods. The HPA keeps at least two replicas and
can increase that number to five. Metrics may take a few minutes to appear.
The existing `.infrastructure` manifests describe the earlier standalone pod
exercise in the `todoapp` namespace; they are not needed for this deployment.

## Resource requests and limits

Each pod requests **100m CPU** (0.1 CPU core) and **128Mi memory**. These are
starting estimates for this small learning app, reserving modest capacity and
providing the baseline for HPA utilization calculations. Each pod is limited
to **500m CPU** and **256Mi memory**, allowing CPU bursts while bounding resource
use. Exceeding the CPU limit causes throttling; exceeding the memory limit can
cause an OOM kill and container restart.

Two pods reserve 200m CPU and 256Mi memory in total. At five replicas, the
requests total 500m CPU and 640Mi memory. A rolling update can require one
additional pod, so allow capacity for six pods (600m CPU and 768Mi memory in
requests), plus the cluster's other workloads. Terminating pods may briefly
consume additional resources.

Use `kubectl top pods -n mateapp` under idle and representative load to tune
these estimates. The memory request and HPA target must be above the observed
idle working set if two idle replicas are to remain sufficient.

## Autoscaling choices

The HPA targets **70% CPU utilization** and **80% memory utilization** relative
to requests, not limits. With these requests, that is an average of 70m CPU
and about 102Mi memory per pod. These thresholds leave headroom before the
limits are reached. Kubernetes calculates a replica recommendation for each
metric and uses the larger recommendation: either CPU or memory can trigger
scaling up; both do not need to exceed their targets together.

The minimum of **2** retains redundancy, and the maximum of **5** bounds this
exercise's resource consumption. Scale-up has no stabilization delay and adds
at most one pod per 60 seconds to grow gradually. Scale-down uses a **300-second
stabilization window** and removes at most one pod per 60 seconds to avoid
frequent replica changes after short load spikes. Missing metrics can prevent
scale-down; inspect `kubectl describe hpa todoapp -n mateapp` when targets show
`<unknown>` or scaling does not occur as expected.

After initial deployment, let the HPA manage the replica count. Reapplying
`deployment.yml` resets replicas to two temporarily because it declares
`spec.replicas`; for image updates, use `kubectl set image` instead.

## Rolling update choices

`RollingUpdate` uses **maxSurge: 1** and **maxUnavailable: 0**. Kubernetes can
start one extra pod and waits for a replacement to become ready before removing
an old pod. With two desired replicas, an update can run three pods while
keeping at least two available, provided the existing pods remain healthy.
These absolute values also apply when the HPA increases the desired replicas.
The cluster must have spare capacity for the extra pod, or the rollout waits.

The pod template retains the existing image, port 8080, unbuffered Python
logging, and health probe timings. Probe paths use the absolute HTTP paths
`/api/health` and `/api/ready`. Readiness controls when a pod can receive
traffic; liveness restarts a container if its health endpoint keeps failing.

For a future update, replace the image tag with a published version, then run:

```sh
kubectl set image deployment/todoapp todoapp=ikulyk404/todoapp:NEW_TAG -n mateapp
kubectl rollout status deployment/todoapp -n mateapp --timeout=180s
```

## Access the app

Forward a local port to a ready pod selected by the Deployment:

```sh
kubectl port-forward -n mateapp deployment/todoapp 8080:8080
```

Keep the command running and open <http://localhost:8080> or the API at
<http://localhost:8080/api/>. Stop forwarding with Ctrl+C. Restart the command
if its selected pod is replaced. This local access method needs no Service
and does not distribute requests across replicas.

This exercise reuses the supplied app image. The source application uses
SQLite stored inside each container, so replicas do not share application
data, and replacement pods lose local changes. A production deployment would
need a shared external database and suitable application server configuration.

## Remove the deployment

```sh
kubectl delete -f hpa.yml -f deployment.yml
```

This leaves the namespace in place for any other workloads.
