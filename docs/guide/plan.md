# Praxis Guide Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the 48-page, three-persona Praxis Guide (Antora) with four diagrams, every statement verified against the five pinned sources.

**Architecture:** One task per diagram and per page. Diagrams come first, then the concept pages (How Praxis works, Overview), then the persona tracks in the order admin, configurer, developer (so most links point at pages that already exist), then the reference, the start page, and a cross-link pass that applies the links earlier tasks had to defer. Each page task adds its content rules to `guide-rules.yaml`, writes the page from the pinned sources, passes `make check`, and commits.

**Tech Stack:** Antora 3.2 (AsciiDoc), the cc-guide toolkit in `tools/guide/`, the Excalidraw MCP canvas for diagrams, podman.

**Spec:** `docs/guide/spec.md`

## Global Constraints

- Guide: "Praxis Guide", format `antora`, rigor `standard`, cc-prose present (present: write with the section voice profiles and run the prose check; absent: follow `style-rules.md`).
- Baseline (captured 2026-12-01); every statement is verified at these commits, never at a branch head:

  | Source id | Repository | Ref | Commit | What it is |
  |---|---|---|---|---|
  | `praxis` | https://github.com/praxis-proxy/praxis | `v0.8.0` | `c3d2ae3628cf3167780e58c5e8b38580d0241399` | the standalone Praxis proxy release |
  | `ai` | https://github.com/praxis-proxy/ai | `v0.13.0` | `4581abd027f36e9223792f75ea4ec0e5fc1e14ad` | the Praxis AI gateway release |
  | `praxis-ai-core` | https://github.com/praxis-proxy/praxis | `f6659c8a74d818a3644f511ddab204fa1eea7e72` | `f6659c8a74d818a3644f511ddab204fa1eea7e72` | the Praxis snapshot embedded in the Praxis AI 0.13.0 image |
  | `policy` | https://github.com/praxis-proxy/policy | `v0.7.0` | `156d253ef7d93a163c92493b40ff38aa743ffd96` | the Praxis Policy Engine release |
  | `grid` | https://github.com/praxis-proxy/grid | `v0.3.2` | `fce66e6e083dbf8aed0142fb629c51aeb57f0565` | the AI Grid Network (AGN) release |

