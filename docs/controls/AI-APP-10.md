# AI-APP-10: Implement a centralized AI Gateway or Control Plane to broker, govern, and monitor all enterprise interactions with external LLMs and AI services.

**Category:** Applications & Data (Layer 7: Application)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 16.4, 16.5  
**NIST CSF Subcategories:** PR.PS, DE.CM  
**Layered with:** AI-NET-08 (enforces gateway-only egress at the network layer — the gateway is only a chokepoint if it cannot be bypassed), AI-APP-11 (secrets baseline preventing provider-key sprawl that bypasses the gateway), AI-GOV-03 (the approved AI service catalog this gateway enforces), AI-GOV-16 (a new or auto-discovered model is a change gate, not a catalog refresh), AI-GOV-02 (the data classification the model allowlist is keyed to)  

## Details
Detailed Description:
Deploy a centralized AI Gateway (or Control Plane) to broker, govern, and monitor all enterprise interactions with internal and external AI models. This gateway must centralize model access, enforce approved provider routing, aggregate telemetry/logging, perform inline DLP and prompt redaction, manage rate limiting, enforce content safety policies, and apply tenant restrictions.

Why AI Compounds Risk:
The rapid proliferation of Generative AI APIs and applications leads to massive "Shadow AI" adoption. If development teams and end-users connect directly to dozens of different LLMs, security enforcement becomes hopelessly fragmented across CASB, SWG, IdP, and individual application teams. A centralized AI gateway acts as a critical, unified chokepoint. It ensures that consistent security, privacy, and compliance guardrails (like prompt filtering and data redaction) are applied uniformly to all AI traffic at machine speed, regardless of the underlying model.

Examples:
1. Deploy an enterprise AI Gateway to intercept and inspect all API calls to external models, enforcing inline data redaction and prompt filtering before the payload leaves the network.
2. Configure rate limiting, quota management, and cost-control guardrails centrally at the gateway to prevent denial-of-wallet attacks or runaway autonomous agents from overwhelming API limits.
3. Enforce strict egress allowlisting and tenant-restriction headers via the gateway, ensuring employees and AI agents can only interact with sanctioned, enterprise-provisioned AI workspaces (rather than consumer instances).
4. Maintain an explicit model allowlist at the gateway that maps each approved model to the highest data classification it may receive and to a named approver; disable automatic addition of models from provider catalogs, and route every new or updated model through the AI-GOV-16 change gate before it becomes routable.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
