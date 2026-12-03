# Changelog

All notable changes to the AC-104 (Argus Centurion) framework. Control IDs are never renumbered; see the [Scoring & Adoption Methodology](docs/methodology.md#control-id-stability) for the ID-stability policy.

## [Unreleased]

Nothing yet. Before changing any control, point `CSV_PATH` in `scripts/regen_csv.py` at `data/AC-104-v1.2.9.csv` so the released v1.2.8 index stays frozen.

## [1.2.8] — 2026-12-02

One action per control (control count 123 → 126). Six controls are split out of compound controls, two pairs of controls that described the same action are merged, and one control is retired, so that each control is one action that one owner can complete and score with a single row.

The fold-ins of v1.2.6 and v1.2.7 had left five controls holding two actions with different owners, and AI-END-03 had named two actions in its title since before v1.2.0. The splits and merges move text between controls; the only new requirements are the two examples noted under Added. The retirement of AI-APP-08 removes two examples of general CASB practice, which AC-104 leaves to the baseline framework. Merges and the retirement were decided from the full text of every control involved, not from titles.

### Added
- `data/AC-104-v1.2.8.csv` — new authoritative index (126 controls). `AC-104-v1.2.7.csv` is frozen at its 2026-12-02 content.
- **AI-DET-02** — *Detect and automatically contain AI-driven intrusions at machine speed.* (Detection & Response, IG 2, 1-High). The half added to AI-DET-01 in v1.2.6: minimum detections, server and database telemetry, the workload-isolation primitive, and the three examples.
- **AI-AUTH-06** — *Prove identity before a credential is first issued.* (Identity & Access, IG 2, 2-Medium). The identity-proofing half added to AI-USR-11 in v1.2.7: remote hiring and onboarding, hiring as an attack surface, enrollment at scale.
- **AI-USR-13** — *Verify documents presented as evidence at their source.* (Governance & People, IG 2, 2-Medium). The document half added to AI-USR-09 in v1.2.7, plus one new example: an inventory of the processes that accept documents as proof.
- **AI-APP-16** — *Run AI-driven vulnerability discovery against the organization's own applications.* (Applications & Data, IG 2, 2-Medium). The half added to AI-APP-07 in v1.2.7, with its minimum requirements and three examples.
- **AI-APP-17** — *Govern AI meeting notetakers and recording assistants.* (Applications & Data, IG 1, 2-Medium). The notetaker material added to AI-APP-02 in v1.2.7.
- **AI-END-12** — *Deploy Runtime Exploit Prevention to protect systems during the gap between a vulnerability becoming known and its patch being applied.* (Endpoints, IG 2, 1-High). The exploit-prevention half of AI-END-03, plus one new example: a coverage check of the systems that cannot take an emergency patch.

### Removed
- **AI-GOV-13** — *Conduct Continuous Red Teaming against AI defenses* (IG 3, 2-Medium). Merged into AI-LLM-16. The two controls described one red-team program for AI systems in nearly the same words, and each mixed automated and human-led testing.
- **AI-LLM-14** — *Implement behavioral anomaly alerting for out-of-bounds AI agent activity* (IG 2, 3-Low). Merged into AI-DET-01, whose title already names agent and tool abuse and whose example 2 already described the same tool-use drift detection.
- **AI-APP-08** — *Monitor 3rd-party connections via Cloud Application Security Broker (CASB)* (IG 3, 2-Medium). Retired. Its one AI-specific example, discovering and blocking unsanctioned AI tools with a CASB, is already example 1 of AI-GOV-03 and of AI-APP-02 at IG 1. Its other two examples (DLP on uploads to sanctioned SaaS platforms, and anomaly detection on bulk downloads) are general CASB practice and are not carried into another control.
- The three IDs are not reused. In a tracker built on an earlier version, score AI-LLM-16 for AI-GOV-13 and AI-DET-01 for AI-LLM-14; the AI-APP-08 row has no successor.

### Changed
- **AI-LLM-16** — absorbs AI-GOV-13. Aggregate risk level 3-Low → 2-Medium (the level AI-GOV-13 carried); one paragraph on continuous testing added to the description and one sentence to the risk rationale; AI-GOV-13's three examples added unchanged as examples 4–6; Layered-with field added. The CIS and NIST mappings of AI-LLM-16 are unchanged.
- **AI-DET-01** — returns to its v1.2.5 title and text (detections for attacks on AI systems); Layered-with points to AI-DET-02. It also absorbs AI-LLM-14: one sentence on the agent behavioral baseline in the description, agent runtime audit logs added to the minimum telemetry sources, one sentence added to the risk rationale, and AI-LLM-14's examples 2 and 3 added unchanged as examples 4–5 (its example 1 was already this control's example 2).
- **AI-USR-11** — returns to service-desk and high-risk-request verification. It keeps the v1.2.7 voiceprint rule (title, description, example 4), which is the same action; identity proofing moves to AI-AUTH-06.
- **AI-USR-09** — returns to its v1.2.6 title and text (out-of-band verification of the request); Layered-with points to AI-USR-13.
- **AI-APP-07** — returns to its v1.2.6 title and text (DAST in CI/CD) and to **IG 3**. The IG 2 placement made in v1.2.7 was for the discovery half, which is now AI-APP-16 at IG 2.
- **AI-END-03** — now patch management only (title, description, examples 1–2: emergency patching and AI-driven reachability analysis); Layered-with field added, pointing to AI-END-12.
- **AI-APP-02** — returns to its v1.2.6 text (network and endpoint Shadow AI monitoring); Layered-with added, pointing to AI-APP-17.
- References to the moved halves repointed: AI-APP-03, AI-APP-11, AI-DLK-03, AI-END-06, AI-END-07, AI-GOV-11, AI-GOV-18, AI-NHI-01 (AI-DET-01 → AI-DET-02) and AI-GOV-12 (AI-USR-11 → AI-AUTH-06).
- References to the merged controls repointed: AI-GOV-16, AI-APP-16 and AI-DET-01 (AI-GOV-13 → AI-LLM-16), and the review prompt in `README.md` (AI-LLM-14 → AI-DET-01).
- **AI-GOV-02** and **AI-LLM-11** — data classification text sorted between the two. AI-GOV-02 (IG 1) had a policy title and scanning-tool examples; AI-LLM-11 (IG 2) had a tooling title and a policy example. AI-GOV-02 now holds the scheme and policy: the classify-at-creation rule (from AI-LLM-11 example 3), a mapping of classification levels to the AI systems that may process them (the policy half of its former example 2), and the unified policy engine. AI-LLM-11 now holds the scanning and enforcement: its own examples 1–2, the legacy-repository scans, and AI-GOV-02's former examples 1–2 unchanged. Each gains a Layered-with field pointing to the other. Titles, groups, and risk levels are unchanged.
- **AI-USR-01** (IG 1) — example 1 rewritten as the first-contact safety tip itself. It had described executive display-name impersonation and mailbox intelligence, which are AI-USR-02 and AI-MSG-02.
- **AI-MSG-02** (IG 2) — example 3 no longer restates the VIP protected-users list of AI-USR-02 (IG 1); it applies the behavioral scrutiny to that list.
- **AI-LLM-21** (IG 3) — example 1 now covers the output side at the gateway; prompt scanning and redaction at the same gateway is AI-LLM-07 (IG 2).
- **AI-AGT-03** (IG 2) — example 2 no longer restates the reasoning and tool logging of AI-LLM-04 (IG 1); it links trace spans to those records and keeps the retrieved-context requirement. Layered-with field added.
- `docs/methodology.md` — the one-action rule stated under Control ID Stability; the rule for merging duplicates; IG distribution 38 / 70 / 18; launch-plan counts (Phase 2: 31, Phase 3: 25, Phase 4: 45, Phase 5: 18); ID ledger, with the three retired IDs.
- `docs/guides/smarter-agents.md` — the control count in its opening note corrected to 126 (it still read 122).
- `scripts/regen_csv.py` — targets `data/AC-104-v1.2.8.csv`; six entries added to `INSERT_AFTER`. A new `RETIRED` set removes retired rows from the index, and the run now fails if any other row has no control file.