- Baseline values available to pages (never type versions or commits): `praxis-version`, `praxis-ppe-version`, `ai-version`, `ai-ppe-version`, `ai-experimental-image`, `policy-version`, `grid-version`, `praxis-ai-core-version`, and for every source id `<id>-repo`, `<id>-commit`, `<id>-commit-short`, `<id>-blob`, `<id>-tree`; plus `baseline-date` and `baseline-sources`. Write them as `{<name>}` (for example `{ai-version}`, `{praxis-ai-core-commit-short}`).
- Change requests documented as experimental (label only through the adapter snippet): none. Alpha (Praxis AI) and technical preview (AGN) are product status from the pinned sources, not experimental labels; the `{ai-experimental-image}` image is a build profile, not a change request.
- Personas and their entry pages: application developer (`developer`) -> `developer/index`; gateway configurer (`configurer`) -> `configurer/index`; platform administrator (`admin`) -> `admin/index`.
- Sections and voices: Overview (`overview`, voice `concepts`); How Praxis works (`architecture`, `concepts`); Application developer guide (`developer`, `technical`); Gateway configuration guide (`configurer`, `technical`); Platform administration guide (`admin`, `technical`); Reference (`reference`, `reference`).
- Every page starts with a source block after the title; entries are `<source-id>:<path>[:<lines>]`, `url:<url>`, (internal pages only) `input:<input-id>`, or (start page and section overview pages only) `why:<slot>@<fingerprint>` for the reader's situation, payoff, and use-case situations from the approved Why card (`uv run tools/guide/sources.py why problem outcome` prints them; product facts never cite the card). This spec's card has no Use cases slot, so use-case situations cite pinned sources (ruling R24). Facts without a pinned source stay out of the page.
- Inputs are hints, never proof. Registered inputs: `existing-site` (link, https://github.com/praxis-proxy/praxis-proxy.github.io, the published Praxis documentation site; not confidential). Content derived from a confidential input (none registered) appears only on internal pages.
- Shareable pages never contain: confidential terms (none configured), text matching confidential patterns (none configured), or links into the internal part (the guide has no internal part; never reference an `internal` module).
- No em dash or en dash characters in any file.
- Format rules (antora): AsciiDoc, one sentence per line; source block as `// Sources:` lines; expectations as `// expect:`; baseline values as `{<name>}` (listings need `subs="attributes+"` and no `${VAR}`); experimental labels through `ROOT:partial$experimental-<tier>.adoc` with the anchor on the section heading; images `image::<name>.svg["<alt>",role=expand]` with quoted alt text; pages under `content/modules/ROOT/pages/`, internal pages under `internal/modules/internal/pages/` (this guide has none).
- Admonitions: only NOTE, TIP, IMPORTANT, WARNING, CAUTION, with their fixed meanings (see `page-procedure.md`).
- Task pages: a why-paragraph, numbered steps with copy-paste commands, `Check:` lines with expectations.
- The start page and the section overview pages follow `overview-contract.md`: why before how, the spec's `## Why` card as their content, every product defined from its own pinned source, and the cold-reader test with its first-screen checks as their review gate. The start page is the guide's introduction: it opens by addressing the reader and their situation, puts the persona entry points on the first screen, gives at least one use case, and keeps versions, release lines, and support status for Status and limits.
- Read every pinned source in the directory printed by `uv run tools/guide/fetch.py where <source-id>`, never in the working tree of a repository.
- Diagrams follow the diagrams skill. Every label, arrow, and frame is a claim with a source in the diagram's claims file (`diagrams/<name>.claims.yaml`); where a product runs its parts comes from its own architecture documentation at the pinned version. Palette: platform gray (`#e9ecef`/`#495057`), governance orange (`#ffe8cc`/`#e8590c`), admin red (`#ffe3e3`/`#c92a2a`), user blue (`#d0ebff`/`#1971c2`); text and legends `#495057`. Palette meanings in this guide: user blue = clients and agents; platform gray = the request-path runtime and what it reaches (Praxis, Praxis AI, providers, backends, storage); governance orange = the `policy` filter and the Praxis Policy Engine; admin red = the AGN control plane and the resources the administrator declares for it.
- Run every command from the guide project root with path arguments; never `cd` into `.guide/cache/`.
- Containers: `podman`, never `docker`. Python packages: `uv`, never pip.
- Commit messages end with the trailer `Assisted-By: 🤖 Claude Code`. Only the controller pushes, and only when the author opted in (local commits only during page tasks; the controller pushes once after the final review).
- Runtime split: a page about the standalone proxy cites `praxis`. A page about the filter pipeline as the AI image runs it (listeners, filters, the `policy` filter) cites `praxis-ai-core`. Behavior of the `praxis-ai` server binary itself (its CLI flags `-c`, `--validate`/`-t`, `--dump`/`-T`; its admin endpoints; readiness; the reload watcher) cites `ai:server/...`, because the AI server wires its own admin, readiness, and reload paths and the `praxis-ai-core` operating docs do not describe them. Never imply that the standalone Praxis image and the Praxis AI image run the same Praxis code. The standalone image embeds Policy Engine `{praxis-ppe-version}`, the AI image `{ai-ppe-version}`; policy pages target the AI gateway and say so.
- Images: standalone `ghcr.io/praxis-proxy/praxis:{praxis-version}` (entrypoint `praxis -c /etc/praxis/config.yaml`, health check on `127.0.0.1:9902/healthy`); AI standard `ghcr.io/praxis-proxy/ai:{ai-version}` (features `full`: `aws-sigv4-filter`, `policy-engine`; entrypoint `praxis-ai`; `linux/amd64` only; health check on `127.0.0.1:9901/healthy`, served only when the config sets `admin.metrics_address`); AI experimental `ghcr.io/praxis-proxy/ai:{ai-experimental-image}` (adds only `openai-all,store-all`: managed Responses, agentic loop, Conversations, compaction, file resolve, MCP tools, SQLite and PostgreSQL stores); FIPS tags `{praxis-version}-fips` and `{ai-version}-fips` have no policy engine. Token limits (`token_ceiling`, `token_rate_limit`, token quota), `inflight_tracker`, `http_callout`, `azure_ad`, `gcp_adc`, Vertex Anthropic, `anthropic_mcp_connector`, and OpenTelemetry are in no published image: a page that needs one names the source build and its Cargo feature. Re-verify every image fact you cite at its line (`.guide/runs/2026-12-03-create/research-reference.md`, section `## Image profiles`, has the locations).
- Managed state limit: no upstream text says "lab-only". Pages about managed Responses, Conversations, stores, or persistence carry a WARNING admonition that states the upstream limit in the source's own terms (`ai:docs/guides/managed-responses.md`: a single-owner loopback lab; `ai:docs/operations/store/schema-migration.md`: disposable by design). "Lab-only" may describe that limit, never as a quotation of upstream text.
- `existing-site` is never cited on a page, not even as `input:`. Where the spec's `## Why` card cites it, use the pinned replacement named in the task.
- Never write "production-ready" or "generally available", not even in a negation (a global rule in `guide-rules.yaml` enforces it).
- Typed values: `make check` flags any baseline value typed outside the source block (`0.8.0`, `0.6.0`, `0.13.0`, `0.7.0`, `0.3.2`, and the commits). When a source names such a number for something else (for example the AGN gateway chart's default image tag), describe it and link the source line with a `{<id>-blob}/<path>#L<n>` permalink instead of typing it.
- Deployment model: container-first with `podman`. Kubernetes appears only on `admin/multi-region` (and as AGN context on the architecture and overview pages). The guide never invents Kubernetes manifests for Praxis or Praxis AI.
- Cross-references only to pages that exist when the task runs. For a link to a planned page that a later task writes, do not write the xref; list it in the report under "Deferred links" as `<this page> -> <target page>: <where on this page, link text>`. Task 53 applies every deferred link.
- Navigation (`content/modules/ROOT/nav.adoc`) is one list in the spec's section and page order, whatever order the tasks run in. Section top-level items, in this order: `* Overview` (with `** xref:index.adoc[Start here]` first), `* How Praxis works`, `* xref:developer/index.adoc[Application developer guide]`, `* xref:configurer/index.adoc[Gateway configuration guide]`, `* xref:admin/index.adoc[Platform administration guide]`, `* Reference`. Until a section's index page exists, its top-level item is the plain section title; the index page's task turns it into the xref. Insert each page's `**` item at its position in the spec's page list, with the page title from the task as link text.
- Research notes with line-level source hints for every page are in `.guide/runs/2026-12-03-create/research-<area>.md` (local, not committed; read only the section for your page plus the cross-cutting part at the top). They are hints: open every cited line range yourself before you cite it.

## Review Focus

1. **Wrong image for the step.** A reader starts a configuration whose filter the image does not compile in and gets an unknown filter type at startup. Every page that configures managed state, the agentic loop, MCP tools, token limits, OpenTelemetry, or a source-build-only filter names the image or the Cargo feature in its prerequisites; the rules of Tasks 12, 15, 27, 29, 30, 36, 38, 42, 43, 44, 50 require `{ai-experimental-image}`, `--features`, or `source build`.
2. **Standalone behavior assumed on the gateway.** A reader uses `praxis-ai --version`, gateway `/api/stats` or `/api/pipelines`, `admin.readiness`, or expects health flags to survive a gateway reload. Tasks 15, 17, 18, 23 cite `ai:server/` and forbid those commands; Task 25 states both reload behaviors.
3. **Unsafe exposure.** A reader publishes the admin port, trusts client-set identity headers, keeps private-upstream opt-ins, or puts a provider key into YAML. Tasks 14, 26, 28, 40 state the source's boundary; their rules require `metrics_address`, `trusted_private_endpoints`, `identity_header_guard`, and forbid a literal `sk-` key and a published 9902 port.
4. **Resilience that does not exist.** A reader expects failover from naming several providers, POST retries, stream resume, or state that survives an upgrade. Tasks 6, 27, 41 require `fallback_upstream`, `iterative_request_router`, `retry`; Tasks 20, 29, 43 require the disposable-state WARNING.
5. **Untested combination.** A reader assumes AGN {grid-version} was qualified with Praxis AI {ai-version}, or that the four releases form a tested matrix. Tasks 11, 21, 22 state the release skew and the AGN chart default from the sources; Task 22 links the chart default instead of typing it.

## Task order

| Tasks | Content |
|---|---|
| 1 to 4 | Diagrams: praxis-stack, life-of-a-request, deployment-topologies, agn-control-plane |
| 5 to 10 | How Praxis works |
| 11 to 13 | Overview pages except the start page |
| 14 to 24 | Platform administration guide (section overview last) |
| 25 to 37 | Gateway configuration guide (section overview last) |
| 38 to 46 | Application developer guide (section overview last) |
| 47 to 51 | Reference |
| 52 | Start page |
| 53 | Cross-link pass |

Every page task runs the steps of `page-procedure.md` (in the plan workspace) with the values in its section; the diagram tasks run the `guide:diagrams` skill. Report files: write the full report to the report path in your dispatch and reply with the short status only.

---

### Task 1: Diagram praxis-stack

**Files:**
- Create (local): `.guide/diagrams/praxis-stack/claims.yaml`, `.guide/diagrams/praxis-stack/scene.py` (when you generate the scene for curved arrows), `.guide/diagrams/praxis-stack/round1/` (scene, `check.txt`, `claims.yaml`, `claims.txt`, `praxis-stack.svg`, `praxis-stack.png`)
- After the controller accepts the round, the controller copies to `diagrams/praxis-stack.excalidraw`, `diagrams/praxis-stack.claims.yaml`, `content/modules/ROOT/images/praxis-stack.svg` and `.png`, and commits.

**Shown on:** `index` (Task 52). **What it shows:** what each component is and how traffic flows: clients on the left, the Praxis AI gateway in the middle (AI filter layer above the Praxis runtime), providers, tools, and storage on the right, and the optional AGN control plane above the gateway, dashed.

**Entities, placement, palette, source hints:**

| Entity | Placement | Palette | Source hint |
|---|---|---|---|
| Applications and SDKs (OpenAI and Anthropic APIs) | left column | user blue | `ai:assets/praxis-ai-architecture.svg`, `ai:README.md` |
| Agents (MCP, A2A) | left column | user blue | `ai:assets/praxis-ai-architecture.svg`, `ai:docs/architecture/agentic-protocols.md` |
| Praxis AI gateway (frame) | middle | frame | `ai:README.md` |
| AI filters: classify, translate, tools and state | inside the gateway frame, upper row | platform gray | `ai:assets/praxis-ai-architecture.svg`, `ai:docs/architecture/ai-inference.md` |
| `policy` filter (Praxis Policy Engine, in process) | inside the gateway frame, upper row | governance orange | `praxis-ai-core:docs/filters/http/security/policy.md` |
| Praxis runtime: listeners, TLS, routing, load balancing, reload | inside the gateway frame, lower row | platform gray | `praxis:docs/architecture/overview.md`, `ai:README.md` (section "Praxis AI and Praxis") |
| Model providers | right column | platform gray | `ai:README.md` |
| MCP and A2A backends | right column | platform gray | `ai:docs/architecture/agentic-protocols.md` |
| Response store (SQLite or PostgreSQL), experimental image only | right column, lower | platform gray, dashed border | `ai:docs/architecture/response-store.md` |
| AGN control plane (optional, technical preview) | above the gateway, dashed | admin red | `grid:README.md`, `grid:docs/architecture/overview.md` |

**Arrows:** solid client -> gateway -> providers and backends (`ai:README.md`); gateway -> response store, dashed, labeled as experimental state (`ai:docs/architecture/response-store.md`); AGN -> gateway, dashed, "routing overlay" (`grid:README.md`).

**Leave out (no pinned source):** a "Praxis Grid" label; any AGN arrow that suggests AGN carries requests; version numbers.

- [ ] **Step 1:** Run the `guide:diagrams` skill steps 1 to 7.2 for `praxis-stack` (canvas `http://localhost:3000`, empty at the start of the run, so no backup is needed; claims file first; layout plan; draw; self-check; both gates at zero findings; export round 1 SVG and PNG). This is the run's first diagram: check that curved arrows render (step 4) and say in the report whether you fell back to elbowed arrows.
- [ ] **Step 2:** Do not copy into `diagrams/` or the image directory and do not commit. Report the round directory, the gate results, and anything that still looks wrong.

### Task 2: Diagram life-of-a-request

**Files:** as Task 1, with the name `life-of-a-request`.

**Shown on:** `architecture/life-of-a-request` (Task 7). **What it shows:** a numbered path from the listener through the filter chain, the AI and policy filters, to the selected backend and back, marking where the request and response split and where state is written.

**Entities and numbered steps (all platform gray unless named):**

| # | Entity | Palette | Source hint |
|---|---|---|---|
| | Client | user blue | `praxis:docs/architecture/life-of-a-request.md` |
| 1 | Listener and TLS | gray | `praxis:docs/architecture/life-of-a-request.md` |
| 2 | Configuration snapshot for the request | gray | `praxis:docs/architecture/life-of-a-request.md` |
| 3 | Head phase: `ai_operation` classification, `policy` admission | gray, `policy` orange | `ai:docs/architecture/ai-inference.md`, `praxis-ai-core:docs/filters/README.md`, `praxis-ai-core:docs/security/policy-enforcement.md` |
| 4 | StreamBuffer pre-read: body facts, policy body checks | gray, `policy` orange | `praxis:docs/architecture/pingora-handler-lifecycle.md` |
| 5 | Request phase filters (with branch chains) | gray | `praxis:docs/architecture/life-of-a-request.md` |
| 6 | Routing: `router` or AI routing, credential injection, `load_balancer` | gray | `ai:docs/guides/routing.md` |
| 7 | Upstream (provider or backend); the request and response paths split here | gray | `praxis:docs/architecture/life-of-a-request.md` |
| 8 to 9 | Response phase in reverse order; the response store writes at the terminal response event (experimental image) | gray, store dashed | `ai:docs/architecture/response-store.md` |
| exits | Reject (policy deny), unmatched route 404, unreachable upstream 502 | gray | `praxis:crates/filter/src/builtins/http/traffic_management/router/mod.rs`, `praxis:docs/architecture/life-of-a-request.md` |

**Leave out:** a fixed "body after request filters" order without the StreamBuffer qualifier; an unmatched route labeled 502 (the code returns 404).

- [ ] **Step 1:** Run the `guide:diagrams` skill steps 1 to 7.2 for `life-of-a-request` (clear the canvas first; the previous diagram is saved in its round directory). Use the arrow style the controller confirmed after Task 1.
- [ ] **Step 2:** No copy, no commit. Report as in Task 1.

### Task 3: Diagram deployment-topologies

**Files:** as Task 1, with the name `deployment-topologies`.

**Shown on:** `architecture/deployment-topologies` (Task 10). **What it shows:** three panels with the same client and provider shapes, so the reader can compare: a standalone proxy, a single AI gateway, and multi-region gateways with the AGN control plane.

**Panels and entities:**

| Panel | Entities and arrows | Palette | Source hint |
|---|---|---|---|
| 1 Standalone proxy | client -> `praxis` process (listener 8080, health 9902 on loopback) -> backends | client blue, rest gray | `praxis:Containerfile`, `praxis:docs/architecture/overview.md` |
| 2 Single AI gateway | clients -> `praxis-ai` (8080; health 9901) -> model providers, MCP and A2A backends | client blue, rest gray | `ai:Containerfile`, `ai:README.md` |
| 3 Multi-region with AGN | per site: AGN operator, overlay ConfigMap, `grid-overlay-sync`, consumer gateway, provider gateway, private backend; dashed state arrows: Grid custom resources -> operator, operator <-> peer operator (SWIM), operator -> ConfigMap -> overlay-sync -> gateway; solid request arrows: client -> consumer gateway -> (mTLS) -> provider gateway -> backend, consumer gateway -> external API | operator, CRs, ConfigMap admin red; gateways, overlay-sync, backends gray; client blue | `grid:README.md`, `grid:docs/architecture/overview.md` |

Credentials are applied only at the final-hop gateway (`grid:docs/architecture/overview.md`); say so in a label only if the claim fits the layout.

**Leave out:** an "ExtProc" layer, AGN routing for MCP or A2A, version labels on panel 3.

- [ ] **Step 1:** Run the `guide:diagrams` skill steps 1 to 7.2 for `deployment-topologies`.
- [ ] **Step 2:** No copy, no commit. Report as in Task 1.

### Task 4: Diagram agn-control-plane

**Files:** as Task 1, with the name `agn-control-plane`.

**Shown on:** `admin/multi-region` (Task 22). **What it shows:** the AGN control plane observing cluster resources, local health, and peer state, publishing a versioned routing overlay, and each gateway validating the overlay and routing locally.

**Entities:**

| Entity | Placement | Palette | Source hint |
|---|---|---|---|
| Grid custom resources in the site's Kubernetes API | control plane band | admin red | `grid:docs/architecture/overview.md`, `grid:docs/architecture/crds.md` |
| Local health (operator probes and scrapes of providers) | control plane band | gray | `grid:docs/architecture/crds.md` |
| AGN operator (outside the request path) | control plane band | admin red | `grid:README.md` |
| Peer operator in another site (one SWIM node per site) | control plane band, right | admin red | `grid:docs/architecture/overview.md` |
| Overlay ConfigMap `grid-overlay-<network>-<gateway>` (versioned envelope: revision, digest) | handoff band | admin red | `grid:docs/installation/existing-clusters.md`, `grid:docs/architecture/overview.md` |
| `grid-overlay-sync` in the gateway Pod | handoff band | gray | `grid:docs/architecture/overview.md` |
| Praxis AI consumer gateway (validates the envelope, keeps the last-known-good) | data plane band | gray | `grid:docs/architecture/overview.md` |
| Provider gateway, inference backend, external API | data plane band | gray | `grid:README.md` |
| Client | data plane band, left | user blue | `grid:README.md` |

**Arrows:** dashed state arrows CRs -> operator, health -> operator, operator <-> peer operator (SWIM/CRDT), operator -> ConfigMap -> overlay-sync -> gateway (`grid:README.md`); solid request arrows client -> consumer gateway -> (mTLS) -> provider gateway -> backend, and consumer gateway -> external API (`grid:README.md`).

**Ruling applied (spec correction):** the spec's "without calling Kubernetes or a peer cluster per request" is not what the source says: requests do reach a peer site's provider gateway over mTLS. The diagram and the page say the gateway calls neither Kubernetes, the operator, nor SWIM or CRDT state per request (`grid:docs/architecture/overview.md`). The spec's "peer signals" is drawn as peer state over SWIM (signal polling is an optional mode).

- [ ] **Step 1:** Run the `guide:diagrams` skill steps 1 to 7.2 for `agn-control-plane`.
- [ ] **Step 2:** No copy, no commit. Report as in Task 1.

### Task 5: architecture/listeners-chains-filters

**Files:** Create `content/modules/ROOT/pages/architecture/listeners-chains-filters.adoc`; modify `content/modules/ROOT/nav.adoc`, `guide-rules.yaml`.
**Title:** Listeners, filter chains, and filters. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all. **Internal:** no.

**Outline:** Explains the configuration model: listeners bind addresses and select filter chains; a chain is an ordered list of filters; filters can route, transform, observe, or respond. Covers ordering effects, conditions and branch chains, and what state filters can keep across requests.

**Facts to verify (source hints; line ranges in `research-overview-architecture.md`):**
- Listener keys: name, address, tls, protocol, filter_chains -> `praxis:docs/operating/configuration.md`
- Chains concatenate into one flat pipeline; chain boundaries vanish at runtime -> `praxis:docs/architecture/pipeline-concepts.md`
- Conditions, response conditions, branch `on_result` -> `praxis:docs/architecture/pipeline-concepts.md`
- Branch chains: skip, terminal, re-enter -> `praxis:docs/filters/branch-chains.md`
- Branch chains run no body hooks -> `praxis-ai-core:docs/security/policy-enforcement.md`
- `failure_mode` open or closed; security filters refuse open -> `praxis:docs/operating/configuration.md`
- Reload resets rate limiters and breakers; KV stores, sticky sessions, health flags survive (standalone) -> `praxis:docs/operating/configuration.md`

**Must not say:** that KV stores are durable, or that per-instance state is shared across replicas.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/listeners-chains-filters.adoc
  require:
    - 'filter_chains'
    - 'failure_mode'
    - '(?i)branch'
  forbid:
    - '(?i)kv stores? (are|is) durable'
```

**Links:** none exist yet (glossary and configurer pages come later: defer).

- [ ] Steps 1 to 7 of `page-procedure.md`: rules first (confirm they fail), skeleton and nav entry under `* How Praxis works` (create that top-level item), verify facts, draft with the voice, remove the stub and pass `make check`, commit `docs(architecture): write listeners-chains-filters`, report with Deferred links.

### Task 6: architecture/routing-and-backends

**Files:** Create `content/modules/ROOT/pages/architecture/routing-and-backends.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Routing and backends. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all.

**Outline:** Explains how requests reach a backend: `router` matches and selects a cluster, `load_balancer` chooses an endpoint, endpoint selection and health remove unhealthy backends, and AI routing adds provider selection by API format, model, or MCP tool name. Explains model rewriting and why configured fallback is not guaranteed by naming several providers.

**Facts to verify:**
- `router` sets the cluster: longest prefix, host, headers -> `praxis:docs/filters/http/traffic_management/router.md`
- `load_balancer` strategies and `cluster_source` -> `praxis:docs/filters/http/traffic_management/load_balancer.md`
- Unhealthy endpoints are skipped; panic mode when all are unhealthy -> `praxis:docs/operating/load-balancing.md`
- An unmatched route returns 404 (the code; the life-of-a-request doc says 502: list the pair under Upstream candidates) -> `praxis:crates/filter/src/builtins/http/traffic_management/router/mod.rs`
- AI routing by API format (`ai_operation`), model (`model_to_provider`), MCP tool name (`mcp`) -> `ai:docs/guides/routing.md`, `ai:docs/filters/routing/model_to_provider.md`
- Routing does not translate protocols -> `ai:docs/guides/routing.md`
- `fallback_upstream` handles unmatched models only; no retry of a failed mapped call; explicit fallback needs `iterative_request_router` -> `ai:docs/guides/routing.md`, `ai:examples/configs/inference/fallback-with-provider-translation.yaml`
- `intelligent_route` failover only at selection time -> `ai:docs/guides/routing.md`
- The AGN overlay chooses only among clusters already configured -> `grid:docs/architecture/overview.md`

**Must not say:** that naming several providers guarantees failover; that an unmatched route returns 502.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/routing-and-backends.adoc
  require:
    - 'fallback_upstream'
    - '\b404\b'
    - 'load_balancer'
  forbid:
    - '(?i)guarantee[sd]? (fallback|failover)'
```

**Links:** `xref:architecture/listeners-chains-filters.adoc[]` exists.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav entry in the spec's order under `* How Praxis works`; commit `docs(architecture): write routing-and-backends`).

### Task 7: architecture/life-of-a-request

**Files:** Create `content/modules/ROOT/pages/architecture/life-of-a-request.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Life of a request. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all.

**Outline:** Traces one request from the listener through the filter chain to the upstream and back, naming each stage and where the AI filters, the policy filter, and state handling sit. Explains request and response phases, buffering, and streaming. Shows the `life-of-a-request` diagram. Cites the standalone Praxis runtime for core stages and the AI core snapshot where the gateway adds behavior.

**Facts to verify:**
- Ten-step core flow from accept to pooled connection -> `praxis:docs/architecture/life-of-a-request.md`
- The head phase runs before any StreamBuffer pre-read -> `praxis:docs/filters/README.md`
- StreamBuffer pre-reads the body before the header-phase pipeline -> `praxis:docs/architecture/pingora-handler-lifecycle.md`, `praxis:docs/architecture/body-buffering.md`
- `ai_operation` classifies from the head; body facts are promoted later -> `ai:docs/architecture/ai-inference.md`
- Policy: the classifier runs before it, body rewrites before it, header rewrites after it -> `praxis-ai-core:docs/security/policy-enforcement.md`, `praxis-ai-core:docs/filters/http/security/policy.md`
- The response store persists at the terminal response event (experimental image) -> `ai:docs/architecture/response-store.md`
- Unmatched route 404, unreachable upstream 502 -> router code as in Task 6
- Diagram claims: `diagrams/life-of-a-request.claims.yaml` (the page text agrees with it)

**Must not say:** that the body always follows the request filters; that an unmatched route returns 502.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/life-of-a-request.adoc
  require:
    - 'StreamBuffer'
    - '\b404\b'
    - 'image::life-of-a-request\.svg\["'
    - '\{ai-experimental-image\}'
```

**Links:** listeners-chains-filters, routing-and-backends exist; policy-evaluation and state-and-agents come next (defer).

- [ ] Steps 1 to 7 of `page-procedure.md` (diagram markup `image::life-of-a-request.svg["<alt>",role=expand]`; commit `docs(architecture): write life-of-a-request`).

### Task 8: architecture/policy-evaluation

**Files:** Create `content/modules/ROOT/pages/architecture/policy-evaluation.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Policy evaluation. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all.

**Outline:** Explains where the `policy` filter sits and what it does in order: resolve user, agent, and workload identity; evaluate authorization against APL rules and decision points; delegate audience-scoped credentials; apply data controls; produce audit records. Explains fail-closed behavior for unknown or ambiguous models (ambiguous means a body that carries both a JSON-RPC envelope and a `model`) and the difference between the filter being compiled in and being configured. States that the standalone image embeds Policy Engine `{praxis-ppe-version}` while the AI image embeds `{ai-ppe-version}`, so the policy pages target the AI gateway. States the source's actual evaluation order (unlisted model denied before identity, rate-limit steps around identity) rather than an idealized one, and that the stock AI image registers no audit sink.

**Facts to verify (line ranges in `research-policy.md`):**
- `policy` embeds the engine in process -> `praxis-ai-core:docs/filters/http/security/policy.md`
- Compiled in vs configured: a chain entry `filter: policy` with `config_path` to a separate policy document -> `praxis-ai-core:docs/security/policy-enforcement.md`
- Inference order: unlisted model denied before identity, then identity, post-identity limit, `llm:` route, delegated tokens, assertions -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/filter.rs`, `praxis-ai-core:docs/filters/http/security/policy.md`
- APL phases `args`, `pre_invocation`, `result`, `post_invocation`; the first deny halts the rest -> `policy:docs/content/apl/index.md`
- Missing, unlisted, ambiguous requests fail closed via filter defaults -> `praxis-ai-core:docs/filters/http/security/policy.md`
- Denials carry `X-Policy-Violation`; an inference deny is an OpenAI-style envelope -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/error.rs`
- Standard AI image compiles `policy` with Cedar, CEL, OPA and omits the Limitador rate limiter; FIPS images have no policy -> `ai:filters/Cargo.toml`, `ai:docs/operations/fips.md`
- Audit sinks are reference plugins that the stock image does not register -> `policy:docs/content/builtins.md`, `policy:crates/ppe/src/lib.rs`
- Engine versions -> `praxis:Cargo.toml`, `ai:Cargo.toml`

**Must not say:** that the stock image emits audit events; that the engine itself denies unrouted models; that Limitador works in the AI image.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/policy-evaluation.adoc
  require:
    - '\{ai-ppe-version\}'
    - '\{praxis-ppe-version\}'
    - '(?i)fail(s|ing)?[ -]closed'
    - 'X-Policy-Violation'
  forbid:
    - 'ratelimit/limitador'
```

**Links:** life-of-a-request, listeners-chains-filters exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(architecture): write policy-evaluation`).

### Task 9: architecture/state-and-agents

**Files:** Create `content/modules/ROOT/pages/architecture/state-and-agents.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** State and agent traffic. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all.

**Outline:** Explains gateway-managed response state, the Conversations endpoints, and the storage backends (PostgreSQL or SQLite), then agent traffic: tool loops, MCP dispatch, A2A follow-ups, and which state outlives a single request. Distinguishes provider-owned state from gateway-owned state and repeats the upstream limit for managed state in a WARNING.

**Facts to verify (line ranges in `research-overview-architecture.md` and `research-developer.md`):**
- Stateful Responses conditions -> `ai:docs/architecture/ai-inference.md`
- Native forwarding leaves state with the provider -> `ai:docs/guides/managed-responses.md`
- Store and Conversations are experimental; SQLite or PostgreSQL -> `ai:docs/architecture/response-store.md`
- Owner isolation by tenant, issuer, subject -> `ai:docs/architecture/response-store.md`
- MCP and A2A filters are always compiled; their maps are per instance -> `ai:docs/architecture/agentic-protocols.md`
- Managed MCP tools need `openai-mcp-tools` -> `ai:docs/features.md`
- The agentic loop ends with 508 at `max_infer_iters` -> `ai:docs/filters/agents/openai_agentic_loop.md`
- The upstream recipe is a single-owner loopback lab -> `ai:docs/guides/managed-responses.md`

**Must not say:** that upstream marks state "lab-only"; that background Responses work.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/state-and-agents.adoc
  require:
    - '\{ai-experimental-image\}'
    - '^\[WARNING\]'
    - '(?i)loopback'
```

**Links:** life-of-a-request, routing-and-backends exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(architecture): write state-and-agents`).

### Task 10: architecture/deployment-topologies

**Files:** Create `content/modules/ROOT/pages/architecture/deployment-topologies.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Deployment topologies. **Section:** How Praxis works. **Voice:** concepts. **Persona:** all.

**Outline:** Compares a single process, a single gateway in front of providers, and the AGN multi-region layout. Explains the control-plane and data-plane split, what each gateway decides locally, and what AGN does not do (proxy requests, inject credentials, terminate data-plane TLS). Shows the `deployment-topologies` diagram.

**Facts to verify:**
- Single process: listener to pipeline to upstream pool -> `praxis:docs/architecture/overview.md`
- Single gateway in front of providers -> `ai:README.md`
- AGN decides, Praxis AI routes; AGN does not proxy, inject credentials, or terminate TLS -> `grid:docs/architecture/overview.md`
- Overlay via ConfigMap and overlay-sync; last-known-good kept -> `grid:docs/architecture/overview.md`
- Dedicated vs combined consumer and provider sites -> `grid:docs/architecture/overview.md`
- Gateways keep serving when the operator is down -> `grid:README.md`
- AGN is a technical preview -> `grid:docs/technical-preview-scope.md`
- Diagram claims: `diagrams/deployment-topologies.claims.yaml`

**Must not say:** that the operator is on the request path; that AGN routes MCP tools or A2A.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/architecture/deployment-topologies.adoc
  require:
    - 'image::deployment-topologies\.svg\["'
    - '(?i)technical preview'
    - '(?i)does not proxy'
  forbid:
    - 'ExtProc'
```

**Links:** routing-and-backends exists; admin/multi-region comes later (defer).

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(architecture): write deployment-topologies`).

