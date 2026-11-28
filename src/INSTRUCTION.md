# Deployment
Run the following commands from the directory containing the manifests:
```
kubectl create namespace mateapp
kubectl apply -f deployment.yml
kubectl apply -f hpa.yml
```
HPA requires a working Metrics Server.

# Resources
Requests: 100m CPU and 128Mi memory.
Limits: 500m CPU and 256Mi memory.
These are initial values for a lightweight Django application with limited resource consumption.

# HPA
Minimum 2 and maximum 5 pods maintain availability and limit resource usage. The target is 70% of CPU and memory requests to allow scaling before resources become overloaded.

# Strategy
RollingUpdate with maxSurge: 1 and maxUnavailable: 0 allows gradual updates while maintaining availability.

# Access
```
kubectl port-forward deployment/kube2py 8000:8000 -n mateapp
```
Open http://localhost:8000.