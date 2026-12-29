# AURA V3 Architecture Blueprint

**Status:** Proposed architecture / implementation baseline  
**Migration strategy:** Hybrid V2-to-V3; preserve proven domain modules, replace unsafe or simulated infrastructure  
**Target product:** Full AI operating ecosystem across desktop, voice, mobile and web  
**Repository baseline:** `devadathdev/AURA-V2`, branch `main`, audited commit `b2fd34ff1637e20a13fccddf8a43da58e9420134`  
**Blueprint branch:** `aura-v3/architecture-blueprint`

> This document is an architecture and migration plan, not a claim that V3 has been implemented. Findings below come from static inspection of repository files. No application build, automated test suite, penetration test or runtime benchmark was executed during this audit.

---

## 1. Product direction

AURA V3 is a local-first, hybrid personal intelligence platform. It accepts text, voice and visual context; plans multi-step missions; delegates bounded work to specialist agents; stores durable project and mission state; and operates tools only through an independently enforced policy and approval boundary.

### Product pillars

1. **Intelligence:** model routing, context construction, planning, evidence evaluation and response synthesis.
2. **Autonomy:** durable missions, task dependency graphs, retries, checkpoints and recoverable workflows.
3. **Awareness:** opt-in screen, audio, device and workspace context with visible permissions.
4. **Cross-device experience:** desktop, mobile, voice and web clients over one versioned API.
5. **Trust:** least privilege, explicit approvals, sandboxing, auditability and emergency stop.

### Non-goals for the first V3 release

- Training a foundation model from scratch.
- Unrestricted self-modification or self-deployment.
- Always-on camera or microphone collection by default.
- Running every agent as an independent microservice.
- Replacing all V2 code in one migration.
- Treating an LLM's confidence or self-reported verification as proof of correctness.

---

## 2. Audit summary

### Existing assets worth preserving

| Existing area | Evidence inspected | V3 disposition |
|---|---|---|
| FORGE adapter | `agents/forge/forge-adapter.ts` | Preserve domain logic; route all operations through hardened tool contracts |
| SENTINEL adapter | `agents/sentinel/sentinel-adapter.ts` | Preserve independent security-review role; make findings schema-validated |
| Holographic Workshop | `core/workshop/*`, master test | Preserve as a specialist domain package |
| Mission and task concepts | `core/missions/mission-service.ts`, shared types | Preserve concepts; replace lifecycle and persistence implementation |
| Model abstraction | `core/models/model-router.ts` | Preserve provider abstraction; redesign routing and tool-call protocol |
| Skill runtime | `skill-runtime/*`, `skills/*` | Preserve manifest/runtime concepts; isolate imported skills and enforce per-skill grants |
| PostgreSQL schema | `database/schema.sql` | Reuse as migration input, not as a production-ready schema |
| Electron shell | `desktop/main-entry.js`, `desktop/preload.js` | Preserve shell; harden navigation, IPC and renderer trust |
| Flutter auth project | `aura-auth/*` | Treat as an isolated prototype; security review required before production use |
| Cyber Guardian | `cyber_guardian/*` | Preserve defensive domain capabilities; unify authorization and event persistence |

### Findings requiring remediation

#### P0 — Execution tools are largely simulated

In `tools/tool-broker.ts`, the inspected SandboxExecutor returns a fixed successful exit code, FileSystemExecutor returns placeholder results, GitExecutor returns a generic success object, and NetworkExecutor returns a fixed HTTP 200 response. Secret and deployment executors also return simulated success.

**Impact:** A caller can receive a success-shaped response without the requested operation having occurred. This makes mission status, audit records and user trust unreliable.

**Required action:** Mark simulated executors explicitly as mocks and prevent their registration in production. Implement real executors only inside a constrained runtime, with typed inputs, bounded outputs, cancellation and failure propagation. Never infer success from a non-throwing placeholder.

#### P0 — Governance identity mapping is incorrect

In `governance/governance-engine.ts`, `request.agentId` is cast directly to `AgentType`. The FORGE adapter sends an identifier such as `forge-adapter`, while policies expect the enum value `FORGE`. This can cause intended policies not to match and the default-deny path to reject legitimate work.

