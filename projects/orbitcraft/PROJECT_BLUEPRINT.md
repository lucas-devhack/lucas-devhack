# OrbitCraft — Project blueprint / especificação fundadora

**Status:** design and discovery only; no working application claimed.  
**Date:** 2026-12-01 · **Owner:** lucas-devhack · **Target repository:** lucas-devhack/orbitcraft (not yet created).  
**Tagline:** Your apps. Your agents. One workspace.

## 1. Product vision

OrbitCraft is a single, modular, open-source-oriented agentic workspace: real web applications on the main surface, a shared conversational agent on the side, and structured interactive responses. It is an independent personal portfolio project, not a prerequisite for DevHack infrastructure. DevHack Engine may become an optional agent provider later. The first working release (primeira versão funcional) proves Gmail end-to-end; the design must accommodate more modules and accounts from day one.

**Confirmed product direction:** one installation and shell; original Gmail UI, not a cloned mail client; Antigravity as initial agent; official Gmail MCP; A2UI in chat; Google-style account switcher; multiple simultaneous signed-in accounts; modules listed below. **Proposed implementation choices:** React/TypeScript, desktop-first Linux, local-first operation, modular monorepo, optional browser extension/native host for initial proof, later Windows/macOS, English UI and documentation with pt-BR localization. Apache-2.0 is a proposed license pending name/license review and repository setup. No vendor affiliation implied.

## 2. Modules and shared core

| Module | Original service surface | Agent tools | Scope |
|---|---|---|---|
| OrbitCraft Mail | Gmail | official Gmail MCP | first release |
| OrbitCraft Drive | Google Drive | official Drive MCP | next |
| OrbitCraft Calendar | Google Calendar | official Calendar MCP | next |
| OrbitCraft Office | Docs, Sheets, Slides | separate official MCP toolsets | later |
| OrbitCraft Dev | GitHub | GitHub MCP, subject to validation | later |
| OrbitCraft Studio | native OrbitCraft UI | agent profiles, MCP, A2UI catalog, accounts, permissions, health | basic first release |

All modules share shell, navigation, account broker, agent adapter, conversation engine, policy checks, audit, theme, localization and accessibility. Modules declare their capabilities, supported identity providers, allowed origins, MCP connections, A2UI catalog, prompt/context hints, settings, version and compatibility; a module is not a separate executable. Disable/remove stops access and revokes or removes associated grants on explicit request. Initially ship trusted built-in modules; external installable modules only after signature, compatibility and permission model exists.

## 3. UX specification

Desktop layout: narrow collapsible left rail (Mail, Drive, Calendar, Office, Dev, Studio); central surface with original service UI; right resizable/collapsible Orbit Agent panel; top bar with workspace/account selector, agent selector, status (ACP/MCP/A2UI), search and settings; bottom optional connection status. Dark theme with graphite/navy, restrained violet/blue accents, orbital logo; support light mode, keyboard navigation, screen-reader labels, reduced motion, high contrast, zoom and persisted layout. Keep native Gmail appearance/theme independent. The prior mockup is a visual reference for shell and agent, NOT a mandate to rebuild Gmail's inbox. Use fictional sample emails only in public screenshots. No Google brand impersonation.

Chat: streaming text, stop/retry, new conversation, history, visible agent and model where supported, tool-call progress, errors, source links to actual messages, context chips, attachment handling only with explicit selection, A2UI cards/forms/checklists/tables/tabs, approval controls, and plain-text fallback. Never represent fabricated emails or success as actual results. Buttons opening a message should resolve validated Gmail deep links for the verified account; unsupported link forms fall back to safe navigation/search. Preserve original service surface while agent runs. Show data freshness; MCP mutations should be reflected after refresh/navigation, not assumed instantaneous.

