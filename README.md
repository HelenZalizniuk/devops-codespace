## Kubernetes Manifests & Prompt Engineering Portfolio

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- | :--- |
| `app.yaml` | Generate a basic Kubernetes Pod manifest running a web application container on port 8080 using the image `nginx:alpine`, with explicit `apiVersion`, `kind`, `metadata.name`, `labels`, and a named container port. Output valid YAML only. | Basic single-container Pod manifest exposing an HTTP port. | [app.yaml](yaml/app.yaml) |
| `app-livenessProbe.yaml` | Create a Kubernetes Pod manifest based on `app.yaml` and add an `httpGet` `livenessProbe` targeting `/healthz` on port 8080 with `initialDelaySeconds: 5`, `periodSeconds: 10`, and `failureThreshold: 3`. | Pod manifest with a liveness probe so kubelet restarts unhealthy containers. | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| `app-readinessProbe.yaml` | Create a Kubernetes Pod manifest with an `httpGet` `readinessProbe` on `/ready` port 8080 (`initialDelaySeconds: 3`, `periodSeconds: 5`) to ensure traffic is routed only when the app is ready to serve requests. | Pod manifest with a readiness probe for safe Service traffic routing. | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| `app-volumeMounts.yaml` | Generate a Kubernetes Pod manifest that mounts a hostPath or emptyDir volume named `app-data` at `/data` inside the container via `volumeMounts`, specifying `readOnly: false`. | Pod manifest demonstrating persistent/ephemeral volume mounting. | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| `app-cronjob.yaml` | Write a Kubernetes `CronJob` manifest (`batch/v1`) scheduled to run every 5 minutes (`*/5 * * * *`) using `busybox`, executing an echo command, with `restartPolicy: OnFailure`. | Scheduled recurring task running inside Kubernetes. | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| `app-job.yaml` | Generate a Kubernetes `Job` manifest (`batch/v1`) that runs a one-off `busybox` task to completion, sets `backoffLimit: 4`, and uses `restartPolicy: Never`. | Short-lived batch Job executed once to completion. | [app-job.yaml](yaml/app-job.yaml) |
| `app-multicontainer.yaml` | Create a multi-container Kubernetes Pod manifest with two containers (`nginx` and `debian`) sharing an `emptyDir` volume: `debian` writes `index.html` into `/usr/share/nginx/html`, and `nginx` serves it. | Sidecar/multi-container Pod pattern sharing local storage and network namespace. | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| `app-resources.yaml` | Generate a Kubernetes Pod manifest with explicit container resource `requests` (`cpu: 100m`, `memory: 128Mi`) and `limits` (`cpu: 250m`, `memory: 256Mi`). | Pod manifest with CPU/memory requests and limits to prevent OOM/throttling issues. | [app-resources.yaml](yaml/app-resources.yaml) |
| `app-secret-env.yaml` | Create a Kubernetes Pod manifest that injects an environment variable `APP_SECRET` from a Kubernetes `Secret` named `app-secret` (key `token`) using `valueFrom.secretKeyRef`. | Pod manifest demonstrating secure injection of sensitive config from a Secret. | [app-secret-env.yaml](yaml/app-secret-env.yaml) |


## kubectl Plugin (`scripts/kubeplugin`)

A refactored Bash plugin for `kubectl` that retrieves resource usage statistics (`pods` or `nodes`) in CSV format:
`Resource, Namespace, Name, CPU, Memory`.

### Usage

Make the script executable and link it into your `PATH` with the `kubectl-` prefix:

```bash
chmod +x scripts/kubeplugin
sudo ln -sf "$(pwd)/scripts/kubeplugin" /usr/local/bin/kubectl-kubeplugin
```

Run as a `kubectl` plugin or directly:

```bash
kubectl kubeplugin --help
kubectl kubeplugin -r pods -n kube-system
kubectl kubeplugin -r nodes
```

### Example Output (`kube-system`)

```text
Resource, Namespace, Name, CPU, Memory
pods, kube-system, coredns-559f6c778d-ph7l7, 1m, 67Mi
pods, kube-system, etcd-minikube, 13m, 54Mi
pods, kube-system, kindnet-v5cbm, 1m, 7Mi
pods, kube-system, kube-apiserver-minikube, 22m, 266Mi
pods, kube-system, kube-controller-manager-minikube, 9m, 81Mi
pods, kube-system, kube-proxy-qxg8l, 1m, 54Mi
pods, kube-system, kube-scheduler-minikube, 6m, 41Mi
pods, kube-system, metrics-server-768f9f6999-wht26, 10m, 13Mi
pods, kube-system, storage-provisioner, 1m, 31Mi
```