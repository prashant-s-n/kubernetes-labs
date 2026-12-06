# Observability

Commands for monitoring, logging and tracing the `backend-api` Deployment in [backend-api-pod.yaml](backend-api-pod.yaml).

## Setup

Install metrics-server (needed for `kubectl top`):

```bash
minikube addons enable metrics-server && kubectl -n kube-system rollout status deploy/metrics-server --timeout=120s
```

Deploy the app:

```bash
kubectl apply -f backend-api-pod.yaml
kubectl rollout status deploy/backend-api
kubectl get pods -l app=backend-api -o wide
```

Generate some traffic so there is something to observe (run the port-forward in a separate terminal):

```bash
kubectl port-forward deploy/backend-api 8080:80
for i in $(seq 1 50); do curl -s localhost:8080 > /dev/null; done
```

## Monitoring

Resource usage (needs metrics-server):

```bash
kubectl top nodes
kubectl top pods
kubectl top pods -l app=backend-api
kubectl top pods -l app=backend-api --containers     # per container
kubectl top pods -A --sort-by=memory                 # all namespaces, highest memory first
```

> A pod created in the last minute may return `podmetrics ... not found` or `metrics not available yet`. metrics-server has not scraped it yet; wait about a minute and retry.

Watch usage live:

```bash
watch -n 5 kubectl top pods -l app=backend-api
```

Compare usage with the configured requests and limits:

```bash
kubectl get pods -l app=backend-api \
  -o custom-columns='NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,CPU_LIM:.spec.containers[*].resources.limits.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory,MEM_LIM:.spec.containers[*].resources.limits.memory'
kubectl describe node minikube | grep -A 10 "Allocated resources"
```

Health and status:

```bash
kubectl get deploy backend-api
kubectl get pods -l app=backend-api -w                # watch status changes
kubectl describe deploy backend-api
kubectl describe pod -l app=backend-api
kubectl get pods -l app=backend-api \
  -o custom-columns='NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,LAST_STATE:.status.containerStatuses[0].lastState.terminated.reason'
```

Query the Metrics API directly:

```bash
kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/default/pods | jq
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes | jq
```

Minikube dashboard (shows CPU/memory graphs once metrics-server is on):

```bash
minikube dashboard
```

## Logging

Container logs:

```bash
kubectl logs deploy/backend-api                       # one pod of the Deployment
kubectl logs -l app=backend-api --prefix              # all replicas, each line tagged with its pod
kubectl logs -l app=backend-api -f --prefix           # follow
kubectl logs <pod-name> --tail=50
kubectl logs <pod-name> --since=10m
kubectl logs <pod-name> --timestamps
kubectl logs <pod-name> -c httpd                      # a specific container
kubectl logs <pod-name> --previous                    # the container's previous run, after a crash or restart
```

Filter logs:

```bash
kubectl logs -l app=backend-api --prefix | grep " 404 "
kubectl logs -l app=backend-api --prefix | grep -i error
```

Cluster events (scheduling, image pulls, OOM kills, probe failures):

```bash
kubectl get events --sort-by=.lastTimestamp
kubectl get events --field-selector involvedObject.kind=Pod -w
kubectl get events --field-selector type=Warning
kubectl events --for deploy/backend-api
```

Control plane and node logs:

```bash
kubectl logs -n kube-system deploy/metrics-server
kubectl logs -n kube-system -l component=kube-apiserver
minikube logs --length=100
minikube ssh -- sudo journalctl -u kubelet --no-pager -n 100
```

## Tracing

Kubernetes has no built-in distributed tracing. Tracing requests across services needs an app that emits traces (for example with OpenTelemetry) and a backend such as Jaeger. The stock `httpd:alpine` image does not emit traces. The commands below trace what happens to a request or a pod at the cluster level.

Trace `kubectl` calls to the API server:

```bash
kubectl get pods -v=6        # request URLs and response codes
kubectl get pods -v=8        # adds request and response bodies
```

Trace a request through the Service network path:

```bash
kubectl expose deploy backend-api --port=80
kubectl get endpoints backend-api                     # which pod IPs back the Service
kubectl run curl --rm -it --image=curlimages/curl --restart=Never -- curl -sv http://backend-api.default.svc.cluster.local
kubectl logs -l app=backend-api --prefix --since=1m   # see which replica served it
```

Debug inside a running pod with an ephemeral container:

```bash
kubectl debug -it <pod-name> --image=busybox --target=httpd
# inside the debug shell:
ps aux
wget -qO- localhost:80
```

Trace a pod's lifecycle (scheduled, pulled, started, killed):

```bash
kubectl describe pod <pod-name> | sed -n '/Events:/,$p'
kubectl get pod <pod-name> -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.lastTransitionTime}{"\n"}{end}'
```

## Cleanup

```bash
kubectl delete svc backend-api --ignore-not-found
kubectl delete -f backend-api-pod.yaml
minikube addons disable metrics-server
```
