# AI-AUTH-06: Prove identity before a credential is first issued: verify new employees, contractors, applicants, and vendors against issuer-backed evidence so that a fabricated identity never receives a genuine credential.

**Category:** Identity & Access (Layer 5: Access Session)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 5.1, 6.1  
**NIST CSF Subcategories:** PR.AA  
**Layered with:** AI-USR-11 (possession-factor verification after enrollment, which is only as trustworthy as this first issuance), AI-USR-04 and AI-USR-05 (the challenge-response and liveness checks used in the supervised steps), AI-GOV-12 (deepfake and injection-attack detection tooling for interviews and proofing sessions), AI-USR-13 (verification of supporting documents at their source), AI-AUTH-03 (notification when a new authentication method is added)  

## Details
Detailed Description:
Verify that a person is who they claim to be before the organization creates an account or issues a first credential for them. Every later authentication check, hardware keys included, confirms only that the same person has returned. None of them tests whether that person was real at enrollment, so an identity fabricated before enrollment passes all of them: the credential was handed to the fabricated person.

Identity proofing applies wherever the organization first creates an account or issues a credential for someone it has not met: employees and contractors hired remotely, applicants and customers who enroll online, and new vendors. Proofing means verifying a government identity document against its issuer or through a proofing service that tests for presentation and injection attacks, binding the first credential to the proofed person in a supervised step, and proofing again when a possession factor is lost instead of falling back to knowledge questions.

Why AI Compounds Risk:
Generative AI manufactures people who do not exist. Generative models produce a consistent face, voice, work history, set of references, and identity documents for a synthetic applicant, and real-time face and voice substitution carries that identity through a live video interview. Organizations have hired remote workers who were not who they claimed to be, shipped them equipment, and granted them access through the normal onboarding process; enrollment and benefit systems have been flooded with automated applications from fabricated people. The controls built to stop impersonation of a known person do not apply, because there is no real person to compare against, and every credential issued afterward is genuine.

Examples:
1. Remote Hiring and Onboarding: Prove identity before issuing the first credential to a remote hire or contractor. Verify a government identity document through a proofing service with liveness and injection-attack detection, or in person at an office or a trusted third party; ship equipment only to an address verified against the proofed identity, never to a forwarding address supplied later; and activate the hardware key in a supervised session in which the person on the document is the person on camera.
2. Hiring as an Attack Surface: Hold at least one interview on camera with a liveness challenge (AI-USR-05), confirm references and employment history through contact details found independently of the candidate, and watch for mismatches between the proofed identity and the payroll account, the shipping address, or the location the issued device first connects from. Give new staff limited access until their first weeks of activity match the role.
3. Enrollment at Scale: For applicants, customers, students, and benefit claimants, score new accounts for signs of automation and synthetic identities (the same device, address, phone number, or payment account across many applications; bursts of near-identical applications; documents that fail issuer checks) and require stronger proofing before an account can receive money, credentials, or access to other people's data.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