## [1.2.7] — 2026-12-02

Eight fold-ins and no new control IDs (control count stays at 123). They close gaps found by reviewing the framework against one test: AC-104 assumes a baseline such as CIS Controls v8 is already in place, and covers only the threats, risks, and changes that AI creates or accelerates. Gaps that a general baseline already addresses (backup and recovery, directory hardening, general application testing, cloud posture) were left to that baseline. Six AI-specific gaps remained and are folded into existing controls here.

### Added
- `data/AC-104-v1.2.7.csv` — new authoritative index (123 controls). `AC-104-v1.2.6.csv` is frozen at its 2026-12-02 content.

### Changed — gap closures folded into existing controls
- **AI-USR-11** — retitled. Two additions: a voiceprint is not a possession factor and is retired as an authenticator; and identity is proven before a credential is first issued, because a fabricated identity (a synthetic remote hire, an AI-generated applicant or vendor) passes every later check. New description, risk rationale, examples 4–7 (remote hiring and onboarding, hiring as an attack surface, enrollment at scale, voice biometrics), and a Layered-with field. Before this release every deepfake control addressed impersonation of a known person; none addressed an invented one.
- **AI-GOV-12** — remote hiring and identity proofing added to the high-risk workflows that warrant detection tooling (description, risk rationale, example 4); Layered-with field added.
- **AI-APP-07** — retitled to add AI-driven vulnerability discovery against the organization's own applications. New minimum requirements (scope set by exposure, source-aware and running-instance testing, a reproducible proof for every finding, the emergency patch clock for confirmed flaws in exposed applications, the testing agent run as an untrusted workload, re-runs as models improve, vendor terms for code sent to a provider), risk rationale, examples 4–6, and a Layered-with field. Moved IG 3 → IG 2 (see below).
- **AI-APP-02** — AI meeting notetakers and recording bots covered: one sanctioned notetaker, the rest blocked through OAuth consent restrictions and meeting-platform settings, and a rule for conversations that are never recorded (description, risk rationale, examples 4–5); Layered-with field added.
- **AI-APP-14** — package names invented by AI coding assistants (slopsquatting): the first use of any package is a reviewed event, and coding agents cannot add dependencies without the pipeline verifying them (description, risk rationale, examples 4–5).
- **AI-NHI-01** — the end of the lifecycle: every agent and non-human identity has an owner, a review date, and a retirement procedure, and orphaned or unused identities are disabled by default (description, risk rationale, example 6).
- **AI-GOV-16** — changes the organization does not choose: pinned model versions, a retirement calendar for provider deprecations, and retirement of an AI system handled as a change (description, a new minimum gate requirement, risk rationale, examples 5–6).
- **AI-USR-09** — retitled to cover the documents presented to support a high-risk action: AI-forged invoices, identity documents, and credentials are confirmed with the issuer or by signature, not by appearance (description, risk rationale, examples 4–5); Layered-with field added.
- `scripts/regen_csv.py` — targets `data/AC-104-v1.2.7.csv`.

