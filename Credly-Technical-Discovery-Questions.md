# Credly Platform — Technical Discovery Questions
## Red Hat × IBM Consulting · Pre-Engagement Due Diligence
### Submitted to: Pearson / Credly Engineering Team
### Date: March 2026

---

## 1. Application Architecture — Monolith vs Microservices

1. Is the Credly platform a **monolithic application** or already decomposed into microservices?
   - If monolith: what is the primary language and framework (Ruby on Rails, Node.js, Java Spring, other)?
   - If microservices: how many discrete services exist today, and do they each have independent deployable units?

2. What is the **primary application runtime**?
   - Ruby on Rails (we see Sidekiq referenced — this implies Rails)?
   - Node.js / TypeScript?
   - Java / Kotlin (Spring Boot / Quarkus)?
   - Go?
   - Polyglot mix — if so, which services use which language?

3. Is there a **public or internal API gateway** sitting in front of the application services today (e.g., Kong, AWS API Gateway, Nginx, Envoy)?

4. What is the **deployment unit** today — a single container image, or separate images per service? Are images stored in AWS ECR?

---

## 2. Web Services & API Specifications

5. Can you provide **OpenAPI / Swagger specifications** (or Postman collections) for all external-facing APIs?
   - Badge issuance API
   - Badge verification / public credential lookup API
   - Wallet / earner profile API
   - OAuth / SAML SSO federation endpoints
   - Blockchain anchor/verification endpoints
   - Any partner / enterprise issuer APIs

6. What is the **authentication model** for each API surface?
   - API key, OAuth2 (which grant types), JWT, mTLS?
   - Are there separate auth flows for issuers vs earners vs enterprise admins?

7. What are the **rate limits and SLA tiers** per API today — are there tiered plans (free, enterprise, partner)?

8. Are there any **webhooks or event callbacks** that enterprise customers are subscribed to (e.g., badge issued event POSTed to customer endpoint)?

9. What is the **current CDN/edge layer** — CloudFront distribution config, WAF rules, custom domain setup, and are there any Lambda@Edge functions performing edge logic (auth, redirects, A/B, geo-routing)?

---

## 3. Kubernetes Workers — What Runs in K8s Today?

10. What workloads are **currently deployed to Kubernetes/EKS**?
    - Please list each Deployment / StatefulSet / DaemonSet name and its purpose
    - Which workloads are stateless (web/API tier) vs stateful (cache, search, messaging)?

11. What **Kubernetes worker node types** are in use today (instance family, CPU/memory profile)?
    - Are there dedicated node groups per workload type (web, worker, ML/data)?
    - Are spot/preemptible instances used for any workers?

12. What is the **current pod count at peak** across all namespaces? What namespace structure is used (one per env, one per service, or flat)?

13. Are there any **CronJobs or Jobs** running in Kubernetes — what do they do and on what schedule?

14. What **Kubernetes add-ons / operators** are installed on the EKS cluster today (e.g., Cluster Autoscaler, Karpenter, AWS Load Balancer Controller, ExternalDNS, Cert-Manager, Sealed Secrets)?

---

## 4. Background Worker Processes (Sidekiq / Queue Workers)

15. **What job queues exist in Sidekiq today** — please list all queue names and their relative priority/weight.

16. For each queue, what are the **worker classes / job types** and what do they do? Specifically we need to understand:
    - Badge issuance workers — what does the issuance pipeline do step by step?
    - Email / notification workers — what triggers them and what providers are used (SendGrid, SES, other)?
    - Blockchain anchoring workers — what chain, what write frequency, what external service?
    - Analytics / reporting workers — what do they compute and where do results land?
    - Image processing workers — badge artwork generation, thumbnail, PDF rendering?
    - Any data sync / integration workers (Salesforce, LMS, HR systems)?

17. What is the **current Sidekiq concurrency** per process, and how many Sidekiq processes run in parallel at peak?

18. What is the **average and peak job queue depth** for each queue — and what is the acceptable processing latency per job type?

19. Are there any **long-running jobs** (>60 seconds) that would be incompatible with Knative's scale-to-zero model without modification?

---

## 5. Messaging — Apache Pulsar

20. What **Pulsar topics** exist today — please list topic names, retention policies, and which producers/consumers are attached?