### Task 11: overview/versions-and-support

**Files:** Create `content/modules/ROOT/pages/overview/versions-and-support.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Versions and support. **Section:** Overview. **Voice:** concepts. **Persona:** all.

**Outline:** Explains the independent release lines, what the pinned baseline means, the release skew between the standalone proxy and the AI image (the AI image embeds Praxis `{praxis-ai-core-commit-short}`), and how versions appear on pages. States the support status of each product, the meaning of alpha and technical preview, and what the guide deliberately does not cover (custom filter development, the full policy language reference, the full filter reference). Tells the reader how to check a page's claims against the pinned tag (the source block and the baseline permalinks).

**Facts to verify:**
- Praxis 0.x: "No (Alpha)" -> `praxis:SECURITY.md`
- Praxis AI 0.13.x "Yes (Alpha)", latest patch only -> `ai:.github/SECURITY.md` (`ai:SECURITY.md` still says 0.1.x: Upstream candidate)
- Praxis AI is alpha -> `ai:README.md`
- Independent versioning, no tested compatibility set -> `ai:docs/getting-started/choose-client-and-provider.md`
- Standalone pins Policy Engine `{praxis-ppe-version}`, AI pins `{ai-ppe-version}`; AI locks Praxis to the snapshot commit -> `praxis:Cargo.toml`, `ai:Cargo.toml`, `ai:Cargo.lock`
- `praxis --version` shows build features; `praxis-ai` has no `--version` -> `praxis:crates/server/src/main.rs`, `ai:server/src/main.rs`
- AGN: technical preview, no mixed-version guarantee -> `grid:docs/technical-preview-scope.md`, `grid:README.md`

**Must not say:** `praxis-ai --version`; AGN status from its SECURITY.md; any SLA.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/overview/versions-and-support.adoc
  require:
    - '\{praxis-ppe-version\}'
    - '\{ai-ppe-version\}'
    - '\{praxis-ai-core-commit-short\}'
    - '(?i)technical preview'
    - '(?i)\balpha\b'
  forbid:
    - 'praxis-ai (-V|--version)'
```

**Links:** architecture pages exist (policy-evaluation for the engine split). Defer reference/build-features, admin/upgrades.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav under `* Overview`, after `Start here` in the spec's order; commit `docs(overview): write versions-and-support`).

### Task 12: overview/deployment-shapes

**Files:** Create `content/modules/ROOT/pages/overview/deployment-shapes.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Deployment shapes. **Section:** Overview. **Voice:** concepts. **Persona:** all.

**Outline:** Compares the three shapes the guide supports: a standalone Praxis proxy, a single AI gateway, and a multi-region gateway with the AGN control plane. For each, states what the reader runs, what it adds over the previous shape, what the reader must supply, which artifact and build profile it uses (standard, `{ai-experimental-image}`, or source build), and which tracks to read. Explains that the gateway is the same runtime project plus AI filters, and that its released artifact carries a newer Praxis snapshot than the standalone proxy.

**Facts to verify:**
- Standard AI image builds `full`: no managed Responses, stores, or loop -> `ai:docs/developing/release.md`, `ai:docs/features.md`
- The experimental image adds the OpenAI groups and SQL stores only ("no other experimental filters") -> `ai:docs/developing/release.md`
- Token limits, http callout, Azure AD, GCP ADC need a source build -> `ai:docs/features.md`, `ai:server/Cargo.toml`
- AI image: entrypoint `praxis-ai`, ports 8080 and 9901, amd64 only -> `ai:Containerfile`, `ai:docs/getting-started/quickstart.md`
- AI links Praxis `main`, locked to the snapshot commit -> `ai:Cargo.toml`, `ai:Cargo.lock`
- The AGN owner supplies clusters, backends, credentials, gateways, connectivity -> `grid:docs/technical-preview-scope.md`
- The AGN gateway chart defaults to an older Praxis AI image (link it, do not type the tag) -> `grid:charts/praxis-gateway/values.yaml`, `grid:charts/praxis-gateway/README.md`

**Must not say:** token limits ship in the experimental image; AGN was qualified with `{ai-version}`; no gateway Helm chart exists.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/overview/deployment-shapes.adoc
  require:
    - '\{ai-experimental-image\}'
    - '(?i)source build'
    - '\{praxis-version\}'
    - '\{ai-version\}'
```

**Links:** architecture/deployment-topologies, overview/versions-and-support exist. Persona tracks come later (defer).

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(overview): write deployment-shapes`).

### Task 13: overview/first-run

**Files:** Create `content/modules/ROOT/pages/overview/first-run.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** First run: proxy your first request. **Section:** Overview. **Voice:** technical (a cross-track tutorial inside the concepts section; the spec makes it the guide's default first step). **Persona:** all.

**Outline:** The cross-track tutorial and the guide's default first step: pull the released standalone image, mount a `router` plus `load_balancer` configuration with an `access_log` filter, validate it, start the proxy, send a `curl` request to a local backend, and read the proxy log line for that request. Uses `podman`, shows the expected status and body, and ends by naming the tracks that go deeper. Assumes no prior Praxis knowledge. You may run the steps locally with `podman` to confirm them (record what you ran in the report); a live run never replaces a source citation.

**Facts to verify (line ranges in `research-overview-architecture.md`):**
- Image `ghcr.io/praxis-proxy/praxis:<version>`; pin the version, not `latest` -> `praxis:docs/release.md`
- The entrypoint already passes `-c /etc/praxis/config.yaml`; mount the config there and do not pass a second `-c` -> `praxis:Containerfile`
- The image health check probes `127.0.0.1:9902/healthy`; a mounted config sets `admin.metrics_address` -> `praxis:Containerfile`, `praxis:docs/operating/configuration.md`
- `--validate` exits 0 without binding ports -> `praxis:docs/operating/configuration.md`
- Loopback backends need `allow_private_endpoints`; container-name backends need `trusted_private_endpoints` or `allow_private_upstreams` -> `praxis:docs/developing/getting-started.md`, `praxis:docs/filters/http/traffic_management/load_balancer.md`
- A request log needs the `access_log` filter -> `praxis:docs/operating/observability.md`
- The default image config answers `{"status": "ok", "server": "praxis"}` on `/` (usable as a known backend) -> `praxis:examples/configs/operations/container-default.yaml`
- Quickstart shape -> `praxis:docs/quickstart.md`

**Must not say:** that the proxy logs requests by default; `:latest`; a second `-c` to the default entrypoint; a platform restriction the source does not state.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/overview/first-run.adoc
  require:
    - '^Check:'
    - 'ghcr\.io/praxis-proxy/praxis:\{praxis-version\}'
    - '--validate'
    - 'access_log'
    - 'podman run'
  require_order:
    - '--validate'
    - '^curl '
```

**Links:** architecture/life-of-a-request, overview/deployment-shapes exist. The persona tracks come later (defer the "where next" links; name the tracks in text now).

- [ ] Steps 1 to 7 of `page-procedure.md` (nav: after `Start here`, before deployment-shapes; commit `docs(overview): write first-run`).

### Task 14: admin/deploy-proxy

**Files:** Create `content/modules/ROOT/pages/admin/deploy-proxy.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Deploy the standalone proxy. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Deploy the standalone proxy: choose and pin the artifact (image tag, FIPS variant), mount a configuration, validate it, start it, and expose it without opening the admin surface. Includes the startup checks that separate a bad config from a bad network path and links the first-run tutorial. FIPS gets a note (the FIPS image has no policy filter).

**Facts to verify (line ranges in `research-admin.md`):**
- Image `ghcr.io/praxis-proxy/praxis` with immutable `:<version>` and `:<version>-fips` tags -> `praxis:docs/release.md`
- Entrypoint `praxis -c /etc/praxis/config.yaml`; non-root `praxis` user; exposes 8080 and 9902 -> `praxis:Containerfile`
- The health check probes `127.0.0.1:9902/healthy`, so mounted configs need that `admin.metrics_address` -> `praxis:examples/configs/operations/container-default.yaml`
- `--validate` (`-t`) builds pipelines, binds no ports, exits 0 on success -> `praxis:docs/operating/configuration.md`
- The admin API binds loopback unless `allow_public_admin`; neither admin listener has authentication -> `praxis:docs/operating/configuration.md`
- The standard build logs the experimental-features warning (the policy rate limiter is in the defaults) -> `praxis:docs/operating/build-features.md`
- A config can pass validation and still fail to bind ports or load TLS files -> `praxis:docs/operating/diagnostics.md`
- FIPS: no policy in the FIPS image -> `praxis:docs/operating/fips.md`

**Must not say:** a platform for the Praxis image; that `-p 9902:9902` exposes health safely; a typed `0.8.0` tag.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/deploy-proxy.adoc
  require:
    - '^Check:'
    - 'ghcr\.io/praxis-proxy/praxis:\{praxis-version\}'
    - 'metrics_address'
    - '--validate'
    - 'xref:overview/first-run\.adoc'
  forbid:
    - '-p\s+\S*9902:9902'
    - '--publish\s+\S*9902:9902'
```

**Links:** overview/first-run, overview/deployment-shapes, architecture pages exist. Defer admin/tls, admin/health-observability, admin/config-lifecycle.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav: create the plain top-level item `* Platform administration guide` in its spec position; commit `docs(admin): write deploy-proxy`).

### Task 15: admin/deploy-gateway

**Files:** Create `content/modules/ROOT/pages/admin/deploy-gateway.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Deploy the AI gateway. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Deploy the AI gateway: choose the artifact (standard or `{ai-experimental-image}`) and its tag, mount the gateway configuration (with `admin.metrics_address` so the image health check works), validate it, start it, check health, and send a first request. States that the image embeds Praxis `{praxis-ai-core-commit-short}` and Policy Engine `{ai-ppe-version}`, that the release is alpha, and what the container mount and health checks verify (and that validation does not test provider connectivity).

**Facts to verify:**
- Image `ghcr.io/praxis-proxy/ai:<version>`, `linux/amd64` only -> `ai:docs/getting-started/quickstart.md`
- Standard `full`; `-experimental` adds only `openai-all,store-all`; `-fips` drops policy -> `ai:docs/developing/release.md`
- Entrypoint `praxis-ai`, workdir `/etc/praxis`; validate with `--validate -c /etc/praxis/praxis-ai.yaml` -> `ai:docs/getting-started/quickstart.md`
- The health check probes `127.0.0.1:9901/healthy`, served only on `admin.metrics_address` (the upstream quickstart config lacks it: Upstream candidate) -> `ai:Containerfile`, `ai:server/src/server.rs`
- Validation does not test provider connectivity or permissions -> `ai:docs/operations/README.md`
- `/var/lib/praxis` is the writable state directory; `/etc/praxis` is root-owned -> `ai:Containerfile`
- Embedded Praxis snapshot and engine version -> `ai:Cargo.lock`, `ai:Cargo.toml`
- Alpha -> `ai:README.md`

**Must not say:** `praxis-ai --version`; that token limits are in the experimental image; that health lives on `admin.address`.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/deploy-gateway.adoc
  require:
    - '^Check:'
    - 'ghcr\.io/praxis-proxy/ai:\{ai-version\}'
    - '\{ai-experimental-image\}'
    - 'metrics_address'
    - '--platform linux/amd64'
    - '\{praxis-ai-core-commit-short\}'
    - '\{ai-ppe-version\}'
  forbid:
    - 'praxis-ai --version'
    - 'praxis-proxy/ai:latest'
    - '^\s*address: "127\.0\.0\.1:9901"'
```

**Links:** admin/deploy-proxy, overview/deployment-shapes, overview/versions-and-support exist. Defer developer/first-request, admin/persistence.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write deploy-gateway`).