### Changed — Implementation Group
- **AI-APP-07** moved IG 3 → IG 2. AI-driven discovery needs no dedicated hardware or specialist team, the framework's other pipeline-gate controls (AI-GOV-16, AI-LLM-10, AI-END-03) are already IG 2, and the threat it answers (an attacker's model studying an organization's bespoke internet-facing code) does not wait for IG 3 maturity. Distribution is now 37 / 67 / 19; `docs/methodology.md` is updated (IG table, Phase 4 count 43 → 44, Phase 5 count 20 → 19). Aggregate risk stays 2-Medium, so the control lands in Phase 4.

## [1.2.6] — 2026-12-02

Ten fold-ins and no new control IDs (control count stays at 123). They close the gaps found by walking the framework through a published account of AI-assisted intrusions into Linux application servers (Microsoft Security, 2026-12-01), in which records were queried about seven minutes after the first command and three peer servers were compromised within thirteen. Before this release the framework's detection, secrets, and response controls were worded for attacks on AI systems; they now also cover attacks carried out with AI tooling against conventional servers.

### Added
- `data/AC-104-v1.2.6.csv` — new authoritative index (123 controls). `AC-104-v1.2.5.csv` is frozen at its 2026-12-02 content.

### Changed — gap closures folded into existing controls
- **AI-DET-01** — retitled to name both halves: detections for attacks on AI systems and for AI-driven intrusions at machine speed. New minimum detections (application runtimes spawning shells, command bursts, retried steps, credential-file reads, database accounts leaving their baseline, relays and unexpected listeners, webhook uploads, decoy touches), two new telemetry sources (server workload telemetry, database audit logs), a server-isolation containment primitive, and examples 4–6 (automatic isolation on combined signals, decoy credentials and hosts, detecting the workaround after a block). High-confidence detections trigger containment automatically, with review afterward.
- **AI-END-06** — coverage extended to servers and Linux application workloads in block-or-isolate mode, not alert-only (description and example 4); Layered-with field added.
- **AI-END-01** — the same execution control applied to server runtimes: no shell from the application runtime, no execution from upload or other writable directories, read-only application code (description and example 4).
- **AI-END-07** — named persistence locations on servers (authorized_keys, sudoers, crontabs, systemd units, web roots, upload directories, stored snippets and plugin settings) and use of the baseline to verify recovery (description and example 4); Layered-with field added.
- **AI-APP-11** — retitled and scope widened from AI stacks to internet-facing applications: credentials in configuration files and backups, cloud instance-role credentials, and signing keys; a secrets manager does not put a secret out of reach of code running as the application, so the baseline adds per-application limits and rotation of everything reachable after a compromise (description, risk rationale, examples 4–5). Note for adopters: this is an IG 1 control in the first-30-days phase, and its scope is now larger.
- **AI-NHI-01** — service and database accounts of conventional applications brought explicitly into scope, with least-privilege database grants and alerting on bulk reads (description and example 5).
- **AI-DLK-03** — segmentation inside a tier: no peer-to-peer traffic between application servers by default, database listeners restricted to their application hosts, and a relay through a peer treated as a segmentation failure (description, risk rationale, examples 4–5); Layered-with field added.
- **AI-GOV-11** — retitled to cover AI-driven intrusions: parallel response tracks, recovery defined as verified application state, and containment time objectives measured in minutes (description and examples 4–6); Layered-with field added.
- **AI-GOV-18** — a minute-by-minute single-intrusion scenario alongside the simultaneous-incident scenario (description and example 3); Layered-with field added.
- **AI-APP-03** — tarpits and decoy responses for automation that iterates (description and example 4); Layered-with field added.
- `scripts/regen_csv.py` — targets `data/AC-104-v1.2.6.csv`.

