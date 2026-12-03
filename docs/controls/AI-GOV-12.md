# AI-GOV-12: Deploy targeted deepfake and synthetic media detection tooling for high-risk workflows (rather than an org-wide mandate)

**Category:** Governance & People (Layer 0: Governance & System Controls)  
**Implementation Group:** IG 3  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 14.1, 17.1  
**NIST CSF Subcategories:** PR.AT, RS.MA  
**Layered with:** AI-GOV-09 (the governing protocol this tooling supports), AI-USR-04 and AI-USR-05 (the human challenge-response and liveness checks the tooling backs up), AI-AUTH-06 (identity proofing before a credential is first issued, the workflow in Example 4), AI-USR-09 (out-of-band confirmation, which does not depend on detection succeeding)  

---

## Details
Detailed Description:
Implement deepfake and synthetic media detection tooling for targeted, high-risk workflows (e.g., executive communications, high-value financial transfers, high-privilege helpdesk requests, and remote hiring and identity proofing). *Maturity Note:* This is designed as a targeted, localized control rather than an organization-wide mandate; a mature organization focuses this tooling specifically where synthetic media poses the highest fraud or reputational risk.

Why AI Compounds Risk:
Generative AI allows threat actors to clone voices (audio deepfakes) with just a few seconds of sample audio, and generate highly convincing synthetic video of key personnel. This technology is actively used to bypass helpdesk voice verification, authorize fraudulent wire transfers (Business Email Compromise via voice/video), and fabricate executive statements for extortion or market manipulation. Because humans can no longer reliably distinguish high-quality deepfakes from reality, specialized technical detection is required for critical validation checkpoints.

Real-time face and voice substitution also carries a fabricated identity through a live video interview or an identity-proofing session. The same tooling therefore belongs wherever the organization first decides that a remote person is who they claim to be, not only where it checks a request from someone it already knows.

Examples:
1. Deploy specialized deepfake and liveness detection software for the IT helpdesk to use when verifying identity for high-privilege account resets or MFA bypass requests.
2. Integrate third-party deepfake analysis APIs into the financial approval workflow to automatically scan voicemail, recorded requests, or teleconferencing streams for synthetic artifacts before processing high-value wire transfers.
3. Establish an incident response playbook that includes access to a specialized digital forensics service or a commercial deepfake-detection platform, enabling PR and Legal teams to rapidly verify the authenticity of suspicious media during a brand crisis.
4. Add deepfake and injection-attack detection to remote hiring and onboarding: analyze video interviews for real-time face or voice substitution and for a virtual camera standing in for a physical one, and run the same checks on the identity-proofing session in which a new hire's first credential is issued (AI-AUTH-06).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
