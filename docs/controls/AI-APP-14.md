# AI-APP-14: Implement Supply-chain Levels for Software Artifacts (SLSA) or equivalent frameworks for all agent dependencies and dynamically loaded tools.

**Category:** Applications & Data (Layer 7: Application)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 16.2, 2.1  
**NIST CSF Subcategories:** GV.SC, PR.DS  
**Layered with:** AI-APP-13 (dependency health evaluation — verify provenance with this control, then evaluate maintenance health), AI-LLM-19 (AIBOM documentation of model and plugin lineage), AI-MCP-01 (MCP server provenance and capability-drift detection), AI-AGT-01 (the tool-call governance that keeps a coding agent from installing packages without review)  

*Note: Re-homed from AI-APP-10 in v1.2.0 to resolve an ID collision with the AI Gateway control.*

## Details
Detailed Description:
Establish and enforce a Secure Software Development Framework (SSDF) that explicitly manages third-party agentic dependencies. Organizations must verify the digital signatures, cryptographic hashes, and provenance of agent packages, tool plugins, and runtime libraries before allowing them into the production execution environment.

The same verification applies to dependencies that a model proposes. AI coding assistants and agents sometimes recommend or import a package that does not exist, and they tend to invent the same plausible names repeatedly. An attacker who registers one of those names in a public registry, with malicious code inside, has only to wait for an assistant to suggest it and for a developer, or a coding agent acting alone, to install it (the technique is sometimes called slopsquatting). Provenance checks stop this only if a package's first appearance is a reviewed event. A name suggested by a model is a claim to verify, not a dependency.

Why AI Compounds Risk:
AI agents rely heavily on dynamic, open-source tool libraries (e.g., Python packages or npm modules) to interact with external services. If an attacker successfully compromises a package in the supply chain, the agent will inadvertently download and execute the backdoor. Because agents have autonomous execution capabilities, a poisoned dependency essentially hands the attacker direct, machine-speed access to the agent's environment and authorized tools.

AI-assisted development also adds a supply-chain entry point that needs no compromise of an existing package. Typosquatting depends on a person mistyping a name; a hallucinated name is produced by the tool itself, looks reasonable in review, and arrives with working example code around it. Coding agents that install what they propose remove the last human glance, and the volume of AI-generated code multiplies the number of new dependencies that nobody chose deliberately.

Examples:
1. Adopt the SLSA framework to ensure artifact integrity from source code to deployment, preventing the injection of unauthorized code into the agent's toolsets.
2. Enforce strict hash-checking in package managers (e.g., package-lock.json or poetry.lock) to verify the SHA-256 signatures of all third-party AI plugins before loading them into the runtime.
3. Maintain an internally vetted, private artifact registry (e.g., Artifactory) for agent dependencies, explicitly blocking the agent platform from dynamically fetching unverified code directly from public repositories.
4. Make the first use of any package a reviewed event. Developer machines, CI runners, and coding agents install only through the private registry or a proxy with an allowlist, and a new package name requires approval. The approval check confirms that the package exists upstream, who publishes it, how long it has existed, and that it is the project the code intended, and it rejects names that were registered only recently or have no history.
5. Deny AI coding agents the ability to add dependencies alone: an agent may propose a change to the manifest or lockfile, and the install runs only after the pipeline has verified each new name against the registry policy (AI-AGT-01). Add a pipeline check that fails the build when an import or manifest entry has no match in the approved registry, and record the names that assistants invent so they can be blocked or reserved.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
