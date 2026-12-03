# AI-DET-01: Implement AI-specific detections and SOAR playbooks for attacks on AI systems (prompt injection, runtime jailbreak/content-safety violations, agent/tool abuse, data exfil via AI, connector compromise) and for AI-driven intrusions at machine speed (command bursts from application runtimes, retried steps, internal relays, bulk data reads)

**Category:** Governance & People (Layer 0: Governance & System Controls (Detection & Response))  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 13.1, 13.2  
**NIST CSF Subcategories:** DE.AE, RS.MI  
**Layered with:** AI-GOV-16 (evaluation gates prevent what this control catches at runtime — confirmed detections become new gate test cases), AI-APP-10 (the AI Gateway is the natural inline enforcement point for runtime classifiers), AI-DEF-01 (AI triage agent consuming these alerts), AI-END-06 (executes the automatic containment these detections trigger on servers), AI-END-04 (the server telemetry they depend on), AI-NHI-01 (baselines for application and database accounts), AI-GOV-11 (the response procedure that runs once a workload is contained), AI-APP-03 (tarpits and decoy responses at the web tier)  

## Details
Detailed Description:
Develop and deploy specialized detection rules within your SIEM/XDR and automated playbooks within your SOAR platform that are specifically tuned for AI-related threat vectors. This includes continuous monitoring and automated response mechanisms for LLM prompt injections, autonomous agent/tool abuse, data exfiltration through AI APIs, and the compromise of third-party AI connectors. This control also owns runtime jailbreak and content-safety detection: deploy inline classifiers (at the AI Gateway or in-application) that score live prompts and model outputs for jailbreak attempts, policy-violating content, and restricted-data disclosure — distinguishing attempted attacks from legitimate edge cases — and route verdicts into the SIEM/SOAR pipelines below. Periodic red teaming (AI-GOV-13, AI-LLM-16) and pre-deployment gates (AI-GOV-16) cannot catch live attacks; this runtime layer is what does.

The control has a second half: detections for intrusions carried out with AI tooling against conventional systems. Agentic offensive frameworks chain application access, command execution, credential use, and lateral movement in one workflow. The techniques are familiar; what identifies them is tempo and iteration. Detections must therefore key on behavior a human operator rarely produces — an application runtime (a web server, PHP, Java, Node.js) spawning shells, dozens of distinct commands in a minute, a failed step retried with small changes, a route rebuilt minutes after a connection is blocked — and on combinations across tactics, because discovery, credential access, movement, and collection overlap instead of arriving in sequence. A rejected login or a blocked connection is not the end of an attempt; it predicts the next variation. Because data has been reached within minutes of the first command in reported cases, the response to a high-confidence detection is an automatic containment action, not a ticket: the playbook isolates the workload first and a person reviews afterward.

Minimum Telemetry Sources for AI Detections:
- Runtime jailbreak/content-safety classifier verdicts (inline at the AI Gateway or in-application)
- LLM application gateway logs (or CASB/Proxy logs for external SaaS models)
- OAuth app governance and consent logs
- Identity Provider (IdP) risk and anomaly events
- EDR and DLP telemetry
- DNS and Secure Web Gateway (SWG) logs
- Process, file, and network telemetry from servers and application workloads, not only user endpoints (AI-END-04, AI-END-06)
- Database audit logs for application and service accounts

Minimum Detections for AI-Driven Intrusions:
- A shell or interpreter launched by an application runtime or network service, especially in labelled or piped command batches
- Bursts of distinct commands from one application context (for example, 20 or more in a minute), and repeats of a failed step with small variations
- Reads of credential, key, session, and backup files from an application context, followed by use of what was read
- An application or service account whose database activity leaves its baseline: counting, sampling, and joining whole tables (AI-NHI-01)
- A server that opens an unexpected listener, forwards traffic for its peers, or probes the internal network
- Uploads from a server to public webhook, paste, or notification services
- Any touch of a decoy: a planted credential, a honeytoken record, or a decoy host

Containment Primitives (SOAR Playbook Actions):
To operationalize the response, playbooks should be built around reusable containment primitives:
- Revoke compromised tokens
- Disable rogue or vulnerable OAuth applications
- Block destination categories or malicious domains
- Quarantine phishing or malicious mailbox messages
- Disable specific non-human/agent identities
- Rotate exposed secrets
- Isolate affected endpoints
- Isolate affected servers and application workloads, and suspend the application's service and database accounts

Why AI Compounds Risk:
Traditional detection rules are designed for standard malware, lateral movement, or SQL injections; they fail to recognize the unique signatures of AI-centric attacks, such as semantic manipulation (prompt injection) or an autonomous agent chaining together authorized API calls in an unauthorized manner. Without AI-specific detections and machine-speed SOAR playbooks, an attacker can hijack an LLM or AI agent to extract sensitive data or pivot into internal networks long before a human analyst identifies the anomalous pattern.

The same compression applies to attacks carried out by AI. Offensive frameworks with agent planning and tool execution run the loop of try, read the result, adjust, and retry faster than an analyst can read the first alert: in intrusions reported publicly in late 2026, customer records were being queried about seven minutes after the first command, and web shells were on three more servers within thirteen. Speed does not make the activity invisible — iteration and duplicated effort leave a larger footprint than a careful human operator does — but an alert that waits for triage arrives after the objective has been met.

Examples:
1. Deploy a runtime jailbreak/content-safety classifier at the AI Gateway that scores every prompt and response inline; block or flag above-threshold interactions, stream verdicts to the SIEM, and feed confirmed attack patterns back into AI-GOV-16's regression test suites.
2. Create a SOAR playbook that automatically isolates an AI agent or revokes its API keys if it begins exhibiting "tool-use drift" (e.g., calling a database query tool it rarely uses or attempting an excessive number of unapproved external web connections).
3. Monitor network egress for sudden spikes in data transfer to known public AI endpoints (e.g., OpenAI, Anthropic APIs) and trigger an automated SOAR response to block the connection and alert the security team of potential AI-driven data exfiltration.
4. Alert, and automatically isolate the workload, when an application runtime spawns a shell and the same context then reads credential files or issues a burst of distinct commands. Treat the combination as high confidence; either signal alone goes to triage. Scope the investigation to every host reachable from the affected application, because the first alert is rarely the earliest activity.
5. Plant decoys where an iterating intruder will find them: credentials in application configuration that no legitimate process uses, a decoy record or table in the database, and a decoy host on the server network. Any use is a high-confidence detection wired to the same containment playbook. (Tarpits and decoy responses at the web tier belong to AI-APP-03.)
6. Detect the workaround, not only the block: alert when a server starts listening on a new port, relays connections for a peer, or reaches the internet through another server shortly after its own outbound connection was denied by AI-NET-02 egress filtering.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
