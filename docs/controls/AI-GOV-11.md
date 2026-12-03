# AI-GOV-11: Develop an AI-specific Incident Response Playbook covering incidents in AI systems and AI-driven intrusions

**Category:** Governance & People (Layer 0: Governance & System Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 15.1, 17.1  
**NIST CSF Subcategories:** GV.PO, GV.OV  
**Layered with:** AI-DET-02 (the detections and automatic containment that start this procedure), AI-GOV-18 (the exercises that rehearse it), AI-APP-11 (the per-application secret list the rotation track uses), AI-END-07 (the baseline recovery is verified against), AI-REC-01 (recovery of AI data stores)  

## Details
Detailed Description:
An AI-specific Incident Response Playbook is a structured guide that establishes step-by-step procedures for detecting, containing, and resolving security events unique to AI systems. Unlike traditional playbooks, it focuses on specialized threats such as prompt injection, model theft, and data poisoning, providing clear protocols for kill switch authority, evidence preservation, and regulatory notification workflows.

The playbook also covers intrusions carried out with AI tooling against any system. These differ from a conventional intrusion in tempo, not technique: stages overlap instead of arriving in order, and a failed step is followed within minutes by a variation. The procedure therefore runs its workstreams in parallel — contain the affected hosts, rotate every secret they could reach, review downstream databases and identity systems, and preserve evidence, all at once — and it defines recovery as verified application state, not the removal of the first artifact found.

Why AI Compounds Risk:
AI exacerbates risk because it compresses attack timelines from hours to minutes, operates at a scale that exceeds human defensive capabilities, and introduces a new attack surface including autonomous agents and complex API connections that traditional security tools are not built to monitor.

Examples:
1. Implement specialized detection by configuring AI Gateway alerts and SIEM correlation rules to monitor for specific threat patterns like jailbreaking and goal hijacking.
2. Define clear containment protocols such as 15-minute windows for activating kill switches or switching to human-in-the-loop mode during active data exfiltration events.
3. Integrate regulatory compliance templates into the playbook to ensure automated reporting for mandates like the EU AI Act or GDPR within required windows.
4. Write the AI-driven intrusion procedure as parallel tracks with named owners that start together on the first high-confidence alert: isolate the workload (pre-authorized, and automatic where AI-DET-02 allows), rotate the application's secrets and revoke its sessions and tokens (AI-APP-11), review the databases, identity systems, and peer servers reachable from it, and capture volatile evidence before cleanup. Scope by reachability from the compromised application, not by the host the alert named.
5. Define recovery by checklist: upload directories, deployed code compared with the release, scheduled tasks, authorized keys, administrator and service accounts, stored code snippets and plugin settings, listeners, and background processes are each verified against a known-good baseline (AI-END-07) before a system returns to service. If exposed credentials were also valid for single sign-on or directory accounts, review their sign-in history and reset them.
6. Set time objectives that match the threat: a target measured in minutes from the first high-confidence detection to containment for internet-facing application servers, reported after every incident and exercise (AI-GOV-18).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
