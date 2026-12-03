# AI-LLM-16: Conduct recurring red-team exercises against internal AI systems.

**Category:** Applications & Data (Layer 7: Internal LLMs & Agentics)  
**Implementation Group:** IG 3  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 16.1  
**NIST CSF Subcategories:** PR.DS  
**Layered with:** AI-GOV-16 (red-team findings become new evaluation-gate test cases), AI-DET-01 (the runtime detection that catches what periodic testing cannot), AI-APP-16 (the same adversarial capability turned on conventional applications)  

*Note: AI-GOV-13 (continuous red teaming against AI defenses) was merged into this control in v1.2.8. The two controls described the same program.*

## Details
Detailed Description:
AI red teaming is a structured, adversarial testing process where security teams simulate real-world attacks to identify vulnerabilities in AI models, data pipelines, and APIs before they can be exploited. This proactive approach goes beyond traditional software testing by focusing on the unique ways AI can misbehave, such as through prompt injection, data poisoning, or model evasion, to ensure the system is resilient and trustworthy.

The program runs continuously as well as in scheduled exercises. Automated adversarial simulations cover AI models, applications, and their surrounding infrastructure, and they are repeated whenever a model or application changes. Unlike traditional time-bound assessments, this provides real-time validation of security controls and adapts to the evolving tactics of attackers.

Why AI Compounds Risk:
AI exacerbates cybersecurity risks because its probabilistic and open-ended nature introduces a larger, more complex attack surface that traditional security tools often miss. Unlike static code, AI systems can be manipulated through natural language (prompt injection), their learning process can be corrupted (data poisoning), and they may inadvertently leak sensitive training data or execute unauthorized actions when integrated with enterprise tools. The rapid evolution of AI models and their integration into agentic systems with execution authority—such as making database queries or tool calls—means that a single successful manipulation can lead to immediate operational or financial harm.

Examples:
1. Implement a policy for continuous automated red teaming by using "red team LLMs" to generate thousands of adversarial prompts at scale to test for jailbreaks and content policy violations.
2. Conduct manual red teaming exercises using diverse security experts to simulate sophisticated "role-playing" or "encoding" attacks that attempt to bypass safety guardrails and access restricted internal information.
3. Perform operational risk assessments on agentic AI by testing whether autonomous agents can be tricked into executing unauthorized financial transactions or database queries through conversational manipulation.
4. Integrate automated red teaming platforms into the CI/CD pipeline to trigger adversarial simulations every time a model is updated or a new software version is deployed, catching regressions before they reach production.
5. Deploy specialized autonomous agents that continuously probe internal AI chatbots and virtual assistants for sensitive data leakage by attempting multi-turn "crescendo" attacks and credential extraction.
6. Establish a dedicated internal "Purple Team" that uses industry-standard threat frameworks to map automated testing results against known adversary behaviors, ensuring that human-led creative testing complements automated scanners to identify complex logic flaws.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
