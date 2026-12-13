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
| `resource-management/` | Resource quotas |
| `roles/` | Roles and access control |
| `job/` | Jobs and CronJobs |
| `statefulsets/` | StatefulSets and headless services |
| `scheduling-policies/` | Node selectors and node affinity |
| `network-policies/` | Network policies (allowing ingress between namespaces) |
| `cluster-level-rbac/` | ClusterRoles and binding them to a service account |
| `observability/` | Monitoring, logging and tracing a Deployment (see its README for commands) |
| `security-context/` | Security contexts (run as user and group, fsGroup, blocking privilege escalation) |
| `helm-chart/`, `nodejs-helm-chart/` | Helm charts (templating a Pod and Service from values) |
| `kustomize-app/` | Kustomize (a shared base with dev and staging overlays) |
| `pdbs/` | Pod disruption budgets (`minAvailable` and `maxUnavailable`) |

Network policy examples need a network plugin that enforces them, such as Calico or Cilium. Without one, the policies are accepted but have no effect.

The observability examples need metrics-server for `kubectl top`. On Minikube, run `minikube addons enable metrics-server`.

The Helm chart examples need `helm` installed. Install one with `helm install <release-name> examples/nodejs-helm-chart`, and remove it with `helm uninstall <release-name>`.

The Kustomize example is applied with `-k` instead of `-f`. Each overlay deploys into its own namespace, so create it first: `kubectl create namespace dev`, then `kubectl apply -k examples/kustomize-app/overlays/dev`. To see the generated YAML without applying it, run `kubectl kustomize examples/kustomize-app/overlays/dev`.

To see a pod disruption budget work, apply a Deployment and its PDB, then drain a node with `kubectl drain <node-name> --ignore-daemonsets`. The drain evicts pods only as far as the budget allows. Run `kubectl uncordon <node-name>` afterwards.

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
