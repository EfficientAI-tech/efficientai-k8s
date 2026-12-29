# Open source vs enterprise

One Helm chart supports both editions. Choose an overlay or set `efficientai.edition` plus matching images and commands.

| | Open source (`oss`) | Enterprise (`enterprise`) |
| --- | --- | --- |
| **Values overlay** | [`examples/opensource-ghcr.yaml`](../examples/opensource-ghcr.yaml) | [`examples/enterprise-ecr.yaml`](../examples/enterprise-ecr.yaml) |
| **Images** | `ghcr.io/efficientai-tech/efficientai-{api,worker}` | Private ECR or GHCR enterprise repos (see [enterprise-images.md](./enterprise-images.md)) |
| **Web process** | `eai start --config /app/config.yml …` | `uvicorn efficientai_enterprise.main:app …` |
| **Workers** | `eai worker --config /app/config.yml …` | `celery -A efficientai_enterprise.worker worker … -E` |
| **License** | Not required | `efficientai.license` (JWT) |

## Install

```bash
# Open source (public GHCR)
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/opensource-ghcr.yaml \
  --set efficientai.secretKey.value="$(openssl rand -hex 32)"

# Enterprise (private registry — configure pull secrets first)
helm upgrade --install efficientai charts/efficientai -n efficientai --create-namespace \
  -f examples/enterprise-ecr.yaml \
  -f my-secrets.yaml
```

## Chart defaults

`values.yaml` defaults to **`edition: oss`** and public GHCR image names. The chart `appVersion` tracks a recent OSS release tag; pin `efficientai.image.*.tag` in your overlay.

Enterprise customers should not rely on chart defaults: use `enterprise-ecr.yaml` (or your own values) with your registry host, tags, license secret, and `global.imagePullSecrets`.

## Switching edition

Set `efficientai.edition` to `oss` or `enterprise` and align all three:

1. `efficientai.image.registry` / `repository` / `tag`
2. `efficientai.web.command`
3. Worker pools: when `workerImports.enabled=true`, set `efficientai.worker.queues` and `.concurrency` for the split-pool layout (both overlays include `celery,audio-metrics` @ `8`).

Worker and worker-imports commands are generated from `edition` unless you set `efficientai.worker.command` or `efficientai.workerImports.command` explicitly.