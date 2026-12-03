# AI-USR-13: Verify documents presented as evidence at their source: confirm invoices, identity documents, credentials, and similar records with the issuer or by cryptographic signature before acting on them.

**Category:** Governance & People (Layer 0: User Facing Controls)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 14.2  
**NIST CSF Subcategories:** PR.AA, PR.AT  
**Layered with:** AI-USR-09 (out-of-band verification of the request itself; this control verifies the evidence attached to it), AI-AUTH-06 (identity documents presented at enrollment), AI-GOV-12 (synthetic media detection tooling for the same workflows), AI-GOV-14 (cryptographic provenance for the organization's own official media and documents)  

## Details
Detailed Description:
A document presented as evidence (an invoice, a letter changing bank details, an identity document, a pay statement, a medical note, an academic transcript, a certificate of insurance) arrives through the same channel as the request it supports and proves nothing about its origin. Where a document supports a high-risk action, such as a payment, an account change, a hire, an admission, or a grant of access, it is confirmed with the party that supposedly issued it, through a channel the organization found independently, or checked against a cryptographic signature or the issuer's own verification service. How genuine a document looks is not evidence.

The work starts from the processes, not the documents: list the business processes that accept a document as proof, and decide for each one how the document is verified before the action proceeds.

Why AI Compounds Risk:
Generative AI has removed the cost and skill of forging documents. A convincing invoice on a real vendor's letterhead, an identity document, a bank statement, or a transcript can be produced in seconds, matched in formatting to a genuine sample, and varied endlessly, and automation can submit them in volume. Visual inspection by staff no longer separates genuine from forged.

Examples:
1. Inventory the processes that accept documents as proof (accounts payable, payroll changes, hiring, admissions and enrollment, benefits, vendor onboarding) and record for each the issuer check required before the action proceeds.
2. Verify a document at its source before acting on it: confirm an invoice or a change of bank details with the vendor contact already on file (never the contact printed on the document), check an academic or professional credential through the issuing institution or its verification service, and confirm an identity document through a proofing service (AI-AUTH-06) instead of by looking at an image of it.
3. Prefer evidence that can be verified cryptographically: accept digitally signed documents and verifiable credentials where issuers offer them, validate the signature automatically on intake, and send unsigned documents that support a payment, an account change, or a grant of access to the out-of-band check. Sign the organization's own official documents so that recipients can do the same (AI-GOV-14).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
