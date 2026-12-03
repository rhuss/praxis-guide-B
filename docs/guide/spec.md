# Praxis Guide: design

Status: proposed guide spec, awaiting author approval.
Run: 2026-12-03-create-retry. Sources pinned in `baseline.yaml`; the existing site is registered as input `existing-site`.

## Why

### Problem

Applications and providers stop speaking the same language. A client may send OpenAI Responses requests while the model it needs is served through Chat Completions (`ai:README.md`). Each application may hold its own provider key, when one gateway could hold it instead (`ai:docs/filters/providers/credential_inject.md`). Policy for model and tool calls may need a sidecar on every service, when it could run in the proxy process (`praxis-ai-core:docs/filters/http/security/policy.md`). Multi-cluster deployments need to choose among providers across sites without a central request path (`grid:README.md`).

The projects also release on separate lines and embed different Praxis snapshots and policy engine versions (`praxis:Cargo.toml:77`, `ai:Cargo.toml:132`, `ai:Cargo.lock:4035-4037`). That is a limit the guide handles in Status and limits, not the reason the reader is here.

### Outcome

The reader can run a standalone Praxis proxy, then run the Praxis AI gateway on its own released artifact, protect model and tool calls with the Praxis Policy Engine, and operate the deployment, including the optional AI Grid Network multi-region control plane (`praxis:README.md`, `ai:README.md`, `policy:README.md`, `grid:README.md`). Each page is verified against the release tag of the artifact it describes, and the guide states the Praxis snapshot the AI image embeds.

The start page states that outcome in one sentence after the use cases, so a reader knows what they have at the end.

### Components

- **Praxis** is a Rust proxy framework that forwards HTTP and TCP traffic through configurable filters, with routing, load balancing, and TLS built in (`praxis:README.md`).
- **Praxis AI** is an AI gateway built on Praxis that classifies model traffic, routes it to providers, translates provider APIs, and carries agent protocols (`ai:README.md`).
- **Praxis Policy Engine** is a policy engine for Praxis that resolves user, agent, and workload identity, evaluates authorization, delegates credentials, controls data in transit, and emits audit events (`policy:README.md`).
- **AI Grid Network (AGN)**, listed as Praxis Grid on the Praxis website, is a multi-cluster control plane that tells gateways in several Kubernetes clusters which inference providers are currently eligible (`grid:README.md`).

### Fit

Praxis supplies the proxy runtime, listeners, TLS, load balancing, and filter framework, and Praxis AI packages the AI-specific filters and server on top of it (`ai:README.md`, section "Praxis AI and Praxis"). The AI release carries its own Praxis snapshot rather than the standalone release: Praxis AI 0.13.0 pins Praxis `f6659c8a` and Policy Engine 0.7.0 (`ai:Cargo.lock:4035-4037`, `ai:Cargo.toml:132`), while the standalone Praxis 0.8.0 image embeds Policy Engine 0.6.0 (`praxis:Cargo.toml:77`). The `policy` filter embeds the engine in-process on the request path (`praxis-ai-core:docs/filters/http/security/policy.md`). AGN runs beside the gateways as a control plane that publishes a versioned routing overlay, while each gateway keeps its request path and routing decision local (`grid:docs/architecture/overview.md`).

### Why this combination

The same runtime project underlies the standalone proxy and the AI gateway, so listeners, TLS, routing, and the filter pipeline use one configuration model, and the AI gateway adds classification, translation, and provider routing instead of a second proxy tier (`ai:README.md`). Policy runs in the same process as the request path, so identity and authorization decisions need no sidecar or network hop (`praxis-ai-core:docs/filters/http/security/policy.md`, `policy:README.md`). The cost of that design is the release skew: the AI gateway's Praxis snapshot is newer than the standalone proxy release, so the guide verifies each page against the artifact it describes instead of claiming one tested composition.

### Status and limits

Praxis is pre-v1, and its security policy marks every 0.x release unsupported (`praxis:SECURITY.md`). Praxis AI is alpha (`ai:README.md`, `existing-site:content/ai/_index.md`). AGN is a technical preview (`grid:docs/technical-preview-scope.md`). The projects release independently, the released artifacts embed different Praxis snapshots and policy engine versions (`praxis:Cargo.toml:77`, `ai:Cargo.toml:132`, `ai:Cargo.lock:4035-4037`), and the documentation does not present a tested compatibility matrix (`existing-site:content/ai/_index.md`). The guide pins each project at its release tag and pins the Praxis snapshot embedded in the AI 0.13.0 image as a separate source, so a page that describes gateway runtime behavior cites the code the AI image actually runs.

