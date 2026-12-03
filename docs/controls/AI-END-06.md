# AI-END-06: Deploy AI-Driven EDR/XDR for behavioral process termination

**Category:** Endpoints (Layer 6: Endpoint Presentation)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 10.1, 10.5  
**NIST CSF Subcategories:** DE.CM, PR.PS  
**Layered with:** AI-DET-01 (the detections for AI-driven intrusions whose containment action this control executes), AI-END-04 (the telemetry both depend on), AI-END-01 (prevents the shell from launching in the first place)  

---

## Details
Detailed Description:
AI-driven Endpoint Detection and Response (EDR) and Extended Detection and Response (XDR) use machine learning and behavioral analysis to monitor system activities in real time. Unlike signature-based tools, these solutions identify suspicious process behaviors—such as unauthorized lateral movement or fileless malware execution—and automatically terminate those processes to contain threats before they can cause damage.

Coverage must include servers and application workloads, Linux included, not only user devices. An intrusion through an internet-facing application begins on a server, where the telling behavior is an application runtime launching a shell. On those systems the agent must run in a mode that blocks or isolates automatically: in reported AI-assisted intrusions, alert-only coverage fired after the operation was already under way.

Why AI Compounds Risk:
AI exacerbates cybersecurity risks because attackers can use it to automate and scale sophisticated threats, such as generating polymorphic malware that evolves to evade traditional defenses or crafting highly convincing, automated phishing campaigns. This increased speed and complexity of attacks reduce the time security teams have to react manually, making automated, AI-driven response a necessity.

Examples:
1. Implement a pilot program by deploying AI-driven agents on a high-risk subset of corporate endpoints, such as executive laptops and servers housing sensitive data, to baseline normal activity before full rollout.
2. Integrate the XDR platform with existing Identity and Access Management (IAM) and network firewalls to ensure that when a behavioral process is terminated, associated user credentials can be automatically suspended and malicious IPs blocked across the entire network.
3. Establish automated response playbooks within the security operations center (SOC) that define specific thresholds for autonomous process termination versus those requiring human-in-the-loop intervention for mission-critical applications.
4. Extend the agent to internet-facing application servers and containers, and set an automatic response for the highest-confidence server behaviors — a web server, PHP, Java, or Node.js process spawning a shell that then reads credential files or opens a reverse connection: terminate the process tree and isolate the host from everything except the management network. Decide in advance which production systems may be isolated without a human, and for those that may not, pre-approve a narrower action such as suspending the application's service account.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
