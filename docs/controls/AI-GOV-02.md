# AI-GOV-02: Implement rigorous Data Classification Mapping and System Agnostic Coverage Policies

**Category:** Governance & People (Layer 0: Governance & System Controls)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 3.2, 3.7  
**NIST CSF Subcategories:** GV.PO, GV.OV  
**Layered with:** AI-LLM-11 (the automated discovery and labeling that applies this scheme, and the enforcement the labels trigger)  

---

## Details
Detailed Description:
This recommendation involves creating a comprehensive framework that identifies, categorizes, and labels data based on its sensitivity (mapping) and applies security controls consistently across all platforms, whether on-premises, in the cloud, or within third-party applications (system-agnostic).

Positioning: This control owns the classification scheme and the policy that maps it to systems. The automated discovery and labeling that applies the scheme across data stores is AI-LLM-11.

Why AI Compounds Risk:
AI exacerbates data risks by requiring massive datasets that are often moved from their original secure contexts, making them harder to track, and by potentially leaking sensitive training data through model outputs or being targeted by new privacy attacks like model inversion.

Examples:
1. Establish a risk-based data governance framework that requires all new data assets to be classified at the point of creation.
2. Map each classification level to the AI systems that may process it, so that the labels can drive automated enforcement (AI-LLM-11), such as blocking the ingestion of "Restricted" files into generative AI corporate copilots.
3. Establish a unified policy engine that applies consistent security tags and encryption requirements to data regardless of its format (structured vs. unstructured) or where it resides, ensuring compliance with standards like GDPR or HIPAA.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