**Required action:** Carry separate, validated `agentId` and `agentType` fields in the request. Do not cast identifiers into enum values.

#### P0 — Approval lifecycle is not durable or observable

The current approval path creates an internal approval ID inside a Promise callback, stores a callback in process memory, and waits for a resolution. The ID is not returned as a durable approval record to the API/UI. A restart loses pending callbacks, and an external approver cannot reliably resolve the request using a persisted record.

**Required action:** Persist an approval request before pausing execution. Return its ID and immutable action digest to the caller. Resume only after a separately authenticated user decision matching that digest, with expiry, rejection, cancellation and replay protection.

#### P0 — Network allowlist matching is unsafe

The current network policy uses string `includes` checks against URLs. Missing URL values can pass the limit check, and substring matching can accept deceptive hostnames.

**Required action:** Parse URLs; allow only approved schemes; compare normalized `hostname` against exact hostnames or carefully defined subdomain rules; reject missing, malformed, credential-bearing and redirect-to-unapproved destinations. Re-check every redirect and resolved IP to reduce SSRF and DNS-rebinding exposure.

#### P0 — AES-GCM nonce reuse in mobile auth storage

In `aura-auth/lib/src/encryption/encryption_service.dart`, a single fixed IV is created with `IV.fromLength(16)` and reused for multiple AES-GCM encryptions under the same key.

**Impact:** Reusing a nonce with AES-GCM under one key breaks the security assumptions of the mode and can compromise confidentiality and authentication.

**Required action:** Do not ship this implementation. Use a fresh cryptographically random nonce for every encryption, store nonce + ciphertext + authentication tag in a versioned envelope, and implement a safe migration strategy. Add test vectors and tamper-detection tests. Have the mobile cryptography reviewed independently.

#### P1 — Mission and execution state are not consistently durable

`server.js` contains in-memory maps for missions, tasks, findings and approvals. `AuraCore` also initializes in-memory mission/task stores. A PostgreSQL schema exists, including mission, task, approval, execution, memory and audit tables, but the inspected runtime path does not demonstrate that these stores are wired as the authoritative source.

**Required action:** Introduce repository interfaces backed by PostgreSQL and make database persistence the source of truth. Keep in-memory caches disposable. Use transactions and idempotency keys for mission transitions, approval resolution and tool execution records.

#### P1 — Mission service has lifecycle gaps

The inspected `MissionService` uses broad `any` types for goals and event bus, does not show enforced transition rules, and emits approval events without itself persisting or resolving an approval record. Task updates only set result/error when truthy, which can prevent intentionally storing falsy values or clearing prior errors.

**Required action:** Define explicit state-transition tables, typed event contracts, atomic state updates, cancellation propagation and idempotent retry semantics.

#### P1 — Model capabilities are overstated

The inspected OpenRouter provider chooses a different model when `options.tools` is present but does not pass a tool schema to the request or parse structured tool calls. The provider returns text only. Capability metadata claims streaming/tool support that this implementation does not expose. The router also defaults to the first registered provider when no route exists.

**Required action:** Define provider capability contracts from actual adapter behavior. Implement structured tool-call round trips, streaming interfaces, timeout/cancellation, retry classification, token/cost budgets, provider health and deterministic fallback. Unknown task types should use an explicit safe default route, not registration order.

#### P1 — Desktop security boundary needs tightening

The Electron window uses `contextIsolation: true`, `nodeIntegration: false` and `sandbox: true`, which are good foundations. The preload currently exposes only basic platform metadata. The main process opens non-local URLs externally and checks the local URL with a string-prefix comparison.

**Required action:** Use exact URL-origin validation, a strict navigation allowlist, a restrictive Content Security Policy, explicit typed IPC methods, sender validation and no generic shell/command IPC. Keep secrets and privileged operations in the main process or backend, never the renderer.

#### P1 — Test command does not represent the whole project

