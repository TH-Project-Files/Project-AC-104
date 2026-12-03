# AI-APP-11: Establish a secrets management baseline for AI stacks and internet-facing applications, mandating centralized secrets managers and prohibiting hardcoded API keys and credentials in repos, notebooks, prompt templates, and application configuration files.

**Category:** Applications & Data (Layer 7: Application)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 16.2, 16.3  
**NIST CSF Subcategories:** PR.DS, DE.CM  
**Layered with:** AI-LLM-22 (environment-variable and secret scoping inside agent runtimes), AI-ACC-03 (aggressive token rotation limiting the lifetime of any leaked key), AI-NHI-01 (non-human identity inventory), AI-USR-12 (secure AI-coding training for the citizen developers most likely to hardcode keys), AI-APP-15 (external scanning for keys that escaped this baseline onto public surfaces), AI-DET-02 (detects credential and key files being read from an application context), AI-GOV-11 (the parallel-rotation track in the response procedure)  

## Details
Detailed Description:
Establish a strict secrets management baseline across all AI development stacks and agent toolchains. This requires prohibiting the hardcoding of API keys, tokens, or credentials within source code repositories, Jupyter notebooks, prompt templates, or CI/CD logs. All sensitive credentials must be dynamically retrieved from a centralized enterprise secrets manager, and automated scanning must be implemented to detect and block leaked keys.

The baseline applies equally to conventional internet-facing applications, because they are where AI-driven intrusions start and their secrets are what such intrusions read first: database passwords in configuration files, credentials recoverable with the application's own decoding routine, keys and tokens in backups the application account can read, cloud role credentials available from the instance metadata service, and SAML or token-signing keys. A secrets manager moves these out of files but does not put them out of reach — code running as the application can fetch whatever the application can — so the baseline also limits what each application identity may retrieve (AI-NHI-01) and requires that every secret an application could reach is rotated after that application is compromised. Removing an intruder's shell does not invalidate access material already taken.

Why AI Compounds Risk:
AI development workflows are highly experimental and fast-paced. Data scientists and engineers frequently rely on Jupyter notebooks, prompt debugging tools, and local tracing environments to rapidly test external LLM APIs or agent integrations. These environments are notorious for inadvertently leaking long-lived API keys. If an adversary or automated bot scrapes a leaked LLM API key or an agent's backend token, they can instantly incur massive cloud compute costs (Denial of Wallet) or pivot directly into backend databases, entirely bypassing the organization's front-end AI security gateways and access controls.

AI-driven intrusion tooling makes stored secrets the fastest path from one compromised application to everything it connects to. Reading configuration, decoding stored credentials, and reusing them against a database is routine work for an agentic framework — completed within minutes in reported incidents — and it is repeated on every host the operation reaches.

Examples:
1. Integrate automated secret scanning tools (e.g., git-leaks, GitHub Advanced Security) into the CI/CD pipeline to detect and block commits containing hardcoded LLM API keys or autonomous agent tokens.
2. Mandate that all AI development environments and agent frameworks retrieve credentials dynamically at runtime via a centralized enterprise Secrets Manager, explicitly forbidding hardcoded credentials in Jupyter notebooks or prompt templates.
3. Configure automated redaction of sensitive credentials, API keys, and authorization headers within LLM observability platforms, tracing tools (like LangSmith/Phoenix), and prompt debugging logs.
4. For internet-facing applications, remove credentials from configuration files, shell histories, and backups readable by the application account; issue the database credential from the secrets manager as a short-lived, per-application secret; require the session-token mode of the cloud instance metadata service and give the instance role only the permissions that application needs; and keep token-signing and SAML-signing keys in a key-management service or HSM, where the application can request a signature but never read the key.
5. Keep a per-application list of every secret the application can reach, and make rotating all of them — database and service credentials, SSH keys, API tokens, signing keys, and active sessions — a standard containment step that starts in parallel with isolating the host, not after the investigation ends.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