## Purpose

This guide gives an application developer, a gateway configurer, and a platform administrator one verified path from a first proxied HTTP request to an operating AI gateway with policy and optional multi-region routing. Every page is tied to the released artifact it describes and states the build profile or snapshot that artifact uses, so the reader can reproduce the page instead of assembling an untested combination.

## Start page

The start page is the guide's introduction, not a scope statement. It is the first thing a reader reads and must read like the opening of a book:

1. Open with the reader's situation in second person, not with version mechanics.
2. Answer why Praxis AI exists and what it is for, before any version, support status, or product inventory.
3. Give at least four concrete use cases, each pairing a reader situation with the capability that answers it: protocol translation, credential injection, in-process policy, and multi-cluster provider selection.
4. State the end state in one sentence: what the reader has after following the guide.
5. Give an overview of the guide itself: the three reading paths near the top, what the guide covers, and where the architecture and reference sections sit.
6. Keep `file:line` citations out of the prose. Every factual sentence is covered by an exact range in the page's `// Sources:` block; the reader does not see repository paths or line numbers.
7. Close with a first-run pointer.

## Audience and personas

The guide has three reading paths. The first run is a cross-track tutorial that belongs to no persona section; after it, the standalone proxy is the default path and the AI gateway is the advanced path. Each persona section opens with a page that states the reader's outcome and the assumptions the section makes.

### Application developer

The developer calls the deployment from application code. The journey chooses an AI API path, sends a first AI request, authenticates, handles streaming and errors, uses tools and conversation state, runs coding harnesses, and diagnoses a failing request. The section assumes a deployment exists and points to the admin track for getting one running. The first HTTP request through the standalone proxy is in the Overview first-run page, not here.

### Gateway configurer

The configurer shapes the request path in YAML without writing Rust. The journey covers the configuration model, HTTP routing, AI provider routing and model mapping, provider credentials, state and tool exchanges, controls, a four-page policy sequence (model and first policy; authorization; identity and delegation; data controls, audit, and testing), traffic tuning, and a filter selection catalog. The section assumes the instance is running and leaves deployment mechanics to the admin track.

### Platform administrator

The administrator owns the instance. The journey covers deploying the standalone proxy, deploying the AI gateway, TLS and mTLS, health and observability, capacity and scaling, persistence and recovery, the configuration lifecycle, upgrades and version compatibility, the AGN multi-region preview, and diagnosis. The section owns every change that needs a restart, a rollout, or a certificate.

Personas are reading paths, not an org chart. Small teams read all three, and pages cross-link at the boundaries: applying and reloading configuration, TLS, secrets, and multi-region.

## Decisions

- **Baseline.** Every project is pinned at its release tag: Praxis v0.8.0, Praxis AI v0.13.0, Policy v0.7.0, AGN v0.3.2. The Praxis commit embedded in the AI 0.13.0 image (`f6659c8a`) is pinned as a fifth source, `praxis-ai-core`, and gateway runtime pages cite it.
- **Build profile.** The first AI request and basic routing use the standard AI 0.13.0 image. Pages that need managed Responses, conversation state, stores, the agentic loop, MCP tools, or token limits require the `0.13.0-experimental` image or a source build with the named features, and each page says so.
- **AI backend.** The runnable AI pages use OpenAI Responses, matching the upstream quickstart. The coding-harness page uses vLLM with a GPU prerequisite as the verified path and explains the OpenAI-backed differences. Managed providers are variants.
- **First run.** A cross-track `overview/first-run` page deploys the standalone proxy and sends the first HTTP request. The guide has 48 pages.
- **Deployment model (call).** The admin track is container-first with `podman`. Kubernetes appears only in the AGN multi-region page. Praxis and Praxis AI ship container quickstarts rather than first-class Kubernetes manifests, and AGN is the only component installed with Helm and custom resources. A reader who runs the gateway on Kubernetes uses their platform's own deployment mechanism; the guide does not invent one.
- **AGN depth (call).** The multi-region page documents the flow, prerequisites, and preview limits only. A hands-on install needs several Kubernetes clusters, Helm, an operator, consumer and provider gateways, and simulators, which is out of scope for an executed walkthrough. No chart or image versions are pinned for AGN beyond the `grid` source, and the page does not claim a qualified combination. The upstream notes say matching version numbers do not establish compatibility (`grid:README.md`).
- **FIPS depth (call).** FIPS gets notes in the deploy and upgrade pages, not a dedicated track.
- **Reference scope (call).** The reference pages are curated for the journeys; the full filter field reference and APL language reference stay on the product site.
- **Managed state (call).** The state pages carry the upstream lab-only warning and make no production-readiness claim.