The root `npm test` runs only `test/workshop-v1-v5.test.js`. Separate runtime, skill and integration tests exist under `tests/*`, but are not included in the default test command. The repository has a CodeQL workflow, but the inspected workflow is not a full build/test/release pipeline.

**Required action:** Add a deterministic test runner that discovers and executes supported suites, then add lint, typecheck, dependency audit, build and security checks in CI. Report skipped suites explicitly.

#### P2 — Imported skills and datasets inflate the repository

The recursive tree contains a large imported skill corpus alongside first-party runtime code and domain datasets.

**Required action:** Keep provenance and licensing metadata, isolate third-party skills, pin versions and hashes, and load skills through a registry with explicit trust levels. Do not blindly execute imported instructions or scripts.

---

## 3. Target architecture

Use a **modular monolith first**, not a distributed microservice mesh. AURA's current team and hardware constraints do not justify the operational complexity of many services. Split components into separate processes only when isolation, resource use or deployment requirements demand it.

### Logical architecture

```text
                 DESKTOP / MOBILE / WEB / VOICE
                              |
                       API GATEWAY
                  Auth • Sessions • Rate Limits
                              |
                     EXPERIENCE SERVICES
              Conversation • Notifications • Settings
                              |
                       COGNITIVE CORE
          Intent • Context • Planner • Evaluator • Router
                              |
                       MISSION RUNTIME
          Durable DAG • Scheduler • Checkpoints • Recovery
                              |
                        AGENT RUNTIME
       FORGE • SENTINEL • RESEARCH • AUTOMATION • WORKSHOP
                              |
                     GOVERNANCE GATEWAY
         Identity • Policy • Approval • Risk • Kill Switch
                              |
                         TOOL BROKER
         Typed Tools • Sandboxes • Adapters • Idempotency
                              |
          LOCAL EXECUTION / CONNECTED SERVICES / CLOUD
                              |
                     OBSERVABILITY LAYER
          Audit • Traces • Metrics • Health • Cost Records

       SHARED PLATFORM SERVICES:
       PostgreSQL • Memory • Object Storage • Event Outbox
       Secrets Vault • Model Providers • Device Registry
```

**Trust boundary:** Agents and model outputs are untrusted request producers. They never receive direct operating-system, database-admin, credential-store or deployment authority. The Governance Gateway independently authorizes every tool request.

### Suggested repository structure

This is the target structure, not a recommendation to move every file immediately.

```text
AURA-V3/
├── apps/
│   ├── desktop/                 # Electron shell + renderer
│   ├── mobile/                  # Flutter client
│   └── web/                     # Browser client
├── services/
│   └── api/                     # Modular monolith API composition
├── packages/
│   ├── contracts/               # Versioned schemas and API types
│   ├── cognitive-core/          # Intent, context, planning, evaluation
│   ├── mission-runtime/         # Durable workflow orchestration
│   ├── agent-runtime/           # Agent lifecycle and delegation
│   ├── model-router/            # Provider adapters and budgets
│   ├── memory-engine/           # Retrieval, retention, consolidation
│   ├── governance/              # Policy and approval enforcement
│   ├── tool-broker/             # Typed tool dispatch
│   ├── sandbox-runtime/         # Isolated execution
│   ├── perception/              # Screen, audio and device context
│   ├── voice/                   # STT, TTS, wake word, audio sessions
│   └── observability/           # Logs, metrics and traces
├── agents/
│   ├── forge/
│   ├── sentinel/
│   ├── research/
│   ├── automation/
│   ├── strategist/
│   ├── observer/
│   └── workshop/
├── infrastructure/
│   ├── docker/
│   ├── database/
│   ├── migrations/
│   ├── monitoring/
│   └── deployment/
├── skills/
│   ├── first-party/
│   └── third-party/
├── datasets/
├── docs/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── security/
    └── e2e/
```

---

## 4. Module contracts

