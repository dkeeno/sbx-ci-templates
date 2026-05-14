# sbx-ci-templates

Reusable GitHub Actions workflows for the **sbx EKS sandbox** project. All apps in `dkeeno/sbx-*` repos `use:` workflows from here so CI logic lives in one place.

GitHub Actions equivalent of GitLab's `include:` + `extends:` template pattern.

---

## Workflows

| File | Purpose |
|---|---|
| `.github/workflows/build-and-push.yml` | Reusable — build a Docker image, push to ECR. Auths to AWS via OIDC. |
| `.github/workflows/ci.yml` | Internal — runs `actionlint` on PRs to catch syntax errors before tagging. |

---

## How to consume `build-and-push.yml` from an app repo

In the app repo's own `.github/workflows/build.yml`:

```yaml
name: build

on:
  pull_request:
    paths:
      - '**.go'
      - 'go.mod'
      - 'Dockerfile'
      - 'index.html'
      - '.github/workflows/**'
  push:
    branches: [main]
    paths:
      - '**.go'
      - 'go.mod'
      - 'Dockerfile'
      - 'index.html'
      - '.github/workflows/**'

jobs:
  build:
    uses: dkeeno/sbx-ci-templates/.github/workflows/build-and-push.yml@v1.0.0
    with:
      image_name: online-shop          # ← only required input; everything else has defaults
    secrets:
      aws_role_arn: ${{ secrets.AWS_ROLE_ARN }}
```

That's the entire CI for an app. Two `paths:` blocks (one per `pull_request` / `push`), one `jobs.build` calling the reusable workflow with `image_name`.

---

## What you get

| Trigger | What happens |
|---|---|
| `pull_request` | docker build (validates Dockerfile + compile). NO push to ECR. |
| `push` to `main` | docker build + push two tags to ECR: `<image_name>-<8-char-sha>` + `<image_name>-latest` |

Image lands at: `<account>.dkr.ecr.us-east-1.amazonaws.com/sbx-images:<image_name>-<sha>`

Single-ECR-repo convention (HARD RULE). Per-app discrimination is in the tag prefix, not in separate ECR repos.

ArgoCD Image Updater (running in EKS) picks up the new tag within ~2 min and commits the bump to the gitops repo. ArgoCD then syncs and rolls the pods.

---

## Inputs reference

| Input | Required? | Default | Notes |
|---|---|---|---|
| `image_name` | yes | — | ECR namespace/image, e.g. `online-shop`. Full path: `<reg>/sbx-images/<image_name>` |
| `aws_region` | no | `us-east-1` | Single-region project; only override if you fork |
| `dockerfile` | no | `Dockerfile` | Path relative to repo root |
| `context` | no | `.` | Build context relative to repo root |

## Secrets reference

| Secret | Required? | Notes |
|---|---|---|
| `aws_role_arn` | yes | IAM role ARN (e.g. `arn:aws:iam::784916389752:role/sbx-github-actions`). Caller passes from its own `AWS_ROLE_ARN` repo secret (managed by Terraform in `github-terraform-aws/bootstrap/`). |

---

## Versioning

App repos pin by **tag**, never `@main`:

```yaml
uses: dkeeno/sbx-ci-templates/.github/workflows/build-and-push.yml@v1.0.0   # ← good
uses: dkeeno/sbx-ci-templates/.github/workflows/build-and-push.yml@main     # ← bad — silent breakage on every template change
```

When this template changes:
1. Open a PR — `actionlint` runs via `ci.yml`
2. Merge to main
3. Tag a new version: `git tag -a v1.1.0 -m "..." && git push origin v1.1.0`
4. Bump callers individually — they opt in by changing `@v1.0.0` → `@v1.1.0`

Semver convention:
- **Patch** (v1.0.x): bug fix, no behavior change for existing callers
- **Minor** (v1.x.0): new optional input, opt-in features
- **Major** (vX.0.0): removed input, changed default behavior, broken contract

---

## Why a separate template repo?

- DRY — one `build-and-push.yml`, three apps reuse it (online-shop, art-gallery, future apps)
- Version control — bump-then-opt-in via tag, not "main updated, surprise broken builds"
- Single review surface for CI security + compliance changes (OIDC role, image registry)
- Consistent log shape across all apps (helps when reading 10+ workflow runs at once)

GitLab equivalent: `sbx-ci-templates/build-templates/build-and-push.yml` in `gitlab-terraform-gcp/`. Same pattern, different syntax.

---

## Related

- Bootstrap stack: `github-terraform-aws/bootstrap/` — creates this repo + the IAM role + the per-repo `AWS_ROLE_ARN` secret
- Beginner walkthrough: `IMPORTANT-FILES/Github-important-files/03-github-actions-vs-gitlab-ci.md`
