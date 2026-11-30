# AI-LLM-26: Treat model output as untrusted at every sink: encode on render, deterministically filter links, images, and markup, and never execute model-relayed instructions without an independent check.

**Category:** Applications & Data (Layer 7: Internal LLMs & Agentics)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 16.1, 16.10, 16.11  
**NIST CSF Subcategories:** PR.PS, PR.DS  
**Layered with:** AI-APP-01 (sanitization of data entering the AI system; this control is the exit side), AI-LLM-23 (boundary markers inside the model's context; this control takes over when output leaves it), AI-LLM-21 (semantic DLP on outputs for data leakage; this control is injection and execution safety), AI-AGT-01 (schema validation of tool calls — the structured-output instance of this control), AI-LLM-12 (the natural-language-to-SQL instance), AI-NET-08 (egress control that blunts image- and link-based exfiltration)  

## Details
Detailed Description:
Everything a model produces is attacker-influenced, because everything the model read may have been. Its output must therefore be handled the way input from an anonymous internet user is handled: encoded at the point of rendering, filtered deterministically before it reaches a browser, a shell, a database, a mail client, or another agent, and never executed on the model's say-so alone. Controls on the way into the model (AI-APP-01, AI-LLM-23) limit how often the model is manipulated; this control limits what a manipulated model can do.

At rendering sinks, model output is encoded for the context it lands in. Markdown and HTML produced by a model are rendered through an allowlist: no scripts, no inline event handlers, no forms, no iframes, and no images or links to hosts outside an approved list — an image tag pointing at an attacker's host is the canonical way a hijacked assistant exfiltrates the conversation, one URL-encoded fragment at a time. Rendering happens in an origin or sandbox that cannot reach the viewer's session.

At execution sinks, a model is never a courier of authority. Statements the model relays from a tool, instructions it extracts from a document, SQL or shell it writes, and tool calls it emits are validated against a schema and an allowlist by deterministic code before anything runs, and the validated artefact — not the model's rendering of it — is what executes. Where output is passed to another agent, it enters that agent's context as untrusted data (AI-LLM-23), not as instructions.

Minimum Requirements for Any Consumer of Model Output:
- Context-appropriate output encoding at every rendering sink, with model-authored HTML and Markdown rendered through an element and attribute allowlist
- Link and image hosts restricted to an approved list; untrusted destinations shown as inert text
- Model-authored pages or widgets rendered in a sandboxed origin that holds no session for the viewer
- Deterministic schema and allowlist validation of every model-produced instruction, query, command, or tool call before execution, with the validated form executed
- No privilege or authority inferred from model text: a model-supplied "approved by", "purpose", or "role" grants nothing
- Output passed between agents labelled and bounded as untrusted data

Why AI Compounds Risk:
Traditional output encoding assumes the application knows what it is rendering; a model does not. It will emit whatever markup, link, or command its context steered it toward, and indirect prompt injection means that context is partly chosen by whoever could get text in front of the model — a web page it browsed, an email it summarized, a document in the retrieval corpus, a tool's error message. The output path is where that influence turns into an effect: script execution in the viewer's browser, exfiltration through an image fetch, a destructive query, or a tool call the user never asked for.

The failure is amplified by trust. Model output looks authoritative, arrives inside an authenticated session, and is often rendered by the same application that holds the user's cookies and tokens, so a single unencoded render is a session compromise rather than a cosmetic bug. Chains of agents compound it again: each agent treats the previous agent's output as a trusted instruction unless something forces it not to, and a courier pattern — the model repeating a privileged statement that a tool produced — lets the executed action diverge from the tool's actual output with nothing deterministic in between to notice.

Examples:
1. Render assistant responses through a Markdown renderer configured with an allowlist (no raw HTML, no `javascript:` or `data:` URLs), rewrite image and link hosts outside the approved list into inert text, and proxy any permitted remote image so the viewer's browser never fetches an attacker-chosen URL.
2. Display model-authored HTML documents and dashboards from a separate origin or a sandboxed iframe without `allow-same-origin`, so the content cannot read the viewer's session, cookies, or storage.
3. Validate every tool call against the tool's JSON schema and an action allowlist in deterministic code, execute the validated object rather than the model's prose, and treat a mismatch between a tool's return value and the model's restatement of it as a failed action, never as a reason to proceed.
4. For generated SQL, shell, or configuration, parse the artefact, check it against a grammar or allowlist (read-only statements, approved commands, permitted paths), and require human approval for anything outside it (AI-AGT-01); never pass the model's string to the interpreter directly.
5. When one agent's output becomes another agent's input, wrap it in the boundary markers of AI-LLM-23 with its provenance, and strip anything that reads as a system instruction or a change to tools or permissions.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