### Account selector (required from first release)
Google-inspired popover from avatar: active account, masked/displayable identity as appropriate, other authorized accounts, switch, add, disconnect individually, manage account and permissions. No app restart. Multiple account sessions may coexist; default module follows active Workspace identity, optional per-module pinning with prominent indication. Separate service account identity from agent login and GitHub identity. Switching Google account does not automatically switch the Antigravity account. Distinguish locally signed-in profiles from multiple humans: initial scope is one local operator with many service identities; true multi-user collaboration/tenancy is not yet approved. Display disconnected/reauthorization state independently for browser and MCP.

Chat scopes:
- Context: selected module + verified account only (default).
- Global: authorized modules for current account.
- Multi-account: explicitly selected account set; results grouped by account; write approval displays exact target accounts. Never silently widen scope.
A running request captures immutable account/module context; account switching never retargets in-flight work. Separate history by workspace and account scope; when crossing contexts create a new scoped session or require explicit rebind with context review. Show badges on every cross-account result. Prevent data transfer across accounts unless explicit intent and grant.

## 4. Architecture and trust boundaries

```mermaid
flowchart LR
  Shell[OrbitCraft Shell] --> Web[Original service tab / browser profile]
  Shell --> Chat[Orbit Agent + A2UI renderer]
  Chat --> Core[Local Core / session and policy broker]
  Core --> ACP[ACP adapter: Antigravity CLI]
  ACP --> Tools[MCP tools with account-bound credentials]
  Tools --> Google[Official Workspace MCP]
  Core --> Vault[OS credential store]
  Core --> Audit[Local redacted audit]
  Core --> Bridge[A2UI validation / event adapter]
  Bridge --> Chat
```

ACP connects the client to the agent; MCP gives the agent tools; A2UI describes UI and user events. These are not interchangeable. Antigravity CLI documents `agy acp` over stdio and remote/local MCP support. Do not assume ACP streams A2UI natively or that it can inject isolated MCP credentials for each session. Establish the actual ACP session capability negotiation and permission flow first; no invented ACP methods. Prefer documented native account-bound MCP configuration where isolation and approvals can be demonstrated; otherwise an explicitly scoped local MCP broker/proxy with allowlisted tools and OAuth managed outside the model. Only one component owns each OAuth token lifecycle. Avoid duplicate connections that bypass policy. MCP proxy must preserve required upstream approval/elicitation; do not auto-approve. Verify whether host supports form elicitation; use documented alternate endpoint only where supported, not to circumvent consent.

### Browser/UI proof (critical)
Compare (A) Chromium extension + native messaging/local service, showing original Gmail in existing authenticated browser; (B) desktop shell with genuine browser surface and compliant sign-in in system browser, isolated persistent profiles, without cookie extraction or token transfer; (C) external browser + companion chat fallback. Do not use a cross-origin iframe to embed Gmail or force OAuth through embedded WebViews; never disable web security, certificate validation, CSP or sandbox. Google OAuth prohibits developer-controlled embedded user agents for authorization. Desktop packaging and choice of Electron/Tauri/other are contingent on login and identity proof; a Chrome extension is a valid early spike, not a change of the intended unified product. Native desktop must be proven, not promised.

### Identity binding
Model entities: Workspace, ServiceAccount (issuer + stable subject ID where available), AgentProfile, BrowserProfile, ModuleInstance, Connection (provider + account + scopes + vault reference), Conversation (scope + account set + agent), ToolInvocation, Approval, AuditEvent, UI surface. Email display labels are not primary keys. Browser state and MCP OAuth are distinct; verify both identities through supported provider mechanisms, never infer from /u/0 or avatar. Fail closed on mismatch, expiry or ambiguity; chat may remain available without tools. No silent fallback to another account. Store tokens in OS keyring (e.g., Secret Service on Linux), not SQLite, logs or renderer. SQLite may hold nonsecret metadata and opt-in conversation history; encryption/retention policy required. OAuth: agentic client configuration per Google docs, external browser consent, documented redirect and PKCE/state where applicable, minimum scopes, explicit revocation, refresh and reauth. No personal accounts, credentials, local addresses or tokens committed.