| Module | Owns | Must not own |
|---|---|---|
| Cognitive Core | Intent, context selection, planning and synthesis | Tool permissions or direct execution |
| Mission Runtime | Durable mission/task state, dependencies, retries and checkpoints | Model-specific prompting |
| Agent Runtime | Agent registry, capability matching and task delegation | Privilege escalation |
| Model Router | Provider selection, budgets, health and response normalization | Approval decisions |
| Memory Engine | Memory lifecycle, retrieval, provenance and retention | Hidden or unreviewable user profiling |
| Governance Gateway | Policy evaluation, approvals, scopes and kill switch | Model reasoning |
| Tool Broker | Schema validation, dispatch, timeout and result normalization | Making policy exceptions |
| Sandbox Runtime | Isolated command/file execution and resource limits | Access to host secrets by default |
| Perception | Explicitly enabled screen/audio/device signals | Background capture without consent |
| Observability | Trace, metrics, audit and redaction | Storing raw secrets or unrestricted media |

### Required request contract

Every tool request should include:

- Request ID and idempotency key.
- Mission, task, project and authenticated user IDs.
- Agent instance ID **and** validated agent type as separate fields.
- Tool name and version.
- Declared capability and requested resource scope.
- Typed parameters validated against a registered schema.
- Workspace or target resource identifier.
- Risk classification and timeout/resource budget.
- Data classification and provenance for model-generated arguments.

The server derives identity and authorization context from authenticated records. It must not trust caller-supplied role, risk or user IDs without verification.

### Required tool execution lifecycle

```text
RECEIVED
   -> SCHEMA_VALIDATED
   -> IDENTITY_RESOLVED
   -> POLICY_EVALUATED
       -> DENIED
       -> PENDING_APPROVAL -> APPROVED / REJECTED / EXPIRED
       -> AUTHORIZED
   -> EXECUTING_IN_BOUNDARY
   -> SUCCEEDED / FAILED / TIMED_OUT / CANCELLED
   -> AUDITED
```

A request in `PENDING_APPROVAL` must never reach an executor. Approval binds to an immutable digest of the exact tool, parameters, target and scope. Any change requires a new approval.

---

## 5. Persistence and memory

### Database

PostgreSQL should be the authoritative store for:

- Users, devices, sessions and projects.
- Missions, goals, tasks and task dependencies.
- Agent runs and model usage.
- Tool requests and executions.
- Approval requests and decisions.
- Security findings and verification records.
- Memory records and provenance.
- Audit events and checkpoint metadata.

Use schema migrations rather than editing the live schema manually. Add foreign-key constraints, unique idempotency keys, status indexes, transaction boundaries and explicit retention policies.

### Memory model

Implement four separately governed memory classes:

1. **Working memory:** short-lived conversation and active-task context.
2. **Episodic memory:** what happened during a mission, including outcomes and timestamps.
3. **Semantic memory:** validated facts and relationships with source/provenance.
4. **Project memory:** durable project decisions, constraints, architecture and status.

Memory writes should include source, confidence, sensitivity classification, created/updated time, retention policy and user visibility. Provide inspect, correct, export and delete workflows. Embeddings are an index, not the canonical source of truth. Use pgvector only after retrieval quality and data lifecycle are tested.

---

## 6. Intelligence and model routing

### Routing policy

Route based on task type, model capability, context length, latency, privacy, current availability, cost ceiling and local resource pressure.

Suggested classes:

- Local lightweight: classification, simple extraction and private low-complexity tasks.
- Local coding/reasoning: bounded development tasks when hardware and context permit.
- Cloud reasoning: complex planning, synthesis and difficult coding tasks.
- Vision/audio models: only for explicit multimodal requests or enabled perception sessions.

For the RTX 4050 6 GB and 24 GB RAM environment, treat local inference as a constrained resource. Do not assume a large model can run comfortably in full precision. Benchmark quantized models and leave headroom for the desktop and other workloads.

### Reliability requirements

- Real streaming interface where supported.
- Structured tool-call parsing and validation.
- Provider timeout and cancellation.
- Bounded retries with backoff for transient errors only.
- No silent fallback to a model with materially different privacy or capability.
- Per-mission token, latency and cost budgets.
- Record provider/model/version, route reason, usage and error metadata.
- Keep secrets out of prompts and logs.
- Treat retrieved documents, webpages and skill content as untrusted data.

