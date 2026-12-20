# Trending Project Ideas

**Week of 2026-12-20** | [About this project](ABOUT.md)

---

> **What's new this week**
>
> Workflow automation has emerged as a distinct theme beyond last week's AI infrastructure focus, with n8n, Plane, and Cal consolidating orchestration capabilities. Secret scanning and credential verification have crystallized into a dedicated infrastructure category (TruffleHog, Nuclei) separate from general DevSecOps. Rust's reach has expanded from editors/VCS into data processing and vector databases, displacing Python-centric tooling in performance-critical domains. Identity and access control infrastructure now represents a parallel pillar to secrets management, reflecting zero-trust architecture adoption.

---

## Trending Topics


### Workflow automation and integration platforms

Fair-code and open-source automation platforms (n8n, Plane, Cal) are consolidating no-code/low-code integration with native AI capabilities, enabling teams to orchestrate complex multi-service workflows without vendor lock-in.

<details>
<summary>Supporting repos (3)</summary>


- [n8n-io/n8n](https://github.com/n8n-io/n8n)

- [makeplane/plane](https://github.com/makeplane/plane)

- [calcom/cal.diy](https://github.com/calcom/cal.diy)


</details>


### Credential verification and secret scanning infrastructure

Tools like TruffleHog and Nuclei are maturing secret detection, vulnerability scanning, and credential verification into production-grade infrastructure for DevSecOps pipelines and compliance automation.

<details>
<summary>Supporting repos (3)</summary>


- [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog)

- [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)

- [projectdiscovery/nuclei-templates](https://github.com/projectdiscovery/nuclei-templates)


</details>


### Rust performance ecosystems and system tooling

Rust continues displacing incumbents in data processing (Polars), linting (Ruff), vector databases (Qdrant), and runtime optimization, driven by safety and performance requirements in AI/ML and infrastructure stacks.

<details>
<summary>Supporting repos (4)</summary>


- [pola-rs/polars](https://github.com/pola-rs/polars)

- [astral-sh/ruff](https://github.com/astral-sh/ruff)

- [qdrant/qdrant](https://github.com/qdrant/qdrant)

- [slint-ui/slint](https://github.com/slint-ui/slint)


</details>


### Headless CMS and backend abstraction layers

Platforms like Directus and projects emphasizing database-first backend design enable developers to generate APIs, admin panels, and content management from schema without custom backend code.

<details>
<summary>Supporting repos (3)</summary>


- [directus/directus](https://github.com/directus/directus)

- [DioxusLabs/dioxus](https://github.com/DioxusLabs/dioxus)

- [oven-sh/bun](https://github.com/oven-sh/bun)


</details>


### Identity and access control infrastructure

Open-source identity platforms (Zitadel, Headscale) and self-hosted networking primitives are enabling enterprises to build zero-trust architecture and federated identity systems without proprietary SaaS dependencies.

<details>
<summary>Supporting repos (3)</summary>


- [zitadel/zitadel](https://github.com/zitadel/zitadel)

- [juanfont/headscale](https://github.com/juanfont/headscale)

- [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)


</details>


---

## Project Ideas

### Short — Weekend Build (4–12 hours, one developer)




#### Workflow automation and integration platforms


##### Workflow Execution Replay and Audit Dashboard

Build a lightweight dashboard that captures execution traces from n8n workflow runs, records variable state at each step, and enables reverse playback to inspect intermediate outputs and identify failure points. Export execution snapshots for compliance and debugging.

**Why now:** Teams automating critical workflows need post-mortem visibility when integrations fail silently; replay capability accelerates root cause analysis without re-triggering external services.

**Stack hints:** `TypeScript`, `n8n API`, `SQLite`, `React`






#### Credential verification and secret scanning infrastructure


##### Secret Rotation Dryrun Simulator for DevOps Pipelines

Build a CLI tool that simulates credential rotation across a fleet of services by parsing TruffleHog scan results and mapping credential dependencies. Generate a visual dependency graph showing which services would need updates, detect circular dependencies, and test rotation sequences in isolation.

**Why now:** Teams rotating secrets at scale risk cascading failures; a dry-run simulator identifies conflicts before applying rotations to production infrastructure.

**Stack hints:** `Go`, `TruffleHog API`, `Graphviz`, `Cobra`






#### Rust performance ecosystems and system tooling


##### Polars DataFrame Schema Versioning and Migration CLI

Build a Rust CLI that tracks schema changes in Polars dataframes over time, detects breaking changes (column removals, type mismatches), and auto-generates migration scripts. Flag non-backward-compatible transformations and suggest migration strategies.

**Why now:** Data pipelines using Polars suffer from schema drift; a versioning tool prevents silent data loss and downstream processing errors when schemas evolve.

**Stack hints:** `Rust`, `Polars`, `Serde`, `Clap`






#### Headless CMS and backend abstraction layers


##### Directus Content Approval Workflow Engine

Build a plugin for Directus that layers multi-stage approval workflows on top of content collections. Define who can edit, review, and publish at each stage, with notifications and rollback capability for rejected changes.

**Why now:** Headless CMS adoption by teams requires governance; a workflow layer enables editorial control without custom backend logic.

**Stack hints:** `TypeScript`, `Directus SDK`, `Vue.js`






#### Identity and access control infrastructure


##### Zitadel Federation Attribute Mapper and Sync

Build a TypeScript utility that maps and syncs user attributes between multiple Zitadel organizations and external identity providers. Handle attribute transformations, conflict resolution, and audit logging for federated identity scenarios.

**Why now:** Enterprises building zero-trust systems need to synchronize identities across federated Zitadel instances; attribute mapping reduces manual provisioning overhead.

**Stack hints:** `TypeScript`, `Zitadel API`, `node-fetch`





---

### Medium — 1–2 Week Project (20–50 hours, portfolio-worthy)




#### Workflow automation and integration platforms


##### n8n Workflow Cost Attribution and Optimization Analyzer

Build a full-stack system (Node.js + React) that instruments n8n workflows, tracks API call costs to third-party integrations (by step and service), and correlates execution time with cost. Recommend optimizations (batching, caching, rate-limit tuning) and provide cost forecasting.

**Why now:** Organizations scaling automation workflows need visibility into integration costs; cost attribution by workflow step enables data-driven optimization decisions.

**Stack hints:** `Node.js`, `React`, `PostgreSQL`, `n8n API`, `Chart.js`






#### Credential verification and secret scanning infrastructure


##### TruffleHog Finding Remediation Workflow Orchestrator

Build a full-stack platform (Go + React) that integrates TruffleHog scan results with incident response workflows. Auto-detect credential type, suggest remediation actions (rotation, revocation, invalidation), trigger n8n workflows for multi-service credential rotation, and track remediation status with audit trails.

**Why now:** Teams detecting leaked credentials need coordinated remediation across dependent services; orchestration reduces mean-time-to-remediate and prevents manual coordination errors.

**Stack hints:** `Go`, `React`, `PostgreSQL`, `TruffleHog API`, `n8n SDK`






#### Rust performance ecosystems and system tooling


##### Polars Data Quality Monitoring and Drift Detection

Build a Rust-based data profiler that monitors Polars dataframe statistics over time (distributions, cardinality, null rates, outlier counts), detects anomalous deviations, and surfaces data quality issues before they propagate. Include alerting and historical trend visualization.

**Why now:** High-performance data pipelines using Polars lack built-in quality monitoring; detecting drift early prevents cascading errors in downstream ML systems.

**Stack hints:** `Rust`, `Polars`, `Arrow`, `Statrs`, `WebAssembly`






#### Headless CMS and backend abstraction layers


##### Directus Multi-Tenant Isolation and Schema Templating

Build a TypeScript extension for Directus that enables schema templating and multi-tenant isolation, allowing SaaS applications to provision isolated content backends for each customer. Include tenant-scoped permission models, usage quotas, and automated schema versioning.

**Why now:** SaaS platforms adopting Directus need multi-tenant safety; a templating system eliminates manual schema provisioning and enforces isolation boundaries.

**Stack hints:** `TypeScript`, `Directus SDK`, `PostgreSQL`, `Prisma`






#### Identity and access control infrastructure


##### Zero-Trust Access Token Lifecycle Manager

Build a full-stack system (Go + React) layered on Zitadel that manages short-lived access tokens across distributed services, enforces token rotation policies, and tracks token lineage (which principals issued tokens to which services). Include anomaly detection for suspicious token usage patterns.

**Why now:** Zero-trust architecture requires granular token lifecycle control; centralized management prevents token compromise and enables real-time revocation.

**Stack hints:** `Go`, `React`, `PostgreSQL`, `Zitadel API`, `gRPC`





---

### Long — 1–3 Month Project (100+ hours, shippable)




#### Workflow automation and integration platforms


##### Enterprise Workflow Governance and Compliance Framework

Build a comprehensive compliance layer (TypeScript/Go backend, React frontend) for n8n that enforces workflow approval gates, audit logging, and regulatory compliance (SOC 2, HIPAA, FedRAMP). Include policy-as-code for workflow constraints, automatic compliance scoring, and drift detection for unapproved workflow modifications.

**Why now:** Enterprises automating sensitive workflows require compliance verification without manually auditing; a governance framework enables regulatory adoption at scale.

**Stack hints:** `TypeScript`, `Go`, `React`, `PostgreSQL`, `n8n API`, `CEL`






#### Credential verification and secret scanning infrastructure


##### Distributed Credential Supply Chain Attestation Platform

Build an end-to-end platform (Go backend, React frontend) that generates cryptographically signed attestations for credential rotation events, integrates TruffleHog leak detection with COSE signing, and enables downstream services to verify credential provenance without trusting intermediaries. Support SLSA compliance and reproducible rotation verification.

**Why now:** Zero-trust systems require proof of credential rotation completeness; attestation enables services to verify that secrets were rotated by authorized actors without trusting a central log.

**Stack hints:** `Go`, `React`, `COSE`, `Protocol Buffers`, `TruffleHog API`, `PostgreSQL`






#### Rust performance ecosystems and system tooling


##### Rust-Native OLAP Analytics Platform with Polars

Build a full-stack OLAP analytics engine (Rust backend with Arrow/Polars, React frontend) that ingests structured data, enables SQL queries compiled to Polars dataframe operations, and provides interactive visualizations. Optimize for sub-second queries on gigabyte-scale datasets and support incremental updates without full recomputation.

**Why now:** Rust's performance advantages in data processing enable analytics platforms that compete with commercial OLAP databases; building a full stack demonstrates why performance-critical tooling is shifting to Rust.

**Stack hints:** `Rust`, `Polars`, `Arrow`, `DataFusion`, `React`, `WebAssembly`






#### Headless CMS and backend abstraction layers


##### Headless CMS Multi-Version Content Management with Directus

Build a full-stack extension platform (TypeScript + React) for Directus that enables versioning, branching, and merging of content collections (similar to Git workflows). Support preview environments, scheduled publications, rollback to previous versions, and collaborative editing with conflict resolution.

**Why now:** Content teams adopting headless CMS need familiar Git-like workflows; a versioning system enables safe experimentation and audit trails without forking databases.

**Stack hints:** `TypeScript`, `React`, `Directus SDK`, `PostgreSQL`, `simple-git`






#### Identity and access control infrastructure


##### Federated Identity and Access Mesh for Microservices

Build a full-stack service mesh authentication layer (Rust daemon + Go control plane + React dashboard) that uses Zitadel for identity, enforces fine-grained access policies between microservices, and provides real-time audit logs of all service-to-service interactions. Enable automatic certificate rotation and anomaly detection for suspicious access patterns.

**Why now:** Zero-trust architecture at scale requires coordination across hundreds of service-to-service connections; a unified mesh prevents lateral movement and enables compliance visibility.

**Stack hints:** `Rust`, `Go`, `React`, `Zitadel API`, `mTLS`, `Protocol Buffers`, `PostgreSQL`





---

## Methodology

This README is automatically regenerated each Sunday using a 7-day rolling aggregate
of [GitHub's trending page](https://github.com/trending?spoken_language_code=en).
Repos are scored by *persistence* — how many days they appeared in the window,
weighted by cumulative stars — to filter out one-day viral spikes. The top 40 repos
are passed to an LLM, which identifies 3–5 durable themes and proposes 9–15 original
project ideas across short, medium, and long scope tiers.
See [ABOUT.md](ABOUT.md) for full methodology details.

---

*Generated 2026-12-14 03:23 UTC · commit `007df04`*