### A2UI bridge
Pin supported protocol/schema and renderer versions after compatibility spike. Validate agent output against schema and allowlisted component catalog; use typed data bindings and stable surface/action IDs. Event envelope includes conversation ID, surface/action ID, scope snapshot, selected IDs and nonce. Resolve actual tool arguments server-side against authenticated context and policy. Reject malformed, unknown, replayed or cross-account events. No raw generated HTML, arbitrary JS, unrestricted URLs, executable templates or secrets in components. Prefer deterministic UI built from validated tool results for critical actions. Natural language fallback if agent cannot emit a compatible surface. A2UI events are requests, not authority to mutate; native confirmation and upstream approval remain enforced. Distinguish A2UI from MCP Apps, optional later exploration.

### Security and operational controls
Treat web page content, email bodies, attachments, tool responses and generated UI as untrusted data; indirect prompt injection cannot alter policy. Least privilege, read-only default, tool allowlists, exact account and destination validation, explicit approval for sends/forwards, trash/delete, bulk label/archive, share, file writes, event writes and cross-account transfers. Show preview, recipients, exact affected objects and count; approvals single-use, time-limited, bound to operation/arguments. No arbitrary shell/terminal/filesystem access for mail agent; sandbox agent process and isolate configuration; disable unrelated tools unless explicitly granted. No unattended mutations in first release. Handle cancellation, rate limits, retries only for safe/idempotent operations; use deduplication and reconcile ambiguous write outcomes. No token or message body in telemetry by default. Local data export/delete, disconnect and revocation flows; audit metadata includes account ID (redacted), operation, decision, status and time. Document Google user-data policies, restricted scopes, consent verification and third-party distribution requirements before public release. No promise of free/unlimited agent use; quotas and terms apply.

## 5. Proposed repository layout

```text
apps/desktop/
apps/browser-extension/       # proof / optional companion
packages/core/
packages/agent-acp/
packages/mcp-client/
packages/a2ui-renderer/
packages/auth/
packages/policy/
packages/module-sdk/
packages/ui/
modules/mail/
modules/drive/
modules/calendar/
modules/office/
modules/dev/
modules/studio/
docs/adr/
docs/design/
tests/contracts/
tests/e2e/
examples/
```

TypeScript contracts and adapters over vendor-specific SDKs. Core must work without DevHack infrastructure; optional remote execution on self-hosted server through authenticated transport, never expose an agent CLI unauthenticated to internet. Start local on Linux; portable agent adapter supports future Codex/Hermes/ECOS only after proof. CI: lint, format, typecheck, unit/contract tests, mocked E2E, secret scanning, dependency and license review, build artifact smoke tests. Real provider tests manual/opt-in with dedicated test accounts. Use fixtures with synthetic identities and mail, no credentials in CI. README should describe what is working versus planned, architecture, install requirements, demo, security and contribution process.

## 6. First working release and acceptance

**Discovery gates (before choosing final desktop stack):**
1. Verify installed Antigravity version, ACP stdio initialization, session creation, streaming, cancellation, resume and permission prompts; check quotas/terms.
2. Configure official Gmail MCP with approved OAuth agentic client; list tools and verify actual identity in dedicated test account; read/search only; test upstream approval.
3. Demonstrate original Gmail page alongside chat with external-browser-compliant sign-in; compare browser extension vs desktop shell, prove account identity binding.
4. Two distinct test accounts: concurrent sign-in, isolation, switch, identity mismatch negative test and no cross-account leakage.
5. A2UI schema negotiation/adapter proof: agent returns validated card, checkbox and button; event reaches correct session; invalid/replayed event rejected.
6. Controlled draft creation, optional send to a dedicated test recipient only after explicit approval. Verify displayed Gmail state, failure handling and no duplicate send.