### Task 16: admin/tls

**Files:** Create `content/modules/ROOT/pages/admin/tls.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** TLS and mTLS. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** TLS and mTLS per listener and per cluster: downstream termination, upstream re-encryption, client certificates, and the verification defaults. States that HTTPS is not implicitly enabled (a `tls` block turns it on) and how to test a certificate chain from the client side, using only commands a pinned source shows. Notes which TLS changes need a restart and the FIPS suite limits.

**Facts to verify:**
- Listener and cluster TLS turn on only with a `tls` block -> `praxis:docs/operating/tls.md`
- Cluster `verify` defaults to true; without `sni`, use `authority: { from: endpoint }` -> `praxis:docs/operating/tls.md`
- Single-certificate listeners hot-reload certificate files; any `tls` block change needs a restart -> `praxis:docs/operating/configuration.md`
- `client_cert_mode` none, request, require; `client_ca` is required for request and require -> `praxis:docs/operating/tls.md`
- `runtime.upstream_ca_file` replaces the system trust store -> `praxis:docs/operating/tls.md`
- TLS 1.2 requires Extended Master Secret; FIPS images offer only approved suites -> `praxis:docs/operating/fips.md`
- Gateway TLS behavior where it differs -> `praxis-ai-core:docs/operating/tls.md`

**Must not say:** that SIGHUP restarts or reloads anything; that port 443 implies TLS; `verify: false` outside development.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/tls.adoc
  require:
    - '^Check:'
    - 'client_cert_mode'
    - 'verify'
  forbid:
    - 'SIGHUP'
```

**Links:** admin/deploy-proxy, admin/deploy-gateway exist. Defer admin/config-lifecycle, configurer/credentials.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write tls`).

### Task 17: admin/health-observability

**Files:** Create `content/modules/ROOT/pages/admin/health-observability.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Health and observability. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Health, the admin endpoints, and observability: `/healthy`, `/ready`, and `/metrics`; the management API and its loopback requirement; access logs; OpenTelemetry with its feature gate and source build; and time-to-first-token for AI traffic. Explains what each signal can and cannot tell the administrator, and where the standalone proxy and the gateway differ (`/ready` semantics, the gateway admin API's KV-only surface).

**Facts to verify:**
- `/healthy`, `/ready`, `/metrics` on `admin.metrics_address`; `/api/*` on `admin.address` -> `praxis:docs/operating/configuration.md`
- Standalone `/ready` returns 503 when a cluster has zero healthy endpoints -> `praxis:docs/operating/health-checking.md`
- Gateway `/ready` is fixed to serving mode -> `ai:server/src/server.rs`
- The gateway admin API serves only KV -> `ai:server/src/server.rs`
- Access logs -> `praxis:docs/operating/observability.md`, `praxis-ai-core:docs/operating/observability.md`
- OTLP export needs the core `otel` feature (off); the AI `opentelemetry` feature adds routing spans only -> `praxis:docs/operating/tracing.md`, `ai:docs/architecture/opentelemetry.md`
- TTFT histogram `praxis_ai_ttft_seconds` from `time_to_first_token` -> `ai:docs/filters/observability/time_to_first_token.md`, `ai:filters/src/time_to_first_token/mod.rs`

**Must not say:** that `admin.readiness` works on the gateway; a working gateway OTLP recipe; gateway `/api/log-level`.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/health-observability.adoc
  require:
    - '^Check:'
    - 'metrics_address'
    - '/healthy'
    - '/ready'
    - 'praxis_ai_ttft_seconds'
  forbid:
    - 'praxis-ai[^\n]*/api/(log-level|pipelines|stats)'
```

**Links:** admin/deploy-proxy, admin/deploy-gateway exist. Defer admin/diagnose.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write health-observability`).

### Task 18: admin/config-lifecycle

**Files:** Create `content/modules/ROOT/pages/admin/config-lifecycle.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Configuration lifecycle. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** The configuration lifecycle: validate a file, apply a supported change by reload (file watching, not a command), know which changes need a restart, and roll out safely. Covers the failed-reload behavior and the state resets a reload causes, for both the standalone proxy and the gateway (whose reload path differs: it logs restart-required changes and swaps anyway, with no health carry-over).

**Facts to verify:**
- The file watcher validates, rebuilds, and swaps atomically; in-flight requests finish on the old pipeline -> `praxis:docs/operating/configuration.md`
- An invalid reload is logged and the old config keeps serving -> `praxis:docs/operating/configuration.md`, `ai:server/src/watcher.rs`
- Restart needed for listeners, `tls` blocks, `admin`, startup-only runtime settings -> `praxis:docs/operating/configuration.md`
- Gateway reload logs restart-required changes as warnings and swaps anyway, no health carry-over -> `ai:server/src/reload.rs`
- Reload resets rate limiters, circuit breakers, and policy rate-limit counters -> `praxis:docs/operating/configuration.md`, `praxis-ai-core:docs/filters/http/security/policy.md`
- Mount the config directory, not the file; rename a validated candidate over it -> `praxis-ai-core:docs/operating/reload.md`
- The gateway logs `config reload complete` / `config reload failed` and emits no reload metric -> `ai:server/src/watcher.rs`

**Must not say:** that SIGHUP reloads; gateway `/api/pipelines`.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/config-lifecycle.adoc
  require:
    - '^Check:'
    - '--validate'
    - 'config reload failed'
  forbid:
    - 'SIGHUP'
```

**Links:** admin/deploy-proxy, admin/deploy-gateway, admin/tls, architecture/listeners-chains-filters exist. Defer configurer/configuration-model.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write config-lifecycle`).

### Task 19: admin/capacity

**Files:** Create `content/modules/ROOT/pages/admin/capacity.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Capacity planning. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Capacity planning for one instance: concurrent requests and file descriptors, buffered versus streamed responses, long-lived streaming connections, and tool execution. Covers the limits the sources define (file descriptors, body limits, shutdown timeout, callout connections, retained payload), the effect of filters on the request path, and how to measure before scaling. Gives no CPU, memory, or replica numbers the sources do not state.

**Facts to verify:**
- The soft FD limit is raised to the hard limit; startup warns below 4096; shedding returns 503 with `Retry-After: 1` -> `praxis:docs/operating/capacity-planning.md`
- Budget 2 FDs per proxied request, plus 1 per callout and per idle keep-alive client -> `praxis:docs/operating/capacity-planning.md`
- Body limits default to 10 MiB request and response and 64 MiB buffer -> `praxis:docs/operating/configuration.md`
- Shutdown gives in-flight requests at most 5 s; long streams are cut -> `praxis:docs/operating/configuration.md`
- Metered requests need 3 to 4 FDs; cap callouts with `subrequest_max_connections` -> `ai:docs/operations/capacity-planning.md`
- `max_retained_bytes` (default 64 MiB) bounds the retained payload per request -> `ai:docs/architecture/responses-retained-payload.md`
- Keep-alive timeout key -> `praxis:docs/operating/capacity-planning.md` (`downstream_keepalive_timeout_ms`)

**Must not say:** CPU, memory, or replica numbers; `/api/stats` (do not mention it).

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/capacity.adoc
  require:
    - 'subrequest_max_connections'
    - 'downstream_keepalive_timeout_ms'
    - '(?i)file descriptor'
  forbid:
    - '/api/stats'
```

**Links:** admin/health-observability, admin/deploy-gateway exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write capacity`).

### Task 20: admin/persistence

**Files:** Create `content/modules/ROOT/pages/admin/persistence.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Persistence and recovery. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Persistence, retention, and recovery for gateway-managed state: PostgreSQL or SQLite, ownership, retention settings, backup, and what the sources say about restore. Requires `{ai-experimental-image}` and carries the managed-state WARNING; states which failures lose state and which only lose availability. Where the sources give no restore procedure, the page says so instead of inventing one.

**Facts to verify:**
- Stores are experimental; `{ai-experimental-image}` ships SQLite and PostgreSQL -> `ai:docs/architecture/response-store.md`
- In containers use `sqlite:///var/lib/praxis/...` and mount a volume there -> `ai:docs/architecture/response-store.md`
- SQLite needs local storage (WAL); back up with SQLite's backup facilities, not a file copy -> `ai:docs/architecture/response-store.md`
- Retention: `ttl` counts from creation; `sweep_interval`; `sweep_batch_size` -> `ai:docs/architecture/response-store.md`
- Schema version required; upgrades are recreate-only; state is disposable by design -> `ai:docs/operations/store/schema-migration.md`
- A failed initial provisioning stops startup; a failed store reload keeps the old generation -> `ai:docs/architecture/response-store.md`
- Owner scoping -> `ai:docs/filters/core/state_owner.md`

**Must not say:** a restore procedure or `pg_dump`; that upstream uses the words "lab-only"; that mixed-version rolling upgrades work.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/persistence.adoc
  require:
    - '\{ai-experimental-image\}'
    - '/var/lib/praxis'
    - '(?i)disposable by design'
    - '^\[(WARNING|CAUTION)\]'
  forbid:
    - 'pg_dump|pg_restore'
    - 'sqlite://[^/]'
```

**Links:** admin/deploy-gateway, architecture/state-and-agents, admin/config-lifecycle exist. Defer configurer/state-tools.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write persistence`).

### Task 21: admin/upgrades

**Files:** Create `content/modules/ROOT/pages/admin/upgrades.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Upgrades and version compatibility. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Upgrades and version compatibility: independent release lines, how to read the pinned versions and the AI image's Praxis snapshot, why the combination is not a tested matrix, and a repeatable upgrade sequence with validation and a rollback point (from the source's operations advice). Includes FIPS variant notes and the store's recreate-only schema upgrades.

**Facts to verify:**
- Praxis publishes immutable `:<version>` and `:sha-<hash>` tags; `latest` moves only for stable releases -> `praxis:docs/release.md`
- Praxis 0.8.0 breaking change: `sticky_sessions` needs `storage: local` -> `praxis:CHANGELOG.md`
- AI changelogs are GitHub Releases, with no upgrade compatibility promise -> `ai:docs/developing/release.md`, `ai:docs/operations/README.md`
- Record the digest and features, validate with the intended binary, keep a backup -> `ai:docs/operations/README.md`
- Store schema upgrades are recreate-only; no mixed-version writers -> `ai:docs/operations/store/schema-migration.md`
- AGN gives no migration or mixed-version guarantee -> `grid:README.md`
- FIPS images and their status -> `ai:docs/operations/fips.md`, `praxis:docs/operating/fips.md`

**Must not say:** that the releases form a tested matrix; `:latest`; that both images run the same Praxis because both report the same version.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/upgrades.adoc
  require:
    - '\{ai-ppe-version\}'
    - '\{praxis-ppe-version\}'
    - '\{praxis-ai-core-commit-short\}'
    - '(?i)fips'
    - '--validate'
  forbid:
    - ':latest(-fips|-experimental)?\b'
```

**Links:** overview/versions-and-support, admin/deploy-proxy, admin/deploy-gateway, admin/persistence exist. Defer reference/build-features.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write upgrades`).

### Task 22: admin/multi-region

**Files:** Create `content/modules/ROOT/pages/admin/multi-region.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Multi-region with AGN (technical preview). **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** The AGN multi-region control plane as a technical preview: what the control plane decides, what the administrator supplies, installing it on existing clusters, enrolling clusters, declaring providers, choosing routing behavior and site selection, and reading its metrics. States the preview limits, that this page documents the flow rather than an executed walkthrough, and that no chart or image combination is presented as qualified: the AGN gateway chart defaults to an older Praxis AI image (link `{grid-blob}/charts/praxis-gateway/values.yaml` at the line; never type the tag). Shows the `agn-control-plane` diagram. The only page with Kubernetes steps.

**Facts to verify (line ranges in `research-admin.md`):**
- AGN decides what is routable and Praxis AI routes; AGN does not proxy, inject credentials, or terminate data-plane TLS -> `grid:docs/architecture/overview.md`
- The overlay envelope is versioned (revision, digest); Praxis AI validates it and keeps the last-known-good -> `grid:docs/architecture/overview.md`
- `grid-overlay-sync` delivers the ConfigMap as a file -> `grid:docs/architecture/overview.md`
- Install: separate Helm releases; prerequisites (kubectl, Helm, jq, python3, yq, Kubernetes version) -> `grid:docs/installation/existing-clusters.md`, `grid:docs/technical-preview-scope.md`
- Enrollment -> `grid:docs/installation/enrollment.md`; providers -> `grid:docs/adding-provider.md`
- Routing: `routingPolicy`, `selectionPolicy.mode` (deterministic default), scoring -> `grid:docs/routing.md`, `grid:docs/site-selection.md`
- Metrics: operator and overlay-sync metrics addresses -> `grid:docs/metrics.md`
- Matching version numbers do not establish compatibility -> `grid:README.md`
- Diagram claims: `diagrams/agn-control-plane.claims.yaml`

