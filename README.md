# Zero-downtime rollouts on k3s with a private registry

A small Node.js service deployed to a single-node k3s cluster on WSL2. Images are built locally, pushed to a private registry on the same machine, and released with Kubernetes rolling updates.

The project covers the full release cycle: ship v1, roll out v2, roll back, then deploy a broken image on purpose and recover from it while the old pods keep running.

![Architecture: docker push to a local registry, k3s pulls the image, two orders-api pods sit behind a NodePort service on port 30080](docs/architecture.png)

How it plays out during your `v1` → `v2` rollout:

1. Start: 2 pods running `v1`.
2. Surge: K8s starts 1 new `v2` pod (now 3 pods total).
3. Wait: K8s waits until the new `v2` pod passes its `readinessProbe`.
4. Swap: Once `v2` is healthy, K8s kills 1 old `v1` pod (back to 2 pods: 1 `v1`, 1 `v2`).
5. Repeat steps 2–4 for the second pod until both are `v2`.

## How it works

1. `docker build` packages `server.js` into an image tagged `localhost:5000/orders-api`.
2. `docker push` sends it to a `registry:2` container listening on port 5000.
3. k3s pulls from that registry over HTTP, using the mirror defined in `registries.yaml`.
4. A Deployment runs two replicas, and a NodePort Service exposes them on port 30080.

Three settings in `deployment.yaml` protect availability during a release:

| Setting | Effect |
| --- | --- |
| `maxUnavailable: 0` | An old pod is not removed until a new pod is available to replace it. |
| `maxSurge: 1` | Kubernetes may run one extra pod during the update, so three at most. |
| `readinessProbe` | A new pod gets traffic only after `GET /` succeeds on port 3000. |

## Project files

| File | Purpose |
| --- | --- |
| `server.js` | HTTP server that returns its version and pod name |
| `Dockerfile` | Builds the app on `node:20-alpine` |
| `deployment.yaml` | Deployment and NodePort Service |
| `registries.yaml` | k3s mirror configuration for the local registry |
| `docs/future-work.md` | Detailed steps for planned improvements |

## Setup

You need Ubuntu on WSL2 with systemd enabled. `systemctl is-system-running` should print `running`. This was built with k3s v1.37.4 and Docker 29.1.3 on Ubuntu 24.04.

### 1. Install k3s and Docker

```bash
curl -sfL https://get.k3s.io | sh -

sudo apt update && sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

### 2. Give your user access to the cluster

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
export KUBECONFIG=~/.kube/config

kubectl get nodes
```

```text
NAME        STATUS   ROLES           AGE    VERSION
<your-pc>   Ready    control-plane   9m1s   v1.37.4+k3s1
```

### 3. Start the registry and connect k3s to it

Clone this repository, then run the following from its folder:

```bash
docker run -d -p 5000:5000 --restart=always --name registry registry:2

sudo mkdir -p /etc/rancher/k3s
sudo cp registries.yaml /etc/rancher/k3s/registries.yaml
sudo systemctl restart k3s
```

The registry has no TLS or authentication, so keep it to local development.

## Deploy v1

```bash
docker build -t localhost:5000/orders-api:v1 .
docker push localhost:5000/orders-api:v1

kubectl apply -f deployment.yaml
kubectl rollout status deployment/orders-api
curl http://localhost:30080
```

```text
deployment "orders-api" successfully rolled out
Hello from v1 on orders-api-576b9c5cb7-4xntr
```

## Roll out v2

```bash
sed -i 's/v1/v2/g' server.js
docker build -t localhost:5000/orders-api:v2 .
docker push localhost:5000/orders-api:v2

kubectl set image deployment/orders-api orders-api=localhost:5000/orders-api:v2
kubectl set env deployment/orders-api APP_VERSION=v2
kubectl rollout status deployment/orders-api
```

```text
Waiting for deployment "orders-api" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "orders-api" rollout to finish: 2 old replicas are pending termination...
Waiting for deployment "orders-api" rollout to finish: 1 old replicas are pending termination...
deployment "orders-api" successfully rolled out
```

## Roll back

```bash
kubectl rollout history deployment/orders-api
kubectl rollout undo deployment/orders-api --to-revision=1
kubectl rollout status deployment/orders-api
```

### Why roll back to a specific revision?

`kubectl set image` and `kubectl set env` each create their own revision, so the v2 release above produced two:

| Revision | Image | `APP_VERSION` |
| --- | --- | --- |
| 1 | `v1` | `v1` |
| 2 | `v2` | `v1` |
| 3 | `v2` | `v2` |

