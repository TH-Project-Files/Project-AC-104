# AI-GOV-16: Establish AI-specific change management and evaluation gates requiring regression testing, approvals, and rollback plans for updates to models, prompts, agent tools, or RAG datasets.

**Category:** Governance & People (Layer 0: Governance & System Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 2.1, 16.6, 16.7  
**NIST CSF Subcategories:** PR.PS, GV.SC  
**Layered with:** AI-LLM-10 (pre-deployment agent testing these gates automate), AI-GOV-13 and AI-LLM-16 (red-team findings feed new gate test cases), AI-DET-01 (runtime detection of what gates miss — confirmed detections become regression tests), AI-REC-01 (the rollback capability these gates invoke), AI-LLM-19 (the AIBOM that records pinned versions and retirement dates), AI-NHI-01 (retirement of the identities and grants an AI system leaves behind)  

---

## Details
Detailed Description:
Establish specialized AI change management workflows and evaluation gates for updates to any component of an AI system. This means that modifications to model versions, prompt templates, agent tools/plugins, or the Retrieval-Augmented Generation (RAG) corpus must go through formal change control, requiring automated regression tests (checking for jailbreaks, data leakage, and tool abuse), explicit approvals, and tested rollback plans before reaching production. When the artefact under review was itself written by a model — a detection rule, its tests, a prompt, an agent instruction — the gate's evaluator must be independent of the author: a different model family, a held-out test set the author never saw, or a human. The same model must never write a change, write its tests, and adjudicate the results.

Change control also covers the changes the organization does not choose. Model providers deprecate and retire model versions on their own schedules, and a floating alias (a name such as "latest") can begin resolving to a different model with no change on the organization's side. Production systems therefore pin an exact model version, record its announced retirement date, and put the replacement through the same gates before that date, so that a forced migration is a planned change and not an outage or an untested swap. Retiring a model, a prompt, an agent, or a RAG corpus is itself a change with its own steps: remove the routes and credentials that reach it, dispose of or archive its data, and confirm that nothing still depends on it.

Minimum Evaluation Gate Requirements:
To make the regression-testing mandate auditable, the CI/CD gate must enforce:
- Versioned golden datasets: curated prompt/response test sets stored and versioned alongside the prompts, model configurations, and RAG manifests they validate, and updated whenever red teaming (AI-GOV-13, AI-LLM-16) or runtime detections (AI-DET-01) surface a new attack pattern.
- Adversarial benchmark coverage: every gate run must execute jailbreak, prompt-injection, and restricted-data-leakage suites against the candidate change, not just functional accuracy checks.
- Defined pass/fail thresholds with block-on-fail: e.g., the safety layer must catch a defined percentage of the known-jailbreak corpus and show zero regressions on restricted-data probes; threshold failures block promotion rather than merely warn.
- Behavioral baseline comparison: diff tool-call patterns and output distributions between the current and candidate versions to surface silent drift that individual test cases miss.
- Pinned versions and a retirement calendar: production references an exact model version, never a floating alias, and each pinned version's announced deprecation date is tracked in the AI-LLM-19 AIBOM, with the replacement scheduled through these gates in advance.

Why AI Compounds Risk:
Unlike traditional software where behavior is strictly governed by static code, AI systems are non-deterministic. Their behavior can drastically change simply by altering a system prompt, adding a new document to the RAG knowledge base, or pointing the application to an updated LLM version. Standard CI/CD change management often misses these non-code updates. Without AI-specific evaluation gates, a seemingly harmless prompt tweak or data upload can silently introduce massive vulnerabilities, such as bypassing safety filters or exposing restricted data to autonomous agents.

Providers also retire models on their own timetable, so an AI system changes even when its owner changes nothing. The version it was evaluated on is withdrawn, or an alias moves, and behavior, refusals, tool-calling, and cost shift underneath a system that passed its gates months earlier.

Examples:
1. Integrate an LLM evaluation framework into the CI/CD pipeline as a blocking gate: every prompt-template or model-version change runs the versioned jailbreak and data-leakage suites, and promotion is denied automatically if detection falls below the defined threshold or any restricted-data probe regresses.
2. Require formal Change Advisory Board (CAB) or security team approval for the introduction of new agentic tools/plugins, treating them with the same rigor as deploying a new firewall rule or external API integration.
3. Establish a version control and rollback strategy for RAG knowledge bases, ensuring that if a newly ingested document causes an AI chatbot to leak sensitive information or hallucinate, the system can instantly revert to the previous verified state.
4. For model-authored detections or rules that auto-promote into production (signature catalogs, SOAR playbooks, prompt patches), require a second check by a different model family against a held-out corpus plus a human sample review before promotion, and record which model authored, which evaluated, and which adjudicated each change.
5. Keep a model retirement calendar: pin exact model versions in configuration, record each provider's deprecation and shutdown dates in the AIBOM (AI-LLM-19), alert the system owner well ahead of each date, and run the replacement through the full evaluation gates with time left to fix regressions. Treat a provider's notice of early retirement as a change request, and keep a tested fallback model for systems that cannot be offline.
6. When an AI system is retired, close it out as a change: remove its gateway routes and credentials (AI-NHI-01), archive the final prompts, configuration, and evaluation results for audit, dispose of its RAG corpus, memory, and fine-tuned weights according to retention rules, and confirm that no other system or agent still calls it.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
