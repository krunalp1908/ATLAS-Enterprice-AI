# Atlas Enterprise AI — CI/CD Deployment Guide

This guide walks you through building the CI/CD pipeline described in
`.github/workflows/cicd.yaml` and deploying the app to AWS using a
**self-hosted GitHub Actions runner running on an EC2 instance**.

The pipeline has three jobs:

| Job | Runs on | Purpose |
|-----|---------|---------|
| `lint-and-test` | `ubuntu-latest` (GitHub-hosted) | Lints Python code and runs unit tests |
| `build-and-push` | `ubuntu-latest` (GitHub-hosted) | Builds a Docker image and pushes it to Amazon ECR |
| `deploy` | `self-hosted` (your EC2 runner) | Pulls the image from ECR and deploys it with zero-downtime rollback |

---

## Phase 0 — Prerequisites

Before you start, make sure you have:

1. **An AWS account** with permissions to create IAM roles, OIDC providers, ECR repositories, EC2 instances, and security groups.
2. **A GitHub repository** (this repo) with admin access so you can add secrets/variables and a self-hosted runner.
3. **The application code** already present:
   - `app/` — FastAPI application (entrypoint: `app.main:app`)
   - `worker/` — background worker code
   - `test/` — pytest unit tests
   - `requirements.txt` — Python dependencies
   - `Dockerfile` — builds the runtime image (exposes port `8000`)
   - `.github/workflows/cicd.yaml` — the pipeline definition


---

## Phase 1 — AWS IAM & OIDC Setup

The pipeline uses **OIDC federation** (no long-lived AWS access keys stored in GitHub). GitHub Actions requests an OIDC token, AWS validates it against an OIDC provider, and assumes an IAM role.

### Step 1.1 — Create the OIDC provider in AWS IAM

In the IAM console → Identity providers → Add provider:

- Provider type: **OpenID Connect**
- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

Click **Add provider** and copy the **Provider ARN**.

### Step 1.2 — Create the IAM role for GitHub Actions

IAM → Roles → Create role → Trusted entity type: **Web identity** → OIDC:

- OIDC provider: the one you just created
- Audience: `sts.amazonaws.com`

