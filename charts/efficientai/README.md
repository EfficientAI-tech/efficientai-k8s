# efficientai

A Helm chart for the [EfficientAI](https://github.com/EfficientAI-tech/efficientAI) Voice AI Evaluation Platform.

This chart deploys:

- **web** — the FastAPI API (also serves the built frontend) — `Deployment`, `Service`, optional `Ingress`, `HPA`, `PDB`.
- **worker** — a Celery worker for the default queue — `Deployment` (optional `HPA`, `PDB`).
- **worker-imports** — a dedicated Celery worker for the `imports`, `diarization`, `eval-control`, and `evaluations` queues (thread pool, concurrency 32 in the high-concurrency overlay) — `Deployment`.
- **beat** — Celery Beat scheduler plus co-located `platform` queue worker (single replica only) — `Deployment`.
- **worker-usage** — dedicated Celery worker for the `usage` queue (usage pricing / Redis flush) — `Deployment`.
- **postgresql** (optional, Bitnami subchart) — toggleable via `postgresql.deploy`.
- **redis** (optional, Bitnami subchart) — toggleable via `redis.deploy`. Cluster mode supported via external endpoints.

## TL;DR

```bash
helm dependency update charts/efficientai
# Generate secrets once; reuse the same values on later helm upgrades.
helm install dev charts/efficientai \
  --set efficientai.secretKey.value="$(openssl rand -hex 32)" \
  --set postgresql.auth.password="$(openssl rand -hex 16)" \
  -n efficientai --create-namespace
```

See [docs/editions.md](../../docs/editions.md) for persisting `my-secrets.yaml` so Postgres passwords are not regenerated on reruns.

## Values

### Global

| Key | Type | Default | Description |
|---|---|---|---|
| `global.defaultStorageClass` | string | `""` | Default StorageClass for all PVCs unless overridden per component. |
| `global.imageRegistry` | string | `""` | Override the image registry used by Bitnami subcharts. |
| `global.imagePullSecrets` | list | `[]` | Image pull secrets passed to subcharts and app pods. |
| `global.security.allowInsecureImages` | bool | `true` | Allow Bitnami legacy (free) images. Set to `false` only if using Bitnami Secure Images. |

### Application secrets (`efficientai.*`)

Each accepts either an inline `value:` or a `secretKeyRef: { name, key }` pointing at a user-managed Secret.

| Key | Required? | Notes |
|---|---|---|
| `efficientai.edition` | no | `oss` (default) or `enterprise`; align with images and `web.command`. |
| `efficientai.secretKey` | yes | Generate via `openssl rand -hex 32`. |
| `efficientai.encryptionKey` | recommended | Field-level encryption key. |
| `efficientai.huggingfaceToken` | optional | For pyannote speaker-diarization model download. |
| `efficientai.license` | optional | EfficientAI enterprise license JWT. |

### Images (`efficientai.image.*`)

| Key | Default |
|---|---|
| `efficientai.edition` | `oss` (`oss` or `enterprise`; drives default worker commands) |
| `efficientai.image.registry` | `ghcr.io` |
| `efficientai.image.pullPolicy` | `IfNotPresent` |
| `efficientai.image.api.repository` | `efficientai-tech/efficientai-api` |
| `efficientai.image.api.tag` | `""` (defaults to `Chart.AppVersion`) |
| `efficientai.image.worker.repository` | `efficientai-tech/efficientai-worker` |
| `efficientai.image.worker.tag` | `""` (defaults to `Chart.AppVersion`) |

Use [docs/editions.md](../../docs/editions.md) and `examples/opensource-ghcr.yaml` / `examples/enterprise-ecr.yaml`. Enterprise pulls need `imagePullSecrets` ([enterprise-images.md](../../docs/enterprise-images.md)).

### App config (`efficientai.config.*`)

Rendered into a `ConfigMap` and mounted at `/app/config.yml` in every app pod. Mirrors `efficientAI/config.yml` for **non-secret fields only**.

**Why no secrets or connection URLs in `config.yml`?** The app's YAML loader (`app/config.py:load_config_from_file`) assigns values literally — it does **not** expand `${...}` placeholders. So writing `database: { url: "${DATABASE_URL}" }` would clobber the env-derived URL with the literal placeholder string and crash SQLAlchemy. Pydantic Settings already reads `DATABASE_URL`, `REDIS_URL`, `SECRET_KEY`, etc. from env vars during startup, so the chart sets them as env and deliberately keeps them out of the ConfigMap. Anything you put under `efficientai.config.{database,redis,celery,license,app.secret_key,diarization.huggingface_token}` is **stripped** by the template before it lands in the ConfigMap.

**Full field-by-field mapping:**

| App setting | Source (`values.yaml`) | How it reaches the pod |
|---|---|---|
| `app.name`, `app.debug` | `efficientai.config.app.*` | ConfigMap (verbatim) |
| `app.frontend_base_url` | `efficientai.config.app.frontend_base_url` | ConfigMap — required for production; drives invite links and Host allowlist |
| `SECRET_KEY` | `efficientai.secretKey` (`value:` or `secretKeyRef:`) | Env var (chart Secret or your Secret) |
| `ENCRYPTION_KEY` | `efficientai.encryptionKey` (`value:` or `secretKeyRef:`) | Env var (chart Secret or your Secret) |
| `server.host` / `server.port` | `efficientai.config.server.*` | ConfigMap (verbatim) |
| `DATABASE_URL` | `postgresql.*` (in-cluster) or `postgresql.deploy: false` + external host | Env var (built from `POSTGRES_USER/PASSWORD/HOST/PORT/DB` env) |
| `REDIS_URL` | `redis.*` (in-cluster) or `redis.deploy: false` + external host/cluster | Env var (built from `REDIS_HOST/PORT[/auth]` env) |
| `CELERY_BROKER_URL` / `CELERY_RESULT_BACKEND` | `redis.*` (same source as `REDIS_URL`) | Env vars |
| `storage.blob_provider` | `s3.enabled` / `gcs.enabled` | ConfigMap (`s3` by default, `gcs` when `gcs.enabled=true`) |
| `storage.upload_dir` / `max_file_size_mb` / `allowed_audio_formats` | `efficientai.config.storage.*` | ConfigMap (verbatim) |
| `s3.enabled` / `bucket_name` / `region` / `endpoint_url` / `prefix` | `s3.enabled` / `bucket` / `region` / `endpoint` / `prefix` | ConfigMap (verbatim) |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | `s3.accessKeyId` / `secretAccessKey` (`value:` or `secretKeyRef:`) | Env vars (chart Secret or your Secret) |
| `gcs.enabled` / `bucket_name` / `project_id` / `prefix` | `gcs.enabled` / `bucket` / `projectId` / `prefix` | ConfigMap (verbatim) |
| `BLOB_STORAGE_PROVIDER` / `GCS_ENABLED` / `GCS_BUCKET_NAME` / `GCS_PROJECT_ID` / `GCS_PREFIX` | `gcs.*` | Env vars (use GKE Workload Identity / ADC for credentials) |
| `diarization.num_speakers` | `efficientai.config.diarization.num_speakers` | ConfigMap (verbatim) |
| `HUGGINGFACE_TOKEN` | `efficientai.huggingfaceToken` (`value:` or `secretKeyRef:`) | Env var (chart Secret or your Secret) |
| `cors.origins` | `efficientai.config.cors.origins` | ConfigMap (verbatim) |
| `api.prefix` / `key_header` / `rate_limit_per_minute` | `efficientai.config.api.*` | ConfigMap (verbatim) |
| `auth.providers` / `auth.local_password.*` | `efficientai.config.auth.*` | ConfigMap (verbatim) |
| `auth.local_password.cookie_session.*` | `efficientai.config.auth.local_password.cookie_session` | ConfigMap — default `secure: false` for dev; **`secure: true`** behind HTTPS ([self-host guide](../../docs/self-host-security.md)) |
| `security.*` (CSP, HSTS, `trusted_hosts`, `public_base_url`) | `efficientai.config.security.*` | ConfigMap (verbatim) |
| `operational.public` / `operational.trusted_ips` / `operational.health_*` | `efficientai.config.operational.*` | ConfigMap — org-specific CIDRs only; see [trusted IPs](../../docs/self-host-security.md#operational-trusted-ips) |
| `telephony.recording_url_allowed_host_suffixes` | `efficientai.config.telephony.*` | ConfigMap — optional custom SSRF allowlist suffixes |
| `judge_alignment.enabled` / `csv_max_rows` | `efficientai.config.judge_alignment.*` | ConfigMap (verbatim) |
| `workers.*` (fair-share import/eval limits) | `efficientai.config.workers.*` | ConfigMap (verbatim) |
| `observability.loki.*` | `efficientai.config.observability.loki.*` | ConfigMap (verbatim — point `url` at an external Loki) |
| `EFFICIENTAI_LICENSE` | `efficientai.license` (`value:` or `secretKeyRef:`) | Env var (chart Secret or your Secret) |
| `DB_CATALOG_URL` / `DB_SHARD_ENTRIES` / `DB_SHARDING_ENABLED` | `additionalEnv` on web, worker, workerImports (from a Secret) | Env vars — required for data-plane sharding; see [database sharding guide](../../docs/database-sharding-and-workers.md) |

### Adding a new secret

1. Add a value/secretKeyRef block under `efficientai.<yourName>` in `values.yaml`.
2. Add one line to `efficientai.appEnvBlock` in `templates/_helpers.tpl`:
   ```
   {{- include "efficientai.secretValueEnv" (dict "root" . "cfg" .Values.efficientai.yourName "envName" "YOUR_ENV") }}
   ```
3. Add a key in `templates/secret.yaml`'s `stringData` block guarded by the same `$hasYourName` check pattern as the existing fields (it'll only render when the user gives an inline `value:`).
4. The app should read `YOUR_ENV` from the environment (Pydantic Settings or `os.environ`). **Do not** render `${YOUR_ENV}` into `config.yml` — the YAML loader treats it as a literal string.

### Adding a new non-secret config field

Just add it under `efficientai.config.*` — no template change needed. It flows through `toYaml` into the rendered `config.yml`.

### Components (`efficientai.web`, `efficientai.worker`, `efficientai.workerImports`, `efficientai.beat`, `efficientai.workerUsage`)

Every component exposes the same surface:

| Key | Default | Notes |
|---|---|---|
| `replicaCount` | `1` | Ignored when `autoscaling.enabled: true` or `keda.enabled: true`. |
| `command` | sensible default per component | Overridable container `command`. |
| `resources` | `{}` | Standard `requests`/`limits`. |
| `autoscaling.enabled` | `false` | When true, creates an `HPA` v2. |
| `autoscaling.minReplicas` / `maxReplicas` / `targetCPUUtilizationPercentage` | — | HPA params. |
| `pdb.enabled` | `false` | When true, creates a `PodDisruptionBudget`. |
| `pdb.minAvailable` / `pdb.maxUnavailable` (web only) | `1` / `null` | — |
| `deployment.strategy` | `{}` | E.g. `{ type: RollingUpdate, rollingUpdate: { maxSurge: 25%, maxUnavailable: 25% } }`. |
| `pod.annotations` / `pod.labels` | `{}` | Added to the pod template. |
| `pod.nodeSelector` / `pod.tolerations` / `pod.affinity` | `{}` | Standard scheduling. |
| `pod.topologySpreadConstraints` | `[]` | Pass-through. |
| `pod.securityContext` / `containerSecurityContext` | `{}` | Pod / container security context. |
| `hostAliases` | `[]` | Added to pod spec. |
| `additionalEnv` | `[]` | Raw env list appended after the chart's env block (last write wins). |
| `extraVolumes` / `extraVolumeMounts` | `[]` | For custom mounts (e.g. TLS certs). |

#### Web-only

| Key | Default |
|---|---|
| `efficientai.web.service.type` | `ClusterIP` |
| `efficientai.web.service.port` | `8000` |
| `efficientai.web.ingress.enabled` | `false` |
| `efficientai.web.ingress.className` | `""` |
| `efficientai.web.ingress.annotations` | `{}` |
| `efficientai.web.ingress.hosts` | one default host |
| `efficientai.web.ingress.tls` | `[]` |
| `efficientai.web.probes.liveness` / `probes.readiness` | HTTP `/health` and `/health/ready` on port `8000` (override readiness to `/health` for pre–PR #124 images — [`examples/chart-without-pr124-app.yaml`](../../examples/chart-without-pr124-app.yaml)) |

#### Database migrations (`efficientai.migrateJob`)

Optional one-off Job (`templates/migrate/job.yaml`) with the same Postgres/Redis/app env as web, plus **`efficientai.web.extraVolumes` / `extraVolumeMounts` / `additionalEnv`** for external DB TLS. Render with `--set efficientai.migrateJob.enabled=true --set efficientai.migrateJob.includeInRelease=true --set efficientai.migrateJob.suffix=UNIQUE -s templates/migrate/job.yaml` (not via normal `helm upgrade`). See [`docs/self-host-security.md`](../../docs/self-host-security.md).

#### Worker-only

| Key | Default |
|---|---|
| `efficientai.worker.queues` | `""` (no `--queues`; drains all queues when worker-imports is disabled) |
| `efficientai.worker.concurrency` | `0` (omit `--concurrency` unless set > 0) |

When `efficientai.workerImports.enabled=true` and `efficientai.worker.command` is empty, set `efficientai.worker.queues` / `.concurrency` to split pools (docker-compose default: `celery,audio-metrics` @ `8`). When worker-imports is disabled, leave both empty so the default worker continues draining every queue.

Celery drains worker-imports queues **in order**: `imports` → `diarization` → `eval-control` → `evaluations`. The `eval-control` queue handles cancel, retry, and materialize operations for eval jobs.

#### Worker-imports-only

| Key | Default |
|---|---|
| `efficientai.workerImports.enabled` | `true` |
| `efficientai.workerImports.queues` | `imports,diarization,eval-control,evaluations` |
| `efficientai.workerImports.pool` | `""` (omit `--pool`; set to `threads` for I/O-bound work) |
| `efficientai.workerImports.concurrency` | `8` |
| `efficientai.workerImports.spreadAcrossNodes` | `false` (release-scoped host spread when `true`) |
| `efficientai.workerImports.keda.enabled` | `false` (mutually exclusive with `autoscaling.enabled`) |
| `efficientai.workerImports.keda.minReplicaCount` / `maxReplicaCount` | `8` / `20` |
| `efficientai.workerImports.keda.listLength` | `32` (target queued tasks per pod; match `concurrency`) |
| `efficientai.workerImports.keda.pollingInterval` / `cooldownPeriod` | `15` / `120` |
| `efficientai.workerImports.keda.queues` | `[]` (default: split `workerImports.queues`) |
| `efficientai.workerImports.keda.redis.address` | `""` (default: in-cluster FQDN or `redis.host:port`) |

If `efficientai.workerImports.command` is left empty, the chart builds `eai worker …` when `edition: oss` or `celery -A efficientai_enterprise.worker worker … -E` when `edition: enterprise`. The web `command` in values must match your edition (`eai start` vs `uvicorn efficientai_enterprise.main:app`). See [docs/editions.md](../../docs/editions.md).

For a 256-thread import/eval pool on GKE with queue-depth autoscaling, use [examples/gke/values-gke-high-concurrency.yaml](../../examples/gke/values-gke-high-concurrency.yaml) (8 pods × 32 threads, KEDA to 20 pods). Install the KEDA operator first: `make keda-install`.

Scale `efficientai.config.workers.eval_global_inflight_limit` to roughly **worker-imports replicas × concurrency**. Full sharding and worker-limit guidance: [docs/database-sharding-and-workers.md](../../docs/database-sharding-and-workers.md).

#### Beat-only

| Key | Default |
|---|---|
| `efficientai.beat.enabled` | `true` |
| `efficientai.beat.replicaCount` | `1` (**must stay 1** — Celery Beat is not HA-safe) |
| `efficientai.beat.platformQueue` | `platform` |
| `efficientai.beat.platformConcurrency` | `2` |
| `efficientai.beat.terminationGracePeriodSeconds` | `60` |
| `efficientai.beat.deployment.strategy` | `{ type: Recreate }` — avoids two Beat schedulers during rollouts |

If `efficientai.beat.command` is left empty, the chart runs Celery Beat plus a co-located platform queue worker in one container (`app.workers.celery_app` when `edition: oss`, `efficientai_enterprise.worker` when `edition: enterprise`). Do not enable HPA or scale beat beyond one replica.

#### Worker-usage-only

| Key | Default |
|---|---|
| `efficientai.workerUsage.enabled` | `true` |
| `efficientai.workerUsage.queues` | `usage` |
| `efficientai.workerUsage.pool` | `threads` |
| `efficientai.workerUsage.concurrency` | `4` |
| `efficientai.workerUsage.resources.requests` | `cpu: 100m`, `memory: 256Mi` (required baseline for CPU HPA) |
| `efficientai.workerUsage.autoscaling.enabled` | `false` |
| `efficientai.workerUsage.autoscaling.minReplicas` / `maxReplicas` / `targetCPUUtilizationPercentage` | `1` / `5` / `70` |

If `efficientai.workerUsage.command` is left empty, the chart builds `eai worker …` when `edition: oss` or `celery -A efficientai_enterprise.worker worker … -E` when `edition: enterprise`.

When `efficientai.workerUsage.autoscaling.enabled=true`, the chart omits `spec.replicas` on the Deployment and creates a CPU `HorizontalPodAutoscaler` (same pattern as `efficientai.worker`). **`resources.requests.cpu` must be set** (chart default `100m`); template render fails if CPU autoscaling is enabled without it.

### Postgres (`postgresql.*`)

| Key | Default | Notes |
|---|---|---|
| `postgresql.deploy` | `true` | Set `false` to skip the Bitnami subchart and use an external Postgres. |
| `postgresql.host` | `""` | Required when `deploy: false`. |
| `postgresql.port` | `5432` | — |
| `postgresql.auth.username` | `efficientai` | — |
| `postgresql.auth.database` | `efficientai` | — |
| `postgresql.auth.password` | `""` | Inline password (rendered into the chart secret). |
| `postgresql.auth.existingSecret` | `""` | Name of a user-managed secret holding the password. |
| `postgresql.auth.secretKeys.userPasswordKey` | `password` | Key inside `existingSecret`. |
| `postgresql.primary.persistence.enabled` | `true` | — |
| `postgresql.primary.persistence.size` | `8Gi` | — |
| `postgresql.primary.persistence.storageClass` | `""` | — |

### Redis (`redis.*`)

| Key | Default | Notes |
|---|---|---|
| `redis.deploy` | `true` | Set `false` to use external Redis (standalone or cluster). |
| `redis.host` | `""` | Required when `deploy: false` and `cluster.enabled: false`. |
| `redis.port` | `6379` | — |
| `redis.architecture` | `standalone` | — |
| `redis.auth.enabled` | `false` | — |
| `redis.auth.password` | `""` | Inline password. |
| `redis.auth.existingSecret` | `""` | User-managed secret. |
| `redis.auth.existingSecretPasswordKey` | `password` | — |
| `redis.cluster.enabled` | `false` | Cluster mode requires `deploy: false`. |
| `redis.cluster.nodes` | `[]` | List of `host:port`. |
| `redis.tls.enabled` | `false` | — |

### External S3 (`s3.*`)

| Key | Default |
|---|---|
| `s3.enabled` | `true` |
| `s3.bucket` | `voiceai-evals-test` |
| `s3.region` | `us-east-1` |
| `s3.endpoint` | `""` (AWS S3) |
| `s3.forcePathStyle` | `false` |
| `s3.prefix` | `audio/` |
| `s3.accessKeyId` | `value: ""` / `secretKeyRef:` |
| `s3.secretAccessKey` | `value: ""` / `secretKeyRef:` |

### External GCS (`gcs.*`)

Enable this for native Google Cloud Storage. On GKE, use Workload Identity so the pod receives Application Default Credentials from its annotated Kubernetes ServiceAccount. Do not enable S3 and GCS at the same time.

| Key | Default |
|---|---|
| `gcs.enabled` | `false` |
| `gcs.bucket` | `""` |
| `gcs.projectId` | `""` |
| `gcs.prefix` | `audio/` |

## Examples

See [../../examples/](../../examples/) for ready-to-use overlays. GKE + GCS: [examples/gke/values-gcs.yaml](../../examples/gke/values-gcs.yaml).

For GCS + Loki + Prometheus + Grafana on GKE, follow [../../docs/gke-gcs-observability.md](../../docs/gke-gcs-observability.md).
