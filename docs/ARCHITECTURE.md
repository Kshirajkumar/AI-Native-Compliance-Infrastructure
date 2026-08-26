# Architecture Plan - AI‑Native Compliance SaaS

## 1. System Overview
The platform consists of three logical layers:
1. **Client Layer** – SPA (React) served via CDN; optional Electron/Tauri desktop wrapper.
2. **API Layer** – Stateless services (Lambda/Fargate) behind an API Gateway; enforces auth, rate‑limiting, request/response transformation.
3. **Data & AI Layer** – Managed datastores (PostgreSQL, Redis, S3, PGVector) and AI services (LLM inference, embedding generation) that run either in the cloud (Lambda/Fargate) or inside an optional on‑prem Docker agent.

All inter‑service communication is via **REST/JSON** or **gRPC** (for internal AI service) over TLS. The API layer exposes a stable OpenAPI contract consumed by the SPA and any external integrations (e.g., GRC tools, SIEM).

## 2. Component Diagram (textual)
```
+-------------------+       HTTPS/WSS       +---------------------+
|   Browser/SPA     | <------------------> |   API Gateway       |
|   (React App)    |                       |   (Auth, RateLimit)|
+-------------------+                       +----------+----------+
                                                |
                                                |  REST/JSON
                                                v
                                      +-------------------+
                                      |   Service Mesh    |   (optional)
                                      |   (Istio/Linkerd)|
                                      +----------+----------+
                                                 |
            +--------------------+---------------+---------------+
            |                    |                               |
            v                    v                               v
+-------------------+  +-------------------+            +-------------------+
|  Auth Service     |  |  Regulation Service|            |  Control Service  |
|  (OIDC, SAML,     |  |  - ingest PDF/URL  |            |  - CRUD controls  |
|   SCIM)           |  |  - OCR & text extract|          |  - versioning     |
+-------------------+  +-------------------+            +-------------------+
            |                    |                               |
            |                    |                               |
            v                    v                               v
+-------------------+  +-------------------+            +-------------------+
|  Mapping Service  |  |  Explain Service  |            |  Audit Service    |
|  - LLM + Retrieval|  |  - LLM reasoning  |            |  - generate PDF/JSON|
|  - PGVector lookup|  |  - confidence calc|            |  - store export logs|
+-------------------+  +-------------------+            +-------------------+
            |                    |                               |
            |                    |                               |
            v                    v                               v
+-------------------+  +-------------------+            +-------------------+
|  Notification Svc|  |  Change Detector  |            |  Settings Service |
|  (email, in‑app)  |  |  - regulator RSS   |            |  - SSO, API keys  |
|  - websocket      |  |    & hash diff     |            |  - local agent cfg|
+-------------------+  +-------------------+            +-------------------+
            |                    |                               |
            |                    |                               |
            v                    v                               v
+-------------------+  +-------------------+            +-------------------+
|   PostgreSQL      |  |   Redis           |  |   Amazon S3          |
|   (PRisma)        |  |   (cache, sess)   |  |   (raw files, exports)|
+-------------------+  +-------------------+            +-------------------+
            |                    |                               |
            |                    |                               |
            v                    v                               v
+-------------------+
|   PGVector (ext)  |   <-- stores embeddings of regulation clauses
+-------------------+
```

**Optional Local Agent** (air‑gap):
- Deploy same Docker image containing API services (Auth, Regulation, Mapping, Explain, Audit, etc.) but pointed to a local PostgreSQL/SQLite and local S3‑compatible storage (MinIO).
- The client (browser or desktop wrapper) can switch API base URL to `http://localhost:8000` (or internal endpoint) via settings.
- All data stays within the air‑gapped network; audit logs can be exported via removable media.

## 3. Data Flow Details

### 3.1 Regulation Ingestion
1. User uploads file via SPA → `POST /api/regulations` (API Gateway → Regulation Service).
2. Service stores raw file in S3 (key: `orgId/uploaded/<uuid>.pdf`).
3. OCR step (if PDF is scanned) using **Tesseract** lambda or external service → raw text.
4. Text is chunked, each chunk embedded via **Embedding model** (API call to HuggingFace endpoint) → vectors stored in PGVector with metadata (regulationId, chunkIndex, source page).
5. Service returns regulation metadata (id, title, extracted text preview).

### 3.2 Mapping Suggestion
1. User requests mappings for a regulation (`POST /api/regulations/{id}/map`).
2. Mapping Service:
   - Retrieves regulation chunks & vectors from PGVector.
   - Retrieves existing controls (from Control Service) and their vector embeddings (pre‑computed and stored in control table).
   - Performs similarity search (top‑k) to find candidate controls.
   - For each candidate, calls LLM (e.g., GPT‑4‑turbo) with prompt: 
       ```
       Regulation clause: "[clause]"
       Control description: "[control]"
       Does the control satisfy the clause? Provide confidence (0‑1) and brief rationale.
       ```
   - LLM returns JSON: `{controlId, confidence, rationale}`.
   - Service aggregates, selects top N (≥ confidence threshold) and returns to UI.
