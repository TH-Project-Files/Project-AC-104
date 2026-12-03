# AI-APP-17: Govern AI meeting notetakers and recording assistants: sanction one, block the rest at the consent and meeting-platform layers, and define which conversations are never recorded.

**Category:** Applications & Data (Layer 7: General Usage & AppSec Defense)  
**Implementation Group:** IG 1  
**Aggregate Risk Level:** 2-Medium  
**CIS v8 Safeguards:** 2.3, 3.3  
**NIST CSF Subcategories:** PR.DS, GV.PO  
**Layered with:** AI-APP-02 (network and endpoint monitoring for other Shadow AI, which does not see a notetaker that joins from its vendor's cloud), AI-GOV-03 (the approved catalog the sanctioned notetaker is listed in), AI-GOV-08 (the OAuth consent governance through which notetakers reach calendars and meetings), AI-VND-02 (the vendor terms the sanctioned notetaker is held to), AI-LOG-01 (retention and legal hold for the transcripts)  

## Details
Detailed Description:
Control which AI assistants may join, record, and transcribe the organization's meetings. An AI notetaker joins a call as a participant, or records from an attendee's device, transcribes everyone present, and stores the recording, transcript, and summary with a third party. One attendee's personal tool therefore captures every other attendee's words, including those of people outside the organization who never agreed to it. Many of these tools connect to the calendar through an OAuth grant, join every meeting on it without being asked each time, and email a summary to all attendees with an invitation to sign up, which is how one installation becomes dozens. The control is to sanction one notetaker under vendor terms, block the rest, and decide in advance which conversations are never recorded by any tool.

Why AI Compounds Risk:
Meeting notetakers capture speech nobody chose to submit. A person who pastes text into a chatbot decides what to paste. A notetaker records the whole conversation (legal advice, personnel and disciplinary matters, health information, incident response calls, negotiations) and turns it into a searchable transcript that is held outside the organization, kept on the vendor's schedule, and open to discovery in litigation. Recording without the consent of every participant is also unlawful in some jurisdictions.

Examples:
1. Control AI notetakers at three points. Restrict user consent for third-party applications that request calendar or meeting-recording permissions (AI-GOV-08). Configure the meeting platform so that unauthenticated and external participants, bots included, wait for the host to admit them, and so that only the sanctioned assistant can record or transcribe. Audit existing OAuth grants and meeting participant lists for known notetaker services, and revoke the ones outside the catalog (AI-GOV-03).
2. Publish a short rule for recorded meetings: which categories are never recorded or transcribed by any tool (legal advice, personnel matters, health information, security incidents), the requirement to announce a recording and obtain consent, how long transcripts are kept, and what a host does when an unknown notetaker joins, which is to remove it and report it.

---
*Part of the Argus Centurion (AC-104) Open Source Security Framework.*