**Must not say:** qualified with `{ai-version}`; that enrollment is required where the source makes it optional; that site selection applies to Praxis AI gateways where the source does not say so.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/multi-region.adoc
  require:
    - '(?i)technical preview'
    - 'image::agn-control-plane\.svg\["'
    - '(?i)does not proxy'
    - '\{grid-version\}'
    - '\{grid-blob\}/charts/praxis-gateway/values\.yaml'
  forbid:
    - 'grid_site_route|gridServing'
```

**Links:** architecture/deployment-topologies, overview/deployment-shapes, admin/deploy-gateway exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write multi-region`).

### Task 23: admin/diagnose

**Files:** Create `content/modules/ROOT/pages/admin/diagnose.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Diagnose a failing gateway. **Section:** Platform administration guide. **Voice:** technical. **Persona:** admin.

**Outline:** Diagnose a failing gateway: work from symptom to layer (client, listener, filter, policy, backend, state, storage), with the log lines, metrics, and health checks that separate them. Includes policy denials that look like gateway errors and streaming failures that look like upstream timeouts, as far as the sources describe them. Uses `--validate` and `--dump` with the same binary; the gateway has no `--version` and no `/api/*` diagnostics.

**Facts to verify:**
- Standalone: `praxis --version`, `--validate`, `--dump` with the same binary and environment -> `praxis:docs/operating/diagnostics.md`
- A config can pass validation and still fail to bind ports or load TLS files -> `praxis:docs/operating/diagnostics.md`
- Gateway boundary table: listener, unknown filter, 401/403, translation 400, truncated stream, state, tools -> `ai:docs/operations/README.md`
- A provider error body means the gateway reached the provider -> `ai:docs/getting-started/quickstart.md`
- Policy responses: `X-Policy-Violation`, `policy.delegation_failed` 500, `llm.duplicate_key` 400, 413, rate-limit statuses -> `praxis-ai-core:docs/filters/http/security/policy.md`
- FD exhaustion shows as 502 bursts with `Too many open files` -> `praxis-ai-core:docs/operating/capacity-planning.md`
- `praxis_errors_total{type}` -> `praxis-ai-core:docs/operating/observability.md`
- Gateway CLI -> `ai:server/src/main.rs`

**Must not say:** a fixed status for a policy deny the source does not state; gateway `/api/stats` or `/api/pipelines`.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/diagnose.adoc
  require:
    - '--dump'
    - 'X-Policy-Violation'
    - '(?i)too many open files'
  forbid:
    - 'praxis-ai --version'
    - 'praxis-ai[^\n]*/api/(stats|pipelines|log-level)'
```

**Links:** all earlier admin pages, architecture/policy-evaluation exist. Defer developer/troubleshoot.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write diagnose`).

### Task 24: admin/index

**Files:** Create `content/modules/ROOT/pages/admin/index.adoc`; modify `nav.adoc` (turn `* Platform administration guide` into `* xref:admin/index.adoc[Platform administration guide]`), `guide-rules.yaml`.
**Title:** Platform administration guide. **Section:** Platform administration guide (section overview, persona entry page). **Voice:** technical, opening in the overview-contract spirit. **Persona:** admin. **Follows `overview-contract.md`** (opening paragraph: what this reader achieves and why it matters, before the page list; cold-reader test).

**Outline:** Section overview: the administrator's outcome, the instance lifecycle, the boundary with the configurer (semantics there, lifecycle here), and the order: proxy deployment first, AI gateway second, then operations. States the artifact and build-profile choices the section makes, and the deployment model: container-first with `podman`, with Kubernetes only on the AGN page. One entry per section page.

**Product definitions (own sources):** Praxis `praxis:README.md`, `praxis:docs/architecture/overview.md`; Praxis AI `ai:README.md`; Praxis Policy Engine `policy:README.md`; AGN `grid:README.md`.

**Facts to verify:**
- The supported AI artifact is the GHCR container image; crates are not published -> `ai:docs/developing/release.md`
- Praxis AI is alpha -> `ai:README.md`; Praxis 0.x unsupported (Alpha) -> `praxis:SECURITY.md`; AI supports only the latest 0.13.x patch -> `ai:.github/SECURITY.md`
- Embedded snapshot and engine versions -> `ai:Cargo.lock`, `praxis:Cargo.toml`, `ai:Cargo.toml`
- Record the image digest and enabled features with each config -> `ai:docs/operations/README.md`
- AGN installs as separate Helm releases -> `grid:docs/technical-preview-scope.md`

**Must not say:** that a tested compatibility matrix exists; that Kubernetes manifests exist for Praxis or Praxis AI.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/admin/index.adoc
  require:
    - 'podman'
    - 'xref:admin/deploy-proxy\.adoc'
    - 'xref:admin/deploy-gateway\.adoc'
    - 'xref:admin/multi-region\.adoc'
    - 'xref:admin/diagnose\.adoc'
    - '\{ai-experimental-image\}'
  forbid:
    - 'kubectl\s+apply'
```

**Links:** every admin page, overview/first-run, overview/deployment-shapes exist. Defer configurer/index.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(admin): write the section overview`).

### Task 25: configurer/configuration-model

**Files:** Create `content/modules/ROOT/pages/configurer/configuration-model.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** The configuration model. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** The YAML model in practice: listeners, filter chains, filters, clusters, and shared options; how to validate a file before applying it (standalone and gateway commands); what reloads and what needs a restart (both reload paths); and how build features differ from runtime configuration. Links the lifecycle details to the admin track.

**Facts to verify (line ranges in `research-configurer.md`):**
- Top-level keys -> `praxis:docs/operating/configuration.md`, `praxis-ai-core:docs/operating/configuration.md`
- `--validate`/`-t` builds pipelines without binding ports; non-zero exit on error -> `praxis:docs/operating/configuration.md`
- AI entrypoint `praxis-ai` needs `--validate -c <path>`; the standalone entrypoint already passes `-c` -> `ai:docs/getting-started/quickstart.md`, `praxis:Containerfile`
- Standalone reload rejects protocol and TCP topology changes and keeps unhealthy flags -> `praxis:crates/server/src/reload.rs`
- Gateway reload logs restart-required changes as warnings, swaps anyway, no health carry-over -> `ai:server/src/reload.rs`
- A failed reload keeps the old config and logs `config reload failed` -> `ai:server/src/watcher.rs`
- Mount the config directory, not the file -> `praxis-ai-core:docs/operating/reload.md`
- A filter missing from the binary fails startup as an unknown filter type -> `ai:docs/features.md`

**Must not say:** that the gateway rejects protocol changes or keeps endpoint health across reload.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/configuration-model.adoc
  require:
    - '^Check:'
    - '--validate'
    - '-c /etc/praxis/'
    - 'filter_chains'
```

**Links:** architecture/listeners-chains-filters, admin/config-lifecycle, admin/deploy-proxy, admin/deploy-gateway exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav: create the plain top-level item `* Gateway configuration guide` in its spec position; commit `docs(configurer): write configuration-model`).

### Task 26: configurer/route-http

**Files:** Create `content/modules/ROOT/pages/configurer/route-http.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Route HTTP traffic. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Configure a standalone proxy for real traffic: `router`, `load_balancer`, `static_response`, and `headers`, with a complete example built from a pinned example configuration and validated with the standalone image. Covers path matching, several backends, and the private-upstream opt-ins and why they stay development settings (per-host `trusted_private_endpoints` preferred).

**Facts to verify:**
- `router` picks the cluster (longest prefix wins); `load_balancer` picks the endpoint -> `praxis:docs/filters/http/traffic_management/router.md`, `praxis:docs/filters/http/traffic_management/load_balancer.md`
- `static_response` answers without an upstream -> `praxis:docs/filters/http/traffic_management/static_response.md`
- `headers`: request and response add, set, remove -> `praxis:docs/filters/http/transformation/headers.md`
- `allow_private_endpoints` is config-time (loopback, link-local, metadata); `allow_private_upstreams` is runtime DNS private ranges -> `praxis:docs/developing/getting-started.md`
- Prefer per-host `trusted_private_endpoints` -> `praxis:docs/operating/security-hardening.md`
- `insecure_options` are for development and testing only -> `praxis:docs/developing/getting-started.md`
- Container listener binds 0.0.0.0; health stays on loopback -> `praxis:examples/configs/operations/container-default.yaml`

**Must not say:** that Praxis blocks all private-network addresses; that private opt-ins suit production.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/route-http.adoc
  require:
    - '^Check:'
    - 'static_response'
    - 'allow_private_(endpoints|upstreams)'
    - 'trusted_private_endpoints'
    - 'ghcr\.io/praxis-proxy/praxis:\{praxis-version\}'
```

**Links:** configurer/configuration-model, overview/first-run, architecture/routing-and-backends exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write route-http`).

### Task 27: configurer/route-ai

**Files:** Create `content/modules/ROOT/pages/configurer/route-ai.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Route model traffic. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Route model traffic to providers: select backends by API format, model, or MCP tool name; rewrite client-facing model names; and configure fallback explicitly rather than assume it. Includes one provider route (standard image) and one translated route (Anthropic Messages to Chat Completions, standard), states that Responses routes need `{ai-experimental-image}`, and validates each with the gateway image.

**Facts to verify:**
- `model_to_provider` maps an exact model and path to a cluster and rewrites the model; `fallback_upstream` only for unmatched -> `ai:docs/filters/routing/model_to_provider.md`
- `ai_operation` routes by API format, `mcp` by tool name, both standard -> `ai:examples/configs/openai/operation-classifier.yaml`, `ai:examples/configs/mcp-classifier-routing.yaml`
- Anthropic Messages to Chat translation is standard -> `ai:examples/configs/anthropic/messages-to-openai.yaml`
- Responses classification and Responses to Chat need `openai-responses` -> `ai:docs/getting-started/choose-client-and-provider.md`
- Explicit fallback: `iterative_request_router` `on_result` 429/502/503/504 -> `ai:examples/configs/inference/fallback-with-provider-translation.yaml`
- Default retry skips POST -> `praxis-ai-core:docs/filters/http/traffic_management/load_balancer.md`
- `provider_route` needs downstream mTLS and `peer_identity_trust` -> `ai:docs/guides/routing.md`, `ai:docs/filters/routing/provider_route.md`
- Model-rewrite example omits a feature it needs: Upstream candidate -> `research-configurer.md`

**Must not say:** that fallback works by naming several providers or endpoints; that `provider_route` is the general selector.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/route-ai.adoc
  require:
    - '^Check:'
    - 'iterative_request_router'
    - 'fallback_upstream'
    - 'model_to_provider'
    - '\{ai-experimental-image\}'
```

**Links:** configurer/route-http, configurer/configuration-model, architecture/routing-and-backends, admin/deploy-gateway exist. Defer developer/choose-api-path.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write route-ai`).

### Task 28: configurer/credentials

**Files:** Create `content/modules/ROOT/pages/configurer/credentials.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Provider credentials. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Configure provider credentials without publishing them: credential injection (core `credential_injection` per cluster, AI `credential_inject` per provider profile), callout credential handling, and the trust boundary around identity supplied in headers. States which parts of the request path can see a secret and which must not, and which credential sources rotate without a restart.

**Facts to verify:**
- `credential_injection` replaces only the configured header on its cluster -> `praxis-ai-core:docs/filters/http/security/credential_injection.md`
- `env_var` credentials are read at build; rotation needs a restart -> `praxis:examples/configs/security/credential-injection-env-vars.yaml`
- `credential_inject` serves dynamic profiles; a `file` source rotates without restart -> `ai:docs/filters/providers/credential_inject.md`
- `callout_credentials` needs an ingress delete-then-set of source headers -> `ai:docs/filters/providers/callout_credentials.md`
- Header capture does not authenticate provenance; `identity_header_guard` strips client-set identity headers -> `ai:docs/filters/README.md`, `ai:docs/filters/control/identity_header_guard.md`
- Three credential boundaries; remove both `x-api-key` and `Authorization` when the gateway owns the key -> `ai:docs/guides/README.md`
- Callout credentials stay bound to the validated origin -> `ai:docs/architecture/outbound-callouts.md`
- `azure_ad`, `gcp_adc` need a source build -> `ai:docs/features.md`

**Must not say:** that `identity_header_guard` authenticates callers; that inline secrets in YAML are acceptable.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/credentials.adoc
  require:
    - 'credential_inject'
    - 'env_var'
    - 'identity_header_guard'
    - '(?i)restart'
  forbid:
    - '(?i)\bvalue:\s*"?sk-'
```

**Links:** configurer/route-ai, admin/tls exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write credentials`).

### Task 29: configurer/state-tools

**Files:** Create `content/modules/ROOT/pages/configurer/state-tools.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** State and tool exchanges. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Enable gateway-managed state and tool exchanges: response store, Conversations, the agentic loop, MCP, and A2A, each with its storage, execution, and resource boundaries. Requires `{ai-experimental-image}` (MCP and A2A routing are standard; `anthropic_mcp_connector` needs a source build), carries the managed-state WARNING, and explains the cost and failure modes of each switch.

**Facts to verify:**
- Managed Responses needs `openai-all` plus a store; the standard image lacks them -> `ai:docs/guides/managed-responses.md`
- Upstream limit: single-owner loopback lab without ingress authentication -> `ai:docs/guides/managed-responses.md`
- SQLite or PostgreSQL; in the container use `sqlite:///var/lib/praxis/...` -> `ai:docs/architecture/response-store.md`
- A store failure at startup stops the process; a failed reload keeps the active generation -> `ai:docs/architecture/response-store.md`
- Conversations are local, owner-scoped; append fails closed -> `ai:docs/filters/agents/openai_conversations.md`
- The agentic loop returns 508 at `max_infer_iters` -> `ai:docs/filters/agents/openai_agentic_loop.md`
- A2A task routing is `store: local`, single instance -> `ai:docs/filters/agents/a2a.md`, `ai:examples/configs/a2a-task-routing.yaml`

**Must not say:** production readiness; "lab-only" as an upstream quote; that state is shared across replicas.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/state-tools.adoc
  require:
    - '^Check:'
    - '\{ai-experimental-image\}'
    - '^\[WARNING\]'
    - '(?i)loopback'
    - 'sqlite:///var/lib/praxis'
    - 'max_infer_iters'