3. UI displays cards with confidence badge and Explanation button.

### 3.3 Explainability
1. User clicks Explain on a card → `GET /api/mappings/{mappingId}/explain`.
2. Explain Service re‑runs the LLM prompt with ask for detailed reasoning (step‑by‑step, citations).
3. Returns structured explanation: 
   - regulationClauseText
   - controlDescription
   - steps: [{action, detail}]
   - confidenceBreakdown: {keywordMatch: 0.3, semanticSimilarity: 0.5, llmJudgment: 0.2}
   - citations: [{source: "regulation.pdf", page: 12}]
4. UI renders modal.

### 3.4 Policy Authoring (Control CRUD)
- Standard REST endpoints backed by PostgreSQL via Prisma.
- Supports soft delete, versioning (each update creates new version row with `effectiveFrom` timestamp).

### 3.5 Audit Export
1. `POST /api/audit/export` with filters (date range, regulationIds).
2. Audit Service queries:
   - Accepted mappings (with timestamps, userId).
   - Related explanations.
   - Regulation version hashes.
   - Org info.
3. Compiles JSON payload.
4. Sends to a **PDF generation Lambda** (headless Chrome via puppeteer) → returns PDF binary.
5. Stores PDF in S3 (presigned URL for download) and logs export event.

### 3.6 Change Detection & Notification
- **Change Detector Service** runs on a schedule (e.g., every 1 hr) via EventBridge (cron) or Lambda@Edge.
- For each subscribed regulator feed:
  - Downloads latest version.
  - Computes SHA‑256 hash; compares to stored hash.
  - If differs:
    - Extracts text, re‑embeds new chunks, stores new vectors (with new regulationVersion).
    - Runs mapping diff: compares old vs new vectors to find changed clauses.
    - Calls Mapping Service to get new suggestions for changed clauses.
    - Creates `RegulationChange` event (stored in DB).
    - Publishes to SNS topic → Notification Service sends email & in‑app WebSocket update.
- Notification Service maintains WebSocket connections (via API Gateway WS API) to push real‑time alerts to SPA.

### 3.7 Authentication & Authorization Flow
- SPA initiates login via Auth0 hosted login page (OIDC Auth Code Flow with PKCE).
- Auth0 returns ID & Access token (JWT) with scopes: `read:regulations`, `write:mappings`, etc.
- API Gateway validates JWT (JWKS from Auth0) and forwards relevant claims (sub, orgId, roles) to services.
- Services enforce RBAC: e.g., only Admin can create/delete controls; Analyst can create mappings; Auditor can only view/export.

### 3.8 Observability
- **Logging**: Structured JSON logs sent to CloudWatch Logs (or Datadog) via Lambda extensions.
- **Metrics**: Custom metrics (mappingsCreated, regulationIngestLatency, llmTokenUsage) emitted via Embedded Metric Format (EMF) to CloudWatch.
- **Tracing**: AWS X‑Ray SDK wrapped around Lambda functions; traces propagate through API Gateway → Lambda → downstream services (S3, RDS) visible in X‑Ray console.
- **Alerts**: CloudWatch Alarms on error rates, latency > 2 s, throttling events.

## 4. Deployment Model

### 4.1 Cloud‑SaaS (Primary)
- **Infrastructure as Code**: AWS CDK (TypeScript) defines VPC, subnets, RDS Aurora (PostgreSQL), Elasticache (Redis), S3 buckets, API Gateway, Lambda functions, ECS/Fargate services for longer‑running AI workloads (LLM inference via container with GPU if needed).
- **CI/CD**:
  - Push to `main` triggers GitHub Actions:
    - Install pnpm, run lint + unit tests.
    - Build Docker images for API services (if any) and push to ECR.
    - Deploy CDK stack (`cdk deploy`).
    - Run Playwright smoke tests against staging endpoint.
    - If success, promote to prod via manual approval or automatic if tests pass.
- **Environments**: `dev`, `staging`, `prod` (separate AWS accounts or same account with namespace).
- **Domain**: API served via `api.compliance.example.com`; SPA hosted on CloudFront distribution at `app.compliance.example.com`.