## Page list

Page paths are relative to the Antora page directory, without extension. Each outline is one paragraph. Pages that need the experimental image or a source build say so in their prerequisites.

### Overview

**`index`** (start page). Follows the overview contract: outcome first, then one definition per component (Praxis, Praxis AI, the policy engine, AGN), how they fit and why run them together, the big-picture diagram, the ways to run the guide (First run as the default path, the AI gateway as the advanced path, multi-region as an optional extension), status and limits (pre-v1, alpha, technical preview, independent releases, release skew), and one entry per persona. Ends with the baseline note.

**`overview/first-run`**. The cross-track tutorial and the guide's default first step: pull the released Praxis 0.8.0 image, mount a `router` plus `load_balancer` configuration, validate it, start the proxy, send a `curl` request to a local backend, and read the proxy log for that request. Uses `podman`, shows the expected status and body, and ends by naming the tracks that go deeper. Assumes no prior Praxis knowledge.

**`overview/deployment-shapes`**. Compares the three shapes the guide supports: a standalone Praxis proxy, a single AI gateway, and a multi-region gateway with the AGN control plane. For each, states what the reader runs, what it adds over the previous shape, what the reader must supply, which artifact and build profile it uses, and which tracks to read. Explains that the gateway is the same runtime project plus AI filters, and that its released artifact carries a newer Praxis snapshot than the standalone proxy.

**`overview/versions-and-support`**. Explains the independent release lines, what the pinned baseline means, the release skew between the standalone proxy and the AI image, and how versions appear on pages. States the support status of each product, the meaning of alpha and technical preview, and what the guide deliberately does not cover (custom filter development, the full policy language reference, the full filter reference). Tells the reader how to check a page's claims against the pinned tag.

### How Praxis works

**`architecture/life-of-a-request`**. Traces one request from the listener through the filter chain to the upstream and back, naming each stage and where the AI filters, the policy filter, and state handling sit. Explains request and response phases, buffering, and streaming. Uses the request-lifecycle diagram. Cites the standalone Praxis runtime for core stages and the AI core snapshot where the gateway adds behavior.

**`architecture/listeners-chains-filters`**. Explains the configuration model: listeners bind addresses and select filter chains; a chain is an ordered list of filters; filters can route, transform, observe, or respond. Covers ordering effects, conditions and branch chains, and what state filters can keep across requests.

**`architecture/routing-and-backends`**. Explains how requests reach a backend: `router` matches and selects a cluster, `load_balancer` chooses an endpoint, endpoint selection and health remove unhealthy backends, and AI routing adds provider selection by API format, model, or MCP tool name. Explains model rewriting and why configured fallback is not guaranteed by naming several providers.

**`architecture/policy-evaluation`**. Explains where the `policy` filter sits and what it does in order: resolve user, agent, and workload identity; evaluate authorization against APL rules and decision points; delegate audience-scoped credentials; apply data controls; emit an audit event. Explains fail-closed behavior for unknown or ambiguous models and the difference between the filter being compiled in and being configured. States that the standalone 0.8.0 image embeds Policy Engine 0.6.0 while the AI 0.13.0 image embeds 0.7.0, so the policy pages target the AI gateway.

**`architecture/state-and-agents`**. Explains gateway-managed response state, the Conversations endpoints, and the storage backends (PostgreSQL or SQLite), then agent traffic: tool loops, MCP dispatch, A2A follow-ups, and which state outlives a single request. Distinguishes provider-owned state from gateway-owned state and repeats the upstream lab-only limit for managed state.

