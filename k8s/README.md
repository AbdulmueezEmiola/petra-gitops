# Running PETRA on Kubernetes (kind + Argo CD)

Runs the full stack — the 6 infra containers from `deploy/compose.yaml`
(SQL Server, Kafka, Azurite, Redis, the Cosmos emulator, Jaeger), all five
.NET services, the Angular UI, and the AI triage agent — as Kubernetes
manifests under `deploy/k8s/` and one Helm chart
(`deploy/k8s/charts/petra-assistant`), synced into a local
[`kind`](https://kind.sigs.k8s.io/) cluster by Argo CD. Fully local, no
Azure dependency, and no dependency on `deploy/compose.yaml` once it's up.

## Prerequisites

- Docker Desktop (with at least ~6 GiB of memory allocated — the Cosmos
  emulator is the heaviest container in this stack)
- `kind`, `kubectl`, `helm`

## Layout

```
deploy/
  docker/             Dockerfiles for all 7 images (5 .NET services, the
                       agent, the Angular/nginx web image) + nginx.conf
  kind-config.yaml     kind's own cluster-bootstrap config (not synced by Argo CD)
  argocd/              the two Argo CD Application manifests (apply once, by hand)
  k8s/
    00-namespace.yaml
    05-serviceaccount.yaml      registry login for every pod (private images)
    10-config.yaml              non-secret ConfigMap shared by every service
    10-secrets.yaml.example     template for the gitignored 10-secrets.yaml
    20-infra-*.yaml             the 6 infra deployments (sqlserver, kafka,
                                 azurite, redis, cosmos, jaeger)
    30-app-*.yaml                the 5 .NET services + the Angular/nginx web service
    40-job-db-migrate.yaml       EF Core migrations, as an Argo CD Sync hook
    charts/petra-assistant/      the agent's Helm chart
```

`deploy/k8s` is a plain directory of manifests (no Kustomize). Argo CD's
default "Directory" source applies every file in it non-recursively, so it
never descends into `charts/` — the two Argo CD Applications split plain
manifests from the Helm chart with no exclude rules needed.

## Building the images

All seven Dockerfiles build from the **repo root** as their context (each
service needs `src/Petra.Contracts`, `src/Petra.Domain`, and
`src/Petra.Infrastructure` alongside its own project):

```bash
cd petra   # repo root
docker build -f deploy/docker/Dockerfile.ingestion-api        -t petra/ingestion-api:dev        .
docker build -f deploy/docker/Dockerfile.ingestion-api        -t petra/ingestion-api:migrate --target migrate .
docker build -f deploy/docker/Dockerfile.operations-api       -t petra/operations-api:dev       .
docker build -f deploy/docker/Dockerfile.mcp                  -t petra/mcp:dev                  .
docker build -f deploy/docker/Dockerfile.corebanking-mock     -t petra/corebanking-mock:dev      .
docker build -f deploy/docker/Dockerfile.processing-functions -t petra/processing-functions:dev .
docker build -f deploy/docker/Dockerfile.agent                 -t petra/agent:dev                .
docker build -f deploy/docker/Dockerfile.web                   -t petra/web:dev                  .
```

`Dockerfile.ingestion-api` has a third target, `migrate` — the same build
stage with `dotnet-ef` installed, used only by the `db-migrate` Job.

Every image runs as a non-root user (`USER $APP_UID` for the .NET images, a
dedicated `petra` user for the agent and nginx images). Each of the four
.NET web services exposes `GET /health` for the readiness/liveness probes
below; `Petra.Processing.Functions` has no HTTP server (just four Kafka
consumer `BackgroundService`s), so it has no Service or liveness probe — a
crash there is caught by Kubernetes' normal restart-on-exit behavior.

## Bringing up the cluster

```bash
# 1. Cluster
kind create cluster --config deploy/kind-config.yaml

# 2. Load the locally-built images (kind nodes don't share the host's
#    Docker image cache)
kind load docker-image \
  petra/ingestion-api:dev petra/ingestion-api:migrate petra/operations-api:dev \
  petra/mcp:dev petra/corebanking-mock:dev petra/processing-functions:dev \
  petra/agent:dev petra/web:dev \
  --name petra

# 3. Argo CD itself
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# --server-side avoids a kubectl-apply failure on Argo CD's larger CRDs
# ("metadata.annotations: Too long") caused by the client-side
# last-applied-configuration annotation.
kubectl wait --for=condition=available deployment --all -n argocd --timeout=180s

# 4. Secrets — applied directly, not synced by Argo CD (see "Secrets" below)
cp deploy/k8s/10-secrets.yaml.example deploy/k8s/10-secrets.yaml
kubectl create namespace petra --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f deploy/k8s/10-secrets.yaml

# 5. Point Argo CD at the manifests
kubectl apply -f deploy/argocd/application-petra.yaml
kubectl apply -f deploy/argocd/application-petra-assistant.yaml
```

From here, everything in the `petra` namespace — all 6 infra deployments,
the 5 .NET services, the web UI, the agent, and the `db-migrate` Job — is
created and kept in sync by Argo CD. No further `kubectl apply`/
`helm install` of app manifests is needed; `kubectl get applications -n argocd`
and `kubectl get pods -n petra` show it converging.

The agent chart can also be installed/upgraded directly with Helm, for local
chart iteration independent of Argo CD:

```bash
helm upgrade --install petra-assistant deploy/k8s/charts/petra-assistant -n petra
```

## Verifying it

```bash
# No pods still restarting
kubectl get pods -n petra

# Health endpoints
kubectl port-forward -n petra svc/ingestion-api 15198:5198 &
curl http://localhost:15198/health

# Full smoke test: upload the demo file, confirm it lands in SQL and
# produces the expected two exceptions
curl -X POST http://localhost:15198/api/files -H "Content-Type: application/xml" \
  --data-binary @../../contracts/samples/demo.xml
kubectl port-forward -n petra svc/operations-api 15219:5219 &
curl http://localhost:15219/api/exceptions -H "X-Dev-User: aisha" -H "X-Dev-Role: Operator"
```

## Tearing down

```bash
kind delete cluster --name petra
```

## Design notes

**Git source.** Both `deploy/argocd/application-*.yaml` files point
`repoURL` at `https://github.com/AbdulmueezEmiola/PETRA.git`,
`targetRevision: master`. If you fork this repo or want to sync from a
different branch, update `repoURL`/`targetRevision` in both files.

**Secrets.** Nothing in `10-secrets.yaml` is a real secret — it's the same
local-dev values already in `deploy/.env.example`, plus the Cosmos
emulator's and Azurite's fixed, publicly-documented well-known keys. It's
still modeled as a Kubernetes `Secret` (rather than a `ConfigMap` or inline
env) because the point is the plumbing: the same `envFrom: secretRef` wiring
is what a real Azure SQL password or API key would use later, just backed
by a real secret store (in Azure, the Secrets Store CSI driver reading Key
Vault) instead. `10-secrets.yaml` itself is gitignored — only
`10-secrets.yaml.example` is tracked — and deliberately left out of what
Argo CD syncs; a GitOps repo is the wrong place for plaintext `Secret`
manifests regardless of how harmless the values are. It's applied once by
hand (step 4 above) before Argo CD takes over everything else.

**Why only the agent gets a Helm chart.** The five .NET services are each a
single Deployment + Service with no templating need, so a plain manifest is
simpler. The agent (`agents/petra_assistant`) is this project's one
component that's fundamentally a Kafka consumer rather than just an HTTP
service (`kafka_resume.py`'s background consumer resumes a paused triage run
on `exception.resolved`), so it's packaged as its own chart
(`deploy/k8s/charts/petra-assistant`). The chart reuses the plain-manifest
`ConfigMap`/`Secret` (`petra-config`, `petra-agent-secret`) rather than
templating its own copies, since both land in the same `petra` namespace.

## Notes and gotchas

- **Private images.** The pipeline's `ghcr.io` packages are private, so the
  cluster needs a login to pull them. Create a **classic** GitHub token with
  only the `read:packages` scope, then run this once per cluster and paste
  the token at the prompt:

  ```bash
  printf 'Token: '; read -rs GHCR_TOKEN; echo
  kubectl create secret docker-registry ghcr-pull -n petra \
    --docker-server=ghcr.io --docker-username=<github-user> \
    --docker-password="$GHCR_TOKEN"
  unset GHCR_TOKEN
  ```

  `05-serviceaccount.yaml` gives it to every pod. Pods created before the
  ServiceAccount had it need deleting so they are recreated with it.
- **Blob storage connection string.** `Petra.Ingestion.Api` reads
  `BlobStorage:ConnectionString` from config, falling back to
  `UseDevelopmentStorage=true` so local `dotnet run` is unaffected — needed
  because Azurite is a separate pod, not `localhost`, in the cluster.
- **Cosmos emulator cert.** `Petra.Operations.Api` and
  `Petra.Processing.Functions` accept a `Cosmos:AllowInvalidCert` flag
  (default `false`, additionally gated on `IsDevelopment()`) that accepts
  the Cosmos emulator's self-signed cert. Only ever set in `10-config.yaml`,
  never against a real Cosmos account. `Petra.Processing.Functions` is a
  generic host (`Host.CreateApplicationBuilder`), so it reads
  `DOTNET_ENVIRONMENT` rather than `ASPNETCORE_ENVIRONMENT` — its Deployment
  sets that explicitly so the flag still takes effect in-cluster.
- **Cosmos database/container creation.** Both services also accept a
  `Cosmos:AutoCreate` flag (default `false`) to create the database/
  container on startup, since nothing else does this against a fresh
  cluster. A real Cosmos account is provisioned ahead of time via
  Bicep/Terraform, and the app's identity there typically only has
  data-plane RBAC, so this stays off outside the emulator.
- **Dev auth.** `Petra.Operations.Api`'s dev-header auth scheme only
  registers under `IsDevelopment()`. Its Deployment sets
  `ASPNETCORE_ENVIRONMENT=Development` to match local dev (real auth is
  Entra ID, a later phase).
- **Cosmos emulator startup flag.** Kubernetes' `command:` replaces the
  image's `ENTRYPOINT` entirely, unlike Compose's `command:` (which only
  replaces `CMD`) — the emulator's `--protocol https` flag needs `args:`,
  not `command:`.
- **Kafka self-registration.** A single-pod KRaft Kafka can't reach itself
  through its own `ClusterIP` Service before it's `Ready` (a `Service` only
  routes to `Ready` endpoints, and readiness depends on registering with
  "the controller" — itself — through that same Service).
  `KAFKA_CONTROLLER_QUORUM_VOTERS` points at `localhost:9093` for that one
  startup handshake; `KAFKA_ADVERTISED_LISTENERS`, used by every other pod's
  actual produce/consume traffic, stays on the Service name.
- **nginx image.** `deploy/docker/Dockerfile.web` uses
  `nginxinc/nginx-unprivileged`, not the stock `nginx:alpine` image — the
  stock image's binary has no `CAP_NET_BIND_SERVICE`, so a non-root
  container can't bind port 80. It listens on 8080 instead (`nginx.conf` and
  `30-app-web.yaml` agree).
- **`corebanking-mock` replicas.** Pinned to `replicas: 1` — its idempotency
  check is an in-memory `ConcurrentDictionary`, which doesn't survive being
  split across replicas.
- **initContainers.** Each app Deployment with an eager-connecting
  dependency (Redis, SQL Server, Kafka, Cosmos, or the CoreBanking mock) has
  a small `busybox` `initContainer` that polls those TCP ports before the
  main container starts, so pods converge on the first try instead of
  relying on crash-loop backoff.
