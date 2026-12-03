# AI-END-12: Deploy Runtime Exploit Prevention to protect systems during the gap between a vulnerability becoming known and its patch being applied.

**Category:** Endpoints (Layer 6: Endpoint Presentation)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 1-High  
**CIS v8 Safeguards:** 10.5  
**NIST CSF Subcategories:** PR.PS  
**Layered with:** AI-END-03 (the emergency patching whose gap this control covers; it is a compensating control, not a replacement), AI-END-06 (behavioral EDR that terminates what gets past exploit mitigation), AI-END-09 (application allowlisting, which limits what a successful exploit can run), AI-END-10 (the scanning that identifies which systems are exposed)  

## Details
Detailed Description:
Deploy runtime exploit prevention on systems that cannot be patched the moment a fix is released: inline memory protection and binary-level exploit mitigation that block the exploitation technique instead of the specific vulnerability. This protects legacy and highly critical systems during the gap between a vulnerability becoming known and its patch being applied. It is a compensating control for that gap, not a replacement for patching (AI-END-03).

Why AI Compounds Risk:
The release of frontier vulnerability-discovery models has triggered a "patch tidal wave," uncovering decades of hidden flaws (e.g., memory safety bugs) and collapsing the exploit window from weeks to minutes. When exploitation can begin before a patch can be tested and deployed, the systems that cannot be patched at once, such as legacy platforms and production services that need a maintenance window, are exposed for the whole gap unless the exploit technique itself is blocked at runtime.

Examples:
1. Runtime Exploit Prevention: Deploy inline memory protection and binary-level exploit mitigation to protect legacy or highly critical systems during the gap when a patch is released but cannot be instantly applied without breaking production.
2. Coverage Check: List the systems that cannot take an emergency patch within the AI-END-03 clock, and confirm that exploit mitigation is enabled and in blocking mode on each of them.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