```

**Links:** architecture/state-and-agents, admin/persistence, configurer/route-ai exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write state-tools`).

### Task 30: configurer/controls

**Files:** Create `content/modules/ROOT/pages/configurer/controls.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Request controls. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Apply request controls: guardrails, token ceilings, token rate limits, identity header protection, and external metering. States which controls the standard image compiles in (`ai_guardrails`, `identity_header_guard`, `external_metering`) and which need a source build with named Cargo features (token ceilings, token rate limits, token quota, in-flight tracking; not in the experimental image), and that enabling a filter is not proof of complete inspection coverage.

**Facts to verify:**
- `ai_guardrails` is security class: open mode and conditions rejected; `ai_operation` first -> `ai:docs/filters/control/ai_guardrails.md`
- The response phase rejects streaming Chat with 422 and screens only 2xx with a body -> `ai:docs/filters/control/ai_guardrails.md`
- `token_ceiling` and `token_rate_limit` need `token-ceiling-filter` / `token-rate-limit-filter` -> `ai:docs/features.md`, `ai:docs/developing/release.md`
- `token_rate_limit` does not authenticate; memory or Redis/Valkey backend -> `ai:docs/filters/control/token_rate_limit.md`
- `external_metering` identity tiers end at raw headers; declare it before `token_count` -> `ai:docs/filters/control/external_metering.md`
- Validation proves registration, not coverage -> `ai:docs/filters/README.md`
- Build from source -> `ai:docs/getting-started/build-from-source.md`

**Must not say:** that token limits ship in `{ai-experimental-image}`; that enabling a filter proves complete inspection.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/controls.adoc
  require:
    - 'token-ceiling-filter|token-rate-limit-filter'
    - '--features'
    - 'ai_guardrails'
    - 'identity_header_guard'
```

**Links:** configurer/credentials, configurer/route-ai exist. Defer reference/build-features.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write controls`).

### Task 31: configurer/policy-model

**Files:** Create `content/modules/ROOT/pages/configurer/policy-model.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Policy model and a first policy. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** The policy model and a first policy: where the `policy` filter runs, the shape of a policy document in APL, how the engine reaches a decision, and how to write a first rule that authorizes one model route (from the pinned inference policy fixture). Explains fail-closed defaults and how to tell a loaded policy from an active one. Targets the AI gateway's Policy Engine `{ai-ppe-version}`.

**Facts to verify (line ranges in `research-policy.md`):**
- Document keys `engine_settings`, `global`, `plugins`, `groups`, `routes`, `secrets`; unknown keys fail the load -> `policy:docs/content/configuration.md`
- Phase lists nest under `authorization:`; a flat `pre_invocation:` is a load error -> `policy:docs/content/configuration.md`
- Quotable minimal inference policy (JWT, `/v1/models` http route, `llm:` routes, custom 403) -> `praxis-ai-core:tests/integration/fixtures/llm-policy.yaml`
- Matching filter chain: `policy` before `router` and `load_balancer` -> `praxis-ai-core:examples/configs/security/policy-llm.yaml`
- `llm.require_model` and `llm.require_route` default true -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/config.rs`
- The policy document loads at filter construction; `praxis-ai --validate` builds the pipelines -> `praxis-ai-core:docs/filters/http/security/policy.md`, `ai:server/src/main.rs`

**Must not say:** the deprecated `header:` key or a `file` secrets provider as working configuration.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/policy-model.adoc
  require:
    - '^Check:'
    - 'config_path'
    - 'filter: policy'
    - '\{ai-ppe-version\}'
  forbid:
    - '^\s*header: Authorization'
    - 'kind: file'
```

**Links:** architecture/policy-evaluation, configurer/configuration-model, admin/deploy-gateway exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write policy-model`).

### Task 32: configurer/policy-authorization

**Files:** Create `content/modules/ROOT/pages/configurer/policy-authorization.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Authorize models and tools. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Authorize models, tools, prompts, and resources: rule structure, attributes, decision points backed by Cedar, CEL, or OPA, and relationship-based checks. Covers unknown and ambiguous models, the Responses limitation (no `llm.input.*`; rules read `llm.request` through CEL or OPA), and how to keep rules small enough to test.

**Facts to verify:**
- Predicates, `require(...)`, `predicate: effect`, `deny('reason', 'code')` -> `policy:docs/content/apl/index.md`
- PDP steps with `on_allow`/`on_deny`; a Cedar relationship check -> `policy:docs/content/apl/pdp.md`
- Cedar, CEL, OPA ship; `authzen` and `nemo` need a host resolver the AI image lacks -> `policy:docs/content/apl/pdp.md`
- `llm.input.*` exists only for Chat Completions and Anthropic Messages -> `praxis-ai-core:docs/filters/http/security/policy.md`
- Responses rules read `llm.request` -> `praxis-ai-core:tests/integration/fixtures/llm-request-policy.yaml`
- MCP entity policy needs the classifier before `policy` -> `praxis-ai-core:docs/security/policy-enforcement.md`
- Attributes -> `policy:docs/content/apl/attributes.md`

**Must not say:** `plugin(name)` as a valid step; `llm.input.*` guards for OpenAI Responses requests.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/policy-authorization.adoc
  require:
    - '^Check:'
    - 'llm\.request'
    - '(?i)cedar'
  forbid:
    - '\bplugin\('
    - 'ratelimit/limitador'
```

**Links:** configurer/policy-model, architecture/policy-evaluation exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write policy-authorization`).

### Task 33: configurer/policy-identity

**Files:** Create `content/modules/ROOT/pages/configurer/policy-identity.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Identity and delegation. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Identity, trust boundaries, and delegation: resolve user, client, and workload tokens (identity slots by JWT role; header names are configuration), map claims into attributes, and exchange credentials with RFC 8693 so each upstream gets an audience-scoped token. Explains the difference between delegation and impersonation in practice, and the assertions that project identity headers and strip inbound credentials.

**Facts to verify:**
- Slots by JWT `role`: `user`, `client`, `caller_workload`; header names are configuration -> `policy:docs/content/apl/identity.md`
- Claim mapping presets and inline `claim_map` with `on_missing: deny` -> `policy:docs/content/identity-delegation.md`, `policy:docs/content/identity-claim-mapping.md`
- `delegate(...)` with `target`, `audience`, `permissions`; post-check granted scopes -> `policy:docs/content/apl/delegation.md`
- `subject:` picks RFC 8693, RFC 7523, or client credentials; `actor:` requests `act` -> `policy:docs/content/identity-delegation.md`
- Keycloak STE v2 is impersonation only and ignores `actor_token` -> `policy:docs/content/apl/delegation.md`
- Assertions project identity headers and strip inbound credentials -> `praxis-ai-core:tests/integration/fixtures/assertions-policy.yaml`

**Must not say:** an `agent` identity slot or the `X-Agent-Token` header from the standalone 0.8.0 doc.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/policy-identity.adoc
  require:
    - '^Check:'
    - 'caller_workload'
    - 'RFC 8693'
    - '(?i)impersonation'
  forbid:
    - 'X-Agent-Token'
```

**Links:** configurer/policy-model, configurer/policy-authorization, configurer/credentials exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write policy-identity`).

### Task 34: configurer/policy-data-audit

**Files:** Create `content/modules/ROOT/pages/configurer/policy-data-audit.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Data controls, audit, and testing. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Data controls, audit, and testing: session taint across calls, redaction and its `body_access` requirement (MCP tool arguments and results only, never inference bodies), out-of-band approval, audit records (the stock image registers no audit sink; a sink needs a source build that registers one), and the policy test harness (a Rust API, no CLI). Ends with a test plan the reader can run before rollout: `praxis-ai --validate` plus a request matrix of allowed and denied calls.

**Facts to verify:**
- `taint(label, session)` read via `security.labels contains`; default store memory, `valkey` persists -> `policy:docs/content/apl/tainting.md`
- Session keyed by `X-Session-Id`, bound to the verified subject -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/mod.rs`
- `redact()` needs `body_access: read_write` and never rewrites inference bodies -> `praxis-ai-core:docs/filters/http/security/policy.md`
- `require_approval` over CIBA suspends with `-32120`; retry with `X-Policy-Elicitation-Id`; `store:` required -> `policy:docs/content/apl/elicitation.md`, `policy:crates/ppe-apl-runtime/src/route_handler.rs`
- Audit sinks are reference plugins, not bundled or registered -> `policy:docs/content/builtins.md`, `policy:crates/ppe/src/lib.rs`, `policy:docs/content/auditing.md`
- Policy tests are a Rust API -> `policy:docs/content/testing.md`; validate -> `ai:server/src/main.rs`

**Must not say:** that redaction applies to inference requests; that `audit/logger` or `audit/ocsf` load in the stock image.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/policy-data-audit.adoc
  require:
    - '^Check:'
    - 'body_access: read_write'
    - 'X-Session-Id'
    - '--validate'
  forbid:
    - 'kind: audit/(logger|ocsf)'
```

**Links:** configurer/policy-model, configurer/policy-authorization, configurer/policy-identity exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write policy-data-audit`).

### Task 35: configurer/tune-traffic

**Files:** Create `content/modules/ROOT/pages/configurer/tune-traffic.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Tune traffic. **Section:** Gateway configuration guide. **Voice:** technical. **Persona:** configurer.

**Outline:** Tune request behavior: timeouts, circuit breaking, rate limits, endpoint health, and load-balancing choices. Explains what a reload resets (in both runtimes), which changes need a restart, and how to watch the effect on the request path. Leaves out options in neither image.

**Facts to verify:**
- The `timeout` filter is post-hoc; `read_timeout_ms` bounds a hung upstream -> `praxis:docs/filters/http/traffic_management/timeout.md`
- `circuit_breaker` returns 503 while open; `rate_limit` returns 429 and has a shadow mode -> `praxis:docs/filters/http/traffic_management/rate_limit.md`, `praxis:docs/filters/http/traffic_management/circuit_breaker.md`
- Default retry: connect failure, idempotent methods only -> `praxis:docs/filters/http/traffic_management/load_balancer.md`
- Health checks live in top-level clusters; panic mode routes to all -> `praxis:docs/operating/health-checking.md`, `praxis:docs/operating/load-balancing.md`
- Reload resets rate limit and breaker state in both runtimes -> `praxis:docs/operating/configuration.md`, `ai:server/src/reload.rs`
- Unhealthy flags survive reload only on the standalone proxy -> `praxis:crates/server/src/reload.rs`
- `rate_limit` is security class; request conditions fail validation -> `praxis:crates/filter/src/pipeline/checks.rs`

**Must not say:** that `slow_start` or `hedge_policy` are available; that the timeout filter cancels hung upstreams.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/tune-traffic.adoc
  require:
    - 'read_timeout_ms'
    - 'circuit_breaker'
    - 'rate_limit'
    - '(?i)reload'
  forbid:
    - 'slow_start:|hedge_policy:'
```

**Links:** configurer/route-http, configurer/configuration-model, admin/config-lifecycle, admin/health-observability exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write tune-traffic`).

### Task 36: configurer/filter-catalog

**Files:** Create `content/modules/ROOT/pages/configurer/filter-catalog.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Filter catalog. **Section:** Gateway configuration guide. **Voice:** technical (task-oriented catalog). **Persona:** configurer.

**Outline:** A task-oriented catalog of the filters this guide uses: proxy routing and transformation, security, observability, AI routing, AI control, and agent filters. Each entry states what the filter does, which image includes it (standalone, AI standard, `{ai-experimental-image}`, or source build with the named feature), and links the page that configures it in context; the exhaustive field reference stays on the product site (link the pinned reference indexes).

**Facts to verify:**
- Core table with a Feature column -> `praxis:docs/filters/reference.md`, `praxis-ai-core:docs/filters/reference.md`
- The AI reference has no feature column; use the feature table -> `ai:docs/features.md`, `ai:docs/filters/reference.md`
- Registration gates per filter -> `ai:filters/src/register.rs`
- `iterative_request_router` and `peer_identity_trust` are in the AI image, not the standalone one -> `ai:apis/Cargo.toml`, `ai:server/Cargo.toml`
- `policy` embeds `{praxis-ppe-version}` standalone and `{ai-ppe-version}` in AI -> `praxis:Cargo.toml`, `ai:Cargo.toml`
- A missing feature shows as an unknown filter at startup -> `ai:docs/features.md`

**Must not say:** "standard image" without naming which image; `basic_auth` for real authentication.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/filter-catalog.adoc
  require:
    - '\{ai-experimental-image\}'
    - '(?i)source build'
    - '\{praxis-version\}'
```

**Links:** every configurer page so far, admin pages. Defer reference/filters, reference/build-features.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write filter-catalog`).

### Task 37: configurer/index

**Files:** Create `content/modules/ROOT/pages/configurer/index.adoc`; modify `nav.adoc` (turn `* Gateway configuration guide` into `* xref:configurer/index.adoc[Gateway configuration guide]`), `guide-rules.yaml`.
**Title:** Gateway configuration guide. **Section:** Gateway configuration guide (section overview, persona entry page). **Voice:** technical, opening in the overview-contract spirit. **Persona:** configurer. **Follows `overview-contract.md`.**

**Outline:** Section overview: what the configurer achieves (shapes the request path in YAML without writing Rust), the assumption that a running instance exists, the boundary with the admin track (semantics here, lifecycle there), and the order: proxy routing first, AI gateway second, then policy and tuning. States which pages need `{ai-experimental-image}` and which need a source build. One entry per section page.

**Product definitions (own sources):** as Task 24.

**Facts to verify:**
- Standard AI image builds `full`; managed Responses, stores, loop excluded -> `ai:docs/features.md`
- `-experimental` adds only the OpenAI groups plus SQLite and PostgreSQL -> `ai:docs/developing/release.md`
- Token limits and in-flight tracking need a source build -> `ai:server/Cargo.toml`
- `mcp` and `a2a` routing are standard; only managed MCP tool execution is experimental -> `ai:filters/src/register.rs`
- A filter missing from the binary fails startup as an unknown filter type -> `ai:docs/features.md`

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/configurer/index.adoc
  require:
    - '\{ai-experimental-image\}'
    - 'xref:configurer/configuration-model\.adoc'
    - 'xref:configurer/policy-model\.adoc'
    - 'xref:configurer/filter-catalog\.adoc'
    - 'xref:admin/index\.adoc'
```

**Links:** every configurer page, admin/index exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(configurer): write the section overview`).

### Task 38: developer/choose-api-path

**Files:** Create `content/modules/ROOT/pages/developer/choose-api-path.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Choose an API path. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** How to choose among OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A. Explains native forwarding versus translated requests (define "native" as the guide uses it; the upstream docs use the word two ways: Upstream candidate), which differences are contractual, which paths the standard image supports, and how to read the translation matrix for the chosen path.

