# Technology Stack - AI‑Native Compliance SaaS

## Frontend (Client‑Side)
| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | **React 18** with **TypeScript** | Mature ecosystem, strong type safety, excellent tooling, easy to hire. |
| UI Library | **Radix UI** (primitives) + **Tailwind CSS** | Accessible, unstyled primitives let us build custom design; Tailwind for rapid utility‑first styling. |
| State Management | **React Query** (TanStack) for server state; **Zustand** or **Context** for UI state. | React Query handles caching, background updates, optimistic updates out‑of‑the‑box. |
| Form Handling | **React Hook Form** + **Zod** validation | Minimal re‑runs, easy schema validation. |
| Routing | **React Router v6** | Declarative, nested routes, lazy loading. |
| Code Quality | **ESLint** (Airbnb + plugin:@typescript), **Prettier**, **Husky** + **lint‑staged** | Consistent style, catch errors early. |
| Testing | **Vitest** + **React Testing Library** (unit); **Playwright** (e2e) | Fast unit tests, reliable browser automation. |
| Build Tool | **Vite** (React plugin) | Lightning‑fast dev server, optimized production build. |
| Deployment | Static assets served via **CDN** (Cloudflare / AWS CloudFront) | Low latency, easy cache invalidation. |

## Backend (Server‑Side)
| Layer | Choice | Reason |
|-------|--------|--------|
| Runtime | **Node.js 20** (or **Bun**) with **TypeScript** | Familiar, strong async performance, rich library ecosystem. |
| API Framework | **Express** (or **Fastify**) + **TypeORM** / **Prisma** | Prisma provides type‑safe ORM, migrations; Fastify for high throughput if needed. |
| API Gateway | **AWS API Gateway** (REST) or **Kong** (self‑hosted) | Handles throttling, auth, request/response transformation, easy integration with Lambda. |
| Serverless Functions | **AWS Lambda** (Node.js) – or **Cloudflare Workers** for edge | Auto‑scale, pay‑per‑use, easy to deploy AI workloads via container images. |
| Container Orchestration (for AI services) | **Amazon ECS/Fargate** or **Kubernetes (EKS)** | For heavier LLMs that need GPU or longer runtime. |
| Database | **PostgreSQL** (managed via Amazon RDS Aurora) + **Prisma** | Relational schema for orgs, users, controls, mappings, audit logs; strong JSONB for flexible metadata. |
| Cache | **Redis** (Amazon Elasticache) | Store temporary extraction results, rate‑limit counters, session stores. |
| Object Storage | **Amazon S3** (or compatible) | Store raw regulation PDFs, extracted text, export artifacts; versioning & lifecycle policies. |
| Search / Vector | **PGVector** (PostgreSQL extension) or **Weaviate** | Store embeddings of regulation clauses for semantic similarity / retrieval‑augmented generation. |
| AI/ML | **Large Language Model** (e.g., OpenAI GPT‑4‑turbo, or open‑source Llama 3 via HuggingFace) accessed via API; **Embedding model** (e.g., text‑embedding‑3‑small) for retrieval. | LLM for generating mapping suggestions & explanations; embeddings for quick lookup. |
| Authentication | **Auth0** (or Azure AD B2B) – supports OIDC, SAML, SCIM | Enterprise‑ready SSO, MFA, user provisioning. |
| Authorization | Role‑Based Access Control (RBAC) enforced at API middleware; roles: Admin, Analyst, Auditor, Viewer. |
| Observability | **Datadog** (logs, metrics, tracing) or **OpenTelemetry** + **Jaeger** + **Prometheus** + **Grafana**. |
| CI/CD | **GitHub Actions** – lint, test, build Docker images, deploy to ECS/Fargate or Lambda via CDK. |
| Infrastructure as Code | **AWS CDK** (TypeScript) or **Terraform** | Version‑controlled infra, reproducible environments. |
| Security | - Secrets in **AWS Secrets Manager** / **Parameter Store**.<br>- Data encrypted at rest (S3, RDS) and in transit (TLS 1.3).<br>- Regular dependency scanning (npm audit, Dependabot).<br>- Periodic penetration testing & SOC 2 Type II preparation. |
| Local Agent (optional) | Docker container exposing same API endpoints; can be run on‑prem or air‑gapped. Uses same codebase; config points to local storage & optional local LLM (e.g., Llama‑cpp). | Allows isolated deployment while keeping UI identical. |

## Dev Tools & Practices
- **Package Manager**: pnpm (fast, deterministic).
- **Monorepo** (optional): `apps/web`, `packages/api`, `packages/ai-service`, `packages/ui-kit` using TurboRepo or Nx.
- **Code Generation**: Prisma generates TypeScript types from DB schema.
- **Feature Flags**: LaunchDarkly or open‑source Unleash for gradual rollouts.
- **Documentation**: Storybook for UI components; Swagger/OpenAPI for API specs (generated via tsoa or typia).
- **Release Process**: Semantic versioning; changelog via conventional commits.

## Why This Stack Fits the MVP
- **Speed**: Vite + React + Tailwind enables rapid UI iteration.
- **Scalability**: Serverless + containers let us scale AI workloads independently.
- **Enterprise‑grade**: Auth0, PostgreSQL, Redis, S3, observability cover security, compliance, and ops needs.
- **Flexibility**: Same API powers both cloud SaaS and optional on‑prem agent.
- **Cost‑Effective**: Pay‑only‑for‑use Lambda/Fargate; free tier services for early validation.