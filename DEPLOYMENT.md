# Atlas Enterprise AI — Deployment Guide

Complete step-by-step guide to deploying Atlas Enterprise AI on AWS using GitHub Actions, Amazon ECR, and a self-hosted EC2 runner.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Phase 1 — AWS IAM & OIDC Setup](#phase-1---aws-iam--oidc-setup)
- [Phase 2 — Amazon ECR Repository](#phase-2---amazon-ecr-repository)
- [Phase 3 — EC2 Instance & Security Group](#phase-3---ec2-instance--security-group)
- [Phase 4 — Self-Hosted GitHub Actions Runner](#phase-4---self-hosted-github-actions-runner)
- [Phase 5 — GitHub Secrets & Variables](#phase-5---github-secrets--variables)
- [Phase 6 — Application Readiness](#phase-6---application-readiness)
- [Phase 7 — Run the Pipeline](#phase-7---run-the-pipeline)
- [Phase 8 — Verify Deployment](#phase-8---verify-deployment)
- [Troubleshooting Matrix](#troubleshooting-matrix)
- [Issues Faced & Resolved](#issues-faced--resolved)

---

## Prerequisites

Before starting, ensure you have:

1. **AWS Account** with permissions to create IAM roles, OIDC providers, ECR repositories, EC2 instances, security groups, and S3 buckets.
2. **GitHub Repository** with admin access (to add secrets, variables, and self-hosted runners).
3. **Application code** already present:
   - `app/` — FastAPI application (entrypoint: `app.main:app`)
   - `worker/` — background worker code
   - `test/` — pytest unit tests
   - `requirements.txt` — Python dependencies
   - `Dockerfile` — builds the runtime image (exposes port `8000`)
   - `.github/workflows/cicd.yaml` — the pipeline definition

---

## Phase 1 — AWS IAM & OIDC Setup

The pipeline uses **OIDC federation** (no long-lived AWS access keys stored in GitHub for the pipeline itself). GitHub Actions requests an OIDC token, AWS validates it against an OIDC provider, and assumes an IAM role.

### Step 1.1 — Create the OIDC Provider

1. AWS Console → **IAM → Identity providers → Add provider**
2. **Provider type:** OpenID Connect
3. **Provider URL:** `https://token.actions.githubusercontent.com`
4. **Audience:** `sts.amazonaws.com`
5. Click **Add provider**

### Step 1.2 — Create the IAM Role

1. AWS Console → **IAM → Roles → Create role**
2. **Trusted entity type:** Web identity
3. **OIDC provider:** `token.actions.githubusercontent.com`
4. **Audience:** `sts.amazonaws.com`
5. Click **Next → Next → Next**, give the role a name (e.g. `atlas-github-actions-oidc-role`), and create it.

### Step 1.3 — Edit the Trust Policy

1. Go to **IAM → Roles → [Your Role] → Trust relationships → Edit trust policy**
2. Paste the following (replace `867344470067` with your actual AWS account ID):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::867344470067:oidc-provider/token.actions.githubusercontent.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringLike": {
                    "token.actions.githubusercontent.com:sub": "repo:krunalp1908/ATLAS-Enterprice-AI:*"
                },
                "StringEquals": {
                    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
                }
            }
        }
    ]
}
```

**Important:** The `sub` condition must match your exact repo path. For newer GitHub repos (created after July 15, 2026), you may need the immutable subject format:
```
repo:krunalp1908@157247364/ATLAS-Enterprice-AI@1462929325:*
```
Check **GitHub → Settings → Actions → OIDC** for your exact subject claim.

3. Click **Update policy**

### Step 1.4 — Attach Permissions to the Role

1. Go to **IAM → Roles → [Your Role] → Permissions → Create inline policy → JSON**
2. Paste the following:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecr:PutImage",
                "ecr:InitiateLayerUpload",
                "ecr:UploadLayerPart",
                "ecr:CompleteLayerUpload"
            ],
            "Resource": "*"
        }
    ]
}
```

3. Name the policy and save.

### Step 1.5 — Copy the Role ARN

1. Go to **IAM → Roles → [Your Role] → Summary**
2. Copy the **Role ARN** (e.g. `arn:aws:iam::867344470067:role/atlas-github-actions-oidc-role`)
3. Save this as the GitHub secret `AWS_ROLE_ARN` in Phase 5.

---

## Phase 2 — Amazon ECR Repository

### Step 2.1 — Create the Repository

1. AWS Console → **ECR → Create repository**
2. **Repository name:** `atlas-enterprise-ai`
3. **Visibility:** Private
4. **Tag immutability:** Enabled (recommended)
5. Click **Create repository**

### Step 2.2 — Add GitHub Variable

1. Go to your repo → **Settings → Secrets and variables → Actions → Variables**
2. Add variable `ECR_REPOSITORY` = `atlas-enterprise-ai`

---

## Phase 3 — EC2 Instance & Security Group

### Step 3.1 — Launch the EC2 Instance

1. AWS Console → **EC2 → Launch Instance**
2. **Name:** `atlas-ec2-runner`
3. **AMI:** Amazon Linux 2023 or Ubuntu Server 22.04/24.04 LTS
4. **Instance type:** t3.medium or larger (2 vCPU / 4 GiB+ recommended)
5. **Storage:** 30+ GiB gp3
6. **Key pair:** Create or select an existing key pair (.pem file)
7. **Network settings:**
   - **Auto-assign public IP:** Enable
   - **Security group:** Create new (`atlas-ec2-runner-sg`)
8. Click **Launch instance**

### Step 3.2 — Configure Security Group Rules

1. EC2 → Instances → Select your instance → **Security** tab → **Security group** link
2. **Inbound rules → Edit inbound rules → Add rule:**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| SSH | TCP | 22 | `My IP` (or `0.0.0.0/0` for testing) | SSH access |
| Custom TCP | TCP | 8000 | `0.0.0.0/0` | FastAPI app / health endpoint |

3. **Outbound rules:** Keep default (All traffic → `0.0.0.0/0`) so the runner can reach GitHub, AWS, Pinecone, Bedrock.
4. Click **Save rules**


---

## Phase 4 — Self-Hosted GitHub Actions Runner

### Step 4.1 — SSH into the EC2 Instance

From your Windows machine (PowerShell):

```powershell
ssh -i "$env:USERPROFILE\Downloads\atlas-key.pem" ec2-user@<EC2_PUBLIC_IP>
```

Replace `atlas-key.pem` with your key file name and `<EC2_PUBLIC_IP>` with your instance's public IP.

### Step 4.2 — Install Docker

```bash
sudo yum install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

### Step 4.3 — Download & Extract GitHub Runner

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner
curl -o actions-runner-linux-x64-2.338.2.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz
rm actions-runner-linux-x64-2.338.2.tar.gz
```

> Check https://github.com/actions/runner/releases for the latest version.

### Step 4.4 — Get Registration Token

1. GitHub → Your repo → **Settings → Actions → Runners**
2. Click **New self-hosted runner** → **Linux → x64**
3. Copy the **registration token** (after `--token`)

### Step 4.5 — Configure the Runner

Replace `YOUR_TOKEN_HERE` with the token you copied:

```bash
cd ~/actions-runner
./config.sh \
  --url https://github.com/krunalp1908/ATLAS-Enterprice-AI \
  --token YOUR_TOKEN_HERE \
  --name atlas-ec2-runner \
  --labels self-hosted,linux,x64,atlas-ec2 \
  --work _work \
  --unattended \
  --replace
```

**The label `atlas-ec2` is required** — it must match the `runs-on` in `cicd.yaml`.

### Step 4.6 — Install & Start as Service

```bash
sudo ./svc.sh install ec2-user
sudo ./svc.sh start ec2-user
sudo ./svc.sh status
```

### Step 4.7 — Verify in GitHub

Go to **Settings → Actions → Runners** — `atlas-ec2-runner` should show **Idle**.


---

## Phase 5 — GitHub Secrets & Variables

Go to your repo → **Settings → Secrets and variables → Actions**.

### Secrets (sensitive)

| Secret | Description | Example |
|--------|-------------|---------|
| `AWS_ROLE_ARN` | IAM role ARN assumed via OIDC | `arn:aws:iam::123456789012:role/atlas-github-actions-oidc-role` |
| `AWS_ACCESS_KEY_ID` | Access key for EC2 container runtime | `AKIA...` |
| `AWS_SECRET_ACCESS_KEY` | Secret key for EC2 container runtime | `wJalr...` |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+psycopg://user:pass@host:5432/db` |
| `PINECONE_API_KEY` | Pinecone vector DB API key | `pcsk_...` |
| `RIUS_API_KEY` | Rius observability API key | `...` |

### Variables (non-sensitive)

| Variable | Description | Default |
|----------|-------------|---------|
| `AWS_REGION` | AWS region | `us-east-1` |
| `ECR_REPOSITORY` | ECR repository name | `atlas-enterprise-ai` |
| `S3_BUCKET` | S3 bucket for uploads | `atlas-ai-uploads` |
| `APP_PORT` | Host port mapped to container 8000 | `8000` |
| `BEDROCK_EMBED_MODEL` | Bedrock embedding model | `amazon.titan-embed-text-v2:0` |
| `BEDROCK_CHAT_MODEL` | Bedrock chat model | `amazon.nova-lite-v1:0` |
| `EMBED_DIM` | Embedding dimension | `1024` |
| `PINECONE_INDEX_NAME` | Pinecone index name | `atlas-enterprise-ai-index` |
| `PINECONE_CLOUD` | Pinecone cloud | `aws` |
| `PINECONE_REGION` | Pinecone region | `us-east-1` |
| `PINECONE_READY_TIMEOUT` | Pinecone ready timeout (sec) | `180` |
| `MIN_RELEVANCE` | Min similarity score threshold | `0.25` |
| `HITL_ENABLED` | Human-in-the-loop flag | `true` |
| `MEMORY_TURNS` | Conversation memory turns | `6` |
| `RIUS_SERVICE_NAME` | Rius service name | `atlas-ai-fde` |
| `RIUS_DISABLED` | Disable Rius flag | `true` |

### Optional: Create Production Environment

1. GitHub → **Settings → Environments → New environment**
2. Name: `production`
3. Add protection rules if desired (required reviewers, etc.)


---

## Phase 6 — Application Readiness

### Step 6.1 — Health Endpoint

The deploy step curls `http://127.0.0.1:${APP_PORT}/health/ready`. Ensure your FastAPI app (`app/main.py`) exposes this:

```python
@app.get("/health/ready")
def health_ready():
    return {"status": "ready"}
```

### Step 6.2 — S3 CORS Configuration

The frontend fetches S3 presigned URLs from the browser. Add CORS to your S3 bucket:

**AWS Console → S3 → [your bucket] → Permissions → CORS → Edit:**

```json
[
    {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "PUT", "POST", "HEAD"],
        "AllowedOrigins": ["http://<EC2_PUBLIC_IP>:8000"],
        "ExposeHeaders": ["ETag"],
        "MaxAgeSeconds": 3000
    }
]
```

### Step 6.3 — Local Verification (Optional)

```bash
python -m pip install -r requirements.txt pytest ruff
python -m compileall -q app worker
ruff check app worker test --exclude test/Bedrock_test.py --select E4,E7,E9,F --ignore E701,E702,F401
python -m pytest -q test --ignore=test/Bedrock_test.py
docker build -t atlas-enterprise-ai:local .
```


---

## Phase 7 — Run the Pipeline

```powershell
git add .
git commit -m "chore: deploy Atlas Enterprise AI"
git push origin main
```

> **Note:** Pushing only `README.md` will skip the pipeline because of `paths-ignore: ["README.md"]`.

Or trigger manually: **Actions → Atlas Enterprise AI CI/CD → Run workflow**.

### Pipeline Execution Order

1. `lint-and-test` (GitHub-hosted Ubuntu)
2. `build-and-push` (GitHub-hosted Ubuntu → ECR)
3. `deploy` (self-hosted EC2 runner → Docker container swap)

---

## Phase 8 — Verify Deployment

1. Get your EC2 **Public IPv4 address** from the AWS console.
2. Open in browser:

```
http://<EC2_PUBLIC_IP>:8000/health/ready
```

Expected: `{"status":"ready"}`

3. Open the app:

```
http://<EC2_PUBLIC_IP>:8000/
```

4. Try uploading a document and asking a question in the chat.


---

## Troubleshooting Matrix

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| `Could not assume role with OIDC` | Trust policy `sub` mismatch / OIDC provider missing | Fix trust policy in IAM → Trust relationships; verify OIDC provider exists |
| Runner offline / deploy job pending | Runner not running or label mismatch | Start `sudo ./svc.sh start ec2-user`; verify label `atlas-ec2` |
| `ssh: connect timed out` | Security group blocking port 22 | Add inbound SSH rule to EC2 security group |
| `crypto.randomUUID is not a function` | Missing JS polyfill | Added polyfill in `app/static/js/app.js` |
| `NoCredentialsError` in container | Container lacks AWS keys | Added `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` to `docker run --env` |
| S3 CORS blocked | Bucket CORS missing origin | Add CORS rule to S3 bucket allowing EC2 origin |
| 404 on `/favicon.ico` | No route defined | Added `@app.get('/favicon.ico')` returning 204 |
| Chat returns "no supporting evidence" | `MIN_RELEVANCE` too high / Pinecone ACL filter | Lower `MIN_RELEVANCE` to `0.1`; fixed ACL filter to use `$eq` per group |
| Runner version out of date | Runner < 2.329.0 | Re-download latest runner and re-register |


---

## Issues Faced & Resolved

This project documents a complete CI/CD journey from zero to production deployment. Below is a summary of every major issue encountered and its resolution:

| # | Issue | Root Cause | Resolution |
|---|-------|-----------|------------|
| 1 | OIDC trust policy validation errors | `Principal` in wrong policy type; double `repo:` prefix | Split into Trust Policy (with Principal) + Permissions Policy (without Principal); fixed `sub` string |
| 2 | Runner registration 404 | Runner version 2.321.0 below GitHub minimum 2.329.0 | Downloaded runner 2.338.2 and re-registered |
| 3 | SSH connection timeout | EC2 security group blocked port 22 | Added inbound SSH rule |
| 4 | Frontend `crypto.randomUUID` TypeError | Browser API missing in some environments | Added JS polyfill in `app.js` |
| 5 | Container `NoCredentialsError` | OIDC role only for Actions, not container runtime | Passed `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` into `docker run --env` |
| 6 | S3 presigned URL CORS error | Bucket CORS didn't allow EC2 origin | Added S3 CORS rule |
| 7 | `/favicon.ico` 404 noise | No route existed | Added route returning `204 No Content` |
| 8 | RAG retrieval returned no evidence | `MIN_RELEVANCE` 0.25 too high; Pinecone ACL `$in` on list metadata didn't match | Lowered threshold to 0.1; changed filter to `$eq` per group |

---

## Architecture Summary

```
GitHub Actions (OIDC) → Amazon ECR → Self-hosted EC2 Runner → Docker Container
                                                            │
                              ┌───────────────┬─────────────┴─────────────┐
                              ▼               ▼                           ▼
                           Amazon S3    Amazon Bedrock              Pinecone + PostgreSQL
                           (documents)  (Titan Embed, Nova Lite)  (vectors + metadata)
```

---

**Author:** Kunal Prajapati  
**GitHub:** [krunalp1908](https://github.com/krunalp1908)  
**Repo:** [ATLAS-Enterprice-AI](https://github.com/krunalp1908/ATLAS-Enterprice-AI)
