# Future work

This page describes the next improvements to the project, with the steps to build and check each one. None of them are part of the project yet.

Everything is sized to run on WSL2 with a 4 GB memory limit. The stages build on each other, so work through them in order.

| Stage | Adds | Depends on |
| --- | --- | --- |
| [1. Harden the Deployment](#1-harden-the-deployment) | Resource limits, liveness probe, graceful shutdown | - |
| [2. Automate releases](#2-automate-releases) | `deploy.sh` with automatic rollback, CI checks | Stage 1 |
| [3. Autoscale under load](#3-autoscale-under-load) | Horizontal Pod Autoscaler and a load test | Stage 1 |
| [4. Add Redis](#4-add-redis) | Shared state, ConfigMap, Secret, cluster DNS | Stage 1 |
| [5. Add observability](#5-add-observability) | Metrics, Prometheus, JSON logs | Stage 4 |
| [6. Secure and trace images](#6-secure-and-trace-images) | Git SHA tags, non-root container | Stage 2 |

Stages 1 and 2 come first because they fix the main gap in the current setup: `server.js` does not shut down cleanly, and a failed rollout has to be undone by hand.

## 1. Harden the Deployment

**Goal:** stop one container from using all of the node's memory, restart frozen pods, and finish requests in progress before a pod exits.

### Steps

1. Replace `server.js` with a version that has a health endpoint and handles `SIGTERM`:

   ```js
   const http = require('http');
   const VERSION = process.env.APP_VERSION || 'v1';

   const server = http.createServer((req, res) => {
     res.setHeader('Content-Type', 'text/plain');
     if (req.url === '/healthz') {
       res.end('ok\n');
       return;
     }
     res.end(`Hello from ${VERSION} on ${process.env.HOSTNAME}\n`);
   });

   server.listen(3000, () => console.log(`Running ${VERSION} on :3000`));

   process.on('SIGTERM', () => {
     console.log('SIGTERM received, closing server');
     server.close(() => process.exit(0));
   });
   ```

2. In `deployment.yaml`, add the grace period to the pod spec, next to `containers`:

   ```yaml
   terminationGracePeriodSeconds: 10
   ```

3. Add these settings to the `orders-api` container, and keep the existing `readinessProbe`:

   ```yaml
   resources:
     requests:
       cpu: 50m
       memory: 64Mi
     limits:
       cpu: 200m
       memory: 128Mi
   livenessProbe:
     httpGet:
       path: /healthz
       port: 3000
     initialDelaySeconds: 5
     periodSeconds: 10
     failureThreshold: 3
   lifecycle:
     preStop:
       sleep:
         seconds: 3
   ```

   The `preStop` sleep gives Kubernetes time to stop sending traffic to the pod before the server closes. It counts toward the 10-second grace period, which leaves about 7 seconds for requests to finish.

4. Change the image tag and `APP_VERSION` in `deployment.yaml` to `v3`, then release it:

   ```bash
   docker build -t localhost:5000/orders-api:v3 .
   docker push localhost:5000/orders-api:v3
   kubectl apply -f deployment.yaml
   kubectl rollout status deployment/orders-api
   ```

### Check it

Send requests in one terminal:

```bash
while true; do
  curl -s -o /dev/null --max-time 2 -w '%{http_code}\n' http://localhost:30080
  sleep 0.1
done
```

Restart the pods in another:

```bash
kubectl rollout restart deployment/orders-api
```

**Done when** every line in the first terminal is `200`. A `000` means a request was dropped.

## 2. Automate releases

**Goal:** release with one command, undo failed releases automatically, and check every push.

### Steps

1. Create `deploy.sh`:

   ```bash
   #!/usr/bin/env bash
   set -euo pipefail

   VERSION="${1:?Usage: ./deploy.sh TAG}"
   TIMEOUT="${TIMEOUT:-30s}"
   IMAGE="localhost:5000/orders-api:${VERSION}"

   docker build -t "$IMAGE" .
   docker push "$IMAGE"

   # One patch changes the image and the version together, so each release is one revision.
   kubectl patch deployment orders-api --patch "
   spec:
     template:
       spec:
         containers:
         - name: orders-api
           image: ${IMAGE}
           env:
           - name: APP_VERSION
             value: \"${VERSION}\"
   "

   if ! kubectl rollout status deployment/orders-api --timeout="$TIMEOUT"; then
     echo "Rollout of ${VERSION} failed. Rolling back." >&2
     kubectl rollout undo deployment/orders-api
     kubectl rollout status deployment/orders-api --timeout=60s
     exit 1
   fi

   echo "Released ${VERSION}"
   ```

2. Make it executable and use it:

   ```bash
   chmod +x deploy.sh
   ./deploy.sh v4
   ```

   The Deployment must already exist. On a new cluster, run `kubectl apply -f deployment.yaml` first.

3. Create `.github/workflows/ci.yml`:

   ```yaml
   name: CI
   on: [push, pull_request]

   permissions:
     contents: read

   jobs:
     validate:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v7
         - uses: actions/setup-node@v7
           with:
             node-version: 24
         - name: Check JavaScript syntax
           run: node --check server.js
         - name: Lint the deploy script
           run: shellcheck deploy.sh
         - name: Build the image
           run: docker build -t orders-api:ci .
         - name: Validate the manifest
           uses: docker://ghcr.io/yannh/kubeconform:latest
           with:
             args: -strict -summary deployment.yaml
   ```

   This uses kubeconform because kubeval is no longer maintained, and `kubectl apply --dry-run=client` normally needs a cluster to connect to. CI only checks the project. GitHub's hosted runners cannot reach a cluster on a laptop, so releases still go through `deploy.sh`.

### Check it

1. In `server.js`, change `server.listen(3000` to `server.listen(3001`, so the readiness probe fails.
2. Run `./deploy.sh broken`.
3. Run `curl http://localhost:30080`, then change the port back.

**Done when** the script rolls back by itself and exits with an error, `curl` still answers from the previous version, and the CI workflow passes on GitHub.

## 3. Autoscale under load

**Goal:** scale from 2 to 5 pods when average CPU use goes above 60% of the CPU request.

This needs the CPU request from stage 1. k3s already includes metrics-server.

### Steps

1. Confirm that metrics are available:

   ```bash
   kubectl top pods
   ```

2. Create `hpa.yaml`:

   ```yaml
   apiVersion: autoscaling/v2
   kind: HorizontalPodAutoscaler
   metadata:
     name: orders-api
   spec:
     scaleTargetRef:
       apiVersion: apps/v1
       kind: Deployment
       name: orders-api
     minReplicas: 2
     maxReplicas: 5
     metrics:
     - type: Resource
       resource:
         name: cpu
         target:
           type: Utilization
           averageUtilization: 60
     behavior:
       scaleDown:
         stabilizationWindowSeconds: 60
   ```

   The default scale-down window is 5 minutes. One minute makes the effect easier to watch.

3. Apply it:

   ```bash
   kubectl apply -f hpa.yaml
   ```

4. Stop `deployment.yaml` from resetting the pod count each time it is applied. Run the command below, delete the `replicas` line in the editor, and save. Then delete the same line from `deployment.yaml`.

   ```bash
   kubectl apply edit-last-applied deployment/orders-api
   ```

   Editing the saved configuration first prevents the next `kubectl apply` from briefly dropping the Deployment to one pod.

### Check it

Watch the autoscaler in one terminal:

```bash
kubectl get hpa orders-api -w
```

Send load from another:

```bash
sudo apt install -y apache2-utils
ab -t 120 -n 1000000 -c 50 http://localhost:30080/
```

**Done when** the replica count rises above 2 during the test and returns to 2 a few minutes after it ends.

## 4. Add Redis

**Goal:** share a counter between pods, and keep configuration and credentials out of the image.

### Steps

1. Create the password as a Secret. Do not commit it.

   ```bash
   kubectl create secret generic redis-auth \
     --from-literal=REDIS_PASSWORD="$(openssl rand -hex 16)"
   ```

2. Create `redis.yaml`:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: orders-api-config
   data:
     REDIS_URL: redis://redis-svc:6379
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: redis
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: redis
     template:
       metadata:
         labels:
           app: redis
       spec:
         containers:
         - name: redis
           image: redis:7-alpine
           args: ["--requirepass", "$(REDIS_PASSWORD)", "--maxmemory", "48mb"]
           envFrom:
           - secretRef:
               name: redis-auth
           ports:
           - containerPort: 6379
           resources:
             requests:
               cpu: 25m
               memory: 32Mi
             limits:
               memory: 64Mi
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: redis-svc
   spec:
     selector:
       app: redis
     ports:
     - port: 6379
   ```

3. Add the values to the `orders-api` container in `deployment.yaml`:

   ```yaml
   envFrom:
   - configMapRef:
       name: orders-api-config
   - secretRef:
       name: redis-auth
   ```

4. Install the client. This creates `package.json` and `package-lock.json`, which should both be committed. Add `node_modules/` to `.gitignore` and `.dockerignore`.

   ```bash
   npm init -y
   npm install redis
   ```

5. Install dependencies in the `Dockerfile`, before the line that copies `server.js`:

   ```dockerfile
   COPY package*.json ./
   RUN npm ci --omit=dev
   ```

6. Connect to Redis near the top of `server.js`:

   ```js
   const { createClient } = require('redis');

   const redis = createClient({
     url: process.env.REDIS_URL,
     password: process.env.REDIS_PASSWORD,
     disableOfflineQueue: true,
   });
   redis.on('error', (err) => console.error('Redis error:', err.message));
   redis.connect().catch(() => {});
   ```

7. Add a route to the request handler, before the final `res.end`:

   ```js
   if (req.url === '/orders/count') {
     redis.incr('orders:count')
       .then((count) => res.end(`${count}\n`))
       .catch(() => {
         res.statusCode = 503;
         res.end('Redis unavailable\n');
       });
     return;
   }
   ```

   The counter has its own route so that readiness checks on `/` do not increase it. `/healthz` does not check Redis either, because restarting the app would not fix a Redis outage.

8. Apply both files, then release the new image:

   ```bash
   kubectl apply -f redis.yaml
   kubectl apply -f deployment.yaml
   ./deploy.sh v5
   ```

### Check it

```bash
for i in 1 2 3 4 5; do curl -s http://localhost:30080/orders/count; done
kubectl scale deployment/redis --replicas=0
curl -i http://localhost:30080/orders/count
curl -i http://localhost:30080/
kubectl scale deployment/redis --replicas=1
```

**Done when** the count goes up by one per request whichever pod answers, and `/` still returns `200` while Redis is down.

Redis has no persistent storage here, so the count resets when its pod restarts. A PersistentVolumeClaim using k3s's built-in `local-path` storage class would keep it.

## 5. Add observability

**Goal:** see request rates, latency and the active version during a rollout, without a full Grafana and Loki stack.

### Steps

1. Install the metrics client:

   ```bash
   npm install prom-client
   ```

2. Define the metrics near the top of `server.js`:

   ```js
   const client = require('prom-client');

   client.register.setDefaultLabels({ version: VERSION });
   client.collectDefaultMetrics();

   const requests = new client.Counter({
     name: 'http_requests_total',
     help: 'HTTP requests',
     labelNames: ['status'],
   });
   const latency = new client.Histogram({
     name: 'http_request_duration_seconds',
     help: 'HTTP request duration in seconds',
     buckets: [0.005, 0.01, 0.05, 0.1, 0.5, 1],
   });
   ```

3. Add this at the start of the request handler. It serves the metrics, then records and logs all other requests except health checks:

   ```js
   if (req.url === '/metrics') {
     client.register.metrics().then((body) => {
       res.setHeader('Content-Type', client.register.contentType);
       res.end(body);
     });
     return;
   }
   if (req.url !== '/healthz') {
     const stop = latency.startTimer();
     res.on('finish', () => {
       stop();
       requests.inc({ status: res.statusCode });
       console.log(JSON.stringify({
         timestamp: new Date().toISOString(),
         version: VERSION,
         pod: process.env.HOSTNAME,
         path: req.url,
         status: res.statusCode,
       }));
     });
   }
   ```

4. Create `prometheus.yaml`. The headless Service lets Prometheus find every pod through DNS, so it needs no extra cluster permissions.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: orders-api-pods
   spec:
     clusterIP: None
     selector:
       app: orders-api
     ports:
     - port: 3000
   ---
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: prometheus-config
   data:
     prometheus.yml: |
       global:
         scrape_interval: 15s
       scrape_configs:
       - job_name: orders-api
         dns_sd_configs:
         - names: [orders-api-pods.default.svc.cluster.local]
           type: A
           port: 3000
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: prometheus
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: prometheus
     template:
       metadata:
         labels:
           app: prometheus
       spec:
         containers:
         - name: prometheus
           image: prom/prometheus:v3.13.0
           args:
           - --config.file=/etc/prometheus/prometheus.yml
           - --storage.tsdb.retention.time=2h
           ports:
           - containerPort: 9090
           resources:
             requests:
               cpu: 50m
               memory: 128Mi
             limits:
               memory: 256Mi
           volumeMounts:
           - name: config
             mountPath: /etc/prometheus
         volumes:
         - name: config
           configMap:
             name: prometheus-config
   ```

5. Release the app and start Prometheus:

   ```bash
   ./deploy.sh v6
   kubectl apply -f prometheus.yaml
   kubectl port-forward deployment/prometheus 9090:9090
   ```

### Check it

Open `http://localhost:9090` and run this query during a rollout:

```promql
sum by (version) (rate(http_requests_total[1m]))
```

Then look at the logs:

```bash
kubectl logs -l app=orders-api --tail=20
```

**Done when** the query shows traffic moving from the old version to the new one, and each request appears as one line of JSON.

## 6. Secure and trace images

**Goal:** link each running image to an exact commit, and stop running the app as root.

### Steps

1. In `deploy.sh`, use the Git commit as the tag. Replace the `VERSION` line with:

   ```bash
   if [ -n "$(git status --porcelain)" ]; then
     echo "Commit your changes before you deploy." >&2
     exit 1
   fi
   VERSION="$(git rev-parse --short HEAD)"
   ```

   The script now runs without an argument.

2. In the `Dockerfile`, move to a supported Node.js release, because Node.js 20 reached end of life in April 2026. Change the first line:

   ```dockerfile
   FROM node:24-alpine
   ```

3. Add the user just before `CMD`:

   ```dockerfile
   USER 1000
   ```

   This is the ID of the image's built-in `node` user. Use the number, because `runAsNonRoot` cannot verify a user given by name and the pod would fail to start.

4. Add this to the `orders-api` container in `deployment.yaml`:

   ```yaml
   securityContext:
     runAsNonRoot: true
     allowPrivilegeEscalation: false
     readOnlyRootFilesystem: true
     capabilities:
       drop: ["ALL"]
   ```

5. Commit the changes and release them. Run `deploy.sh` first so that the running image is already non-root when the security settings are applied:

   ```bash
   git add Dockerfile deploy.sh deployment.yaml
   git commit -m "Run as non-root and tag images by commit"
   ./deploy.sh
   ```

6. `deployment.yaml` still names an older image. Set its image tag and `APP_VERSION` to the commit you just released, then run `kubectl apply -f deployment.yaml`.

### Check it

```bash
kubectl exec deployment/orders-api -- id
kubectl get deployment orders-api -o jsonpath='{.spec.template.spec.containers[0].image}'
```

**Done when** the user ID is `1000`, and the image tag matches a commit in `git log --oneline`.

## Memory budget

These are the highest limits with every stage running. They leave room for k3s, Docker and Ubuntu within 4 GB.

| Component | Limit | Maximum pods | Total |
| --- | --- | --- | --- |
| `orders-api` | 128 Mi | 6 (5 plus 1 during a rollout) | 768 Mi |
| Redis | 64 Mi | 1 | 64 Mi |
| Prometheus | 256 Mi | 1 | 256 Mi |
| **Total** | | | **1,088 Mi** |
