# AI-USR-11: Require Possession-Factor Based Authentication (e.g., hardware tokens, device-bound keys) rather than Knowledge-Based or Voice-Based ID for Service Desk verification and high-risk requests, and prove identity before a credential is first issued.

**Category:** Governance & People (Layer 0: User Facing Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 6.1  
**NIST CSF Subcategories:** PR.AA  
**Layered with:** AI-GOV-09 (the governing protocol of the deepfake defense chain), AI-USR-04 and AI-USR-05 (the challenge-response and liveness checks used in the supervised steps), AI-GOV-12 (deepfake and injection-attack detection tooling for interviews and proofing sessions), AI-USR-09 (confirmation with the issuer when a supporting document is presented), AI-AUTH-03 (notification when a new authentication method is added)  

## Details
Detailed Description:
Shift identity verification for IT Service Desk interactions (e.g., password resets, MFA device additions) and critical financial requests away from knowledge-based factors (passwords, security questions, employee IDs) toward possession-based factors (something the user *has*). This ensures that even if an attacker successfully uses AI to mimic an employee's voice or steal their knowledge factors, they cannot bypass the physical hardware requirement to authorize the action.

A voiceprint is not a possession factor and must not be used as one. Voice-biometric verification, whether on the organization's own service desk line or at a vendor's call center acting for it, can be passed with a cloned voice. It is retired as an authenticator and kept, at most, as one signal among several that never grants access alone.

The chain of possession factors begins when the first one is issued, and that moment needs the same rigor as every later check. An identity that was fabricated before enrollment passes all of them, because the hardware key was handed to the fabricated person. Identity proofing therefore applies wherever the organization first creates an account or issues a credential for someone it has not met: employees and contractors hired remotely, applicants and customers who enroll online, and new vendors. Proofing means verifying a government identity document against its issuer or through a proofing service that tests for presentation and injection attacks, binding the first credential to the proofed person in a supervised step, and proofing again when a possession factor is lost instead of falling back to knowledge questions.

Why AI Compounds Risk:
AI models can instantaneously scrape the internet, cross-reference breach databases, and solve knowledge-based verification questions. AI voice cloning and deepfakes completely defeat traditional knowledge-based identity verification over the phone, making the IT Helpdesk a massive vulnerability for social engineering. A true possession factor is cryptographically or physically bound to the user, making it immune to AI simulation and deepfakes.

The same tools also manufacture people who do not exist. Generative models produce a consistent face, voice, work history, set of references, and identity documents for a synthetic applicant, and real-time face and voice substitution carries that identity through a live video interview. Organizations have hired remote workers who were not who they claimed to be, shipped them equipment, and granted them access through the normal onboarding process; enrollment and benefit systems have been flooded with automated applications from fabricated people. The controls built to stop impersonation of a known person do not apply, because there is no real person to compare against, and every credential issued afterward is genuine.

Examples:
1. IT Service Desk Verification: When a user calls the helpdesk for a password reset or to register a new MFA device, the agent must verify their identity by sending a secure push notification or OTC to the user's pre-registered manager or an existing, trusted corporate device, rather than asking for their date of birth.
2. High-Value Financial Transfers: Enforce an out-of-band verification tool that sends a One-Time Code (OTC) or cryptographic push notification to a pre-registered personal mobile device before allowing a wire transfer.
3. Infrastructure Changes: Enforce FIDO2/WebAuthn hardware security keys (e.g., YubiKeys) for all privileged IT administrators and executives before allowing high-risk infrastructure changes.
4. Remote Hiring and Onboarding: Prove identity before issuing the first credential to a remote hire or contractor. Verify a government identity document through a proofing service with liveness and injection-attack detection, or in person at an office or a trusted third party; ship equipment only to an address verified against the proofed identity, never to a forwarding address supplied later; and activate the hardware key in a supervised session in which the person on the document is the person on camera.
5. Hiring as an Attack Surface: Hold at least one interview on camera with a liveness challenge (AI-USR-05), confirm references and employment history through contact details found independently of the candidate, and watch for mismatches between the proofed identity and the payroll account, the shipping address, or the location the issued device first connects from. Give new staff limited access until their first weeks of activity match the role.
6. Enrollment at Scale: For applicants, customers, students, and benefit claimants, score new accounts for signs of automation and synthetic identities (the same device, address, phone number, or payment account across many applications; bursts of near-identical applications; documents that fail issuer checks) and require stronger proofing before an account can receive money, credentials, or access to other people's data.
7. Voice Biometrics: Remove voiceprint verification as an authenticator wherever the organization or a vendor acting for it accepts one, replace it with a push to an enrolled device or a hardware key, and confirm in vendor reviews that outsourced service desks and call centers have done the same.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
