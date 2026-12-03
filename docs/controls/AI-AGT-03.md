# AI-AGT-03: Implement Distributed Tracing (e.g., OpenTelemetry) across multi-agent workflows for end-to-end explainability.

**Category:** Applications & Data (Layer 7: Internal LLMs & Agentics)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 8.1, 8.5, 16.1  
**NIST CSF Subcategories:** DE.CM, AU.AU  
**Layered with:** AI-LLM-04 (the per-agent audit log whose records these traces connect end to end)  

## Details
Detailed Description:
Instrument all agentic applications with distributed tracing standards. Generate unique request identifiers for every user prompt and propagate these IDs through all resulting sub-agent spawns, tool invocations, and memory retrievals.

Why AI Compounds Risk:
When agents delegate tasks to other agents (multi-agent coordination), standard application logging loses the thread of execution. Without distributed tracing, it is impossible to reconstruct the provenance chain from a final action back to the original user input, making root cause analysis and regulatory explainability impossible during an incident.

Examples:
1. Implement OpenTelemetry to capture timing and dependency information across agent boundaries.
2. Link each span to the decision record kept under AI-LLM-04 (the intermediate reasoning steps and the tool selected), and attach the specific chunks of retrieved RAG context as span attributes, so that a complete decision history can be read along the trace.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