**`architecture/deployment-topologies`**. Compares a single process, a single gateway in front of providers, and the AGN multi-region layout. Explains the control-plane and data-plane split, what each gateway decides locally, and what AGN does not do (proxy requests, inject credentials, terminate data-plane TLS). Uses the deployment-topologies diagram.

### Application developer guide

**`developer/index`**. Section overview: what the developer achieves, the API shapes the gateway exposes, the assumption that a deployment exists and is reachable, the reason the gateway sits between client and providers (the client keeps its API shape while the gateway owns backend selection and policy), and a link to the admin track. States the per-page journey and the standard versus experimental image split.

**`developer/choose-api-path`**. How to choose among OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A. Explains native forwarding versus translated requests, which differences are contractual, which paths the standard image supports, and how to read the conformance material for the chosen path.

**`developer/first-request`**. Tutorial: send a first OpenAI Responses request through the deployed AI gateway to OpenAI, read the expected status and body, and check the gateway log. States the prerequisites (running gateway, provider key, outbound access) and the standard image's scope: this pipeline forwards and classifies but does not enable managed state, tool execution, or client authorization.

**`developer/authenticate`**. What the gateway expects from a client: provider credentials versus client authentication, identity headers and the trust boundary they assume, and the difference between the gateway rejecting a call (policy) and the upstream rejecting it (credentials or model access). Includes a minimal working header set for the OpenAI path.

**`developer/streaming-errors`**. Streaming responses, cancellation, and error handling from the client side: event shapes, what ends a stream, how errors arrive in streaming and non-streaming modes, what changes under translation, and how to retry safely.

**`developer/tools-and-agents`**. Tool calls, MCP, the agentic loop, and A2A follow-ups from the client's perspective: which requests the client sends, what the gateway executes or forwards, and what the client must keep track of. Requires the experimental image for managed tool loops and repeats the limits the gateway does not hide.

**`developer/conversation-state`**. Gateway-managed Responses state and the Conversations endpoints from the client's side: how to continue a conversation, what the storage mode changes, and what happens to state on retention limits or a backend switch. Requires the experimental image, carries the upstream lab-only warning, and makes no production-readiness claim.

**`developer/coding-harnesses`**. Running Codex, Claude Code, OpenCode, and pi through the gateway: which API shape each uses, the vLLM setup that upstream verified, the GPU prerequisite, the OpenAI-backed differences, and a check the reader can run with their own harness. Requires the translation filters from the experimental image or a source build.

**`developer/troubleshoot`**. A diagnostic sequence for a failing request: classify the status code, check the client's path and model name, separate gateway policy denial from upstream error, inspect streaming and tool failures, and find the matching log or metric. Ends with when to escalate to the configurer or administrator.

### Gateway configuration guide

**`configurer/index`**. Section overview: what the configurer achieves, the assumption that a running instance exists, the boundary with the admin track (semantics here, lifecycle there), and the order: proxy routing first, AI gateway second, then policy and tuning. States which pages need the experimental image.

**`configurer/configuration-model`**. The YAML model in practice: listeners, filter chains, filters, clusters, and shared options; how to validate a file before applying it; what reloads and what needs a restart; and how build features differ from runtime configuration. Links the lifecycle details to the admin track.

**`configurer/route-http`**. Configure a standalone proxy for real traffic: `router`, `load_balancer`, `static_response`, and `headers`, with a complete example. Covers path matching, several backends, and the private-upstream opt-in and why it stays a development setting.

**`configurer/route-ai`**. Route model traffic to providers: select backends by API format, model, or MCP tool name; rewrite client-facing model names; and check fallback and failure behavior rather than assume it. Includes one provider route and one translated route, and states which filters the standard image lacks.

**`configurer/credentials`**. Configure provider credentials without publishing them: credential injection, callout credential handling, and the trust boundary around identity supplied in headers. States which parts of the request path can see a secret and which must not.

**`configurer/state-tools`**. Enable gateway-managed state and tool exchanges: response store, Conversations, the agentic loop, MCP, and A2A, each with its storage, execution, and resource boundaries. Requires the experimental image, carries the upstream lab-only warning, and explains the cost and failure modes of each switch.

