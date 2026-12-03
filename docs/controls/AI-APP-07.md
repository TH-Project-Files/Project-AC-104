# AI-APP-07: Integrate Dynamic Application Security Testing (DAST) into CI/CD, and run AI-driven vulnerability discovery against the organization's own applications before attackers do

**Category:** Applications & Data (Layer 7: General Usage & AppSec Defense)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 16.1  
**NIST CSF Subcategories:** PR.DS  
**Layered with:** AI-END-03 (the patch clock that confirmed findings in exposed applications run on), AI-GOV-13 and AI-LLM-16 (red teaming of AI systems; this control turns the same capability on conventional applications), AI-APP-13 (AI-assisted reachability analysis for dependencies), AI-DET-01 and AI-APP-03 (detecting and slowing an attacker's agent doing the same work from outside), AI-AGT-01 (governance of the testing agent's own tools)  

---

## Details
Detailed Description:
Integrate Dynamic Application Security Testing (DAST) into CI/CD involves automating black-box security scans that test running applications from the outside-in. Unlike static analysis, DAST simulates real-world attacks (like SQL injection or XSS) on a deployed staging or ephemeral environment to identify runtime vulnerabilities, misconfigurations, and business logic flaws. By embedding these scans directly into the CI/CD pipeline, organizations can catch exploitable issues before code reaches production, creating a continuous security feedback loop.

Scanning for known vulnerability classes is no longer the whole job. Models can read source code, reason about how an application is meant to behave, propose a flaw, and confirm it by building a working proof against a running instance: the work of a skilled tester, at the cost of compute. Attackers point that capability at whatever is exposed, so the organization must point it at its own applications first. AI-driven discovery covers the code that scanners have no signatures for: applications written in-house, customizations and plugins, old internet-facing systems nobody has reviewed in years, and the business logic and authorization rules that pattern-based tools cannot judge. The order of work follows exposure. Internet-facing and bespoke applications come first, because a flaw in software that only this organization runs will never appear in a vulnerability feed and no vendor will patch it.

Minimum Requirements for AI-Driven Discovery:
- Scope set by exposure: every internet-facing application and every application written or customized in-house, including legacy systems outside active development
- Source-aware and running-instance testing together, in a staging or ephemeral environment, with credentials so the tester reaches the logic behind the login
- Every finding confirmed by a reproducible proof before it reaches a developer, so the volume does not bury the team in unverified claims
- Confirmed flaws in exposed applications fixed on the same clock as an actively exploited vulnerability (AI-END-03)
- The testing agent run as an untrusted workload: scoped credentials, an isolated environment, no production data, and a log of every action (AI-AGT-01)
- A recurring schedule plus a run on each significant change. The models improve, so a clean result from an older model is not a clean result today
- Source code and findings sent only to model providers covered by the organization's vendor terms (AI-VND-02)

Why AI Compounds Risk:
AI exacerbates the risk because AI coding assistants generate code at a velocity that traditional manual security reviews cannot sustain, leading to a massive increase in potential vulnerabilities. Furthermore, AI-generated code can introduce systematic risks and "context gaps" such as misunderstood authentication flows or prompt injection vulnerabilities that static tools often miss. Because AI allows for multiple daily deployments, traditional weekly or manual scans leave a significant window of time where unchecked, AI-generated vulnerabilities can be exploited in a live environment.

The same shift cuts the other way. AI-assisted discovery has raised the rate at which flaws are found, in commercial products and bespoke code alike, and an attacker's agent needs only a URL to begin. An application that was safe because nobody had the time to study it is no longer protected by obscurity or by its small user base. The defender's advantages are source code, credentials, and a test environment, and a model with all three finds more than one working from outside. They count only if the defender runs the test before someone else does.

Examples:
1. Automate DAST scans as a non-blocking stage in an enterprise code repository's CI/CD pipeline that triggers immediately after code is successfully deployed to a dedicated staging environment.
2. Use API-first DAST tools to automatically scan OpenAPI or GraphQL schemas, ensuring that modern API endpoints are covered during every build or merge request.
3. Configure "scan-in-scope" tests for routine pull requests to maintain development speed, while reserving full, deep-dive DAST scans for nightly builds or pre-production deployment schedules.
4. Run an AI-driven code review and exploit-confirmation pass against every internet-facing application the organization wrote or customized, starting with the oldest. Give the tool source access and an authenticated staging instance, require a reproducible proof for each finding, and fix confirmed flaws in exposed applications on the emergency patch clock.
5. Add AI-driven review to the pipeline for changes that touch authentication, authorization, file handling, or query construction, blocking on confirmed findings, and re-run a full pass over the whole application when a materially more capable model becomes available.
6. Where the organization has no source code (a vendor product with local customization, an inherited application), run an AI-driven black-box assessment against a non-production copy, and ask vendors in procurement and renewal for the results of their own AI-assisted testing (AI-GOV-10).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