Attach this trust relationship (replace `<REPO_OWNER>` and `<REPO_NAME>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<REPO_OWNER>/<REPO_NAME>:ref:refs/heads/main"
        },
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

### Step 1.3 — Attach permissions to the role

Create an inline policy granting:

- `ecr:GetAuthorizationToken` (all resources)
- `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload` on your ECR repository ARN

Copy the **Role ARN** — save it as the GitHub secret `AWS_ROLE_ARN`.


---

## Phase 2 — Amazon ECR

### Step 2.1 — Create the ECR repository

ECR console → Create repository:

- Repository name: e.g. `atlas-enterprise-ai`
- Visibility: Private
- Tag immutability: **enabled**

Copy the **Repository URI** (e.g. `123456789012.dkr.ecr.us-east-1.amazonaws.com/atlas-enterprise-ai`).

Set these GitHub **Variables** (Settings → Secrets and variables → Actions → Variables):

| Variable | Value |
|----------|-------|
| `AWS_REGION` | e.g. `us-east-1` |
| `ECR_REPOSITORY` | e.g. `atlas-enterprise-ai` (repository name, not full URI) |

---

## Phase 3 — EC2 Instance & Self-Hosted Runner

The `deploy` job runs on `runs-on: [self-hosted, linux, x64, atlas-ec2]`. You need an EC2 instance labeled `atlas-ec2` running Docker and the GitHub self-hosted runner.

### Step 3.1 — Launch the EC2 instance

- AMI: Amazon Linux 2023 or Ubuntu Server 22.04/24.04 LTS
- Instance type: t3.medium or larger (2 vCPU / 4 GiB+)
- Storage: 30+ GiB gp3
- Security group:
  - SSH (22) from your IP
  - HTTP `APP_PORT` (default `8000`) from `0.0.0.0/0` or your ALB range
- IAM role: **none needed on the instance** (pipeline authenticates via OIDC)

### Step 3.2 — Install Docker and the runner

SSH into the instance:

```bash
# Install Docker (Amazon Linux 2023 example)
sudo yum install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

# Create a dedicated runner user
sudo useradd -m -s /bin/bash runner
sudo usermod -aG docker runner
```

Check the latest runner version at https://github.com/actions/runner/releases, then:

```bash
sudo -u runner -i <<'EOF'
mkdir -p actions-runner && cd actions-runner
curl -o actions-runner-linux-x64-2.321.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.321.0/actions-runner-linux-x64-2.321.0.tar.gz
tar xzf ./actions-runner-linux-x64-2.321.0.tar.gz
rm actions-runner-linux-x64-2.321.0.tar.gz
EOF
```

### Step 3.3 — Configure the runner

In GitHub: Settings → Actions → Runners → New self-hosted runner → Linux → x64. Copy the registration token.

On the EC2 instance, as the `runner` user:

```bash
cd ~/actions-runner
./config.sh \
  --url https://github.com/<REPO_OWNER>/<REPO_NAME> \
  --token <TOKEN_FROM_GITHUB> \
  --name atlas-ec2-runner \
  --labels self-hosted,linux,x64,atlas-ec2 \
  --work _work \
  --unattended \
  --replace
```

The label **`atlas-ec2`** must match the workflow exactly.

### Step 3.4 — Install the runner as a service

```bash
cd ~/actions-runner
sudo ./svc.sh install runner
sudo ./svc.sh start runner
sudo ./svc.sh status
```

Verify in GitHub: Settings → Actions → Runners — the runner should appear as **Idle**.

---

## Phase 4 — GitHub Secrets & Variables

Go to your repository → Settings → Secrets and variables → Actions.

### Secrets (sensitive)

| Secret | Description | Example |
|--------|-------------|---------|
| `AWS_ROLE_ARN` | IAM role ARN assumed via OIDC | `arn:aws:iam::123456789012:role/github-atlas-deploy` |
| `DATABASE_URL` | Application database connection string | `postgresql+psycopg://user:pass@host:5432/db` |
| `PINECONE_API_KEY` | Pinecone vector DB API key | `pcsk_...` |
| `RIUS_API_KEY` | Glassflow RIUS API key | `...` |

### Variables (non-sensitive)

| Variable | Description | Default |
|----------|-------------|---------|
| `AWS_REGION` | AWS region | `us-east-1` |
| `ECR_REPOSITORY` | ECR repository name | `atlas-enterprise-ai` |
| `S3_BUCKET` | S3 bucket used by the app | `atlas-ai-uploads` |
| `APP_PORT` | Host port mapped to container 8000 | `8000` |
| `BEDROCK_EMBED_MODEL` | Bedrock embedding model | `amazon.titan-embed-text-v2:0` |
| `BEDROCK_CHAT_MODEL` | Bedrock chat model | `amazon.nova-lite-v1:0` |
| `EMBED_DIM` | Embedding dimension | `1024` |
| `PINECONE_INDEX_NAME` | Pinecone index | `atlas-enterprise-ai-index` |
| `PINECONE_CLOUD` | Pinecone cloud provider | `aws` |
| `PINECONE_REGION` | Pinecone region | `us-east-1` |
| `PINECONE_READY_TIMEOUT` | Pinecone ready timeout (sec) | `180` |
| `MIN_RELEVANCE` | Minimum relevance threshold | `0.25` |
| `HITL_ENABLED` | Human-in-the-loop flag | `true` |
| `MEMORY_TURNS` | Conversation memory turns | `6` |
| `RIUS_SERVICE_NAME` | RIUS service name | `atlas-ai-fde` |
| `RIUS_DISABLED` | Disable RIUS flag | `true` |

Also create a GitHub **Environment** named `production` (Settings → Environments → New environment) if you want deployment protection rules such as required reviewers.

---

## Phase 5 — Application Readiness

The deploy step curls `http://127.0.0.1:${APP_PORT}/health/ready` to verify the container is healthy. Make sure your FastAPI app (`app/main.py`) exposes this endpoint:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health/ready")
def health_ready():
    return {"status": "ready"}
```

Verify locally before the first run:

```bash
python -m pip install -r requirements.txt pytest ruff
python -m compileall -q app worker

---

## Phase 6 — Run the Pipeline

1. Commit and push to `main`:

   ```bash
   git add .
   git commit -m "chore: add CI/CD pipeline and deployment guide"
   git push origin main
   ```

   > Note: pushing only `README.md` skips the pipeline because of `paths-ignore: ["README.md"]`.

2. Or trigger manually: **Actions → Atlas Enterprise AI CI/CD → Run workflow**.

3. Watch the run in the **Actions** tab. Jobs execute in order:
   1. `lint-and-test`
   2. `build-and-push` (only after lint/test pass)
   3. `deploy` (only after build/push passes, on your self-hosted EC2 runner)

---

## Phase 7 — Verify the Deployment

Once the `deploy` job succeeds:

1. Find your EC2 public IP/DNS.
2. Open `http://<EC2_PUBLIC_IP>:${APP_PORT}/health/ready`
3. You should see `{"status":"ready"}`.

If a deployment fails, the workflow's `rollback()` trap:
- Removes the candidate container
- Renames the previous container back to `atlas-enterprise-ai`
- Starts the previous container

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `configure-aws-credentials` fails | OIDC trust policy doesn't match repo/branch | Check `Condition.StringLike` sub in the trust policy |
| ECR login / push fails | Role lacks ECR permissions or wrong repo name | Add ECR actions to the role; verify `ECR_REPOSITORY` variable |
| `deploy` job never starts / runner offline | Self-hosted runner not running or label mismatch | Start `svc.sh`; verify label `atlas-ec2` in GitHub runner settings |
| Container fails health check | App not listening on `0.0.0.0:8000` or missing env | Check `docker logs --tail=100 atlas-enterprise-ai` on EC2 |
| `paths-ignore` skips run | You only changed `README.md` | Change source code or trigger `workflow_dispatch` manually |

---

## Summary Checklist

- [ ] AWS OIDC provider created (`token.actions.githubusercontent.com`)
- [ ] IAM role created with OIDC trust policy for `repo:<owner>/<repo>:ref:refs/heads/main`
- [ ] IAM role has ECR permissions; Role ARN saved as `AWS_ROLE_ARN` secret
- [ ] ECR repository created; name saved as `ECR_REPOSITORY` variable
- [ ] EC2 instance running Docker + self-hosted runner with label `atlas-ec2`
- [ ] Runner installed as a service and showing Idle in GitHub
- [ ] All secrets and variables added to the GitHub repo
- [ ] `production` environment created (optional but recommended)
- [ ] App exposes `/health/ready` endpoint
- [ ] First push to `main` triggers the pipeline successfully

You now have a complete GitHub Actions → Amazon ECR → self-hosted EC2 CI/CD pipeline for Atlas Enterprise AI.