**`configurer/controls`**. Apply request controls: guardrails, token ceilings, token rate limits, identity header protection, and external metering. States which controls are compiled into the standard image, which need the experimental image or a source build, and that enabling a filter is not proof of complete inspection coverage.

**`configurer/policy-model`**. The policy model and a first policy: where the `policy` filter runs, the shape of a policy document in APL, how the engine reaches a decision, and how to write a first rule that authorizes one model route. Explains fail-closed defaults and how to tell a loaded policy from an active one. Targets the AI gateway's Policy Engine 0.7.0.

**`configurer/policy-authorization`**. Authorize models, tools, prompts, and resources: rule structure, attributes, decision points backed by Cedar, CEL, or OPA, and relationship-based checks. Covers unknown and ambiguous models, and how to keep rules small enough to test.

**`configurer/policy-identity`**. Identity, trust boundaries, and delegation: resolve user, agent, and workload tokens from separate headers, map claims into attributes, and exchange credentials with RFC 8693 so each upstream gets an audience-scoped token. Explains the difference between delegation and impersonation in practice.

**`configurer/policy-data-audit`**. Data controls, audit, and testing: session taint across calls, redaction and its `body_access` requirement, out-of-band approval, audit events per decision, and the policy test harness. Ends with a test plan the reader can run before rollout.

**`configurer/tune-traffic`**. Tune request behavior: timeouts, circuit breaking, rate limits, endpoint health, and load-balancing choices. Explains what a reload resets, which changes need a restart, and how to watch the effect on the request path.

**`configurer/filter-catalog`**. A task-oriented catalog of the filters this guide uses: proxy routing and transformation, security, observability, AI routing, AI control, and agent filters. Each entry states what the filter does, whether the standard image includes it, and links the page that configures it in context; the exhaustive field reference stays on the product site.

### Platform administration guide

**`admin/index`**. Section overview: the administrator's outcome, the instance lifecycle, the boundary with the configurer (semantics there, lifecycle here), and the order: proxy deployment first, AI gateway second, then operations. States the artifact and build-profile choices the section makes, and states the deployment model: container-first with `podman`, with Kubernetes only in the AGN page.

**`admin/deploy-proxy`**. Deploy the standalone proxy: choose and pin the Praxis 0.8.0 artifact (image tags, platform, FIPS variant), mount a configuration, validate it, start it, and expose it without opening the admin surface. Includes the startup checks that separate a bad config from a bad network path and links the first-run tutorial.

**`admin/deploy-gateway`**. Deploy the AI gateway: choose the artifact (standard or experimental) and its tag, mount the gateway configuration, start it, check health, and send a first request. States that the image embeds Praxis `f6659c8a` and Policy Engine 0.7.0, that the release is alpha, and what the container mount and health checks verify.

**`admin/tls`**. TLS and mTLS per listener and per cluster: downstream termination, upstream re-encryption, client certificates, and the verification defaults. States that HTTPS is not implicitly enabled and how to test a certificate chain from the client side.

**`admin/health-observability`**. Health, the admin endpoints, and observability: `/healthy`, `/ready`, and `/metrics`; the management API and its loopback requirement; access logs; OpenTelemetry with its feature gate and source build; and time-to-first-token for AI traffic. Explains what each signal can and cannot tell the administrator.

**`admin/capacity`**. Capacity planning for one instance: concurrent requests, buffered versus streamed responses, long-lived streaming connections, and tool execution. Covers resource limits, the effect of filters on the request path, and how to measure before scaling.

**`admin/persistence`**. Persistence, retention, and recovery for gateway-managed state: PostgreSQL or SQLite, ownership, retention settings, backup, and restore. Requires the experimental image and carries the upstream lab-only warning; states which failures lose state and which only lose availability.

**`admin/config-lifecycle`**. The configuration lifecycle: validate a file, apply a supported change by reload, know which changes need a restart, and roll out safely. Covers the failed-reload behavior and the state resets a reload causes.

**`admin/upgrades`**. Upgrades and version compatibility: independent release lines, how to read the pinned versions and the AI image's Praxis snapshot, why the combination is not a tested matrix, and a repeatable upgrade sequence with validation and a rollback point. Includes FIPS variant notes.