### 4.2 Optional On‑Prem / Air‑Gap
- Provide a `docker-compose.yml` and Helm chart that runs the same set of containers:
  - `api-gateway` (Kong or Traefik)
  - `postgres` (official image)
  - `redis`
  - `minio` (S3‑compatible)
  - `api-services` (same Node.js containers, pointing to local DB & MinIO)
  - `llm-service` (optional: can use local Llama‑cpp server via `llamacpp-python` wrapper).
- Configuration via environment variables or a `config.yaml`; includes feature flag `localMode=true`.
- The SPA can be served from the same NGINX container, pointed to `http://localhost`.
- For truly air‑gap (no internet), the LLM service must be self‑hosted; otherwise, the agent can still reach external LLM via a corporate proxy (if allowed).
- Updates: provide new Docker images via internal registry; customers pull and redeploy.

## 5. Security Controls

| Control | Implementation |
|---------|----------------|
| **Identity & Authentication** | Auth0 OIDC (MFA enforced); service‑to‑service JWTs signed by internal private key (or use AWS IAM Roles for Lambda). |
| **Authorization** | RBAC middleware; attribute‑based checks for org‑level tenancy. |
| **Data Encryption** | S3 SSE‑S3 or SSE‑KMS; RDS storage encrypted; Redis optionally encrypted in transit; volume encryption on EBS/EKS nodes. |
| **Network Security** | VPC with private subnets for DB/Redis; API Gateway in public subnets; security groups restrict traffic to needed ports; no public DB access. |
| **Secrets Management** | AWS Secrets Manager for DB credentials, API keys, LLM API keys; referenced in task definitions. |
| **Input Validation** | Schema validation (Zod) on all API endpoints; sanitize file uploads (limit size, virus scan via ClamAV Lambda). |
| **Audit Logging** | Every mutating action writes to `audit_log` table (who, what, when, outcome); retained per compliance policy (e.g., 7 years). |
| **Pen‑Testing & Vulnerability Scanning** | Quarterly third‑party pen test; automated Dependabot, Snyk scans; container image scanning via ECR scanning. |
| **GDPR/CCPA** | Data subject request endpoints (export, delete) built into API; ability to anonymize regulation text if needed. |
| **ISO 27001 / SOC 2** | Controls mapped to policies; evidence collected via automated logs, configurations, and access reviews. |

## 6. Scalability & Performance

- **Stateless API Layer**: Horizontal scaling via Lambda concurrency limits or Fargate service auto‑scaling based on CPU/memory or request count (CloudWatch alarms).
- **Database Read Replicas**: Aurora replicas for heavy read workloads (regulation search, control listings).
- **Caching**: Redis caches recent regulation extracts, mapping results (TTL 10 min) to reduce LLM calls.
- **Vector Search**: PGVector provides approximate nearest neighbor (ANN) indexes (IVFFLAT) for sub‑second similarity search over millions of embeddings.
- **LLM Inference**: Batch requests; use async pooling; if using external provider (OpenAI) respect rate limits; for self‑hosted Llama, allocate GPU instances and configure concurrency.
- **CDN**: SPA assets cached at edge; API responses (public, non‑personal) can be cached via CloudFront with appropriate TTL.
- **Load Testing**: Use k6 or Locust to simulate 1k concurrent users; tune Lambda reserved concurrency and DB connection pool sizes.

## 7. Monitoring & Alerting (Sample Metrics)

| Metric | Threshold | Action |
|--------|-----------|--------|
| API 5xx errors | > 1% per 5 min | PagerDuty alert |
| Mapping latency (p95) | > 3 s | Scale Lambda concurrency, check LLM latency |
| LLM token usage per org | > 80% of daily quota | Notify org admin, suggest optimization |
| DB connection pool usage | > 80% | Consider read replica or increase max connections |
| S3 PUT errors | > 0.5% | Check IAM permissions, retry with backoff |
| WebSocket disconnect rate | > 5% | Investigate network, enable sticky sessions if needed |
| Regulatory change detection lag | > 30 min | Review scheduler, increase frequency |

## 8. Future Extensions (Post‑MVP)

- **Workflow Engine**: Integrate Temporal or Camunda for approval chains, task assignments.
- **Advanced Analytics**: Dashboard with PowerBI/Looker embeddings showing compliance trends.
- **Multi‑Tenant SaaS**: Stronger isolation via schema-per-tenant or row‑level security + encrypted tenant keys.
- **Marketplace**: Allow third‑party regulators to submit feeds via API; revenue share.
- **Mobile Companion App**: React Native for offline data capture (e.g., photos of signed policies) syncing when online.
- **EDR Integration**: Push compliance events to SIEM (Splunk, QRadar) via webhook.
- **AI Model Fine‑Tuning**: Private LLM fine‑tuned on org‑specific regulation corpus for higher accuracy.

---

*End of Architecture Plan*.