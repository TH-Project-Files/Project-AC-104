# AI-END-07: Utilize File Integrity Monitoring (FIM) for critical OS files

**Category:** Endpoints (Layer 6: Endpoint Presentation)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 4.1  
**NIST CSF Subcategories:** PR.PS  
**Layered with:** AI-END-01 (prevents execution from the locations this control watches), AI-DET-01 (correlates these changes with application-origin shell activity), AI-GOV-11 (the recovery verification that relies on this baseline)  

---

## Details
Detailed Description:
File Integrity Monitoring (FIM) is a security process that validates the integrity of critical operating system and application files by comparing their current state against a known, trusted baseline. It uses cryptographic hashes to detect unauthorized creations, deletions, or modifications to file content, permissions, and attributes, triggering alerts for security teams to investigate potential tampering or corruption.

On servers, the monitored set must include the places an intruder writes in order to stay: SSH authorized_keys files, sudoers, crontabs and systemd units, web roots and upload directories, and — for content-management systems — the stored code snippets, plugin settings, and administrator accounts kept in the application's own database.

Why AI Compounds Risk:
AI exacerbates the risk to critical files by enabling more sophisticated, automated, and stealthy cyberattacks that can occur at a scale and speed traditional manual monitoring cannot match. AI-driven malware can use advanced techniques to obfuscate attacks or compromise privileged accounts, while the rapid deployment of complex AI systems themselves can create new security gaps and unintended configuration changes that increase the overall attack surface.

Examples:
1. Implement FIM by deploying a centralized security platform, such as an EDR or SIEM solution, to automatically scan and establish cryptographic baselines for all core OS directories and registry keys.
2. Define granular monitoring policies that distinguish between expected administrative updates and anomalous changes, using automated "who-data" attribution to identify the specific user or process responsible for every modification.
3. Integrate FIM alerts with an automated Incident Response or SOAR workflow to immediately quarantine compromised endpoints or roll back unauthorized changes to a secure state.
4. Monitor persistence locations on Linux application servers and alert on any change made outside the deployment pipeline: authorized_keys, sudoers and sudoers.d, user and system crontabs, systemd units, shell profiles, and new script files in web roots or upload directories. After an incident, use the same baseline to confirm recovery — removing one web shell does not establish that the host is clean.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
