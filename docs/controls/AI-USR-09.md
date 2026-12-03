# AI-USR-09: Implement Out-of-Band/Verbal Verification for high-risk financial/data actions and for the documents presented to support them

**Category:** Governance & People (Layer 0: User Facing Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 6.3, 6.4, 6.5  
**NIST CSF Subcategories:** PR.AA, PR.IR  
**Layered with:** AI-USR-11 (possession-factor verification and identity proofing), AI-USR-04 (challenge-response for urgent voice and video requests), AI-GOV-12 (synthetic media detection tooling for the same workflows), AI-GOV-14 (cryptographic provenance for the organization's own official media and documents), AI-AUTH-03 (out-of-band notification of account changes)  

---

## Details
Detailed Description:
Out-of-band verification is a security process that requires two separate and independent communication channels to validate a user's identity or a specific high-risk request. By moving the verification away from the primary channel (like an email or web portal) to a secondary one (like a known phone number or a dedicated app), organizations ensure that an attacker must compromise two unconnected systems simultaneously to succeed.

The same rule applies to documents. A document presented as evidence (an invoice, a letter changing bank details, an identity document, a pay statement, a medical note, an academic transcript, a certificate of insurance) arrives through the primary channel and proves nothing about its origin. Where a document supports a high-risk action, it is confirmed with the party that supposedly issued it, through a channel the organization found independently, or checked against a cryptographic signature or the issuer's own verification service. How genuine a document looks is not evidence.

Why AI Compounds Risk:
AI exacerbates this risk by enabling sophisticated social engineering through high-quality deepfake audio and video that can impersonate executives or colleagues with near-perfect accuracy. Generative AI also allows attackers to create hyper-personalized, convincing phishing emails at scale, increasing the likelihood that employees will trust fraudulent instructions if they rely on a single communication channel.

Generative AI has also removed the cost and skill of forging documents. A convincing invoice on a real vendor's letterhead, an identity document, a bank statement, or a transcript can be produced in seconds, matched in formatting to a genuine sample, and varied endlessly, and automation can submit them in volume. Visual inspection by staff no longer separates genuine from forged.

Examples:
1. Require a secondary verbal confirmation via a known, pre-verified phone number for any wire transfer or change to vendor payment details initiated via email.
2. Implement automated push notifications through a secure mobile authentication app that requires biometric approval (like facial or fingerprint recognition) for any high-risk data access or administrative account changes.
3. Establish a dual-approval mandate where one employee initiates a sensitive financial action in the primary system and a second authorized employee must verify and approve it through a separate, out-of-band communication method.
4. Verify a document at its source before acting on it: confirm an invoice or a change of bank details with the vendor contact already on file (never the contact printed on the document), check an academic or professional credential through the issuing institution or its verification service, and confirm an identity document through a proofing service (AI-USR-11) instead of by looking at an image of it.
5. Prefer evidence that can be verified cryptographically: accept digitally signed documents and verifiable credentials where issuers offer them, validate the signature automatically on intake, and send unsigned documents that support a payment, an account change, or a grant of access to the out-of-band check. Sign the organization's own official documents so that recipients can do the same (AI-GOV-14).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
