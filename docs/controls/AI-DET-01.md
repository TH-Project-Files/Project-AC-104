# AI-DET-01: Implement AI-specific detections and SOAR playbooks (prompt injection, runtime jailbreak/content-safety violations, agent/tool abuse, data exfil via AI, connector compromise)

**Category:** Governance & People (Layer 0: Governance & System Controls (Detection & Response))  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 13.1, 13.2  
**NIST CSF Subcategories:** DE.AE, RS.MI  
**Layered with:** AI-GOV-16 (evaluation gates prevent what this control catches at runtime — confirmed detections become new gate test cases), AI-APP-10 (the AI Gateway is the natural inline enforcement point for runtime classifiers), AI-DEF-01 (AI triage agent consuming these alerts), AI-DET-02 (detections and automatic containment for AI-driven intrusions against conventional servers; the two share the SIEM and SOAR pipeline), AI-LLM-04 (the agent audit logs that the behavioral baseline is built from)  

*Note: AI-LLM-14 (behavioral anomaly alerting for AI agent activity) was merged into this control in v1.2.8. It was the agent and tool-abuse detection this control already required.*

## Details
Detailed Description:
Develop and deploy specialized detection rules within your SIEM/XDR and automated playbooks within your SOAR platform that are specifically tuned for AI-related threat vectors. This includes continuous monitoring and automated response mechanisms for LLM prompt injections, autonomous agent/tool abuse, data exfiltration through AI APIs, and the compromise of third-party AI connectors. Agent and tool-abuse detections rest on a behavioral baseline: establish each agent's normal tool invocation sequences, data access patterns, and reasoning steps, and alert in real time when its actions deviate from that baseline or from predefined safety boundaries, before a prompt injection or autonomous drift results in data exfiltration or system damage. This control also owns runtime jailbreak and content-safety detection: deploy inline classifiers (at the AI Gateway or in-application) that score live prompts and model outputs for jailbreak attempts, policy-violating content, and restricted-data disclosure — distinguishing attempted attacks from legitimate edge cases — and route verdicts into the SIEM/SOAR pipelines below. Periodic red teaming (AI-LLM-16) and pre-deployment gates (AI-GOV-16) cannot catch live attacks; this runtime layer is what does.

Minimum Telemetry Sources for AI Detections:
- Runtime jailbreak/content-safety classifier verdicts (inline at the AI Gateway or in-application)
- LLM application gateway logs (or CASB/Proxy logs for external SaaS models)
- Agent runtime audit logs (AI-LLM-04): tool-call sequences, token consumption, restarts, and iteration counts
- OAuth app governance and consent logs
- Identity Provider (IdP) risk and anomaly events
- EDR and DLP telemetry
- DNS and Secure Web Gateway (SWG) logs

Containment Primitives (SOAR Playbook Actions):
To operationalize the response, playbooks should be built around reusable containment primitives:
- Revoke compromised tokens
- Disable rogue or vulnerable OAuth applications
- Block destination categories or malicious domains
- Quarantine phishing or malicious mailbox messages
- Disable specific non-human/agent identities
- Rotate exposed secrets
- Isolate affected endpoints

Why AI Compounds Risk:
Traditional detection rules are designed for standard malware, lateral movement, or SQL injections; they fail to recognize the unique signatures of AI-centric attacks, such as semantic manipulation (prompt injection) or an autonomous agent chaining together authorized API calls in an unauthorized manner. Without AI-specific detections and machine-speed SOAR playbooks, an attacker can hijack an LLM or AI agent to extract sensitive data or pivot into internal networks long before a human analyst identifies the anomalous pattern. Unlike traditional software with coded paths, an agent's behavior changes based on runtime prompts, making malicious actions indistinguishable from normal operations to standard security tools that lack AI-aware behavioral analysis.

Examples:
1. Deploy a runtime jailbreak/content-safety classifier at the AI Gateway that scores every prompt and response inline; block or flag above-threshold interactions, stream verdicts to the SIEM, and feed confirmed attack patterns back into AI-GOV-16's regression test suites.
2. Create a SOAR playbook that automatically isolates an AI agent or revokes its API keys if it begins exhibiting "tool-use drift" (e.g., calling a database query tool it rarely uses or attempting an excessive number of unapproved external web connections).
3. Monitor network egress for sudden spikes in data transfer to known public AI endpoints (e.g., OpenAI, Anthropic APIs) and trigger an automated SOAR response to block the connection and alert the security team of potential AI-driven data exfiltration.
4. Set up threshold-based alerts for technical metrics such as a sudden spike in token consumption, high frequency of agent restarts, or a "max iterations" breach where an agent is stuck in a logic loop.
5. Integrate AI-aware runtime detection that reconstructs the causal chain of events, alerting security teams when a sequence of individually benign actions—like a RAG query followed by a tool call—indicates a developing "escape chain" attack.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
