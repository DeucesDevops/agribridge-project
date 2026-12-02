# Pipeline

[`.github/workflows/ci.yaml`](../.github/workflows/ci.yaml) is the entry point.
It calls the other workflows in this order. A failure stops everything after it.

| Workflow | What it does |
|---|---|
| [ci.yaml](../.github/workflows/ci.yaml) | ESLint, unit tests, coverage, script and SonarQube helper tests, API tests against PostgreSQL, and the JUnit report |
| [security.yaml](../.github/workflows/security.yaml) | Gitleaks, SonarQube, Trivy filesystem scan, Helm lint, and Checkov |
| [terraform.yaml](../.github/workflows/terraform.yaml) | `terraform fmt -check -recursive`, then `init -backend=false` and `validate` for every module and root |
| [build-push.yaml](../.github/workflows/build-push.yaml) | Builds both images, scans them with Trivy, writes CycloneDX SBOMs, and publishes changed application images on `main` |
| [deploy.yaml](../.github/workflows/deploy.yaml) | Waits for `production`, then prepares the image tag on `dev` for a pull request into `main` |

SonarQube is the quality gate on `main`, only when the token and URL are set.
Otherwise that job succeeds and says it was skipped. Trivy fails on high or
critical findings in `api/` and `frontend/`. Checkov runs after Helm lint.

Pull requests and pushes to `dev` run through the image scan. They do not push
images or change the production tag. A push to `main` with changes under
`api/` or `frontend/` publishes images. Starting **CI** manually on `main`
also publishes images. Other changes still build and scan, but do not start
another image release.

After the production environment gate, the deploy workflow commits the tag
on the existing `dev` branch and opens a `dev → main` pull request. It
dispatches CI explicitly because pushes made with `GITHUB_TOKEN` do not
trigger another workflow. Review the green checks and merge that pull request.
Argo CD syncs the merged tag. Tag-only merges do not publish new images, so
this does not create a release loop. The deploy job does not call AWS or Helm.

The workflow stops if `dev` contains unmerged work, and skips an obsolete
release if `main` advanced while its images were building. It never force-pushes.
After merging, fast-forward `dev` to `main` before starting new work.

The final CI check is named **Build, scan, SBOM and push**, matching the
existing branch rule. It fails unless the complete reusable build workflow
succeeds.

Checkov runs a short starter list in [`config/policies/checkov.yaml`](../config/policies/checkov.yaml).
It scans the Terraform in this repository.

## GitHub settings

Create these under **Settings → Secrets and variables → Actions**.

| Kind | Name | Required | Value |
|---|---|---|---|
| Secret | `DOCKERHUB_USERNAME` | To push | Docker Hub user that owns the image repositories |
| Secret | `DOCKERHUB_TOKEN` | To push | Docker Hub access token with write access to those repositories |
| Variable | `API_IMAGE_REPOSITORY` | No | `docker.io/macroni607/agribridge-api` when unset |
| Variable | `WEB_IMAGE_REPOSITORY` | No | `docker.io/macroni607/agribridge-web` when unset |
| Variable | `AWS_ROLE_ARN` | No | Terraform writes this. The pipeline does not assume it. Use it when you export a kubeconfig |
| Variable | `AWS_REGION` | No | Terraform writes `us-east-1` |
| Variable | `KOPS_STATE_STORE` | No | Terraform writes `s3://kops-state-607` |
| Variable | `KOPS_CLUSTER_NAME` | No | Terraform writes `k8s.agribridge.deuces.dev` |
| Variable | `ZONE_NAME` | No | Terraform writes the zone |
| Variable | `ACM_CERTIFICATE_ARN` | No | Terraform writes this and passes it to the Argo CD Application |
| Variable | `BACKUP_BUCKET` | No | Terraform writes this and passes it to the Argo CD Application |
| Variable | `BACKUP_ROLE_PRODUCTION` | No | Terraform writes this and passes it to the Argo CD Application |
| Variable | `PRODUCTION_URL` | No | Terraform writes `https://production.agribridge.deuces.dev`. The production environment link uses it |
| Variable | `GRAFANA_URL` | No | Terraform writes `https://grafana.agribridge.deuces.dev` |
| Variable | `ARGOCD_URL` | No | Terraform writes `https://argocd.agribridge.deuces.dev` |
| Variable | `SONAR_HOST_URL` | No | HTTPS URL of SonarQube. The job skips when this is empty |
| Secret | `SONAR_TOKEN` | No | SonarQube project token. The job skips when this is empty |

The build and deploy workflows resolve image repository names directly from
`API_IMAGE_REPOSITORY` and `WEB_IMAGE_REPOSITORY`, with the same defaults.
Only the `pushed` flag is passed as a job output. GitHub can suppress an image
name passed as an output when it contains the Docker Hub username stored as
a secret, leaving the deploy job with an empty repository name.

Image push uses the Docker Hub token and does not need AWS. Release preparation
uses `GITHUB_TOKEN` with `contents: write`, `pull-requests: write`, and
`actions: write`. Under **Settings → Actions → General → Workflow permissions**,
enable **Allow GitHub Actions to create and approve pull requests** to let the
workflow open the release PR. If that setting is disabled, the workflow still
prepares the tag on `dev` and dispatches CI; its summary links to the comparison
page so you can open the PR yourself. No personal access token is required.

The default public repositories are `docker.io/macroni607/agribridge-api`
and `docker.io/macroni607/agribridge-web`. Set both repository variables when
the Docker Hub user is different. The nodes need public images unless you
configure an image pull secret.

The lint job uploads `api/reports/junit-unit.xml`,
`api/reports/junit-integration.xml` and `frontend/reports/junit.xml` as the
`junit` artifact, writes a summary of failures on the job, and publishes the
same files to the Actions test report. A failed test still fails the job.
The report step does not decide that.

## Environments

Terraform creates one environment, `production`, and adds `github_reviewer`
as a required reviewer.

| Environment | Reviewers | What it protects |
|---|---|---|
| `production` | Required reviewer | Preparing the production image-tag PR. Argo CD syncs after the reviewed PR reaches `main` |

GitHub creates an environment automatically the first time a job uses it, and
that automatic environment has no reviewers. Let Terraform create `production`
and add the reviewer before the first image push, or the first tag commit will
not wait.

The tag job starts from `main`, writes `api.tag` and `web.tag` in
`helm/agribridge/values-production.yaml`, and pushes a normal commit to
`dev`. The author and committer are
`DeucesDevops <macroni607@gmail.com>`. There is no `[skip ci]` marker:
the required branch check must run before the release PR is merged.

The GitHub Actions role can still read the kOps state bucket.
`kops export kubeconfig --admin` uses that to write a kubeconfig. The admin
key is in the state bucket, so treat the role as cluster-admin access. The
image-tag job does not assume the role.
