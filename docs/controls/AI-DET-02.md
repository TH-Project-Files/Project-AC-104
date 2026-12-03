# AI-DET-02: Detect and automatically contain AI-driven intrusions at machine speed: alert on command bursts from application runtimes, retried steps, internal relays, and bulk data reads, and isolate the workload before a person reviews.

**Category:** Governance & People (Layer 0: Governance & System Controls (Detection & Response))  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 13.1, 13.2, 13.7  
**NIST CSF Subcategories:** DE.CM, DE.AE, RS.MI  
**Layered with:** AI-DET-01 (detections for attacks on AI systems; the two share the SIEM and SOAR pipeline), AI-END-06 (executes the automatic containment these detections trigger on servers), AI-END-04 (the server telemetry they depend on), AI-NHI-01 (baselines for application and database accounts), AI-GOV-11 (the response procedure that runs once a workload is contained), AI-APP-03 (tarpits and decoy responses at the web tier), AI-DEF-01 (AI triage agent consuming these alerts)  

## Details
Detailed Description:
Build detections and automatic containment for intrusions carried out with AI tooling against conventional systems: servers, application workloads, and databases. Agentic offensive frameworks chain application access, command execution, credential use, and lateral movement in one workflow. The techniques are familiar; what identifies them is tempo and iteration. Detections must therefore key on behavior a human operator rarely produces — an application runtime (a web server, PHP, Java, Node.js) spawning shells, dozens of distinct commands in a minute, a failed step retried with small changes, a route rebuilt minutes after a connection is blocked — and on combinations across tactics, because discovery, credential access, movement, and collection overlap instead of arriving in sequence. A rejected login or a blocked connection is not the end of an attempt; it predicts the next variation. Because data has been reached within minutes of the first command in reported cases, the response to a high-confidence detection is an automatic containment action, not a ticket: the playbook isolates the workload first and a person reviews afterward.

Minimum Telemetry Sources:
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

Containment Primitive:
- Isolate affected servers and application workloads, and suspend the application's service and database accounts

Why AI Compounds Risk:
Offensive frameworks with agent planning and tool execution run the loop of try, read the result, adjust, and retry faster than an analyst can read the first alert: in intrusions reported publicly in late 2026, customer records were being queried about seven minutes after the first command, and web shells were on three more servers within thirteen. Speed does not make the activity invisible — iteration and duplicated effort leave a larger footprint than a careful human operator does — but an alert that waits for triage arrives after the objective has been met.

Examples:
1. Alert, and automatically isolate the workload, when an application runtime spawns a shell and the same context then reads credential files or issues a burst of distinct commands. Treat the combination as high confidence; either signal alone goes to triage. Scope the investigation to every host reachable from the affected application, because the first alert is rarely the earliest activity.
2. Plant decoys where an iterating intruder will find them: credentials in application configuration that no legitimate process uses, a decoy record or table in the database, and a decoy host on the server network. Any use is a high-confidence detection wired to the same containment playbook. (Tarpits and decoy responses at the web tier belong to AI-APP-03.)
3. Detect the workaround, not only the block: alert when a server starts listening on a new port, relays connections for a peer, or reaches the internet through another server shortly after its own outbound connection was denied by AI-NET-02 egress filtering.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
