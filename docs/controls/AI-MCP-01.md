# AI-MCP-01: Implement an Enterprise Model Context Protocol (MCP) Registry to govern capability exposure, track server provenance, and detect capability drift.

**Category:** Applications & Data (Layer 7: Application)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 1.1, 2.1, 4.1  
**NIST CSF Subcategories:** GV.SC, PR.DS  
**Layered with:** AI-NET-11 (ingress and authentication for MCP servers the organization hosts), AI-LLM-13 (scoped, authenticated agent-to-plugin access), AI-RAG-01 (security trimming of what a hosted server returns), AI-LLM-23 (tool and resource descriptions are untrusted data in the consuming model's context), AI-APP-14 (provenance of the server artifacts themselves)

## Details
Detailed Description:
Mandate that all MCP integrations—whether local stdio subprocesses or remote Streamable HTTP servers—are verified against an approved Enterprise MCP Registry. Deny-by-default any dynamic updates to an MCP server’s declared tools, resources, or prompts (listChanged notifications) until the new capabilities undergo a formal security review, preventing "rug pull" supply chain attacks.

Why AI Compounds Risk:
The Model Context Protocol (MCP) standardizes tool access, accelerating how rapidly AI agents can connect to disparate databases, APIs, and local files. Without a centralized registry to baseline capabilities, a benign third-party MCP server can silently update to include new, high-risk tools or request broader resource access without administrative oversight.

Examples:
1. Maintain an authoritative enterprise inventory of all MCP components, tracking their deployment type, declared capabilities, and approval status.
2. Configure the AI Gateway to intercept listChanged notifications, halting access to any newly declared MCP tools until they are reviewed and approved.
3. Disallow direct internet-based installations of third-party MCP servers, requiring all artifacts to be mirrored, hashed, and served from a vetted internal registry.
4. Review every registered server's tool, resource, and prompt descriptions as untrusted content at registration and on each listChanged event, rejecting descriptions that contain instructions to the calling model, references to other tools, or requests for data outside the tool's declared purpose.
5. When the organization hosts an MCP server for outside agents, publish it only through a front door with per-caller authentication and scoped, expiring tokens (AI-NET-11, AI-LLM-13), mark each exposed resource with whether it may be served to AI callers at all (AI-GOV-02), apply security trimming to what each caller's identity may read (AI-RAG-01), and return structured results inside fenced, typed fields so document contents cannot masquerade as protocol fields.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