---

## 7. Security architecture

### Identity and session security

- Use a standard, reviewed authentication flow; do not make face recognition the only recovery path.
- Store refresh/session tokens in OS-backed secure storage.
- Require device registration and revocation.
- Enforce session expiry, re-authentication for sensitive actions and rate limits.
- Keep biometric processing local unless the user explicitly opts into another design.
- Minimize biometric data retention; document deletion and backup behavior.

### Execution security

- Default deny.
- Separate read, write, execute, network, secret and deployment capabilities.
- Resolve filesystem paths and verify canonical paths remain within the granted workspace; defend against symlinks and time-of-check/time-of-use races.
- Run commands in a dedicated sandbox/container with CPU, memory, process, filesystem and network limits.
- Never mount the user's home directory or host credential directories by default.
- Use exact hostname allowlists, redirect checks and outbound network policy.
- Use short-lived scoped credentials; redact secrets from tool output and audit logs.
- Require explicit approval for external side effects, destructive actions, pushes, releases, production changes and credential operations.
- Add a global emergency stop that blocks new actions and cancels cancellable work.

### Audit security

The existing schema has hash-chain concepts, but the trigger's previous-hash selection by timestamp alone can race under concurrent inserts and does not itself guarantee tamper resistance against a privileged database administrator.

Use a serialized append mechanism or partitioned chains with deterministic ordering, append-only database permissions, signed periodic checkpoints and off-host backup. Never log raw credentials, private keys, biometric templates or unrestricted screen/audio content.

---

## 8. Desktop, mobile, voice and awareness

### Desktop

Keep Electron for the Windows-first desktop client. Retain context isolation and renderer sandboxing. Add:

- Strict Content Security Policy.
- Exact origin checks, not URL-prefix checks.
- Narrow typed IPC methods with sender validation.
- Main-process permission prompts for screen/audio capture.
- Visible capture indicators and immediate stop controls.
- No generic execute-command bridge exposed to the renderer.

### Mobile

Use Flutter for the cross-device client. Integrate mission, notification, approval and memory views first. Keep local secrets in platform secure storage and use versioned authenticated encryption with unique nonces. The current `aura-auth` code is not production-ready until its cryptography is corrected and independently reviewed.

### Voice

Implement a session-based pipeline:

`wake word (local) -> capture consent/state -> STT -> intent/context -> response -> TTS`

Provide push-to-talk as the baseline. Wake-word activation must have a visible state, configurable disable control and local processing where feasible. Do not continuously upload ambient audio.

### Environmental awareness

Start with explicit, user-triggered screen snapshots and application metadata. Add continuous observation only as an opt-in feature with a visible indicator, per-app exclusions, local redaction and retention controls. The Observer agent summarizes context; it does not independently authorize actions.

---

## 9. Migration plan

### Phase 0 — Baseline and safety freeze

- Pin the audited V2 commit and create a clean migration branch.
- Add a baseline build/test inventory.
- Mark placeholder executors as mock-only.
- Disable production use of unsafe or simulated execution paths.
- Add regression tests for the P0 findings.

**Exit gate:** No simulated executor can report production success; governance identity and approval tests pass.

### Phase 1 — Contracts and governance

- Define versioned tool, agent, approval and event schemas.
- Fix agent identity/type separation.
- Replace callback-only approvals with persisted approval records.
- Implement exact URL allowlists and filesystem path boundaries.
- Add policy decision explanations and audit records.

**Exit gate:** Denied and pending-approval requests cannot invoke executors; approved requests are bound to an immutable action digest.

### Phase 2 — Persistence and mission runtime

- Wire PostgreSQL repositories to the existing schema through migrations.
- Persist missions, tasks, approvals, tool runs and audit events.
- Add explicit state-transition validation.
- Add idempotency, retry policy, cancellation and checkpoint recovery.
- Introduce an outbox for reliable event publication.

**Exit gate:** Restarting the API does not lose mission state or pending approvals; duplicate requests do not duplicate side effects.