**Facts to verify (line ranges in `research-developer.md`):**
- Chat Completions native, Messages native, Messages to Chat, and Responses native forwarding are standard -> `ai:docs/getting-started/choose-client-and-provider.md`
- Managed Responses, Responses to Chat, and Conversations are experimental -> `ai:docs/getting-started/choose-client-and-provider.md`
- Native forwards bytes and the backend owns semantics; translated covers only the documented mapping -> `ai:docs/getting-started/choose-client-and-provider.md`
- Matrix status `gap` means accepted and silently wrong; only five surfaces have rows -> `ai:docs/conformance/translation-matrix.md`
- Praxis claims conformance only for state it owns -> `ai:docs/conformance/openai-responses-state-conformance.md`
- MCP and A2A filters are always compiled and execute no model tools -> `ai:docs/architecture/agentic-protocols.md`

**Must not say:** that `http-passthrough.yaml` runs on the standard image; that a listed adapter covers every model or operation.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/choose-api-path.adoc
  require:
    - '(?i)translation matrix'
    - '\{ai-experimental-image\}'
    - '(?i)native'
  forbid:
    - 'http-passthrough\.yaml'
```

**Links:** configurer/route-ai, architecture/routing-and-backends, admin/deploy-gateway exist. Defer reference/api-paths.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav: create the plain top-level item `* Application developer guide` in its spec position; commit `docs(developer): write choose-api-path`).

### Task 39: developer/first-request

**Files:** Create `content/modules/ROOT/pages/developer/first-request.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Send your first AI request. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** Tutorial: send a first OpenAI Responses request through the deployed AI gateway to OpenAI, read the expected status and body, and check the gateway log (the quickstart configuration plus an `access_log` filter, which the upstream quickstart lacks). States the prerequisites (running gateway on the standard image, provider key, outbound access, `linux/amd64`) and the standard image's scope: this pipeline forwards and classifies but does not enable managed state, tool execution, guardrails, or client authorization.

**Facts to verify:**
- Prerequisites: Podman, `linux/amd64`, curl, outbound HTTPS to `api.openai.com`, a key with model access -> `ai:docs/getting-started/quickstart.md`
- Config: listener `0.0.0.0:8080`; `ai_operation`, `router` on `/v1`, `headers` Host, `load_balancer` to `api.openai.com:443` with SNI -> `ai:docs/getting-started/quickstart.md`
- `--validate -c /etc/praxis/praxis-ai.yaml` exits 0; run with `--publish 127.0.0.1:8080:8080` -> `ai:docs/getting-started/quickstart.md`
- `curl --fail-with-body` to `/v1/responses` with a Bearer key returns 200 and a Responses object; an OpenAI 401 still means the provider was reached -> `ai:docs/getting-started/quickstart.md`
- The pipeline adds no storage, tool execution, guardrails, or client authentication -> `ai:docs/getting-started/quickstart.md`
- `access_log` emits an `access` event with method, path, status, cluster, upstream -> `praxis-ai-core:docs/operating/observability.md`

**Must not say:** a hard-coded model the source does not use; a log line `access_log` does not produce.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/first-request.adoc
  require:
    - '^Check:'
    - 'podman run'
    - 'ghcr\.io/praxis-proxy/ai:\{ai-version\}'
    - 'access_log'
    - '/v1/responses'
```

**Links:** admin/deploy-gateway, developer/choose-api-path, overview/first-run exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write first-request`).

### Task 40: developer/authenticate

**Files:** Create `content/modules/ROOT/pages/developer/authenticate.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Authenticate to the gateway. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** What the gateway expects from a client: provider credentials versus client authentication, identity headers and the trust boundary they assume, and the difference between the gateway rejecting a call (policy, `X-Policy-Violation`) and the upstream rejecting it (credentials or model access). Includes a minimal working header set for the OpenAI path.

**Facts to verify:**
- The quickstart forwards the caller's `Authorization`; the gateway holds no key -> `ai:docs/getting-started/quickstart.md`
- Three boundaries; remove both `x-api-key` and `authorization` when the gateway owns the key -> `ai:docs/guides/README.md`
- Anthropic SDK header forms; `basic_auth` rejects Bearer with 401 -> `ai:docs/anthropic-messages.md`
- Client-set identity headers are trusted only after `identity_header_guard` strips them; `state_owner` does not authenticate -> `ai:docs/filters/control/identity_header_guard.md`, `ai:docs/filters/core/state_owner.md`
- Policy denials carry `X-Policy-Violation`; identity failures are 401 with `WWW-Authenticate: Bearer` -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/mod.rs`
- With `llm:` routes, missing, unlisted, and ambiguous models fail closed -> `praxis-ai-core:docs/filters/http/security/policy.md`

**Must not say:** a fixed status code for inference policy denials; that Claude Code bearer and `x-api-key` forms are verified.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/authenticate.adoc
  require:
    - 'X-Policy-Violation'
    - 'Authorization: Bearer'
    - 'identity_header_guard'
```

**Links:** developer/first-request, configurer/credentials, configurer/policy-identity exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write authenticate`).

### Task 41: developer/streaming-errors

**Files:** Create `content/modules/ROOT/pages/developer/streaming-errors.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Streaming and errors. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** Streaming responses, cancellation, and error handling from the client side: event shapes, what ends a stream, how errors arrive in streaming and non-streaming modes, what changes under translation, and how to retry safely given that the gateway does not retry POST by default and does not resume streams.

**Facts to verify:**
- Native paths forward provider events; Chat Completions SSE ends with `[DONE]` -> `ai:docs/getting-started/build-from-source.md`
- Managed Responses streams one lifecycle ending in `response.completed` or an explicit failure -> `ai:docs/guides/managed-responses.md`
- Anthropic to Chat streams can end without `message_stop` and drop mid-stream errors -> `ai:docs/conformance/translation-matrix.md`
- Without a formatter, errors are RFC 9457 `application/problem+json`; oversized bodies get a generic 413 -> `ai:docs/conformance/translation-matrix.md`
- The gateway does not retry POST by default -> `praxis-ai-core:docs/filters/http/traffic_management/load_balancer.md`
- Stream replay serves completed responses only -> `ai:docs/filters/agents/openai_responses_store.md`

**Must not say:** that the gateway resumes or retries interrupted streams; that fault handling is validated for coding clients.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/streaming-errors.adoc
  require:
    - 'problem\+json'
    - '\[DONE\]'
    - '(?i)retr(y|ies)'
```

**Links:** developer/first-request, developer/choose-api-path, configurer/route-ai exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write streaming-errors`).

### Task 42: developer/tools-and-agents

**Files:** Create `content/modules/ROOT/pages/developer/tools-and-agents.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Tools and agents. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** Tool calls, MCP, the agentic loop, and A2A follow-ups from the client's perspective: which requests the client sends, what the gateway executes or forwards, and what the client must keep track of. Requires `{ai-experimental-image}` for managed tool loops (MCP and A2A routing are standard) and repeats the limits the gateway does not hide.

**Facts to verify:**
- Client function tools go back to the client; a recognized declaration is not an executor -> `ai:docs/guides/managed-responses.md`
- MCP with `require_approval: "always"` returns `mcp_approval_request`; resume with `previous_response_id` -> `ai:docs/guides/managed-responses.md`
- The managed path rejects `code_interpreter`, `background:true`, and a non-null `prompt` -> `ai:docs/guides/managed-responses.md`
- `max_infer_iters` (default 10) ends the loop with 508 -> `ai:docs/filters/agents/openai_agentic_loop.md`
- MCP and A2A classification route traffic but run no model tools; A2A task routes live in process memory -> `ai:docs/architecture/agentic-protocols.md`
- Responses to Chat lowers hosted tools lossily and rejects MCP unless dispatch filters run first -> `ai:docs/conformance/translation-matrix.md`

**Must not say:** that A2A task routes are shared across replicas; that the managed lab is safe for several tenants.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/tools-and-agents.adoc
  require:
    - '\{ai-experimental-image\}'
    - 'mcp_approval_request'
    - 'max_infer_iters'
```

**Links:** architecture/state-and-agents, configurer/state-tools, developer/streaming-errors exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write tools-and-agents`).

### Task 43: developer/conversation-state

**Files:** Create `content/modules/ROOT/pages/developer/conversation-state.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Conversation state. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** Gateway-managed Responses state and the Conversations endpoints from the client's side: how to continue a conversation, what the storage mode changes, and what happens to state on retention limits or a backend switch. Requires `{ai-experimental-image}`, carries the managed-state WARNING, and makes no readiness claim.

**Facts to verify:**
- `store` defaults to true; `previous_response_id` needs a completed stored response -> `ai:docs/conformance/openai-responses-state-conformance.md`
- `previous_response_id` together with `conversation` returns 400; a missing store returns 500 -> `ai:docs/conformance/openai-responses-state-conformance.md`
- Conversations endpoints run locally and owner-scoped; direct OpenAI passthrough leaves history with the provider -> `ai:docs/filters/agents/openai_conversations.md`
- TTL counts from creation; the reaper is off without `ttl`; deleting a conversation keeps item rows -> `ai:docs/architecture/response-store.md`
- Upgrades are recreate-only; state is disposable by design -> `ai:docs/operations/store/schema-migration.md`
- `single_tenant` gives no per-user isolation -> `ai:docs/filters/core/state_owner.md`

**Must not say:** that upstream ships a "lab-only" banner; any migration path between store backends; that SDKs are fully supported.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/conversation-state.adoc
  require:
    - '\{ai-experimental-image\}'
    - '^\[WARNING\]'
    - '(?i)disposable by design'
    - 'previous_response_id'
```

**Links:** developer/tools-and-agents, configurer/state-tools, admin/persistence exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write conversation-state`).

### Task 44: developer/coding-harnesses

**Files:** Create `content/modules/ROOT/pages/developer/coding-harnesses.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Coding harnesses. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** Running Codex, Claude Code, OpenCode, and pi through the gateway: which API shape each uses, the vLLM setup that upstream verified (and on which build: a pre-release build, not the tag), the GPU prerequisite, the OpenAI-backed differences as far as the sources state them, and a check the reader can run with their own harness. Codex paths need `{ai-experimental-image}` or a source build.

**Facts to verify:**
- Codex uses Responses, Claude Code uses Messages, OpenCode and pi use Chat Completions -> `ai:docs/developing/cli-vllm-through-praxis.md`
- Upstream verified Codex and Claude Code versions on vLLM, Qwen3-8B, NVIDIA A10G, build `55e32ba` -> `ai:docs/conformance/coding-harness-compatibility.md`
- vLLM flags: `--tool-call-parser hermes`, `--reasoning-parser qwen3`, thinking off, `--max-model-len 32768` -> `ai:docs/developing/cli-vllm-through-praxis.md`
- Codex needs its own listener (client tool compat needs `openai_stream_events` inside an iterative step) -> `ai:docs/developing/cli-vllm-through-praxis.md`
- OpenCode and pi versions named -> `ai:docs/developing/cli-vllm-through-praxis.md`
- Native Codex in a container needs an absolute SQLite `database_url` under `/var/lib/praxis` -> `ai:docs/developing/cli-vllm-through-praxis.md`

**Must not say:** that upstream verified the release tag itself, hosted OpenAI or Anthropic backends, or GPUs other than the A10G.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/coding-harnesses.adoc
  require:
    - 'A10G'
    - '55e32ba'
    - '\{ai-experimental-image\}'
    - '(?i)vllm'
```

**Links:** developer/choose-api-path, developer/first-request, developer/tools-and-agents exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write coding-harnesses`).

### Task 45: developer/troubleshoot

**Files:** Create `content/modules/ROOT/pages/developer/troubleshoot.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Troubleshoot a failing request. **Section:** Application developer guide. **Voice:** technical. **Persona:** developer.

**Outline:** A diagnostic sequence for a failing request: classify the status code, check the client's path and model name, separate gateway policy denial from upstream error, inspect streaming and tool failures, and find the matching log or metric. Ends with when to escalate to the configurer or administrator.

**Facts to verify:**
- An OpenAI error body means the gateway reached the provider -> `ai:docs/getting-started/quickstart.md`
- Policy denials carry `X-Policy-Violation` -> `praxis-ai-core:crates/filter/src/builtins/http/security/policy/mod.rs`
- `application/problem+json` instead of an OpenAI error means `ai_operation` is missing -> `ai:docs/developing/cli-vllm-through-praxis.md`
- `praxis_errors_total{type}` classifies failures -> `praxis-ai-core:docs/operating/observability.md`
- 508 means the loop hit `max_infer_iters`; 500 `unable to open database file` means an unwritable store path -> `ai:docs/filters/agents/openai_agentic_loop.md`, `ai:docs/developing/cli-vllm-through-praxis.md`
- Logs carry metadata, never prompt or provider error text -> `ai:AGENTS.md`

**Must not say:** the core binary name `praxis` for AI commands; that `--validate` proves credentials or backend compatibility.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/troubleshoot.adoc
  require:
    - 'X-Policy-Violation'
    - 'problem\+json'
    - 'xref:admin/diagnose\.adoc'
  forbid:
    - '(^|\s)praxis --(validate|dump|version)'
```

**Links:** admin/diagnose, developer pages, configurer/index exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write troubleshoot`).

### Task 46: developer/index

**Files:** Create `content/modules/ROOT/pages/developer/index.adoc`; modify `nav.adoc` (turn `* Application developer guide` into `* xref:developer/index.adoc[Application developer guide]`), `guide-rules.yaml`.
**Title:** Application developer guide. **Section:** Application developer guide (section overview, persona entry page). **Voice:** technical, opening in the overview-contract spirit. **Persona:** developer. **Follows `overview-contract.md`.**

**Outline:** Section overview: what the developer achieves, the API shapes the gateway exposes, the assumption that a deployment exists and is reachable (link the admin track), the reason the gateway sits between client and providers (the client keeps its API shape while the gateway owns backend selection and policy), the per-page journey, and the standard versus `{ai-experimental-image}` split (plus source-build-only features). One entry per section page.

**Product definitions (own sources):** as Task 24.

**Facts to verify:**
- The gateway keeps the client's API shape while it selects backends and applies policy -> `ai:README.md`
- It classifies Responses, Chat Completions, and Anthropic Messages and routes by API format, model, or MCP tool name -> `ai:README.md`
- Praxis AI is alpha -> `ai:README.md`
- Standard image profile; experimental adds the OpenAI groups and stores only -> `ai:docs/features.md`, `ai:docs/developing/release.md`
- Three credential boundaries -> `ai:docs/guides/README.md`

**Must not say:** that the experimental image provides token limits; that the releases form a tested set.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/developer/index.adoc
  require:
    - '\{ai-experimental-image\}'
    - '(?i)\balpha\b'
    - 'xref:developer/first-request\.adoc'
    - 'xref:developer/troubleshoot\.adoc'
    - 'xref:admin/index\.adoc'
```

