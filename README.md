# Trending Project Ideas

**Week of 2026-12-21** | [About this project](ABOUT.md)

---

> **What's new this week**
>
> Self-hosted media and personal data management has emerged as a distinct theme, reflecting growing privacy concerns and adoption of decentralized storage. Rust's footprint has expanded beyond the editor/VCS domain into shell environments (Nushell), async runtimes (Tokio), and GUI frameworks (egui), signaling a fundamental shift in systems programming. Container security and orchestration have consolidated into a unified DevSecOps category with Trivy and Meshery leading. Web framework maturity has crystallized around type-safe APIs and developer experience, with TypeScript frameworks and testing tools demonstrating sustained momentum. Credential and infrastructure security themes from last week persist, strengthened by additions like Tailscale and RustDesk representing zero-trust networking adoption.

---

## Trending Topics


### Self-hosted media and data management

Privacy-first platforms for managing photos, videos, notes, and personal data without cloud vendor lock-in. Immich, Joplin, and related projects enable users to retain full control over sensitive personal information.

<details>
<summary>Supporting repos (3)</summary>


- [immich-app/immich](https://github.com/immich-app/immich)

- [laurent22/joplin](https://github.com/laurent22/joplin)

- [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io)


</details>


### Rust system performance and developer tooling

Rust continues displacing incumbents in linting, shell environments, and runtime performance. Projects like Ruff, Nushell, and Tokio demonstrate sustained momentum in replacing Python and JavaScript tooling with performance-critical Rust implementations.

<details>
<summary>Supporting repos (5)</summary>


- [astral-sh/ruff](https://github.com/astral-sh/ruff)

- [nushell/nushell](https://github.com/nushell/nushell)

- [tokio-rs/tokio](https://github.com/tokio-rs/tokio)

- [emilk/egui](https://github.com/emilk/egui)

- [ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide)


</details>


### Container orchestration, vulnerability scanning, and DevSecOps

Tools like Trivy, Docker Compose, and Meshery consolidate infrastructure security, container orchestration, and cloud-native observability. This category reflects enterprises' sustained focus on supply chain security and declarative infrastructure.

<details>
<summary>Supporting repos (3)</summary>


- [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

- [docker/compose](https://github.com/docker/compose)

- [meshery/meshery](https://github.com/meshery/meshery)


</details>


### Modern web frameworks, full-stack type safety, and testing

TypeScript-first frameworks (Svelte, Nestjs, Astro) and end-to-end testing tools (Playwright) are maturing toward developer experience and productivity. tRPC and similar projects emphasize type-safe API boundaries without runtime overhead.

<details>
<summary>Supporting repos (5)</summary>


- [sveltejs/svelte](https://github.com/sveltejs/svelte)

- [microsoft/playwright](https://github.com/microsoft/playwright)

- [nestjs/nest](https://github.com/nestjs/nest)

- [withastro/astro](https://github.com/withastro/astro)

- [trpc/trpc](https://github.com/trpc/trpc)


</details>


### Credential verification, secret scanning, and remote access

TruffleHog, Tailscale, and RustDesk represent a cohesive security category focused on credential leakage detection, zero-trust networking, and secure remote access without traditional VPN infrastructure.

<details>
<summary>Supporting repos (3)</summary>


- [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog)

- [tailscale/tailscale](https://github.com/tailscale/tailscale)

- [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)


</details>


---

## Project Ideas

### Short — Weekend Build (4–12 hours, one developer)




#### Self-hosted media and data management


##### Immich AI-Powered Photo Deduplication Engine

Build a lightweight plugin for Immich that uses perceptual hashing and ML embeddings to identify and deduplicate visually similar photos stored across libraries. Surface duplicate candidates with confidence scores, allowing batch approval for deletion or merging of metadata.

**Why now:** Self-hosted photo libraries grow rapidly without built-in deduplication; users waste storage on near-duplicates from burst shooting, screenshots, and accidental re-imports.

**Stack hints:** `TypeScript`, `Immich API`, `OpenCV.js`, `React`






#### Rust system performance and developer tooling


##### Ruff Rule Compliance Scorer for Legacy Python Codebases

Build a CLI tool that runs Ruff on a Python codebase, scores compliance against a custom ruleset, tracks improvements over time, and identifies which rules have the highest impact on code quality. Export compliance reports in JSON and HTML.

**Why now:** Teams migrating Python codebases to Ruff need visibility into which linting rules are most impactful; a compliance scorer accelerates adoption by quantifying improvement.

**Stack hints:** `Rust`, `Ruff API`, `Clap`, `Serde`






#### Container orchestration, vulnerability scanning, and DevSecOps


##### Trivy Vulnerability Remediation Priority Ranker

Build a CLI tool that integrates Trivy scan results, correlates vulnerability severity with actual service dependencies (via Docker Compose or Kubernetes manifests), and ranks vulnerabilities by blast radius and exploitability. Generate actionable remediation roadmaps.

**Why now:** Teams scanning container images with Trivy face overwhelming vulnerability lists; prioritization by actual exposure prevents alert fatigue and focuses remediation on highest-risk vulnerabilities.

**Stack hints:** `Go`, `Trivy API`, `Graphviz`, `Docker SDK`






#### Modern web frameworks, full-stack type safety, and testing


##### Svelte Component Token-Based Theme Generator

Build a CLI tool that generates Svelte component libraries and CSS token files from design token JSON (Figma tokens, Style Dictionary). Automatically create theme variants, document component APIs, and sync tokens to live Svelte stores for reactive theme switching.

**Why now:** Svelte teams adopting design systems need fast component generation and token synchronization; a CLI tool eliminates manual token maintenance and keeps component libraries in sync with design specs.

**Stack hints:** `Svelte`, `TypeScript`, `Clap`, `Handlebars`






#### Credential verification, secret scanning, and remote access


##### TruffleHog Credential Rotation Dryrun Simulator

Build a CLI tool that takes TruffleHog scan results, models credential dependencies across services, and simulates rotation sequences to detect circular dependencies and service-to-service breaks before applying rotations in production.

**Why now:** Teams rotating credentials at scale risk cascading failures; a simulator identifies conflicts before applying rotations without manual dependency mapping.

**Stack hints:** `Go`, `TruffleHog API`, `Graphviz`, `Cobra`





---

### Medium — 1–2 Week Project (20–50 hours, portfolio-worthy)




#### Self-hosted media and data management


##### Joplin Privacy Audit and Export Compliance Tool

Build a full-stack utility (Node.js + React) that audits Joplin note encryption, generates GDPR/CCPA compliance reports, tracks data residency across sync backends, and enables selective export with redaction for sensitive information. Include encryption key rotation and backup verification.

**Why now:** Self-hosted note apps storing sensitive information require compliance auditing; a tool automates verification of encryption, backup integrity, and data portability without manual inspection.

**Stack hints:** `TypeScript`, `Joplin API`, `React`, `SQLite`, `libsodium`






#### Rust system performance and developer tooling


##### Nushell Plugin Ecosystem and Package Manager

Build a full-stack package manager and plugin registry (Rust + React) for Nushell plugins, enabling one-click installation, automatic dependency resolution, and version management. Include a plugin marketplace with ratings, usage statistics, and automated compatibility testing.

**Why now:** Nushell adoption requires ecosystem tooling; a package manager reduces friction in discovering and installing community plugins, accelerating adoption of the shell.

**Stack hints:** `Rust`, `Nushell API`, `React`, `PostgreSQL`, `GitHub API`






#### Container orchestration, vulnerability scanning, and DevSecOps


##### Kubernetes Mesh Deployment Advisor with Meshery

Build a full-stack system (Go + React) that integrates Meshery with cluster audit logs, analyzes service-to-service traffic patterns, and recommends optimal mesh deployment strategies (canary, blue-green, shadow). Generate deployment playbooks with rollback procedures.

**Why now:** Teams adopting service meshes through Meshery need guidance on deployment patterns; an advisor reduces risk by modeling traffic shifts and generating tested playbooks.

**Stack hints:** `Go`, `Meshery API`, `React`, `Kubernetes API`, `Protocol Buffers`






#### Modern web frameworks, full-stack type safety, and testing


##### Playwright Test Flakiness Analyzer and Fix Suggester

Build a full-stack system (TypeScript + React) that runs Playwright tests repeatedly, correlates flakiness with timing, DOM stability, and async operations, and suggests fixes (waits, retries, element selectors). Generate a flakiness dashboard and trend analysis.

**Why now:** Teams using Playwright for end-to-end testing struggle with intermittent failures; a flakiness analyzer identifies root causes and proposes actionable fixes, reducing test maintenance burden.

**Stack hints:** `TypeScript`, `Playwright`, `React`, `PostgreSQL`, `Jest`






#### Credential verification, secret scanning, and remote access


##### Tailscale Policy Engine with Attribute-Based Access Control

Build a full-stack policy management system (Go + React) layered on Tailscale that enables fine-grained attribute-based access control (ABAC) across devices. Define policies based on user roles, device type, OS, location, and time-of-access; include real-time policy enforcement and audit logging.

**Why now:** Tailscale users building zero-trust networks need attribute-based policies beyond IP ranges; a policy engine enables granular access control without forking device configuration.

**Stack hints:** `Go`, `Tailscale API`, `React`, `PostgreSQL`, `CEL`





---

### Long — 1–3 Month Project (100+ hours, shippable)




#### Self-hosted media and data management


##### Immich Media Synchronization and Cloud Backup Orchestrator

Build a full-stack application (Go backend + React frontend) that orchestrates selective media synchronization between Immich libraries and multiple cloud backends (S3, Backblaze, Wasabi) with encryption, deduplication, and bandwidth optimization. Include scheduled backups, selective sync rules, and recovery procedures.

**Why now:** Self-hosted media libraries require robust backup strategies; a synchronization orchestrator enables encrypted cloud backup while maintaining privacy and avoiding vendor lock-in.

**Stack hints:** `Go`, `React`, `Immich API`, `AWS SDK`, `PostgreSQL`






#### Rust system performance and developer tooling


##### Rust Systems Performance Profiler and Optimization Advisor

Build an end-to-end profiling and optimization platform (Rust daemon + Go control plane + React dashboard) that instruments Rust applications, collects flamegraph data, correlates performance regressions with code commits, and recommends algorithmic and concurrency optimizations based on profiling patterns.

**Why now:** Rust's performance advantage requires visibility into bottlenecks; a full-stack profiler enables data-driven optimization across teams building performance-critical systems.

**Stack hints:** `Rust`, `Go`, `React`, `Perf`, `Flamegraph`, `PostgreSQL`






#### Container orchestration, vulnerability scanning, and DevSecOps


##### Kubernetes Security Posture Dashboard with Trivy and OPA Integration

Build a comprehensive security dashboard (Go backend + React frontend) that aggregates Trivy vulnerability scans, OPA policy violations, RBAC misconfigurations, and network policies across Kubernetes clusters. Provide security scoring, compliance trending, and automated remediation suggestions with audit trails.

**Why now:** Enterprises managing multi-cluster Kubernetes environments need unified security visibility; a dashboard consolidates Trivy and policy data to enable data-driven security decisions.

**Stack hints:** `Go`, `React`, `Kubernetes API`, `Trivy API`, `OPA API`, `PostgreSQL`






#### Modern web frameworks, full-stack type safety, and testing


##### Full-Stack Type-Safe API Testing Framework with tRPC

Build a comprehensive testing framework (TypeScript) that leverages tRPC's type information to auto-generate test suites, mock clients, and contract tests. Include property-based testing, mutation testing, and regression detection. Generate visual API documentation and coverage reports.

**Why now:** Teams adopting tRPC need testing tools that leverage type safety; a framework that auto-generates tests from tRPC schema reduces test maintenance and improves coverage.

**Stack hints:** `TypeScript`, `tRPC`, `Vitest`, `fast-check`, `React Testing Library`






#### Credential verification, secret scanning, and remote access


##### Zero-Trust Infrastructure Audit and Compliance Framework

Build an end-to-end compliance platform (Go backend + React frontend) that audits zero-trust infrastructure components (TruffleHog leaks, Tailscale policies, RustDesk sessions) against SOC 2, Zero Trust eXtended (ZTX) framework, and custom policies. Generate compliance scorecards, automate remediation, and provide real-time alerting.

**Why now:** Enterprises adopting zero-trust architecture need compliance verification across multiple security tools; a unified audit platform enables regulatory adoption and drift detection.

**Stack hints:** `Go`, `React`, `TruffleHog API`, `Tailscale API`, `RustDesk API`, `PostgreSQL`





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

*Generated 2026-12-20 16:55 UTC · commit `eaa752c`*