**Release 0.1 acceptance:** one app shell with Mail and basic Studio; original Gmail visible; add/switch at least two accounts without restart; persistent legitimate sessions, explicit logout; verified matching browser/MCP identity; Antigravity ACP chat streaming; Gmail MCP read/search; A2UI interactive results and source navigation; account-bound draft approval; read-only Context default; Global and Multi-account scopes present only when supported/tested (otherwise clearly disabled); basic local audit, error/reconnect and cancellation; mocked automated regression tests; no leaked secrets or real mail in repository. All acceptance tests require evidence before marking complete.

**Roadmap:** 0.1 Mail + Core + Studio basic; 0.2 SDK and Drive/Calendar; 0.3 Office/Dev and agent adapter expansion; 0.4 opt-in automation and cross-module workflows; 1.0 reviewed extension ecosystem, packaging, governance. No schedule or completed implementation implied. Future A2A is optional agent-to-agent interoperability, not required for first release.

## 7. Research and references (reviewed/collected 2026-12-01)

Primary documentation:
- Antigravity ACP: https://antigravity.google/docs/cli/acp
- CLI MCP: https://antigravity.google/docs/cli/mcp/
- Gmail MCP: https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server
- Workspace MCP setup and tools: https://developers.google.com/workspace/guides/configure-mcp-servers ; https://developers.google.com/workspace/guides/mcp-server-tools
- Gmail MCP base endpoint documented as https://gmailmcp.googleapis.com/mcp/v1 ; confirm current setup, scope and approval requirements against official docs.
- OAuth policy: https://developers.google.com/identity/protocols/oauth2/policies ; https://developers.google.com/identity/protocols/oauth2/native-app
- A2UI: https://a2ui.org/ ; https://github.com/a2ui-project/a2ui ; https://a2ui.org/reference/messages/ ; https://a2ui.org/concepts/actions-and-functions/
- ACP: https://agentclientprotocol.com/
- MCP: https://modelcontextprotocol.io/

Prior research leads to independently audit before reuse: Ferdium (https://github.com/ferdium/ferdium-app) for module recipes; BrowserOS (https://github.com/browseros-ai/BrowserOS) for browser and agent UX; Browsentic (https://github.com/imshaikot/browsentic) for agent integration; Lumo (https://github.com/mscststs/lumo) and AgentBoard (https://github.com/igrigorik/AgentBoard) for browser sidebar; Skilljack (https://github.com/olaservo/skilljack-client) for protocol integration; Octoweb (https://github.com/Muvon/octoweb) and AgentRQ (https://github.com/agentrq/agentrq) for generative UI and modules. These are research candidates, not verified compatibility or licensed code selections. Check activity, exact commit, license, dependencies and security before incorporating anything. No uniqueness or trademark clearance claimed.

## 8. Open decisions / ADR queue

ADR-001 browser surface and authentication; ADR-002 account identity and credential isolation; ADR-003 ACP runtime and MCP routing; ADR-004 A2UI renderer and action trust model; ADR-005 storage/retention; ADR-006 packaging and optional remote runtime; ADR-007 module API and versioning; ADR-008 licensing, branding and distribution. Status: proposed. Record alternatives, evidence, decision, consequences and rollback. Name/brand availability, costs, exact provider support and multi-account capability remain unverified in runtime.

## 9. Handoff for implementation agent

Read this document before touching code. Create dedicated repository and migrate this blueprint; do not modify unrelated projects. Start with ORBIT-001 discovery and produce evidence/ADR, no production credentials or writes. Do not build a fake Gmail client or claim browser sign-in works without testing. Implement smallest vertical slice after discovery, then expand. Report branch, commits, changed files, tests, actual logs with sensitive information removed, blockers and next prompt. No deployment, billing changes, public service, or external code import without appropriate authorization and review.

Registro em português: aplicação única modular, Gmail original no painel central, chat lateral com Antigravity ACP, ferramentas Gmail MCP oficial e A2UI, seletor de contas estilo Google com sessões simultâneas e isolamento obrigatório. Primeira versão funcional começa pelo Mail e Studio básico. Demais módulos evoluem sem reconstruir o núcleo. Este documento é planejamento, não código executável nem confirmação de integração.