### Phase 3 — Model and agent runtime

- Replace registration-order fallback with explicit task routes.
- Implement actual provider capability negotiation and structured tool calls.
- Add model budgets, telemetry and redaction.
- Preserve FORGE, SENTINEL and Workshop behind stable contracts.
- Add Strategist and Observer only after agent isolation and task contracts are stable.

**Exit gate:** Agent tasks are traceable, bounded and cannot bypass the Governance Gateway.

### Phase 4 — Memory and perception

- Implement working, episodic, semantic and project memory.
- Add provenance, retention and user correction/deletion controls.
- Add opt-in screen context and push-to-talk voice.
- Benchmark local inference on the target laptop.

**Exit gate:** Memory retrieval is explainable and deletable; perception cannot run without an active user-visible permission state.

### Phase 5 — Cross-device experience

- Upgrade Electron desktop.
- Integrate Flutter mobile mission and approval workflows.
- Add device registration, notifications and secure session revocation.
- Add web client only where it provides meaningful value.

**Exit gate:** All clients use the same versioned contracts and enforce equivalent approval semantics.

### Phase 6 — Release hardening

- Full unit, integration, contract, security and end-to-end suites.
- Dependency and secret scanning.
- Backup/restore and disaster-recovery tests.
- Performance, resource and privacy testing.
- Signed release artifacts and rollback procedure.

**Exit gate:** No open P0 security or correctness issue; P1 issues have an accepted mitigation and owner.

---

## 10. Testing and CI requirements

Root scripts should distinguish at least:

- `test:unit`
- `test:integration`
- `test:contract`
- `test:security`
- `test:e2e`
- `lint`
- `typecheck`
- `build`

CI should run the relevant suites on pull requests and main-branch pushes. Do not make a test pass merely because a mock returned success. Use explicit mock mode in tests and separate integration tests against real sandbox infrastructure.

### Mandatory security regression cases

1. A FORGE agent ID cannot impersonate a different agent type.
2. A pending approval never invokes the executor.
3. Approval cannot be replayed or reused after parameters change.
4. Expired or rejected approvals remain blocked.
5. URL allowlist rejects deceptive suffix/prefix hosts, missing URLs and unapproved redirects.
6. Filesystem traversal and symlink escapes are blocked.
7. Sandbox timeouts and resource ceilings are enforced.
8. Secrets are absent from prompts, logs and child-process environments unless specifically scoped.
9. AES-GCM encryption uses unique nonces and rejects modified ciphertext.
10. Mission state and pending approvals survive process restart.
11. Duplicate idempotency keys do not duplicate external side effects.
12. Kill switch blocks all new autonomous tool execution.

---

## 11. Recommended implementation order

Do not start with holographic UI, wake-word polish or more agents. Those features amplify the underlying system and will make defects harder to isolate.

The correct order is:

1. Governance correctness and real-vs-mock execution separation.
2. Typed contracts and test coverage.
3. Durable approvals and mission persistence.
4. Sandboxed executors and audit trail.
5. Model routing and structured tool calls.
6. Memory and recovery.
7. Desktop/mobile/voice integration.
8. Environmental awareness and new agents.

### First implementation milestone

**AURA V3 Foundation 0.1** should deliver:

- Typed tool request/response contracts.
- Correct agent identity mapping.
- Durable approval workflow.
- Default-deny policy enforcement.
- Production-disabled mock executors.
- Regression tests for every P0 finding.
- No change to FORGE, SENTINEL or Workshop domain behavior unless required by the new contracts.

This milestone creates the safe execution foundation on which the rest of V3 depends.

---

## 12. Audit limitations and open questions

- The audit was static; the repository was not cloned or executed.
- The root test suite was inspected but not run.
- The full contents of every imported skill, dataset and external subsystem were not reviewed.
- Mobile biometric model quality, liveness effectiveness and device-specific secure-storage behavior were not validated.
- No threat model workshop or independent penetration test has been completed.
- The exact production deployment topology and remote-access model remain to be decided.

These limitations must be closed before production deployment.