21. Is Pulsar used for **async event streaming** (badge events, webhook fan-out), **task queuing** (replacing or supplementing Sidekiq), or both?

22. Is Pulsar **self-hosted on EKS** or is a managed service in use (StreamNative Cloud, Astra Streaming)?

23. The RFP scope mentions migrating to **Kafka + Redis** — is the Pulsar → Kafka migration already approved by Credly engineering, or is this still under evaluation? Are there any Pulsar-specific features in use (multi-tenancy, geo-replication, tiered storage) that have no direct Kafka equivalent?

---

## 6. Data Layer

24. What **PostgreSQL extensions** are in use today (e.g., pgvector, PostGIS, pg_partman, uuid-ossp, hstore, ltree)?

25. What is the current **database size** (data + indexes, in GB), number of tables, and approximate row counts for the largest tables?

26. Are there **multiple databases** or a single PostgreSQL instance — one DB per tenant, schema-per-tenant, or a shared multi-tenant schema?

27. What **Elasticsearch / OpenSearch indices** exist, what is the index size, and what are the primary search use cases (badge search, earner lookup, full-text)?

28. What is the **Redis usage pattern**:
    - Session store only?
    - Sidekiq backend (job persistence)?
    - Application-level caching (query cache, rate limiting, feature flags)?
    - Approximate Redis memory footprint at peak?

29. Is **Redshift / the data warehouse** used for operational queries or analytics-only? What ETL/ELT tooling moves data from RDS → Redshift (Glue, dbt, Fivetran)?

---

## 7. Security & Compliance

30. What **secrets management** is in use today — AWS Secrets Manager, Parameter Store, HashiCorp Vault, or env vars baked into manifests/config?

31. Are container images **currently scanned** for CVEs as part of the CI/CD pipeline — if so, what tooling (Snyk, Trivy, Clair, AWS Inspector)?

32. Is there an existing **SBOM (Software Bill of Materials)** process for container images?

33. Are **network policies** enforced on the EKS cluster today — is pod-to-pod traffic unrestricted, or are there existing rules?

34. What **compliance certifications** does Credly currently hold beyond ISO 27001 (SOC 2 Type II, PCI-DSS, FedRAMP, GDPR)?

---

## 8. CI/CD Pipeline

35. What is the **current CI/CD toolchain** end to end:
    - Source control: GitHub / GitLab / Bitbucket?
    - CI: GitHub Actions / Jenkins / CircleCI / AWS CodeBuild?
    - CD: ArgoCD / Flux / Spinnaker / manual kubectl?
    - Is GitOps already in use, or is CD push-based?

36. What is the **current deployment frequency** to production — daily, weekly, on-demand?

37. What does the **test pipeline** include — unit, integration, contract (Pact), E2E (Cypress/Playwright), load tests?

38. How are **database migrations** managed and deployed — Rails migrations run as a Job/Init container, or separately by a DBA?

---

## 9. Observability & Operations

39. What **Datadog products** are currently active on the Credly account — APM, Logs, Infrastructure, Synthetics, SLOs, RUM, Security (CSPM/SIEM)?

40. Are there existing **Datadog dashboards, monitors, and SLO definitions** that must be replicated in the Azure environment — can these be exported as JSON/Terraform?

41. Beyond Datadog, is there any **distributed tracing** in use (Jaeger, X-Ray, OpenTelemetry instrumentation)?

42. What is the **current on-call / incident response process** — PagerDuty, Opsgenie, or other? Will the Supplier team be in the on-call rotation during hypercare?

---

## 10. Blockchain

43. What **blockchain network** is Credly integrated with — Ethereum mainnet, a permissioned chain (Hyperledger), or a third-party credential anchoring service (Blockcerts, Learning Machine)?

44. Is the blockchain integration **a write-only audit trail** (anchor badge hash on issuance), or is there a read path where verifiers query the chain directly?

45. Is this integration managed via a **third-party SaaS** (e.g., Hyland Credentials, Blockcerts) or custom smart contracts owned by Credly?

---

*Total: 45 discovery questions*
*Please prioritise sections 3 (K8s Workers), 4 (Sidekiq), and 2 (API Specs) for the first response — these are on the critical path for architecture scoping.*
