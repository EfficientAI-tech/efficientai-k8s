# Open source vs enterprise

One Helm chart supports both editions. Choose an overlay or set `efficientai.edition` plus matching images and commands.

| | Open source (`oss`) | Enterprise (`enterprise`) |
| --- | --- | --- |
| **Values overlay** | [`examples/opensource-ghcr.yaml`](../examples/opensource-ghcr.yaml) | [`examples/enterprise-ecr.yaml`](../examples/enterprise-ecr.yaml) or [`enterprise-ghcr.yaml`](../examples/enterprise-ghcr.yaml) |
| **Images** | `ghcr.io/efficientai-tech/efficientai-{api,worker}` | Private ECR or GHCR enterprise repos (see [enterprise-images.md](./enterprise-images.md)) |
| **Web process** | `eai start --config /app/config.yml …` | `uvicorn efficientai_enterprise.main:app …` |
| **Workers** | `eai worker …` (beat / worker-usage / worker-imports included) | `celery -A efficientai_enterprise.worker … -E` on all Celery pods |
| **License** | Not required | `efficientai.license` (JWT) |

## Install

Generate secrets **once** and reuse the same file on every `helm upgrade`. Regenerating `postgresql.auth.password` updates the Kubernetes Secret, but Bitnami Postgres keeps the password from first volume init, so new pods fail to log in.

Write `my-secrets.yaml` with a restrictive umask so other local users cannot read the keys. The file is gitignored; do not commit it.

```bash
# First install only — keep my-secrets.yaml for later upgrades
umask 077
cat > my-secrets.yaml <<EOF
efficientai:
  secretKey:
    value: "$(openssl rand -hex 32)"
  encryptionKey:
    value: "$(openssl rand -hex 32)"
postgresql:
  auth:
    password: "$(openssl rand -hex 16)"
EOF
chmod 600 my-secrets.yaml

# Open source (public GHCR) — chart appVersion defaults to 2.0.0
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/opensource-ghcr.yaml \
  -f my-secrets.yaml
```

Enterprise overlays set `efficientai.license.secretKeyRef` to `efficientai-license`. The chart marks that reference **optional**, so pods start even if the Secret is missing; licensed features stay disabled until you create it. Do **not** also put an inline `license.value` in `my-secrets.yaml` when using these overlays or `examples/gke/values-gcs.yaml`: Helm merges maps, and `secretKeyRef` wins, so the inline JWT is ignored.

```bash
kubectl create namespace efficientai --dry-run=client -o yaml | kubectl apply -f -
kubectl -n efficientai create secret generic efficientai-license \
  --from-file=jwt=./license.jwt

# my-secrets.yaml: app keys + Postgres password only (see OSS recipe above)
# Create pull secrets first (see enterprise-images.md), then:
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/enterprise-ecr.yaml \
  -f my-secrets.yaml
```

GKE installs that use `examples/gke/values-gcs.yaml` already reference `efficientai-license`. Create that Secret (see the GKE guide) and do not add an inline license on top.

Without a license Secret (or an inline value when no `secretKeyRef` is set), licensed features stay disabled. Pods still start because `EFFICIENTAI_LICENSE` is optional.

On later upgrades, pass the **same** `-f my-secrets.yaml` (or `--reuse-values` plus only the fields you intend to change). Do not run `openssl rand` again for an existing Postgres volume.

## Chart defaults

`values.yaml` defaults to **`edition: oss`** and public GHCR image names. Chart `appVersion` is **2.0.0** (open-source). Enterprise tags (e.g. `0.1.0`) are set only in enterprise overlays.

Enterprise customers should not rely on chart defaults: use `enterprise-ecr.yaml` (or your own values) with your registry host, tags, license secret, and `global.imagePullSecrets`.

## Switching edition

Set `efficientai.edition` to `oss` or `enterprise` and align all three:

1. `efficientai.image.registry` / `repository` / `tag`
2. `efficientai.web.command`
3. Worker pools: when `workerImports.enabled=true`, set `efficientai.worker.queues` and `.concurrency` for the split-pool layout (both overlays include `celery,audio-metrics` @ `8`).

Worker, worker-imports, beat, and worker-usage commands are generated from `edition` unless you set each component's `command` explicitly.

With in-cluster Postgres (`postgresql.deploy: true`), you must set `postgresql.auth.password` or `postgresql.auth.existingSecret` so the chart can render `POSTGRES_PASSWORD`. Persist that password for the life of the database volume.