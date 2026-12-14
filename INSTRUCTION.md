# Deploy the ToDo app to Kubernetes

## Prerequisites

Run the commands from the repository root in PowerShell. Use a running Docker Desktop
Kubernetes cluster with the `docker-desktop` context, a compatible `kubectl` client, and
permission to create workloads in `mateapp`. The cluster needs access to Docker Hub to
pull the public `ikulyk404/todoapp:3.0.0` image. The tested image platform is `linux/amd64`.
A working `metrics.k8s.io` API is required for resource-based autoscaling. Metrics Server
normally supplies that API.

## Image and namespace

The Deployment uses the image from the original Pod manifest. It runs Django on port
`8080`, serves `/api/health` and `/api/ready`, and retains `PYTHONUNBUFFERED=1` for timely
logs. The readiness endpoint returns HTTP 500 during the first 30 seconds of its startup
window. The earlier `dmytrotverdun/todoapp:3.0.0` image has a different runtime contract
with port `8000` and `/api/liveness/` and `/api/readiness/`.

The task uses `mateapp`. The existing namespace, Pod, and Service manifests belong to
`todoapp`. Apply only the two new workload manifests for this assignment.

## Deploy with PowerShell

Confirm the context and inspect the namespace. Create `mateapp` if the API reports
`NotFound` for that namespace.

```powershell
kubectl config current-context
$context = 'docker-desktop'
kubectl --context $context get namespace mateapp
```

If needed, run `kubectl --context $context create namespace mateapp` and then inspect
the workloads and Service selectors.

```powershell
kubectl --context $context -n mateapp get deployment,replicaset,pod,service,hpa --show-labels
kubectl --context $context -n mateapp get service -o 'custom-columns=NAME:.metadata.name,SELECTOR:.spec.selector'
```

Before creating the resources, check that the `todoapp` Deployment and HPA names are
free and that existing workload or Service selectors will not select `app=todoapp` Pods.
Resolve any overlap before proceeding.

```powershell
$deploymentFile = '.infrastructure/deployment.yml'
$hpaFile = '.infrastructure/hpa.yml'
kubectl --context $context -n mateapp create --dry-run=client --validate=strict -f $deploymentFile -f $hpaFile
kubectl --context $context -n mateapp create --dry-run=server --validate=strict -f $deploymentFile -f $hpaFile
kubectl --context $context -n mateapp create -f $deploymentFile -f $hpaFile
kubectl --context $context -n mateapp rollout status deployment/todoapp --timeout=180s
```

Run `create` once for the initial deployment. The Deployment starts with two replicas.
After the HPA takes ownership of scaling, reapplying `spec.replicas: 2` can temporarily
reset the live count. For later rollout exercises, update the image with `kubectl set image`
to leave the active replica count under HPA control.

## Verify the workload

```powershell
kubectl --context $context -n mateapp get deployment todoapp
kubectl --context $context -n mateapp get replicaset,pod -l app=todoapp
kubectl --context $context -n mateapp get replicaset,pod -l app=todoapp -o 'custom-columns=NAME:.metadata.name,OWNER-KIND:.metadata.ownerReferences[0].kind,OWNER-NAME:.metadata.ownerReferences[0].name'
kubectl --context $context -n mateapp describe deployment todoapp
kubectl --context $context -n mateapp get hpa todoapp
kubectl --context $context -n mateapp describe hpa todoapp
kubectl --context $context -n mateapp top pod -l app=todoapp
```

At idle, expect two ready Pods. The Deployment owns the ReplicaSet, the ReplicaSet owns
the Pods, and the HPA targets the Deployment. Check the HPA's `Metrics` and `Conditions`
for both current utilization values and the reason for any scaling decision.

## Access the app

In one PowerShell terminal, forward a local port to a Pod selected by the Deployment.

```powershell
kubectl --context docker-desktop -n mateapp port-forward deployment/todoapp 18080:8080
```

Open http://localhost:18080/ or use another terminal to check the endpoints.

```powershell
Invoke-WebRequest -UseBasicParsing http://localhost:18080/ | Select-Object StatusCode
Invoke-RestMethod http://localhost:18080/api/health
Invoke-RestMethod http://localhost:18080/api/ready
```

Each replica has its own SQLite file in its container filesystem. Use this setup for
the deployment exercise. Writes are local to the selected replica and are lost when
that replica is replaced.

## Resource settings and autoscaling

| Resource | Request per Pod | Limit per Pod | HPA target | Usage corresponding to the target |
| --- | ---: | ---: | ---: | ---: |
| CPU | `100m` | `500m` | `70%` | `70m` average per Pod |
| Memory | `128Mi` | `256Mi` | `80%` | about `102Mi` average per Pod |

Requests determine how much capacity the scheduler accounts for and are the denominator
for HPA utilization. The CPU request leaves headroom for idle probes. The CPU limit
allows short bursts and can throttle sustained work. The memory request leaves headroom
for Django and its autoreloader. The memory limit bounds per-Pod consumption, and a
container exceeding it can be OOM-killed. Increasing requests reserves more node capacity.

The HPA keeps at least two replicas and caps the desired count at five for the lab. CPU
at 70% gives the controller room to scale before the CPU limit. Memory at 80% of the
request puts the target above the idle footprint. An idle kubelet snapshot on Docker
Desktop showed about `15–17m` CPU and `64Mi` of memory working set per Pod. The HPA
computes a recommendation for each metric and chooses the larger replica count, subject
to its scaling rules.
Memory retained by each replica can keep the replica count elevated. Recheck both
thresholds with `kubectl top pod` when changing the image or workload.

## Rolling updates

`maxUnavailable: 0` keeps the old ready replicas serving until replacements are ready.
`maxSurge: 1` permits one extra replica above the desired count during the rollout.
At the idle count, plan for three scheduled Pods while the rollout progresses. If the
node lacks room for the extra Pod or the new readiness probe fails, the rollout stalls
while the available old replicas continue serving.

## Troubleshooting

- For `ImagePullBackOff`, check the Pod events, Docker Hub access, and node architecture.
- For an unready or restarting Pod, run `kubectl --context docker-desktop -n mateapp describe pod <pod-name>`
  and `kubectl --context docker-desktop -n mateapp logs <pod-name>`. Check the startup
  window and confirm the Pod is using port `8080` with the documented probe paths.
- For `<unknown>` HPA metrics, run `kubectl --context docker-desktop get apiservice v1beta1.metrics.k8s.io`.
  If the APIService exists, confirm it is `Available` and give newly started Pods time to
  report samples. If it is missing or unavailable, ask the cluster administrator to
  provide a working resource metrics API. The `kubectl top` and `describe hpa` commands
  help distinguish missing samples from missing requests or an unavailable metrics API.
  A successful server dry run validates the HPA object. Observing replica changes under
  load with working metrics verifies autoscaling.

## Validation on Docker Desktop

Both manifests passed strict client and server dry runs, and the Deployment rolled out
with two ready Pods. Port forwarding returned HTTP 200 for `/`, `/api/health`, and
`/api/ready`. The HPA resolved its Deployment target (`AbleToScale=True`). The resource
metrics API was unavailable, so both metrics showed `<unknown>` and `ScalingActive`
was `False` with `FailedGetResourceMetric`. Autoscaling under load remains unverified.