### Not addressed
- Directory-service attacks from a server foothold (authentication relay and certificate-service abuse) remain out of scope; they belong to platform hardening guidance.

## [1.2.5] — 2026-12-02

Adds AI-NET-12, the framework's first post-quantum cryptography control (control count 122 → 123). Before this release no control addressed which public-key algorithms are in use or how to migrate them.

### Added
- `data/AC-104-v1.2.5.csv` — new authoritative index (123 controls). `AC-104-v1.2.4.csv` is frozen at its 2026-11-29 content.
- **AI-NET-12** — *Deploy post-quantum cryptography in tunnels and applications: inventory quantum-vulnerable public-key cryptography, move key establishment to NIST-standardized ML-KEM first, plan the signature and PKI migration, and build in crypto-agility.* (Networking, IG 3, 2-Medium). Built on NIST's guidance: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), SP 800-208, and the transition schedule in NIST IR 8547 (final, October 2026), which deprecates quantum-vulnerable public-key algorithms after 2030 and disallows them after 2035. Requires an evidence-based cryptographic inventory, a priority order driven by how long data must stay confidential, TLS 1.3 with hybrid ML-KEM key exchange on front doors, gateways, and outbound connections, post-quantum key establishment on IPsec and SSH tunnels, a dated signature and PKI plan with long-lived roots of trust first, crypto-agility as an engineering standard, vendor roadmap commitments, and measurement of the key exchange actually negotiated. Existing cryptographic controls (AI-NHI-02, AI-GOV-14, AI-ACC-07, AI-LLM-20) govern what cryptography is used for, not which algorithms or how to replace them. Cross-referenced from AI-NET-11, AI-NET-08, AI-NET-09, AI-NHI-02, AI-VND-02, and AI-LLM-19. Control count 122 → 123 (IG 3: 19 → 20).

### Changed
- **AI-NET-11**, **AI-NET-08**, **AI-NET-09**, **AI-NHI-02**, **AI-VND-02**, **AI-LLM-19** — Layered-with back-references to AI-NET-12 (the field is new on AI-NET-09, AI-NHI-02, AI-VND-02, and AI-LLM-19). No change to their requirements.
- `docs/methodology.md` — IG distribution 37 / 66 / 20; launch-plan Phase 5 count 19 → 20; ID ledger.
- `scripts/regen_csv.py` — targets `data/AC-104-v1.2.5.csv`.

## [1.2.4] — 2026-11-29

Two new agentic controls (control count 120 → 122) and seven fold-ins, all drawn from gap clusters an automated AC-104 code review raised across production repositories, each checked against the full text of its nearest controls before being accepted.

