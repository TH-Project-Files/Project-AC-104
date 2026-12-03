# AI-NHI-01: Establish Non-Human Identity (NHI) Inventory and Governance (service accounts, API keys, tokens, agent identities)

**Category:** Identity & Access (Layer 0: Governance & System Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 5.1, 5.2, 6.8  
**NIST CSF Subcategories:** ID.AM, PR.AA  
**Layered with:** AI-NHI-02 (hardware-backed agent identities), AI-PAM-01 (just-in-time elevation), AI-ACC-03 (token rotation). The behavioral monitoring in Example 3 belongs to the behavioral-baselining family (AI-GOV-15, AI-DLK-04, AI-MSG-02, AI-APP-05, AI-ACC-06) — evaluate shared platforms before procuring per-layer point tools., AI-LLM-04 (the actor-and-subject attribution those identities make possible), AI-DET-01 (detections and automatic containment for application and database accounts that leave their baseline)  

---

## Details
Detailed Description:
Implement a comprehensive centralized inventory and lifecycle governance program for all non-human identities (NHIs). This includes service accounts, API keys, OAuth tokens, machine identities, and autonomous AI agent identities. The program must track ownership, enforce least privilege (RBAC), and mandate regular rotation and auditing of these credentials.

The program covers the accounts that conventional applications run under and connect to databases with, not only AI-associated identities: they are non-human identities too, and they are what an intrusion through an application inherits.

Why AI Compounds Risk:
AI systems, particularly autonomous agents and large language model (LLM) pipelines, heavily rely on non-human identities to interact with databases, APIs, and cloud services at machine speed. As organizations deploy more AI integrations, the rapid proliferation of unmanaged API keys, hidden service accounts, and overly permissive OAuth tokens creates a massive, invisible attack surface. If an adversary compromises an AI prompt or an agent's workspace, they can immediately harvest these NHIs to pivot laterally, exfiltrate data, or escalate privileges without ever triggering human-centric MFA or behavioral alerts.

Examples:
1. Deploy an NHI management platform or Cloud Infrastructure Entitlement Management (CIEM) tool to continuously auto-discover and map all service accounts, API keys, and OAuth tokens.
2. Enforce strict lifecycle policies for AI-associated identities, prioritizing the use of short-lived/ephemeral tokens and mandatory automated credential rotation rather than static API keys.
3. Implement behavioral monitoring specifically for non-human accounts to detect anomalies, such as an AI agent service account suddenly calling an administrative API or moving large volumes of data outside its baseline.
4. Give every agent its own identity even when it acts for a signed-in person: delegated access uses token exchange that carries both the human subject and the agent actor, rather than the agent borrowing the person's interactive session, so audit trails, rate limits, and revocation can separate the two.
5. Apply the same least privilege and monitoring to the service and database accounts of conventional applications: run each application under its own low-privilege account, grant its database account only the tables and operations the application uses, and alert when that account's activity leaves its baseline — schema enumeration, row counts and samples across tables, or joins the application never issues — which is what data theft through a compromised application looks like from the database's side.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
