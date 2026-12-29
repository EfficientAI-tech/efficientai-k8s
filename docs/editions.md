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

```bash
# Open source (public GHCR) — chart appVersion defaults to 2.0.0
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/opensource-ghcr.yaml \
  --set efficientai.secretKey.value="$(openssl rand -hex 32)" \
  --set postgresql.auth.password="$(openssl rand -hex 16)"

# Enterprise ECR (create pull secret first; see enterprise-images.md)
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/enterprise-ecr.yaml \
  -f my-secrets.yaml \
  --set postgresql.auth.password="$(openssl rand -hex 16)"
```

## Chart defaults

`values.yaml` defaults to **`edition: oss`** and public GHCR image names. Chart `appVersion` is **2.0.0** (open-source). Enterprise tags (e.g. `0.1.0`) are set only in enterprise overlays.

Enterprise customers should not rely on chart defaults: use `enterprise-ecr.yaml` (or your own values) with your registry host, tags, license secret, and `global.imagePullSecrets`.

## Switching edition

Set `efficientai.edition` to `oss` or `enterprise` and align all three:

1. `efficientai.image.registry` / `repository` / `tag`
2. `efficientai.web.command`
3. Worker pools: when `workerImports.enabled=true`, set `efficientai.worker.queues` and `.concurrency` for the split-pool layout (both overlays include `celery,audio-metrics` @ `8`).

Worker, worker-imports, beat, and worker-usage commands are generated from `edition` unless you set each component's `command` explicitly.

With in-cluster Postgres (`postgresql.deploy: true`), you must set `postgresql.auth.password` or `postgresql.auth.existingSecret` so the chart can render `POSTGRES_PASSWORD`.