### Added
- `data/AC-104-v1.2.4.csv` — new authoritative index (122 controls). `AC-104-v1.2.3.csv` is frozen at its 2026-11-23 content.
- **AI-LLM-25** — *Govern persistent agent memory: record provenance at write time, reject instruction-shaped content, scope memory to its subject, expire it, and treat every recall as untrusted data.* (Applications & Data, IG 2, 2-Medium). Memory is the one place a prompt injection becomes durable and crosses sessions and users; no existing control governed it — AI-LLM-18 isolates sessions, AI-LLM-20 covers training data, AI-LLM-23 marks boundaries at read time, AI-REC-01 only restores. Write-time provenance, an instruction-shaped-content filter, subject confirmation for inferred memories, subject-scoped storage, expiry and self-service deletion, labelled untrusted recall, and logged writes. Cross-referenced from AI-LLM-18, AI-LLM-20, AI-LLM-23, AI-REC-01, and AI-LLM-04.
- **AI-LLM-26** — *Treat model output as untrusted at every sink: encode on render, deterministically filter links, images, and markup, and never execute model-relayed instructions without an independent check.* (Applications & Data, IG 2, 2-Medium). AI-APP-01 covers data entering the model and AI-LLM-23 the boundaries inside its context; nothing covered the exit: output encoding, allowlisted Markdown/HTML rendering, link and image host restriction against image-based exfiltration, sandboxed origins for model-authored pages, deterministic validation of tool calls, queries, and relayed instructions, and no authority inferred from model text. Cross-referenced from AI-APP-01, AI-LLM-21, AI-LLM-23, AI-AGT-01, and AI-LLM-17.

### Changed — gap closures folded into existing controls
- **AI-LLM-23** — tool, agent, and MCP resource descriptions are untrusted data in an orchestrating model's context (new example 4); Layered-with field added.
- **AI-MCP-01** — description review at registration and on `listChanged` (example 4); the hosting side of MCP — front-door publication, scoped tokens, per-resource AI-exposure flags, security trimming, fenced structured output (example 5); Layered-with field added.
- **AI-APP-10** — explicit gateway model allowlist keyed to data classification with a named approver, no automatic addition from provider catalogs, new models through the AI-GOV-16 gate (example 4).
- **AI-LLM-17** — sandboxing extended to AI ingestion parsers (document extraction, OCR, conversion services that open untrusted files with native libraries): ephemeral, authenticated, network-isolated, never WAF-exempt (description and example 4); Layered-with field added.
- **AI-GOV-16** — evaluator independence: a model-authored change is never tested and adjudicated by the model that wrote it (description and example 4).
- **AI-LLM-04** and **AI-NHI-01** — delegated actions carry both the human subject and the agent actor; agents never borrow a person's interactive session (example 4 on each); Layered-with added to AI-LLM-04.
- `docs/methodology.md` — two new Applicability Triggers (persistent agent memory → AI-LLM-25; rendering or executing model output → AI-LLM-26); IG distribution 37 / 66 / 19; launch-plan Phase 4 count 41 → 43; ID ledger.

## [1.2.3] — 2026-11-23

Adds AI-NET-11 (control count 119 → 120) and collects the documentation changes published after the v1.2.2 index was cut on 2026-09-03.

### Added
- `data/AC-104-v1.2.3.csv` — new authoritative index (120 controls). `AC-104-v1.2.2.csv` is frozen at its 2026-09-03 content (119 controls); the audit prompt and the docs-site download instruction select the highest-versioned file automatically.
- **AI-NET-11** — *Enforce front-door-only ingress: publish internet-facing services solely through consolidated, hardened front doors, require pre-authentication for every non-public application, and lock origins against direct access.* (Networking, IG 2, 1-High). The preventive, standing posture for the internet-facing attack surface, and the inbound mirror of AI-NET-08: an exposure register with owners, publication only through approved front doors, identity-aware pre-authentication by default, origin lockdown verified by test, machine authentication for webhooks and MCP servers, and drift detection for new public listeners and detached WAF or authentication rules. Distinct from AI-APP-04 and AI-NET-05 (which discover exposure), AI-TRN-01 (port-level default-deny), and AI-APP-05 (which filters traffic to whatever is exposed); cross-referenced from all four and from AI-NET-08. Control count 119 → 120 (IG 2: 63 → 64).

