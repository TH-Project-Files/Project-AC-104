# AI-END-01: Harden Script Execution: Restrict script execution (PowerShell/Python/JS) to only digitally signed scripts and enforce allowlists for trusted script paths to block AI-generated droppers.

**Category:** Endpoints (Layer 6: Endpoint Presentation)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 7.1  
**NIST CSF Subcategories:** PR.PS  
**Layered with:** Execution-control chain — this control hardens the script engines (PowerShell/Python/JS signing and path allowlists); AI-END-02 disables macros and embedded document code; AI-END-09 allowlists applications. Intentional defense-in-depth, not duplication. On servers, AI-END-06 contains what this control fails to prevent and AI-END-07 detects files written where nothing should be.  

---

## Details
Detailed Description:
Hardening script execution involves configuring the operating system to only run scripts that have been digitally signed by a trusted authority and limiting execution to specific, pre-approved file paths. This prevents unauthorized or malicious code from running even if it is successfully delivered to an endpoint.

The same principle applies to server workloads, where the script engine is the application runtime itself. A web application should not be able to launch a shell, and a directory that accepts uploads should never execute what it receives. Those two settings remove the step that turns a web-application flaw into command execution and a web shell.

Why AI Compounds Risk:
AI exacerbates this risk by enabling attackers to rapidly generate unique, sophisticated malware droppers and obfuscated scripts that can bypass traditional signature-based antivirus or heuristic detections. Because AI can create endless variations of scripts, relying on reactive detection is insufficient; proactive execution control is required to block these untrusted, AI-generated payloads.

Examples:
1. Configure PowerShell execution policies to AllSigned via Group Policy Objects (GPO) to ensure only scripts signed by the corporate Certificate Authority or trusted vendors can run.
2. Implement application control solutions to enforce an allowlist that restricts script execution to specific, read-only directories like C:\\Program Files\\ where users cannot save AI-generated files.
3. Utilize an endpoint management tool to deploy and manage code-signing certificates to all internal developers, ensuring that custom administrative or automation scripts are signed before deployment to production environments.
4. On application servers, deny the runtime the ability to start a shell or to execute from writable locations: disable command-execution functions in the language runtime where the application does not need them (for example, PHP's disable_functions), confine the service with a mandatory access control profile (SELinux or AppArmor) that forbids spawning shells, serve upload directories as static content with script handling switched off, and deploy application code read-only to the account the application runs as.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
