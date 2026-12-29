# Kubernetes Labs

A collection of Kubernetes example files for learning and practice.

## Requirements

- A running Kubernetes cluster (for example, Minikube, Kind or Docker Desktop)
- `kubectl` installed and connected to the cluster

## Project Structure

All examples are in the `examples` folder.

| Folder or File | What it covers |
| --- | --- |
| `nginx-pod.yaml`, `mysql-pod.yaml`, `app-pod.yaml` | Basic pods |
| `app-secret.yaml` | Secrets |
| `ghost-replicaset.yaml` | ReplicaSets |
| `httpd-deployment.yaml` | Deployments |
| `namespaces.yaml`, `namespaces/` | Namespaces |
| `multi-containers/` | Init containers |
| `persistent-volumes/` | Persistent volumes and claims |
| `probes/` | Readiness probes |
| `autoscaling/` | Horizontal pod autoscaling |
| `resource-management/` | Resource requests and limits for a pod |
| `qos/` | Quality of Service classes (Guaranteed, Burstable and BestEffort) |
| `limit-range/` | LimitRanges (default, minimum and maximum resources for containers, pods and PVCs in a namespace) |
| `resource-quota/` | ResourceQuotas (caps on pods, CPU and memory for high-priority pods, and namespace-wide caps on services and PVCs) |
| `priority-class/` | PriorityClasses (high and low priority pods, and preemption) |
| `roles/` | Roles and access control |
| `job/` | Jobs and CronJobs |
| `statefulsets/` | StatefulSets and headless services |
| `scheduling-policies/` | Node selectors, node affinity and pod anti-affinity |
| `network-policies/` | Network policies (allowing ingress between namespaces) |
| `cluster-level-rbac/` | ClusterRoles and binding them to a service account |
| `observability/` | Monitoring, logging and tracing a Deployment (see its README for commands) |
| `security-context/` | Security contexts (run as user and group, fsGroup, blocking privilege escalation) |
| `helm-chart/`, `nodejs-helm-chart/` | Helm charts (templating a Pod and Service from values) |
| `kustomize-app/` | Kustomize (a shared base with dev and staging overlays) |
| `pdbs/` | Pod disruption budgets (`minAvailable` and `maxUnavailable`) |
| `crd/` | Custom resource definitions (a `Backup` resource with a validated schema, plus an instance of it) |
| `linkerd/` | Linkerd service mesh (a client, frontend and backend app with proxy injection) |

Network policy examples need a network plugin that enforces them, such as Calico or Cilium. Without one, the policies are accepted but have no effect.

The observability examples need metrics-server for `kubectl top`. On Minikube, run `minikube addons enable metrics-server`.

The Helm chart examples need `helm` installed. Install one with `helm install <release-name> examples/nodejs-helm-chart`, and remove it with `helm uninstall <release-name>`.

The Kustomize example is applied with `-k` instead of `-f`. Each overlay deploys into its own namespace, so create it first: `kubectl create namespace dev`, then `kubectl apply -k examples/kustomize-app/overlays/dev`. To see the generated YAML without applying it, run `kubectl kustomize examples/kustomize-app/overlays/dev`.

To see a pod disruption budget work, apply a Deployment and its PDB, then drain a node with `kubectl drain <node-name> --ignore-daemonsets`. The drain evicts pods only as far as the budget allows. Run `kubectl uncordon <node-name>` afterwards.

The `limit-range` and `resource-quota` examples target the `production` namespace, so create it first with `kubectl create namespace production`.

For the CRD example, apply the definition before the resource: `kubectl apply -f examples/crd/backup-resource.yaml`, then `kubectl apply -f examples/crd/backup.yaml`. List backups with `kubectl get backups` (or `kubectl get bk`).

The Linkerd example needs the Linkerd control plane installed (`linkerd install --crds | kubectl apply -f -`, then `linkerd install | kubectl apply -f -`). The `linkerd-test` namespace is annotated for proxy injection, so its pods start with a Linkerd sidecar. Check them with `linkerd check --proxy -n linkerd-test`.

## Usage

Apply an example:

```bash
kubectl apply -f examples/nginx-pod.yaml
```

Check that it is running:

```bash
kubectl get pods
```

Remove it when done:

```bash
kubectl delete -f examples/nginx-pod.yaml
```