**Links:** every developer page, admin/index, configurer/index exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(developer): write the section overview`).

### Task 47: reference/configuration

**Files:** Create `content/modules/ROOT/pages/reference/configuration.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Configuration quick reference. **Section:** Reference. **Voice:** reference. **Persona:** all.

**Outline:** A curated quick reference for the configuration blocks this guide uses: listeners, filter chains, filters, clusters, admin, private-upstream options, and the validate and dump commands (reload is file watching, not a command). One table row per block or key: name, what it does, default, where defined. Field-level detail links to the product reference.

**Facts to verify (line ranges in `research-reference.md`):**
- One YAML file via `-c` or `PRAXIS_CONFIG`; top-level blocks (AI core adds `shutdown_drain_delay_secs`) -> `praxis:docs/operating/configuration.md`, `praxis-ai-core:docs/operating/configuration.md`
- `praxis-ai` CLI has only `-c/--config`, `-t/--validate`, `-T/--dump`; validate binds no ports -> `ai:server/src/main.rs`
- Reload is file watching; an invalid file keeps the old config; mount a directory -> `praxis-ai-core:docs/operating/reload.md`
- Top-level `clusters:` feeds health checks only; traffic uses inline `load_balancer` clusters -> `praxis:docs/operating/configuration.md`
- `admin.address` (loopback unless `allow_public_admin`) and `admin.metrics_address` (`/healthy`, `/ready`, `/metrics`) -> `praxis-ai-core:docs/operating/configuration.md`
- `allow_private_endpoints` vs `allow_private_upstreams` -> `praxis:docs/developing/getting-started.md`
- `/ready` semantics differ between runtimes -> `praxis:docs/operating/configuration.md`, `ai:server/src/server.rs`

**Must not say:** that a reload command exists; that a single-file bind mount hot-reloads; that both runtimes share `/ready` semantics.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/reference/configuration.adoc
  require:
    - '--validate'
    - '--dump'
    - 'metrics_address'
  forbid:
    - '--reload\b'
```

**Links:** configurer/configuration-model, admin/config-lifecycle, admin/health-observability exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (nav: create the plain top-level item `* Reference`; commit `docs(reference): write configuration`).

### Task 48: reference/filters

**Files:** Create `content/modules/ROOT/pages/reference/filters.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Filters. **Section:** Reference. **Voice:** reference. **Persona:** all.

**Outline:** A table of the filters used in the guide, grouped by task, with a one-line purpose, which image includes it (standalone, AI standard, `{ai-experimental-image}`, source build with feature), and the page that shows it in context. Field-level detail links to the product reference. Complements the configurer's task-oriented catalog without repeating its prose.

**Facts to verify:**
- Core filter index with a Feature column -> `praxis:docs/filters/reference.md`, `praxis-ai-core:docs/filters/reference.md`
- AI filter index grouped by task -> `ai:docs/filters/reference.md`, `ai:docs/filters/README.md`
- Image inclusion follows registration gates -> `ai:filters/src/register.rs`, `praxis-ai-core:crates/filter/src/registry.rs`
- `mcp` and `a2a` are always compiled -> `ai:docs/architecture/agentic-protocols.md`
- Core `credential_injection` vs AI `credential_inject` -> `ai:docs/filters/README.md`
- `provider_route` is the provider-side mTLS hop and follows `peer_identity_trust` -> `ai:docs/filters/routing/provider_route.md`

**Must not say:** that token filters ship in any image; that `provider_route` is general backend selection; that the AI `policy` filter includes the rate limiter.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/reference/filters.adoc
  require:
    - '\{ai-experimental-image\}'
    - '(?i)source build'
    - 'xref:configurer/filter-catalog\.adoc'
```

**Links:** configurer/filter-catalog and every page that configures a listed filter exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(reference): write filters`).

### Task 49: reference/api-paths

**Files:** Create `content/modules/ROOT/pages/reference/api-paths.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** API paths. **Section:** Reference. **Voice:** reference. **Persona:** all.

**Outline:** A compatibility table for the client-facing API paths: OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A, by native forwarding or translation, with streaming, tools, and state support and the image profile that provides each. Derived from the conformance material at the pinned tags, not from general knowledge; MCP and A2A have no conformance rows and the table says so.

**Facts to verify:**
- The matrix covers five translation surfaces; some pairs have no rows -> `ai:docs/conformance/translation-matrix.md`
- Native surfaces -> `ai:docs/conformance/translation-matrix.md`
- Build column per client path -> `ai:docs/getting-started/choose-client-and-provider.md`
- Managed state claims only `previous_response_id`, `conversation`, `store`, lifecycle endpoints -> `ai:docs/conformance/openai-responses-state-conformance.md`
- MCP and A2A: classification, broker, task routing; no conformance rows -> `ai:docs/architecture/agentic-protocols.md`
- Harness evidence covers Codex CLI and Claude Code only, on build `55e32ba` -> `ai:docs/conformance/coding-harness-compatibility.md`
- Responses to Chat passes the in-scope OpenResponses templates -> `ai:docs/conformance/openresponses-translation.md`

**Must not say:** "native" without the guide's definition; MCP or A2A conformance; OpenCode or pi as verified; `http-passthrough.yaml` on the standard image.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/reference/api-paths.adoc
  require:
    - '\{ai-experimental-image\}'
    - '(?i)native'
    - 'xref:developer/choose-api-path\.adoc'
```

**Links:** developer/choose-api-path, developer/coding-harnesses, configurer/route-ai exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(reference): write api-paths`).

### Task 50: reference/build-features

**Files:** Create `content/modules/ROOT/pages/reference/build-features.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Build features and image profiles. **Section:** Reference. **Voice:** reference. **Persona:** all.

**Outline:** Build features and their defaults, focused on the features the guide relies on: the standalone image, the AI standard and `{ai-experimental-image}` profiles, the FIPS images, the policy engine, OpenTelemetry, and the source-build-only features that change the guide's advice. States that a runtime switch does not remove a compiled capability and that a configuration naming an absent filter fails at startup.

**Facts to verify:**
- Praxis defaults `pingora`, `config-reload`, `admin-api`, `policy-builtins`; the limiter triggers the experimental warning -> `praxis:docs/operating/build-features.md`, `praxis:Cargo.toml`
- AI `full` = `aws-sigv4-filter`, `policy-engine`; Responses and stores experimental -> `ai:docs/features.md`, `ai:server/Cargo.toml`
- Experimental image build argument `full,openai-all,store-all`; "no other experimental filters" -> `ai:.github/workflows/release.yaml`, `ai:docs/developing/release.md` (the Containerfile comment disagrees: Upstream candidate)
- FIPS: Praxis has no policy; AI is `aws-sigv4-filter` only -> `praxis:docs/operating/fips.md`, `ai:docs/operations/fips.md`
- A config naming an absent filter fails at startup with an unknown filter type -> `ai:docs/features.md`
- Runtime still gates behavior; Cargo unions features across the graph -> `praxis:docs/operating/build-features.md`
- AI `opentelemetry` adds routing spans only and installs no exporter -> `ai:docs/architecture/opentelemetry.md`

**Must not say:** that token limits, OpenTelemetry, `azure_ad`, or `gcp_adc` are in the experimental image.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/reference/build-features.adoc
  require:
    - 'full,openai-all,store-all'
    - '\{ai-experimental-image\}'
    - '\{praxis-ppe-version\}'
    - '\{ai-ppe-version\}'
    - '(?i)fips'
```

**Links:** reference/filters, configurer/controls, admin/upgrades exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(reference): write build-features`).

### Task 51: reference/glossary

**Files:** Create `content/modules/ROOT/pages/reference/glossary.adoc`; modify `nav.adoc`, `guide-rules.yaml`.
**Title:** Glossary. **Section:** Reference. **Voice:** reference. **Persona:** all.

**Outline:** Definitions for the terms the guide introduces: listener, filter chain, filter, cluster, route, upstream, provider route, policy decision, session taint, response store, overlay, control plane, data plane. Each definition uses words the audience already knows, cites its defining source, and links the concept page that explains it.

**Facts to verify:**
- Listener -> `praxis:docs/operating/configuration.md`
- Filter, filter chain, pipeline -> `praxis:docs/architecture/pipeline-concepts.md`
- Cluster, route, upstream -> `praxis:docs/filters/http/traffic_management/load_balancer.md`, `praxis:docs/filters/http/traffic_management/router.md`, `praxis:docs/architecture/life-of-a-request.md`
- Provider route (`provider_route`, distinguished from routing to a provider in general) -> `ai:docs/filters/routing/provider_route.md`
- Policy decision, session taint -> `policy:docs/content/auditing.md`, `policy:docs/content/apl/tainting.md`
- Response store -> `ai:docs/architecture/response-store.md`
- Overlay, control plane, data plane -> `grid:docs/architecture/overview.md`

**Must not say:** that AGN proxies requests, injects credentials, or terminates data-plane TLS.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/reference/glossary.adoc
  require:
    - '(?i)technical preview'
    - '(?i)session taint'
    - '(?i)overlay'
```

**Links:** all architecture pages exist.

- [ ] Steps 1 to 7 of `page-procedure.md` (commit `docs(reference): write glossary`).

### Task 52: index (start page)

**Files:** Modify `content/modules/ROOT/pages/index.adoc` (replace the scaffold placeholder); modify `guide-rules.yaml`.
**Title:** Praxis Guide (nav text stays "Start here"). **Section:** Overview. **Voice:** concepts. **Persona:** all. **Follows `overview-contract.md` and the spec's `## Start page` contract.**

**Outline:** The start page is the guide's introduction, not a scope statement, and reads like the opening of a book. In order (sections may merge, the order holds):
1. Open with the reader's situation in second person, not with version mechanics.
2. Why Praxis AI exists and what it is for, before any version, support status, or product inventory (slot Problem).
3. At least four concrete use cases, each pairing a reader situation with the capability that answers it: protocol translation, credential injection, in-process policy, and multi-cluster provider selection. For protocol translation use Anthropic Messages to Chat Completions (standard image) or say that Responses to Chat Completions needs `{ai-experimental-image}`.
4. The end state in one sentence after the use cases (slot Outcome).
5. One definition per component (Praxis, Praxis AI, the Praxis Policy Engine, AGN), each passing the four tests, then how they fit and why together (slots Fit and Why this combination) with the `praxis-stack` diagram.
6. An overview of the guide: the three reading paths near the top (First run as the default path, the AI gateway as the advanced path, multi-region as an optional extension), what the guide covers, and where the architecture and reference sections sit. One entry per persona.
7. Status and limits (pre-v1, alpha, technical preview, independent releases, release skew), after the value.
8. Close with a first-run pointer, then the baseline note.
No `file:line` citations or repository paths in the prose; every factual sentence is covered by an exact range in the `// Sources:` block. Image pins, file layouts, and directory names stay off this page.

**Why-card sources (replacing `existing-site`, line ranges in `research-overview-architecture.md`):** Problem: `ai:README.md`, `ai:docs/getting-started/choose-client-and-provider.md`, `praxis-ai-core:docs/filters/http/security/credential_injection.md` or `ai:docs/filters/providers/credential_inject.md`, `praxis-ai-core:docs/filters/http/security/policy.md`, `grid:README.md`. Outcome: `praxis:docs/quickstart.md`, `ai:docs/getting-started/quickstart.md`, `praxis-ai-core:docs/security/policy-enforcement.md`, `grid:README.md`. Components: Praxis `praxis:README.md`, `praxis:docs/README.md`, `praxis:docs/architecture/overview.md`; Praxis AI `ai:README.md`; Policy Engine `policy:README.md`; AGN `grid:README.md` ("listed as Praxis Grid" only with a `url:` source on the live Praxis website that shows the label; otherwise leave it out). Fit: `ai:README.md`, `ai:Cargo.lock`, `ai:Cargo.toml`, `praxis:Cargo.toml`, `grid:docs/architecture/overview.md`. Why this combination: `ai:README.md`, `praxis-ai-core:docs/filters/http/security/policy.md`, `policy:README.md`. Status and limits: `praxis:SECURITY.md`, `ai:README.md`, `ai:.github/SECURITY.md`, `ai:docs/getting-started/choose-client-and-provider.md` (no tested compatibility set), `grid:docs/technical-preview-scope.md`.

**Must not say:** "Praxis Grid" without a `url:` source; that the versions form a tested set.

**Rules:**
```yaml
- glob: content/modules/ROOT/pages/index.adoc
  require:
    - 'include::(ROOT:)?partial\$baseline-note\.adoc\[\]'
    - 'image::praxis-stack\.svg\["'
    - 'xref:overview/first-run\.adoc'
    - 'xref:developer/index\.adoc'
    - 'xref:configurer/index\.adoc'
    - 'xref:admin/index\.adoc'
    - 'xref:admin/multi-region\.adoc'
    - '(?i)technical preview'
    - '(?i)\balpha\b'
  forbid:
    - '^[^/].*\b(praxis|ai|policy|grid|praxis-ai-core):[\w./-]+\.(md|rs|toml|yaml|lock):?\d'
    - '^:guide-no-sources:'
  require_order:
    - '(?i)\byou\b'
    - 'xref:overview/first-run\.adoc'
    - 'include::(ROOT:)?partial\$baseline-note\.adoc\[\]'
```

**Links:** every page exists.

- [ ] Steps 1 to 7 of `page-procedure.md` (the page exists as a placeholder: replace its body, keep the nav item `** xref:index.adoc[Start here]`; commit `docs(overview): write the start page`).

### Task 53: Cross-link pass

**Files:** Modify the pages named in the ledger's `deferred link` lines; `content/modules/ROOT/nav.adoc` (check only).

**What:** Apply every deferred link that earlier tasks recorded (`Task <N>: deferred link <from> -> <to>: <where, link text>` lines in the ledger; the controller lists them in the brief it hands you). Add each as an `xref` at the named place. Add boundary cross-links the spec names where both pages now exist and neither links the other: applying and reloading configuration (`configurer/configuration-model` <-> `admin/config-lifecycle`), TLS (`admin/tls` <-> `configurer/credentials`), secrets (`configurer/credentials` <-> `developer/authenticate`), multi-region (`architecture/deployment-topologies` <-> `admin/multi-region`). Change no facts and add no source entries; a link sentence that states a fact needs its source like any other sentence.

**Rules:** none new.

- [ ] **Step 1:** Apply the deferred links and the boundary links.
- [ ] **Step 2:** Check that `nav.adoc` lists all 48 pages in the spec's order with the six section items; run `make check` and `uv run tools/guide/check.py --structure`; both pass.
- [ ] **Step 3:** Commit `docs(guide): apply deferred cross-links` and report the list of links added (from page, to page).
