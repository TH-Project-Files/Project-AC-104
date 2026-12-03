# AI-APP-02: Monitor employee devices and networks to block the use of unsanctioned or hidden 'Shadow AI' apps.

**Category:** Applications & Data (Layer 7: General Usage & AppSec Defense)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 3-Low  
**CIS v8 Safeguards:** 16.1  
**NIST CSF Subcategories:** PR.DS  
**Layered with:** AI-GOV-03 (the approved catalog this monitoring enforces), AI-GOV-08 (the OAuth consent governance through which notetakers and other AI productivity apps reach calendars and meetings), AI-END-11 (endpoint-hosted AI runtimes and browser extensions), AI-VND-02 (the vendor terms the sanctioned notetaker is held to)  

---

## Details
Detailed Description:
This recommendation focuses on gaining visibility and control over the unauthorized use of artificial intelligence tools, often called Shadow AI, by monitoring corporate endpoints and network traffic. It involves identifying unapproved standalone applications, browser extensions, and hidden AI features within sanctioned software that employees use without IT oversight. By monitoring these access points, organizations can enforce security policies, prevent the input of sensitive data into external models, and mitigate risks related to data residency and compliance.

Meeting assistants are a form of Shadow AI that needs its own attention. An AI notetaker joins a call as a participant, or records from an attendee's device, transcribes everyone present, and stores the recording, transcript, and summary with a third party. One attendee's personal tool therefore captures every other attendee's words, including those of people outside the organization who never agreed to it. Many of these tools connect to the calendar through an OAuth grant, join every meeting on it without being asked each time, and email a summary to all attendees with an invitation to sign up, which is how one installation becomes dozens. The control is to sanction one notetaker under vendor terms, block the rest, and decide in advance which conversations are never recorded by any tool.

Why AI Compounds Risk:
Unlike traditional software, AI models are designed to ingest and process data to generate outputs, and many consumer-grade tools use these inputs for further training, potentially leading to the permanent exposure of proprietary information. The ease of access via browsers and the rapid, often silent, integration of AI features into existing SaaS platforms make it difficult for traditional IT asset management to keep pace. Furthermore, the unpredictable nature of AI outputs and the lack of audit trails for these interactions create significant blind spots for security and compliance teams.

Meeting notetakers add a risk the other tools do not: they capture speech nobody chose to submit. A person who pastes text into a chatbot decides what to paste. A notetaker records the whole conversation (legal advice, personnel and disciplinary matters, health information, incident response calls, negotiations) and turns it into a searchable transcript that is held outside the organization, kept on the vendor's schedule, and open to discovery in litigation. Recording without the consent of every participant is also unlawful in some jurisdictions.

Examples:
1. Deploy Cloud Access Security Brokers (CASB) or intercepting proxies to analyze network traffic and DNS queries for signatures of known AI platforms and APIs.
2. Utilize Endpoint Detection and Response (EDR) or browser monitoring tools to identify locally installed AI agents and browser extensions used for unauthorized tasks like code debugging or document summarization.
3. Implement Data Loss Prevention (DLP) rules that use regex or sensitive data identifiers to block the pasting of confidential information, such as source code or PII, into web-based AI chat interfaces.
4. Control AI notetakers at three points. Restrict user consent for third-party applications that request calendar or meeting-recording permissions (AI-GOV-08). Configure the meeting platform so that unauthenticated and external participants, bots included, wait for the host to admit them, and so that only the sanctioned assistant can record or transcribe. Audit existing OAuth grants and meeting participant lists for known notetaker services, and revoke the ones outside the catalog (AI-GOV-03).
5. Publish a short rule for recorded meetings: which categories are never recorded or transcribed by any tool (legal advice, personnel matters, health information, security incidents), the requirement to announce a recording and obtain consent, how long transcripts are kept, and what a host does when an unknown notetaker joins, which is to remove it and report it.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
