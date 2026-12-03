# AI-DLK-03: Implement Zero-Trust segmentation to prevent lateral movement

**Category:** Networking (Layer 2: Data Link)  
**Implementation Group:** IG 2  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 12.1, 13.4  
**NIST CSF Subcategories:** PR.IR, DE.CM  
**Layered with:** AI-AGT-02 (the same segmentation applied to agent-to-agent communication), AI-NET-02 (egress filtering, which a relay through a peer defeats unless this control holds inside the tier), AI-DET-02 (detects relays, new listeners, and internal probing)  

---

## Details
Detailed Description:
Zero-Trust segmentation, or microsegmentation, divides a network into small, isolated zones to stop threats from spreading laterally by requiring strict identity verification and authorization for every access request, regardless of whether the user is inside or outside the network perimeter.

Segmentation must hold inside a tier as well as between tiers. Servers that do the same job rarely need to talk to each other, yet a flat application tier lets one compromised server reach its peers' web endpoints, SSH, and upload handlers, and lets any of them act as a relay for the others. Database and directory services should accept connections only from the specific hosts and accounts that need them.

Why AI Compounds Risk:
AI exacerbates lateral movement risk by enabling attackers to automate discovery, operate in parallel, and compress attack timelines from months to minutes, allowing them to exploit vulnerabilities and move through a network faster than traditional security teams can react.

In AI-assisted intrusions reported in late 2026, the operation placed web shells on three peer servers within thirteen minutes through an upload handler on a neighbouring application, and rebuilt its outbound path through a peer within minutes of being blocked.

Examples:
1. Use software-defined networking (SDN) or next-generation firewalls (NGFW) to create granular micro-perimeters around specific application workloads, ensuring that a breach in one zone does not grant access to others.
2. Implement identity-based access control and multi-factor authentication (MFA) to verify the authenticity of every digital interaction based on user identity and device posture rather than static network location.
3. Deploy AI-powered segmentation platforms to automatically discover application behaviors and generate precise, real-time security policies that adapt as cloud and hybrid environments grow.
4. Deny server-to-server traffic within an application tier by default — peer web ports, SSH, and file-transfer paths — and permit only named flows such as an application server to its own database. Restrict each database listener to the application hosts that use it, and SSH to a management network or bastion.
5. Treat a server relaying traffic for another as a segmentation failure: after blocking a host's outbound path, verify that it cannot reach the internet through a peer, and alert on new listeners and forwarded connections between servers (AI-DET-02).

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