A plain `kubectl rollout undo` from revision 3 goes back to revision 2. The app then answers `Hello from v1`, because it reads the version from `APP_VERSION`, but it is still running the v2 image. The pod names give it away: they carry the hash `697fd64968` instead of the original `576b9c5cb7`. Using `--to-revision=1` restores the real v1.

To release both changes as one revision, pause the Deployment while you make them:

```bash
kubectl rollout pause deployment/orders-api
kubectl set image deployment/orders-api orders-api=localhost:5000/orders-api:v2
kubectl set env deployment/orders-api APP_VERSION=v2
kubectl rollout resume deployment/orders-api
```

## Break a release and recover

Point the Deployment at an image tag that does not exist:

```bash
kubectl set image deployment/orders-api orders-api=localhost:5000/orders-api:does-not-exist
kubectl get pods
```

```text
NAME                          READY   STATUS         RESTARTS   AGE
orders-api-576b9c5cb7-llh8p   1/1     Running        0          42s
orders-api-576b9c5cb7-zv78c   1/1     Running        0          47s
orders-api-7dbbf9c4f-br6wx    0/1     ErrImagePull   0          7s
```

The new pod cannot pull its image, so it never becomes ready. Because `maxUnavailable` is 0, both v1 pods stay up. Undo the release to remove the failed pod:

```bash
kubectl rollout undo deployment/orders-api
kubectl rollout status deployment/orders-api
kubectl get pods
```

```text
NAME                          READY   STATUS    RESTARTS   AGE
orders-api-576b9c5cb7-llh8p   1/1     Running   0          113s
orders-api-576b9c5cb7-zv78c   1/1     Running   0          118s
```

The pod names match the earlier output, which shows that the original pods were never replaced.

## Command reference

The main commands used in this project, grouped by task.

### Cluster

| Command | What it does |
| --- | --- |
| `systemctl is-system-running` | Checks that systemd is running in WSL2 |
| `kubectl get nodes` | Shows whether the node is ready |
| `sudo systemctl restart k3s` | Restarts k3s, for example after changing `registries.yaml` |

### Images and registry

| Command | What it does |
| --- | --- |
| `docker build -t localhost:5000/orders-api:v1 .` | Builds and tags an image |
| `docker push localhost:5000/orders-api:v1` | Pushes the image to the local registry |
| `curl http://localhost:5000/v2/_catalog` | Lists the repositories in the registry |
| `docker context use default` | Switches the Docker CLI from Docker Desktop to the local engine |

### Deploy and update

| Command | What it does |
| --- | --- |
| `kubectl apply -f deployment.yaml` | Creates or updates the Deployment and Service |
| `kubectl set image deployment/orders-api orders-api=localhost:5000/orders-api:v2` | Changes the image and starts a rollout |
| `kubectl set env deployment/orders-api APP_VERSION=v2` | Changes an environment variable and starts a rollout |
| `kubectl rollout status deployment/orders-api` | Waits for the rollout and shows its progress |

### Roll back

| Command | What it does |
| --- | --- |
| `kubectl rollout history deployment/orders-api` | Lists the saved revisions |
| `kubectl rollout undo deployment/orders-api` | Returns to the previous revision |
| `kubectl rollout undo deployment/orders-api --to-revision=1` | Returns to a specific revision |

### Inspect

| Command | What it does |
| --- | --- |
| `kubectl get pods` | Shows pod status, restarts and age |
| `kubectl describe pod -l app=orders-api` | Shows pod details and events |
| `curl http://localhost:30080` | Calls the app through the NodePort Service |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `failed to connect to the docker API at npipe:...` | The Docker CLI is pointing at Docker Desktop. Run `docker context use default`. |
| `open /etc/rancher/k3s/k3s.yaml: permission denied` | Set `KUBECONFIG=~/.kube/config`, as shown in setup step 2. |
| `ErrImagePull` | Check that the tag was pushed: `curl http://localhost:5000/v2/orders-api/tags/list`. |
| Warning about `last-applied-configuration` after an undo | The live Deployment no longer matches the last `kubectl apply`. Update `deployment.yaml` before you apply it again. |

## Limitations

- The cluster has one node, so it does not survive a machine failure.
- Availability was checked through pod status and single requests, not under sustained load.
- `server.js` does not handle `SIGTERM`, so requests in progress can be cut off when a pod stops.

## Future work

[Future work](docs/future-work.md) has step-by-step plans for the next improvements: graceful shutdown and resource limits, one-command releases with automatic rollback, autoscaling, Redis, metrics, and image security.

## Clean up

```bash
kubectl delete -f deployment.yaml
docker rm -f registry
```

To remove k3s as well, run `/usr/local/bin/k3s-uninstall.sh`.
