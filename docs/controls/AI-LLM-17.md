# AI-LLM-17: Sandbox all AI-generated code execution in isolated runtimes.

**Category:** Applications & Data (Layer 7: Internal LLMs & Agentics)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 16.1  
**NIST CSF Subcategories:** PR.DS  
**Layered with:** AI-APP-13 (dependency health of the parsing libraries these sandboxes run), AI-RAG-01 (authorization on what the ingestion pipeline is allowed to index), AI-LLM-26 (what leaves the sandbox is still untrusted output)

---

## Details
Detailed Description:
Sandboxing creates a secure, isolated runtime environment where AI-generated code can execute without direct access to the host operating system, production databases, or internal networks. This isolation ensures that even if the AI generates malicious or buggy code, the impact is contained within a temporary "bubble," preventing system-wide crashes, data exfiltration, or unauthorized lateral movement across the corporate infrastructure. The same isolation applies to the parsers an AI pipeline runs over untrusted input — document extraction, OCR, and format-conversion services that open arbitrary uploaded files with native libraries — which are as exploitable as generated code and are often deployed as unauthenticated internal services.

Why AI Compounds Risk:
Unlike human-written code that goes through peer review, AI models can generate billions of lines of code instantly that may contain hallucinations, unintentional vulnerabilities, or "jailbroken" malicious logic. Since AI agents often require autonomy to perform tasks, allowing them to execute code directly on application servers or local machines without isolation creates a high-speed vector for spreading malware, leaking secrets, or corrupting critical data at scale.

Examples:
1. Deploy ephemeral, container-based sandboxes using tools like container orchestration platforms with sandboxed runtimes to provide microVM isolation for every AI-generated task.
2. Integrate specialized AI execution APIs to run untrusted code in short-lived environments that automatically terminate after a task is completed.
3. Use WebAssembly (WASM) runtimes to execute AI-generated Python or JavaScript in a lightweight, browser-based or server-side sandbox that strictly limits filesystem and network access.
4. Run document-extraction, OCR, and conversion services (Tika-style parsers, PDF and image libraries) as ephemeral, non-root, network-isolated workers that are reachable only by the ingestion pipeline with authentication, never exempted from the WAF or exposed on a shared load balancer, with their native libraries tracked under AI-APP-13.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
