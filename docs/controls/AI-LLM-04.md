# AI-LLM-04: Implement comprehensive audit logging of AI agent prompts and actions.

**Category:** Applications & Data (Layer 7: Internal LLMs & Agentics)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 8.1  
**NIST CSF Subcategories:** DE.CM  
**Layered with:** AI-NHI-01 (the agent identity that must appear as the actor in delegated actions), AI-LLM-25 (memory writes and recalls are logged actions), AI-LOG-01 (retention, masking, and legal hold for these logs), AI-DET-01 (the detections that consume them)

---

## Details
Detailed Description:
This recommendation involves maintaining comprehensive audit trails of all AI agent activities, including the specific prompts received, the internal reasoning or decision-making steps taken, the tools invoked, and the final outputs or actions executed. These logs serve as a critical observability mechanism for monitoring performance, ensuring regulatory compliance, and facilitating rapid debugging when autonomous systems behave unexpectedly.

Why AI Compounds Risk:
Unlike traditional software that follows static, predictable code, AI agents are non-deterministic and can make autonomous, on-the-fly decisions in dynamic environments. This complexity creates "invisible blind spots" where a single user request can trigger dozens of interconnected tool calls and LLM prompts, making it nearly impossible to diagnose failures, detect bias, or identify security breaches without structured, granular records.

Examples:
1. Deploy a centralized log management platform that uses machine-readable formats (like JSON) to capture timestamps, user context, intent classification, and the full sequence of actions for every agent transaction.
2. Establish graduated logging levels—such as Basic, Detailed, and Audit—to balance operational needs with storage costs, ensuring that high-risk activities are documented with full decision trees and reasoning pathways.
3. Integrate real-time monitoring and alerting systems that scan agent logs for anomalies, such as attempts to access sensitive PII or unauthorized external data sharing, to trigger immediate remediation workflows.
4. When an agent acts on behalf of a signed-in person, record both the human subject and the agent actor on every log entry (an on-behalf-of or actor claim), so that agent actions are never attributed solely to the human and can be filtered, rate-limited, and revoked separately.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
