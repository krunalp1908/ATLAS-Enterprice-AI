# Atlas Enterprise AI

> Enterprise-grade RAG (Retrieval-Augmented Generation) knowledge workspace with secure document ingestion, vector search, human-in-the-loop approvals, and full CI/CD on AWS.

[![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green?logo=fastapi)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2-orange?logo=langchain)](https://langchain-ai.github.io/langgraph/)
[![Pinecone](https://img.shields.io/badge/Pinecone-VectorDB-purple?logo=pinecone)](https://pinecone.io)
[![AWS ECR](https://img.shields.io/badge/AWS-ECR-orange?logo=amazonaws)](https://aws.amazon.com/ecr/)
[![GitHub Actions](https://img.shields.io/badge/CI/CD-GitHub%20Actions-2088FF?logo=github-actions)](https://github.com/krunalp1908/ATLAS-Enterprice-AI/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Directory Structure](#directory-structure)
- [CI/CD Pipeline](#cicd-pipeline)
- [Deployment Guide](#deployment-guide)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

**Atlas Enterprise AI** is a production-ready enterprise knowledge assistant that lets organizations upload PDF/DOCX/TXT/MD documents, automatically ingests them into a Pinecone vector database using Amazon Titan embeddings, and answers natural-language questions grounded in those documents via Amazon Bedrock (Nova Lite).

The platform includes:

- **Secure document upload** via S3 presigned URLs
- **Automated ingestion pipeline** — text extraction, chunking, embedding, and vector upsert
- **Semantic search** with Pinecone and ACL-aware filtering (tenant + group isolation)
- **Human-in-the-loop (HITL)** approval workflow for destructive actions (delete, export, send)
- **Guardrails** for input and output safety
- **Full CI/CD** with GitHub Actions → Amazon ECR → self-hosted EC2 runner with zero-downtime rollback
- **OIDC-based AWS authentication** — no long-lived AWS credentials stored in GitHub

---

## Architecture

```text
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   GitHub Repo   │─────▶│ GitHub Actions   │─────▶│   Amazon ECR        │
│  (source code)  │      │  CI/CD Pipeline  │      │  (Docker images)    │
└─────────────────┘      └──────────────────┘      └─────────────────────┘
                                                        │
                                                        ▼ (pull + deploy)
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   Frontend      │◄─────│  Docker Container│◄─────│   Amazon EC2        │
│  (HTML/JS/CSS)  │      │  (FastAPI + Uvicorn)│   │ (Self-Hosted Runner)│
└─────────────────┘      └──────────────────┘      └─────────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   Amazon S3     │◄─────│   AWS SDK (boto3)│─────▶│   Amazon Bedrock    │
│  (documents)    │      │  (presigned URLs)│      │  (Titan Embed,      │
└─────────────────┘      └──────────────────┘      │   Nova Lite Chat)   │
                                                    └─────────────────────┘
                                                        │
                                                        ▼
                                              ┌─────────────────┐
                                              │   Pinecone      │
                                              │  (Vector DB)    │
                                              └─────────────────┘
                                                        │
                                                        ▼
                                              ┌─────────────────┐
                                              │   PostgreSQL    │
                                              │  (metadata,     │
                                              │   chat, audit)  │
                                              └─────────────────┘
```

---

## Features

| Feature | Description |
|---------|-------------|
| 📄 **Document Upload** | Upload PDF, DOCX, TXT, MD via browser with S3 presigned URLs (10 MB max) |
| 🔍 **Semantic Search** | Vector similarity search via Pinecone with Titan V2 embeddings |
| 💬 **Chat with Sources** | Ask questions and get cited answers grounded in your documents |
| 🛡️ **ACL Isolation** | Tenant + group-based access control so users only see authorized documents |
| ⚖️ **HITL Approvals** | Admin approval required for delete/export/send-to actions |
| 🚦 **Guardrails** | Input and output safety checks with audit logging |
| 📊 **Metrics Dashboard** | Document status, feedback ratings, and guardrail events |
| 🔄 **CI/CD Pipeline** | Lint → Test → Build → ECR → Deploy with automated rollback |
| 🔐 **OIDC Auth** | GitHub Actions assumes AWS IAM role via OIDC — no access keys in GitHub secrets |
| 🏥 **Health Checks** | `/health/ready` and `/health/live` endpoints |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | FastAPI 0.115, Python 3.13, Uvicorn |
| **Orchestration** | LangGraph 0.2 (stateful RAG graph) |
| **Vector Database** | Pinecone Serverless (cosine similarity) |
| **Embeddings** | Amazon Bedrock Titan Embed Text V2 |
| **LLM** | Amazon Bedrock Nova Lite |
| **Database** | PostgreSQL (documents, chat history, approvals, audit) |
| **Object Storage** | Amazon S3 (document storage) |
| **Container** | Docker (Python 3.13-slim) |
| **CI/CD** | GitHub Actions, Amazon ECR, OIDC |
| **Deployment** | Self-hosted EC2 runner (Linux x64) with Docker |
| **Frontend** | Vanilla HTML/CSS/JS (no framework) |

---

## Directory Structure

```
ATLAS-Enterprice-AI/
├── .github/
│   └── workflows/
│       └── cicd.yaml              # GitHub Actions CI/CD pipeline
├── app/
│   ├── main.py                    # FastAPI application + routes
│   ├── graph.py                   # LangGraph RAG graph (guard → retrieve → generate → validate)
│   ├── aws.py                     # boto3 clients (S3 presigned URLs, Bedrock embed/chat)
│   ├── vector.py                  # Pinecone index, upsert, search, ACL filtering
│   ├── config.py                  # Pydantic settings from environment variables
│   ├── db.py                      # PostgreSQL connection pool & helpers
│   ├── rag.py                     # RAG retrieval helpers
│   ├── guardrails.py              # Input/output guardrail checks
│   ├── memory.py                  # Conversation history persistence
│   ├── observability.py           # Rius tracing instrumentation
│   ├── demo_context.py            # Demo principal (tenant, groups, subject)
│   ├── static/
│   │   ├── css/styles.css
│   │   └── js/app.js              # Frontend chat UI (with crypto.randomUUID polyfill)
│   └── templates/
│       └── index.html             # Jinja2 frontend template
├── worker/
│   └── ingest.py                  # Document ingestion: S3 download → parse → chunk → embed → upsert
├── test/                          # Pytest unit tests
├── requirements.txt               # Python dependencies
├── Dockerfile                     # Multi-stage Docker build
├── DEPLOYMENT.md                  # Detailed deployment & troubleshooting guide
├── README.md                      # This file
└── LICENSE
```

---

## CI/CD Pipeline

The pipeline runs on every push to `main` (excluding `README.md`) and can also be triggered manually via `workflow_dispatch`.

### Pipeline Jobs

| Job | Runner | Purpose |
|-----|--------|---------|
| **lint-and-test** | `ubuntu-latest` (GitHub-hosted) | Python 3.13, install deps, compile sources, ruff lint, pytest |
| **build-and-push** | `ubuntu-latest` (GitHub-hosted) | OIDC → AWS → ECR login → Docker Buildx build → push immutable image (tag = git SHA) |
| **deploy** | `self-hosted` (EC2, label `atlas-ec2`) | OIDC → ECR login → pull image → blue/green-style swap → health check → auto-rollback on failure |

### Pipeline Concurrency

- Concurrency group: `atlas-production`
- `cancel-in-progress: false` — ensures one deployment completes before another starts

### AWS Authentication

The pipeline uses **OIDC federation** — GitHub Actions requests an OIDC token, AWS validates it against an OIDC provider, and assumes an IAM role. No long-lived AWS access keys are stored in GitHub for the pipeline itself.

### Container Runtime Credentials

The running container on EC2 receives `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as environment variables so it can generate S3 presigned URLs and call Amazon Bedrock at runtime.

---

## Deployment Guide

See **[DEPLOYMENT.md](./DEPLOYMENT.md)** for the complete, step-by-step guide covering:

1. AWS IAM & OIDC provider setup
2. Amazon ECR repository creation
3. EC2 instance launch & security group rules
4. Self-hosted GitHub Actions runner installation
5. GitHub secrets & variables configuration
6. Application health endpoint (`/health/ready`)
7. Running the pipeline & verifying deployment
8. Troubleshooting common issues

---

## Configuration

Configure via GitHub repository **Secrets** and **Variables** (Settings → Secrets and variables → Actions).

### Required Secrets

| Secret | Description | Example |
|--------|-------------|---------|
| `AWS_ROLE_ARN` | IAM role ARN assumed via OIDC by GitHub Actions | `arn:aws:iam::123456789012:role/atlas-github-oidc-role` |
| `AWS_ACCESS_KEY_ID` | Access key ID for the EC2 container runtime | `AKIA...` |
| `AWS_SECRET_ACCESS_KEY` | Secret access key for the EC2 container runtime | `wJalr...` |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+psycopg://user:pass@host:5432/db` |
| `PINECONE_API_KEY` | Pinecone vector database API key | `pcsk_...` |
| `RIUS_API_KEY` | Rius observability API key (optional) | `...` |

### Required Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `AWS_REGION` | AWS region | `us-east-1` |
| `ECR_REPOSITORY` | ECR repository name | `atlas-enterprise-ai` |
| `S3_BUCKET` | S3 bucket for document uploads | `atlas-ai-uploads` |
| `APP_PORT` | Host port mapped to container 8000 | `8000` |
| `BEDROCK_EMBED_MODEL` | Bedrock embedding model | `amazon.titan-embed-text-v2:0` |
| `BEDROCK_CHAT_MODEL` | Bedrock chat model | `amazon.nova-lite-v1:0` |
| `EMBED_DIM` | Embedding dimension | `1024` |
| `PINECONE_INDEX_NAME` | Pinecone index name | `atlas-enterprise-ai-index` |
| `PINECONE_CLOUD` | Pinecone cloud provider | `aws` |
| `PINECONE_REGION` | Pinecone region | `us-east-1` |
| `PINECONE_READY_TIMEOUT` | Pinecone index ready timeout (seconds) | `180` |
| `MIN_RELEVANCE` | Minimum similarity score threshold | `0.25` |
| `HITL_ENABLED` | Enable human-in-the-loop approvals | `true` |
| `MEMORY_TURNS` | Conversation memory turns | `6` |
| `RIUS_SERVICE_NAME` | Rius service name | `atlas-ai-fde` |
| `RIUS_DISABLED` | Disable Rius observability | `true` |

---

## Troubleshooting

This section documents real issues encountered during development and deployment, and how they were resolved.

### 1. `Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity`

**Cause:** The IAM role trust policy `sub` condition did not match the GitHub OIDC token subject exactly. Common causes:
- Double `repo:` prefix in the `sub` string (`repo:repo:owner/repo:*`)
- Missing immutable subject claim format for newer GitHub repos (`owner@00000000/repo@00000000:*`)
- OIDC provider not created in AWS IAM
- Wrong Role ARN in the GitHub secret `AWS_ROLE_ARN`

**Fix:** Verified the OIDC provider exists in IAM → Identity providers. Corrected the trust policy `sub` to exactly match GitHub's OIDC subject claim. Ensured the policy is in the **Trust relationships** tab (not Permissions). Confirmed `AWS_ROLE_ARN` secret matches the role ARN exactly.

### 2. Self-hosted runner registration failed (`Runner version is out of date`)

**Cause:** GitHub now requires self-hosted runner version ≥ 2.329.0. The downloaded runner was version 2.321.0.

**Fix:** Removed the old runner folder, downloaded the latest runner (2.338.2), obtained a fresh registration token from GitHub → Settings → Actions → Runners, and re-configured with label `atlas-ec2`.

### 3. `ssh: connect to host ... port 22: Connection timed out`

**Cause:** EC2 security group inbound rules did not allow SSH (port 22) from the client IP.

**Fix:** Added an inbound security group rule for SSH (TCP 22) from `0.0.0.0/0` (temporarily for testing) or `My IP`.

### 4. `Uncaught TypeError: crypto.randomUUID is not a function`

**Cause:** The frontend `app.js` called `crypto.randomUUID()` without a polyfill, which is unsupported in some browser environments.

**Fix:** Added a `crypto.randomUUID` polyfill at the top of `app/static/js/app.js` before any usage.

### 5. `botocore.exceptions.NoCredentialsError: Unable to locate credentials`

**Cause:** The Docker container running on EC2 had no AWS credentials inside it. The OIDC role only existed for the GitHub Actions runner, not the container runtime.

**Fix:** Added `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as GitHub secrets, passed them into the workflow environment, and injected them into the `docker run --env` flags so boto3 can generate S3 presigned URLs and call Bedrock.

### 6. S3 CORS policy blocking presigned URL fetch

**Cause:** The S3 bucket did not allow cross-origin requests from `http://<EC2_IP>:8000`.

**Fix:** Added a CORS configuration to the S3 bucket allowing `GET`, `PUT`, `POST`, `HEAD` from the EC2 origin with `MaxAgeSeconds: 3000`.

### 7. 404 on `/favicon.ico`

**Cause:** Browsers automatically request `/favicon.ico`, but no route existed.

**Fix:** Added a `@app.get('/favicon.ico')` route returning `204 No Content` in `app/main.py`.

### 8. "I could not find supporting evidence in documents you are authorized to access."

**Cause:** Two issues in the retrieval path:
- `MIN_RELEVANCE` default of `0.25` was too high for cosine similarity scores from Titan embeddings on general queries
- Pinecone ACL filter used `{'$in': list(groups)}` on a metadata field stored as a list `["workspace"]`, which does not match correctly in Pinecone

**Fix:** Lowered `MIN_RELEVANCE` to `0.1` via GitHub Variables. Updated `app/vector.py` `search()` to use `{'allowed_groups': {'$eq': g}}` for each group individually instead of `$in` on a list.

---

## Roadmap

- [ ] Multi-tenant support with dynamic principal resolution (auth integration)
- [ ] Scanned PDF OCR via Amazon Textract
- [ ] Document deletion with HITL approval execution
- [ ] Redis caching for chat sessions
- [ ] OpenTelemetry distributed tracing
- [ ] Kubernetes deployment manifests

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## About

Built as a demonstration of enterprise AI engineering skills including RAG architecture, vector databases, AWS infrastructure, CI/CD automation, container orchestration, and production troubleshooting.

**Author:** Kunal Prajapati  
**GitHub:** [krunalp1908](https://github.com/krunalp1908)  
**Repo:** [ATLAS-Enterprice-AI](https://github.com/krunalp1908/ATLAS-Enterprice-AI)
