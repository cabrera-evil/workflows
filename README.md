<!--

********************************************************************************

WARNING:

    DO NOT EDIT "workflows/README.md"

    IT IS PARTIALLY AUTO-GENERATED

    (based on reusable workflow files and usage examples)

********************************************************************************

-->

# Quick reference

- **Maintained by**:  
  [Douglas Cabrera](https://github.com/cabrera-evil)

- **Where to get help**:  
  [GitHub Issues](https://github.com/cabrera-evil/workflows/issues)

# What is workflows?

**workflows** is a curated collection of reusable GitHub Actions workflows designed to standardize CI/CD pipelines across multiple repositories. Each workflow is modular, version-controlled, and production-ready, making it easy to compose consistent automation logic for testing, building, deploying, and more.

These workflows follow GitHub’s [reusable workflow model](https://docs.github.com/en/actions/using-workflows/reusing-workflows) and are designed for flexibility, extensibility, and easy integration.

# How to use these workflows

In any repository where you want to reuse a workflow:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [master]

jobs:
  analyze:
    uses: cabrera-evil/workflows/.github/workflows/code-analysis.yaml@master
    secrets: inherit
```

> Replace `code-analysis.yaml` with the workflow you want to use.
> Pin to a specific commit or tag in production environments. Internal composite references
> are `@master`; to pin, replace them in the workflows with the same tag or SHA.

# Available workflows

| Workflow File                | Purpose                                                            |
| ---------------------------- | ------------------------------------------------------------------ |
| `code-analysis.yaml`         | Run static analysis (e.g., ESLint, TypeScript, format checks)      |
| `container-analysis.yaml`    | Analyze Dockerfile or image vulnerabilities using Trivy            |
| `deploy-dokploy.yaml`        | Deploy applications to servers using Dokploy webhook               |
| `deploy-helm.yaml`           | Deploy Helm charts to Kubernetes clusters                          |
| `deploy-k8s.yaml`            | Apply raw Kubernetes manifests using `kubectl`                     |
| `deploy-vercel.yaml`         | Trigger Vercel deployment using token and team/project info        |
| `deps-analysis.yaml`         | Analyze dependencies using tools like `npm audit`, `osv-scanner`   |
| `notify-status-discord.yaml` | Send job status notifications to Discord via webhook               |
| `prisma-migrate.yaml`        | Run Prisma database migrations                                     |
| `publish-docker.yaml`        | Build and push Docker images to Docker Hub or any registry         |
| `publish-npm.yaml`           | Publish JavaScript packages to NPM registry                        |
| `register-deployment.yaml`   | Register a deployment in GitHub to be tracked in UI/metrics        |
| `semantic-release.yaml`      | Automate versioning and changelog generation with semantic-release |
| `set-deployment-status.yaml` | Mark a deployment as success/failure in GitHub                     |
| `set-environment.yaml`       | Set dynamic environment variables at runtime or per context        |

> Each workflow is self-documented via `inputs:` and `secrets:` in the YAML header.

## Common overrides

Every input below is optional; see each workflow's `inputs:` for the full list.

| Need                                   | Workflow                  | Inputs                                                                  |
| -------------------------------------- | ------------------------- | ----------------------------------------------------------------------- |
| npm or yarn instead of pnpm            | Node workflows            | none, detected from the lockfile                                        |
| App in a subfolder, other Node version | Node workflows            | `working_directory`, `node_version`                                     |
| Other build command, or no build       | Vercel, npm, release      | `build_command` (empty skips it)                                        |
| Another registry, one platform         | `publish-docker.yaml`     | `registry`, `image`, `platforms`, `dockerfile`, `context`, `target`     |
| Build without pushing                  | `publish-docker.yaml`     | `push: false`                                                           |
| Your own chart                         | `deploy-helm.yaml`        | `chart`, `chart_repo_url` (empty for local/OCI), `values_file`          |
| Exact namespace, other image value     | `deploy-helm.yaml`        | `namespace_suffix: false`, `image_tag_key`, `extra_args`, `timeout`     |
| Manifests elsewhere, with or without kustomize | `deploy-k8s.yaml` | `manifests_path`, `image`                                               |
| Other branch or naming conventions     | `set-environment.yaml`    | `production_branches`, `staging_branches`, `namespace`, `release_name`  |

Node workflows are `deps-analysis`, `prisma-migrate`, `deploy-vercel`, `semantic-release`, `publish-npm` and
`expo-build-apk`. Pushing to `ghcr.io` needs `permissions: packages: write` in the calling job.

## Environments

`set-environment.yaml` picks the environment from the ref and event:

| Run                                   | `environment` | Lifetime           |
| ------------------------------------- | ------------- | ------------------ |
| A branch in `production_branches`     | `production`  | long-lived         |
| A branch in `staging_branches`        | `staging`     | long-lived         |
| A pull request, or any other branch   | `preview`     | throwaway (canary) |

The name is also the default Infisical environment slug and the `deploy-helm` namespace suffix. To deploy a
pull request, publish its image first: `publish-docker.yaml` tags it `pr-<number>` and `sha-<head commit>`.
All pull requests share one `preview` namespace and release, so pass your own `release_name` to keep them apart.
Use the `pull_request` event: `pull_request_target` builds the base branch. A pushed pull request image is
built from the head commit, unless you pass your own `context`.

## Pipeline secrets

Scan, build and release workflows read plain GitHub secrets. To manage them in Infisical, add a
[GitHub Secret Sync](https://infisical.com/docs/integrations/secret-syncs/github) from a pipeline folder
(e.g. `/ci`) to the repository. No workflow change is needed.

## Deploying through Infisical PAM

`deploy-helm.yaml` and `deploy-k8s.yaml` use the `KUBECONFIG` secret by default. Pass `pam_account` to run `kubectl` and Helm
inside an Infisical PAM session instead; pass it from a variable to switch without editing the workflow:

```yaml
    with:
      pam_account: ${{ vars.PAM_ACCOUNT }} # e.g. infra/k3s-deploy; empty = KUBECONFIG
```

The login is keyless: set the `INFISICAL_DOMAIN` and `INFISICAL_IDENTITY_ID` variables, the Tailscale settings and
`permissions: id-token: write` in the calling job. `PAM_CLIENT_ID` and `PAM_CLIENT_SECRET` are only a fallback for
Universal Auth. The namespace must exist, and there is no automatic fallback to `KUBECONFIG` when Infisical is
unreachable.

## Reading secrets from Infisical

`deploy-helm`, `deploy-k8s`, `deploy-dokploy`, `prisma-migrate` and `notify-status-discord` read Infisical when the
`INFISICAL_PROJECT_SLUG` variable is set (override with the `infisical` input).
`infisical_path` is the folder that workflow reads. Set the `INFISICAL_ENV` variable (or the `infisical_env` input)
when the environment slug differs from the deployment environment. Reading Infisical also joins the tailnet when
`TS_CLIENT_ID` is set. Keep pipeline-only secrets in their own folder, since a deploy injects every secret of its
path into the app. Non-secret Helm values belong in a file in the repository (`values_file`); `deploy-helm` then
ignores the `HELM_VALUES` secret while Infisical is on.

# Composite actions

Each does one thing and is used by the deploy/migrate/notify workflows (`tailscale: true`, `infisical: true`).
Composite actions cannot read `vars` or `secrets`, so the workflows pass them in as inputs.

| Action                          | Responsibility                                                              |
| ------------------------------- | --------------------------------------------------------------------------- |
| `.github/actions/node-setup`    | Set up Node and install with pnpm, npm or yarn, detected from the lockfile |
| `.github/actions/tailscale`     | Join the tailnet as an ephemeral node (keyless OIDC; OAuth/authkey fallback) |
| `.github/actions/infisical`     | Fetch secrets as masked env vars, or as a dotenv file (OIDC; Universal Auth fallback) |
| `.github/actions/secrets-convert` | Turn the Infisical dotenv file into Helm values or a Kubernetes Secret (`convert.py`, tested by `test_convert.py`) |

# Setup (once per org)

**Actions variables** (org level; no secrets needed for the keyless flow):
`TS_CLIENT_ID`, `TS_AUDIENCE`, `TS_TAGS` (e.g. `tag:ci`), `INFISICAL_DOMAIN`, `INFISICAL_PROJECT_SLUG`, `INFISICAL_IDENTITY_ID`.

**Tailscale**: create a federated identity (workload identity federation) with GitHub as issuer, a subject
pattern for your repos and the tag(s) above; copy its client ID and audience into the variables.

**Infisical**: create a Machine Identity with OIDC Auth (issuer `https://token.actions.githubusercontent.com`,
subject pattern for your repos), grant it read access to the project and paths, and put its ID in `INFISICAL_IDENTITY_ID`.

**Callers** must grant `permissions: id-token: write` (the reusable workflows deliberately declare no job
`permissions`, so they inherit the caller's and existing callers keep working). With `secrets: inherit`, optional
fallbacks work without declaration: `TS_OAUTH_CLIENT_ID`, `TS_OAUTH_SECRET`, `TAILSCALE_AUTHKEY`,
`INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`.

Secrets live in Infisical at `<path>` per service (default `/<release_name>` for Helm, `/<docker_image>` for k8s); the
environment slug is the workflow's `environment` input.

# License

This project is released under the [MIT License](LICENSE).