**`admin/multi-region`**. The AGN multi-region control plane as a technical preview: what the control plane decides, what the administrator supplies, installing it on existing clusters, enrolling clusters, declaring providers, choosing routing behavior and site selection, and reading its metrics. States the preview limits, that this page documents the flow rather than an executed walkthrough, and that no chart or image combination is presented as qualified. Uses the AGN control-plane diagram.

**`admin/diagnose`**. Diagnose a failing gateway: work from symptom to layer (client, listener, filter, policy, backend, state, storage), with the log lines, metrics, and health checks that separate them. Includes policy denials that look like gateway errors and streaming failures that look like upstream timeouts.

### Reference

**`reference/configuration`**. A curated quick reference for the configuration blocks this guide uses: listeners, filter chains, filters, clusters, admin, private-upstream options, and the validate and reload commands. Field-level detail links to the product reference.

**`reference/filters`**. A table of the filters used in the guide, grouped by task, with a one-line purpose, whether the standard image includes it, and the page that shows it in context. Field-level detail links to the product reference.

**`reference/api-paths`**. A compatibility matrix for the client-facing API paths: OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A, by native forwarding or translation, with streaming, tools, and state support and the image profile that provides each. Derived from the conformance material at the pinned tags, not from general knowledge.

**`reference/build-features`**. Build features and their defaults, focused on the features the guide relies on: the standard and experimental image profiles, the policy engine, OpenTelemetry, FIPS, and the experimental features that change the guide's advice. States that a runtime switch does not remove a compiled capability.

**`reference/glossary`**. Definitions for the terms the guide introduces: listener, filter chain, filter, cluster, route, upstream, provider route, policy decision, session taint, response store, overlay, control plane, data plane. Each definition uses words the audience already knows.

## Diagrams

Four diagrams, all drawn with the `guide:diagrams` skill and verified against pinned sources:

1. **The Praxis stack** (`index`): application clients and agents on the left, the Praxis runtime with listeners and filter chains in the middle (AI classification, policy, routing), model providers, tools, and storage on the right, and the AGN control plane above the gateways as a dashed optional component. Shows what each component is and how traffic flows.
2. **Life of a request** (`architecture/life-of-a-request`): a numbered path from listener to filter chain to the AI and policy filters to the selected backend and back, marking where requests and responses split and where state is written.
3. **Deployment topologies** (`architecture/deployment-topologies`): three panels for standalone proxy, single AI gateway, and multi-region gateways with the AGN control plane, each with the same client and provider shapes so the reader can compare them.
4. **AGN control plane and data plane** (`admin/multi-region`): the control plane observing cluster resources, local health, and peer signals, publishing a versioned routing overlay, and each gateway validating the overlay and routing locally without calling Kubernetes or a peer cluster per request.

## Captured visuals

None. The proxy and gateway expose no standalone web UI, and AGN is a Kubernetes control plane without a documented standalone UI. CLI captures would show version-specific log or command output that the surrounding text already quotes, with little explanatory value. Diagrams carry the visual explanation instead.

## Experimental content

No upstream change requests are documented as experimental content. AGN is labeled a technical preview and Praxis AI is labeled alpha, both because the pinned sources say so, not as experimental change requests. The experimental image is a build profile, not an upstream change request.

## Internal part

None. The guide has no internal pages, no confidential terms, and no confidential patterns.

## Scope boundaries

In scope: the standalone proxy first run; the AI gateway; the policy engine's working subset; the AGN multi-region preview; the instance lifecycle; and a curated reference for the material the journeys use.

Out of scope: writing custom filters or extensions in Rust (the site's Extend path), the full APL language reference, the exhaustive filter field reference, contributor development setup, release engineering, and non-Kubernetes multi-region approaches.

## Open questions

None that block the plan. The author settled the baseline, build profile, AI backend, and first-run structure. The remaining calls are recorded under Decisions.

## Sources and inputs

Pinned sources: `praxis` (standalone runtime, v0.8.0), `ai` (AI gateway, v0.13.0), `praxis-ai-core` (the Praxis snapshot inside the AI 0.13.0 image, f6659c8a), `policy` (policy engine, v0.7.0), `grid` (AGN control plane, v0.3.2). Input: `existing-site` (the published documentation site, read-only). Research notes: `.guide/runs/2026-12-01-create/research.md`.
