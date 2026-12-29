# Enterprise container images

The Helm chart deploys the **private EfficientAI Enterprise** edition. Images are
not pulled from the public `efficientAI` GHCR repos. Enterprise features require
a valid `EFFICIENTAI_LICENSE` **and** registry access to the private images.

Release publishing (merges to `efficientAI-enterprise` `main`) pushes the same
tags to **GitHub Container Registry** and **Amazon ECR**. See
[`efficientAI-enterprise/docs/enterprise-install.md`](https://github.com/EfficientAI-tech/efficientAI-enterprise/blob/main/docs/enterprise-install.md).

## Image names and tags

| Component | Image repository (under your registry host) | Tag |
| --------- | --------------------------------------------- | --- |
| API (web) | `efficientai-enterprise-api` | `efficientai.image.api.tag` or chart `appVersion` |
| Worker / worker-imports | `efficientai-enterprise-worker` | same as API tag |
| Harbor (optional, not in chart by default) | `efficientai-enterprise-worker` | `<base-tag>-harbor` |

Published release tags look like `0.1.0`, `0.1`, and `latest`. Harbor worker
tags are `0.1.0-harbor`, `latest-harbor`, etc. Set **one base tag** in values;
do not append `-harbor` to the main worker tag unless you intend to run only the
Harbor image.

Use [`examples/enterprise-ecr.yaml`](../examples/enterprise-ecr.yaml) (sets `edition: enterprise`, web command, and pull secrets). Replace the registry host with the one provisioned for your AWS account and region:

```yaml
efficientai:
  edition: enterprise
  image:
    registry: "<account-id>.dkr.ecr.<region>.amazonaws.com"
    api:
      repository: efficientai-enterprise-api
      tag: "0.1.0"
    worker:
      repository: efficientai-enterprise-worker
      tag: "0.1.0"
```

## Registry authentication

### Amazon ECR

1. EfficientAI grants your AWS account (or IAM role used by the cluster) **pull**
   access on the enterprise ECR repositories (repository policy on both repos).
2. Create an `imagePullSecret` and reference it from `global.imagePullSecrets`:

```bash
aws ecr get-login-password --region ap-south-1 \
  | kubectl create secret docker-registry efficientai-ecr \
      --docker-server=211125345101.dkr.ecr.ap-south-1.amazonaws.com \
      --docker-username=AWS \
      --docker-password-stdin \
      --namespace efficientai
```

```yaml
global:
  imagePullSecrets:
    - name: efficientai-ecr
```

On EKS, you can instead attach an IAM policy allowing `ecr:GetAuthorizationToken`
and `ecr:BatchGetImage` on the enterprise repositories to the node/instance role
and use [ECR credential helpers](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html)
so pods pull without a static secret.

### GitHub Container Registry

Customers may use GHCR instead of ECR:

```yaml
efficientai:
  image:
    registry: ghcr.io
    api:
      repository: efficientai-tech/efficientai-enterprise-api
    worker:
      repository: efficientai-tech/efficientai-enterprise-worker
```

Create a pull secret with a GitHub PAT that has `read:packages` for
`EfficientAI-tech/efficientAI-enterprise`, then set `global.imagePullSecrets`.

## Process entrypoints

The chart starts enterprise entrypoints (not public `eai start` / `app.workers.celery_app`):

- **web:** `uvicorn efficientai_enterprise.main:app`
- **worker / worker-imports:** `celery -A efficientai_enterprise.worker worker …`

`/app/config.yml` is still mounted from the chart ConfigMap; database, Redis, and
secrets are injected as environment variables as before.

## Upgrading

After a new enterprise release is published, bump tags and upgrade:

```bash
helm upgrade efficientai charts/efficientai -n efficientai \
  --set efficientai.image.api.tag=0.2.0 \
  --set efficientai.image.worker.tag=0.2.0
```

Use the same semver tag published to your registry; confirm with:

```bash
aws ecr describe-images --region ap-south-1 \
  --repository-name efficientai-enterprise-api \
  --query 'imageDetails[*].imageTags'
```