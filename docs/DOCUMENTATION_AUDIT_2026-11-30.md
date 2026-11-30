# NexusAgent Documentation Audit — 2026-11-30

Scope: documentation-only audit performed through a connector-based repository scan on 2026-11-30. No test suite, lint, type check, or client build was executed by this audit. Observations come from the repository's own documentation, commit history, and CI records referenced by documentation, as observed on this date.

## Purpose

NexusAgent is a local-first, general-purpose multi-agent platform for software development, research, analysis, and automation, designed for both personal local use and authenticated multi-user deployment. Version 0.3.0-alpha.5 (unreleased prerelease; SemVer 2.0.0 with VERSION file canonical). MIT licensed. Python core (src/nexus_agent/), Rust native clients (nexus-rs/ CLI-TUI, nexus-desktop/ egui control center), web app (nexus gui), team CLI (nexus-team).

## Capability surface recorded by README

- Two execution modes: single-agent (nexus chat) and multi-agent team mode; team architect creates professional roles (architect, implementation/test engineers, security specialist, repository analyst, primary-source researcher, evidence verifier, contradiction/skeptic reviewer, formal-methods specialist, auditor, synthesizer); workers are real AgentLoop instances over a persistent team blackboard with dependency-aware execution and lifecycle controls (pause/resume/stop persisted for cross-client control).
- Agent profiles: Markdown + YAML frontmatter, scope precedence builtin/global/user/project/workspace; natural-language generation with --max-agents and --preview; validation via nexus agent validate; teams can pin saved agents while generating additional specialists.
- Tool surface: file/code tools (read/write/move, reversible delete and restore, batch editing, symbol rename, import/call graph, LSP, repository RAG, TODO persistence), execution (shell, Git, smart commits, PR generation, CI analysis, permission-gated mutation), internet/research (web search, fetching, browser automation, source snapshots, claim recording, deterministic quotation verification, contradiction coordination, formal-analysis tools), memory layers (working/session, persistent long-term; user/project/workspace/agent/team/session scopes; direct agent-to-agent messages, broadcasts, dependency-aware handoffs), and first-class MCP server loading.
- Research engine: modes user_only/hybrid/autonomous; 21-step depth ladder (glance through universal/maximal) controlling budgets; evidence-first persistence (source metadata/snapshots, exact source text, claims, quotations, deterministic quotation verification, contradictions/counterevidence, quality gates); output modes chat/file/both with markdown/text/json.
- Providers: local GGUF/ONNX plus OpenAI, Anthropic, Google, xAI, Mistral, Groq, Together AI, Fireworks, DeepInfra, Cerebras, SambaNova, Perplexity, Moonshot/Kimi, OpenRouter, NVIDIA NIM, Hugging Face inference, custom OpenAI-compatible endpoints; per-agent provider/model/fallback routing; nexus auth login/list/logout with optional OS-keychain credential store; model catalogs intentionally not hardcoded.
- Storage model: global/user/project/workspace/agent/team/session boundaries; workspace runtime under .nexus-agent/ (agent definitions, memory, teams, research evidence, artifacts, RAG indexes, todos, reversible trash); provider credentials outside workspace runtime.
- Security posture: permission-gated tools, workspace boundary checks, reversible trash default; until Gate 2 passes, the GUI/API refuses non-loopback bind addresses; browser-originated API requests restricted to the exact local origin; these are exposure/CSRF mitigations, not authenticated multi-user authorization.

## Governance and versioning (from README and docs)

- Authoritative product direction dated 2026-10-13: general-purpose multi-agent platform; both local and authenticated multi-user operation in scope from the initial architecture; clients must not duplicate orchestration/authorization/provider routing/durable state; policy enforcement mandatory and not overridable by agent-generated instructions; Python recommended as the core language, TypeScript for web frontend, Rust for native/system-sensitive components; language-neutral versioned API/event schemas between components.
- Gate 2 multi-user identity and isolation foundation implemented 2026-10-13 (AuthStore with tenant user management), per commit history.
- Branch governance: main is the canonical integration branch; expected protection policy documented in .github/BRANCH_PROTECTION.md (PR review, Code Owner review, required status checks, conversation resolution, no force-pushes, administrator enforcement). The README itself notes the repository currently reports master as default branch while main also exists, and asks for deliberate reconciliation before treating branch-governance documentation as enforced policy. This audit commits to the default branch (master) accordingly.
- CI/validation: multi-Python-version testing across Ubuntu/Windows/macOS, Ruff, strict MyPy gated to typed runtime/evidence boundary modules (full legacy codebase not strict-MyPy clean), Rust checks for both native clients, version-contract validation, CodeQL, dependency audits, Dependabot; release tags validated against main history; artifacts provenance-attested in GitHub Actions.

## Observed activity (commit history)

- 2026-10-19 feat: update documentation and improve greeting display in CLI
- 2026-10-13 feat: add planner and tester agent profiles, core dependency group; implement Gate 2 multi-user identity and isolation foundation (AuthStore with tenant user management); docs: reconcile branch governance with live workflow state (#382)
- Latest push observed 2026-11-24.

## Documentation inventory (code search, path:docs, 20 matches)

- docs/ARCHITECTURE.md, docs/HYBRID_ARCHITECTURE.md, docs/MULTI_AGENT_PLATFORM.md, docs/ORCHESTRATION.md, docs/API.md, docs/AGENTS.md, docs/PROVIDERS.md, docs/STORAGE_AND_GOVERNANCE.md, docs/VERSIONING.md, docs/SECURITY.md, docs/ROADMAP.md, docs/CONTEXT.md, docs/CONTRIBUTING.md, docs/CODEBASE_AUDIT.md, docs/exhaustive_audit.md, docs/implementation_plan.md, docs/examples/ (local_models, cli_reference, getting_started, cloud_providers).

## Observations and recommended documentation actions

1. The default-branch (master) versus main discrepancy flagged in the README is still live; reconciling it is the single highest-value governance doc action, because .github/BRANCH_PROTECTION.md's policy cannot bind contributors until the canonical branch question is settled.
2. docs/CODEBASE_AUDIT.md, docs/exhaustive_audit.md, and docs/implementation_plan.md predate the 2026-10-13 Gate 2 work; refresh or date-stamp them so they are not mistaken for current state.
3. The full legacy codebase is not strict-MyPy clean by design (CI gates typed boundary modules); keep that boundary list in sync as more modules are typed, so CI gates and documentation stay aligned.
4. VERSION remains 0.3.0-alpha.5 across manifests per the version contract; run scripts/check_version.py before any release tagging and keep docs/VERSIONING.md's 1.0.0 stability-commitment list current.
5. The README's security section correctly limits exposure to loopback until Gate 2; keep docs/API.md and docs/STORAGE_AND_GOVERNANCE.md synchronized whenever the principal/tenant contract moves.
