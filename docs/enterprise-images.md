# Enterprise container images

Use this guide with **`efficientai.edition: enterprise`**. The chart defaults to the
open-source edition on public GHCR; see [editions.md](./editions.md).

Enterprise features require a valid `EFFICIENTAI_LICENSE` and registry access to
private `efficientai-enterprise-{api,worker}` images.

Release publishing (merges to `efficientAI-enterprise` `main`) pushes the same
tags to **GitHub Container Registry** and **Amazon ECR**. See
[`efficientAI-enterprise/docs/enterprise-install.md`](https://github.com/EfficientAI-tech/efficientAI-enterprise/blob/main/docs/enterprise-install.md).

## Quick start overlays

| Registry | Values file |
| --- | --- |
| Amazon ECR | [`examples/enterprise-ecr.yaml`](../examples/enterprise-ecr.yaml) |
| GHCR | [`examples/enterprise-ghcr.yaml`](../examples/enterprise-ghcr.yaml) |

Both set `edition: enterprise`, enterprise web command, worker pool split,
`imagePullSecrets`, and `efficientai.license.secretKeyRef` for
`efficientai-license`. The license env is optional: pods start without the
Secret, and gated features stay off until you create it
(see [editions.md](./editions.md)).
Replace registry host / tags for your account.

## Image names and tags

| Component | Image repository (under your registry host) | Tag |
| --------- | --------------------------------------------- | --- |
| API (web) | `efficientai-enterprise-api` | `efficientai.image.api.tag` (not chart `appVersion`) |
| Worker / worker-imports / beat / worker-usage | `efficientai-enterprise-worker` | same as API tag |
| Harbor (optional) | `efficientai-enterprise-worker` | `<base-tag>-harbor` |

Published enterprise tags look like `0.1.0`, `0.1`, and `latest`. Harbor worker
tags are `0.1.0-harbor`, `latest-harbor`, etc.

Example ECR values (host is customer-specific):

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
2. Create the namespace and an `imagePullSecret`, then reference it from
   `global.imagePullSecrets`:

```bash
kubectl create namespace efficientai --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret docker-registry efficientai-ecr \
  --docker-server=211125345101.dkr.ecr.ap-south-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-1)" \
  --namespace efficientai
```

```yaml
global:
  imagePullSecrets:
    - name: efficientai-ecr
```

On EKS, the **kubelet** pulls images with the **EC2 node / instance role**, not the
pod's IRSA role. Attach the ECR pull policy to that node role. IRSA on the
EfficientAI ServiceAccount does not authenticate image pulls.

Minimum actions:

- `ecr:GetAuthorizationToken` on `Resource: "*"` (account-wide, not per-repo)
- On each enterprise repository ARN:
  `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`

Optional for tag discovery: `ecr:DescribeImages` on the repository ARNs.

See [ECR on EKS](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html).

### GitHub Container Registry

Use [`examples/enterprise-ghcr.yaml`](../examples/enterprise-ghcr.yaml) — do not
reuse the open-source GHCR defaults with enterprise repository names only.

Create a pull secret with a GitHub PAT that has `read:packages` for
`EfficientAI-tech/efficientAI-enterprise`, then set `global.imagePullSecrets`.
Supply `postgresql.auth.password` (or `existingSecret`) in `my-secrets.yaml` the
same way as the ECR overlay; reuse that file on upgrades.

## Process entrypoints

When `edition: enterprise`, the chart uses `efficientai_enterprise.worker` for
all Celery processes (not public `eai` / `app.workers.celery_app`):

- **web:** `uvicorn efficientai_enterprise.main:app` (set in overlay)
- **worker / worker-imports / worker-usage:** `celery -A efficientai_enterprise.worker worker … -E`
- **beat:** Celery Beat plus co-located `platform` queue worker (same app module)

`/app/config.yml` is still mounted from the chart ConfigMap; database, Redis, and
secrets are injected as environment variables as before.

## Upgrading

Re-apply the same values files you used at install time, then bump image tags:

```bash
helm upgrade efficientai charts/efficientai -n efficientai \
  -f examples/enterprise-ecr.yaml \
  -f my-secrets.yaml \
  --set efficientai.image.api.tag=0.2.0 \
  --set efficientai.image.worker.tag=0.2.0
# Re-apply the overlay so efficientai.license.secretKeyRef stays set.
# my-secrets.yaml must keep the original postgresql.auth.password.
```

Use the same semver tag published to your registry. Cross-account tag checks must
target EfficientAI's registry ID:

```bash
aws ecr describe-images --region ap-south-1 \
  --registry-id 211125345101 \
  --repository-name efficientai-enterprise-api \
  --query 'imageDetails[*].imageTags'
```

Repeat for `efficientai-enterprise-worker`. Requires `ecr:DescribeImages` on those
repositories (separate from pull-only access).