### Changed
- `docs/methodology.md` — new Applicability Trigger: publishing an AI application, agent endpoint, or MCP server reachable from the internet makes AI-NET-11 baseline immediately. IG distribution updated to 37 / 64 / 19. Launch-plan Phase 3 count corrected to 23 (it was left at 21 when AI-APP-15 was added, and AI-NET-11 adds one more).
- `README.md` — **Master Agentic Audit Prompt v2.** Rewritten as a five-phase, approval-gated review: Phase 1 pins every reference file to a single resolved commit SHA (closes the open SHA-pinning item), selects the highest `AC-104-vX.Y.Z.csv` by three-part semver, mandates an RFC 4180 parser (every row's `Details` cell is multi-line), loads all control documents plus the methodology's Applicability Triggers, excludes companion guides, and must report load failures instead of noting them "internally". Phase 2 establishes scope and trust boundaries (with a fast path for small non-agentic workspaces) and forbids reading real secret files. Phase 3 is read-only: local static analysis only, live services need approval; the Universal AI-Code Hygiene boundary (slopsquatting, local-admin assumptions, replay nonces, dynamic tool loading without hash/lockfile checks, consent fatigue) is retained; findings carry severity and confidence separately, with severity explicitly decoupled from the control's Aggregate Risk Level and IG; each control is classified into five states mapped to the tracker's 0/1/2 Control Implemented score; probabilistic safeguards are distinguished from deterministic enforcement. Phase 4 proposes minimal patches and lists infrastructure/governance dependencies separately; Phase 5 runs only after explicit approval. A fixed report format adds Coverage and Framework Feedback sections. Fixes the v1 sample comment that claimed a parameterized query prevents *prompt* injection.
- `README.md` — audit prompt: **loop and consumption limits are advisory.** Missing rate limits, cost budgets, and iteration/recursion caps (AI-LLM-02, AI-APP-10, AI-LLM-14) are reported as Control Assessment observations, not findings, and the auditor must not patch in hard iteration caps, loop detectors, or kill switches, which in practice terminate legitimate long-running work more often than they stop runaway agents; observability is suggested instead. Exception: a loop that can repeat a destructive or externally visible action without per-action approval is still a finding, mitigated by the approval gate or idempotency rather than a counter. Destructive-action constraints are split out as their own evaluation item.
- `docs/guides/smarter-agents.md` — **Smarter Agents v2** and **Contract v2**, revised against a month of production transcripts, adversarial audits, and a cost review of a multi-agent infrastructure assistant. New chapters: §11 *Empty Results and Negative Findings* (a mandatory classification — permissions-zero, retention, logging disabled, wrong vantage point, incomplete store, partial read, rejected query, transport failure — before any "none / zero / never" claim; "a caveat does not license the conclusion it caveats"); §21 *Coverage and Scope* (every multi-step answer names what was checked, what was not, and why; required coverage overrides stop rules; counts carry their definitions); §23 *Tool Contracts That Emit Labels* (ten principles for tools that return empty-result classes, INDETERMINATE instead of false negatives, coverage and truncation as data, and fail-closed resolution — so the Output Contract becomes testable under AI-LLM-10 / AI-GOV-16); §24 *Deploying the Contract in Multi-Agent Systems* (subagents never see the orchestrator prompt; rules go where they are executed). Added throughout: authority is per question with evidence ladders (§7.1–7.2), "a name is not a configuration" (§7.3), proxy-independence warning (§7.5), the agent's own reference material is Type 1 (§4), window and counter-comparability rules (§8), a retraction rule for self-contradiction (§9), SUPPORTS / WEAKENS / SILENT hypothesis re-scoring and candidate-until-counted (§10.6), one-retry-then-change-strategy and never-raise-the-cap (§13.2), deferred evidence (§13.3), the premature-root-cause rule (§20), and Failure Mode C, the undisclosed boundary (§3). The Output Contract gains *Hypotheses* and *Coverage* sections. Consolidated: the three divergent copies of the stop rules into one canonical list (§10.10); v1's 19-subsection curiosity chapter into 11. Corrected: the v1 recovery rule "narrow scope" now applies only after an oversized result — after an empty result the agent widens or changes axis; the companion note's control count (118 → 119).
- `README.md` — Smarter Agents blurb updated for v2.
- `docs/guides/smarter-agents.md` — **Smarter Agents v2.1** and **Contract v2.1**: adds "Check it before you caveat it" (Contract Source Discipline item 8; §6 Must, two Must Nots, and a worked example). An agent must run any check a tool or delegate it holds can answer before listing it as a caveat, an unknown, or an input it needs, and must never tell the user to run one of its own tools. Drawn from a production session in which every caveat in the agent's first reply was answerable from live data and was answered only after the operator asked. README version references updated to v2.1.

## [1.2.2] — 2026-09-03

Adds AI-APP-15 (control count 118 → 119) and the Companion Guides tier.

### Added
- `data/AC-104-v1.2.2.csv` — new authoritative index (119 controls) carrying the changes below. `AC-104-v1.2.1.csv` is frozen at its release-day content; the audit prompt and the docs-site download instruction select the highest-versioned file automatically.
- **AI-APP-15** — *Continuously scan public internet sources for exposed organizational secrets, AI API keys, and non-human identity credentials, and automatically revoke on discovery.* (Applications & Data, IG 2, 1-High). Covers the external surfaces that in-pipeline scanning cannot reach — developer and contractor repositories, gists and paste sites, package and container registries, public buckets, mobile bundles, and model-hosting repositories — and mandates automated revocation on discovery rather than deletion of the exposure. Distinct from AI-AUTH-05 (human passwords) and AI-APP-11 (inward-facing secrets baseline); cross-referenced from both. Control count 118 → 119 (IG 2: 62 → 63).
- **Companion Guides** — a new documentation tier for engineering standards that ship alongside, but deliberately outside, the scored control set (no control ID, IG, or risk score; excluded from the CSV, the master list, and the audit prompt's control loading).
- `docs/guides/smarter-agents.md` — **Smarter Agents: A Balanced Epistemic Framework for Building Useful, Trustworthy AI Agents.** Evidence tiers (Type 0–3, Tier A–D), an objective three-part confidence model, mandatory claim labels, disciplined-curiosity rules with stop conditions, contradiction handling, reasoning modes, action thresholds, and a standard output contract. Cross-referenced with AI-AGT-01, AI-LLM-08, AI-LLM-10, AI-GOV-16, AI-LLM-04, and AI-DEF-01. Linked from the README ("Beyond the Controls"), the docs-site landing page, and the mkdocs navigation.
- **Smarter Agents Contract v1** — a condensed, copy-paste system-prompt block at the top of the guide (Quick Deploy section), distilled from the Governing Principle, Confidence Model, Claim Labels, Inference Permission Rules, and Output Contract, for direct use in agent instructions, `CLAUDE.md`, or `.cursorrules`.

## [1.2.1] — 2026-06-12

Closes the remaining Tier-1 coverage gaps from the v1.2.0 CISO review by amending existing controls (no new IDs — count remains 118), adds the methodology page, and patches post-release documentation defects.

### Added
- `docs/methodology.md` — Scoring & Adoption Methodology: the two-axis model (Implementation Group = priority, Aggregate Risk = asset descriptor), full four-pillar risk definitions, the availability-weighting caveat, scoring unit and re-scoring cadence (wired to AI-GOV-16 change gates), cumulative IG profiles with CIS v8 comparison, Applicability Triggers (IG overrides for agent-deploying organizations), the five-phase launch plan, maturity scale definition (0/1/2 across four dimensions), control anatomy, and the control ID stability changelog. Added to the mkdocs site navigation.
- `data/AC-104-v1.2.1.csv` — new authoritative index reflecting all changes below. `AC-104-v1.2.0.csv` restored to its release-day content.
- `CHANGELOG.md` (this file).

### Changed — gap closures folded into existing controls
- **AI-GOV-16** — added auditable "Minimum Evaluation Gate Requirements": versioned golden datasets, adversarial benchmark coverage (jailbreak / prompt-injection / data-leakage suites), defined pass-fail thresholds with block-on-fail promotion, and behavioral baseline comparison. Closes the CI/CD evaluation-gate gap.
- **AI-DET-01** — takes explicit ownership of runtime jailbreak and content-safety detection: inline classifiers at the AI Gateway or in-application, classifier verdicts added as a minimum telemetry source, confirmed detections feed back into AI-GOV-16 regression suites. Title updated accordingly.
- **AI-END-11** — broadened to Browser AI Extensions: enterprise browser management allowlisting (block-by-default), recurring extension permission audits (clipboard/DOM/cookie/tab), and extension-aware DLP against in-session exfiltration. Title updated accordingly.
- **AI-AGT-01** — extended to computer-use and browser-driving agents: isolated ephemeral browser profiles with no ambient credentials, domain allowlists, rendered pages treated as untrusted input (AI-LLM-23), and a new "Credentialed Web Actions" human-in-the-loop trigger.
- **AI-GOV-08** — broadened from OAuth app inventory to the full consent-grant attack lifecycle: consent phishing, rogue app registrations, and stale/over-scoped grants; new examples for high-risk consent alerting/quarantine and quarterly grant recertification. Title updated; two rationale statements previously mislabeled as examples moved into the risk narrative.
- **AI-LOG-01** — legal hold added to scope: hold triggers that suspend automated purging, records-law reconciliation (e.g., FERPA/public-records, HIPAA/SEC), a documented hold workflow with counsel, and a hold carve-out on the 30-day retention example that previously created spoliation risk. Title updated.

### Fixed
- `docs/index.md` — framework statistics corrected (103 → 118 controls; IG counts 37/62/19) and the CSV download link repointed from a legacy file under a wrong repository slug to the live data folder.
- **AI-ACC-07** — references to retired controls AI-GOV-04 and AI-ACC-04 replaced with AI-ACC-05 and AI-GOV-15.
- Leftover pre-unification prefixes ("Explanation:", "AI Risk Exacerbation:", etc.) stripped from 21 control Details sections; broken example numbering fixed in AI-ACC-01, AI-APP-02, AI-LLM-03.
- `README.md` — maturity tracking description aligned with the methodology (four columns, 0/1/2 scale; previously "1-10"), tracker download wording now references the highest-versioned CSV, the Audience pillar definition expanded to its blast-radius meaning, and the Risk Assessment section now links to the methodology page.
- `docs/controls_list.md` — header column renamed "Risk Level" → "Aggregate Risk Level" for terminology consistency.

## [1.2.0] — 2026-06-11

First revision driven by a full CISO-perspective review of the framework. 115 → 118 controls.

### Added
- **AI-USR-12** — "Secure AI Prompting and Vibe Coding" training for citizen developers (IG 1).
- **AI-APP-14** — SLSA supply-chain control, re-homed from AI-APP-10 to resolve an ID collision.
- **AI-NET-10** — BGP route-hijack monitoring, re-homed from AI-NET-08 to resolve an ID collision.
- "Layered with" field cross-referencing 25+ controls: the behavioral-ML baselining family, the malicious-domain defense chain (NET-06 → NET-01 → NET-03), the execution-control chain (END-01 → END-02 → END-09), and the deepfake defense chain (GOV-09 → USR-04 → USR-05).
- Maintenance tooling: `scripts/regen_csv.py` (regenerates the CSV and master list from the markdown source of truth) and `scripts/cleanup_v120.py` (records the editorial pass).

### Changed
- **Content fork resolved** (CSV and markdown previously disagreed on three IDs): AI-APP-10 is the centralized AI Gateway; AI-APP-11 is the AI-stack secrets management baseline (IG 1, 1-High); AI-NET-08 is gateway-only egress enforcement (IG 2, 1-High).
- **Implementation Group recalibration (9):** AI-DLK-03, AI-END-08, AI-END-09, AI-LLM-17, AI-LLM-18, AI-AGT-02 moved IG 3 → IG 2; AI-AUTH-05 and AI-LLM-09 moved to IG 1 (LLM-09 repositioned as AI-AGT-01's starter tier); AI-NET-09 set to IG 2, also reconciling a CSV/markdown conflict.
- **Taxonomy** converged on five domains (Governance & People, Identity & Access, Networking, Endpoints, Applications & Data) with the original defense layer retained as a Category sub-tag.
- **Template unified** across all controls: title in H1, Aggregate Risk Level, split CIS v8 / NIST CSF fields, tracking blocks removed (they live in the CSV).
- **20 plain-language titles** rewritten to a technical register; NIST mappings standardized on CSF 2.0 vocabulary; AI-GOV-02 CIS mapping corrected to 3.2/3.7.
- Overlapping controls demarcated with scope notes (AI-ACC-05 vs AI-ACC-06; AI-LLM-08 → AI-AGT-01; AI-NET-07 as AI-NET-04's maturity tier).
- **Master Agentic Audit Prompt** hardened (fetched content is reference data, not instructions) and broadened to audit any AI-generated code — including vibe-coded scripts and web apps — via a new Universal AI-Code Hygiene boundary.

### Fixed
- Weak technical claims: typing-cadence biometrics removed (AI-ACC-06); "un-mutable" notifications reframed as multi-channel (AI-AUTH-03); outdated reverse-Turing examples replaced (AI-USR-06); AI-LLM-18's risk rationale completed.
- Residual artifacts: placeholder text in AI-APP-04 replaced with repeatable queries; university-specific scoping genericized (AI-GOV-14).

## [1.1.7] and earlier

Pre-review baseline. 115 controls; versioned CSVs under `/data` (v1 through v1.1.7). No changelog was maintained for these versions.
