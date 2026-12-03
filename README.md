# business-email-compromise
# Business Email Compromise: Incident Response (INC-1042)

**Severity:** SEV-1 (Critical)  **Status:** Closed  **Account:** m.ortiz (Finance)
*Fictional company (Riverbend). Completed as part of the Transition to Cyber 8-Week SOC program.*

## Scenario
An attacker got into a Finance user's mailbox through an MFA fatigue attack. They read 412 files, added a hidden rule that forwarded company mail outside the organization, and sent a phishing email to 14 internal inboxes. I worked the incident through all six phases of NIST SP 800-61.

## Preparation
These controls were already in place before the incident:
- Incident response plan approved by leadership and tested in a tabletop exercise
- A business email compromise playbook to follow step by step
- A SIEM collecting email, sign-in and file server logs
- An on-call roster with Legal, Privacy, IT and leadership contacts

## Detection and Analysis
- Called the user on her desk phone, not by email, in case the attacker was reading her mailbox
  - She confirmed she did not create the forwarding rule
  - She admitted approving an MFA prompt "to make them stop," which confirmed an **MFA fatigue attack**
- Searched all SIEM logs for the attacker IP (203.0.113.45)
  - Activity was limited to m.ortiz: 1 sign-in, 1 mailbox rule created, **412 files read**
  - No other accounts were affected, so the scope was contained to one user
- Set severity with the company's policy matrix: confirmed attacker + Confidential data = **SEV-1**
  - Policy requires notifying Legal within 1 hour, so the privacy review started right away

## Containment
- Exported the mailbox audit log **before** making changes, recorded its SHA-256 hash and stored it in the evidence locker (chain of custody)
- Revoked all sessions and reset the password to lock the attacker out
- Deleted the malicious forwarding rule ("archive") so mail stopped leaving the company
- Blocked the attacker IP at the firewall and in sign-in policy under emergency change ticket CHG-2310

## Eradication
- Purged the phishing email from all 14 inboxes (13 recipients never opened it)
- Checked every mailbox for other hidden rules and found none
- Switched the user to MFA with number matching, which stops push-spam attacks

## Recovery
- Gave the user her account back with a new password and the stronger MFA
- Added the account to a SIEM watchlist for 30 days, alerting on any new mailbox rule or sign-in from a new country

## Post-Incident Activity
**Root cause:**
- MFA push notifications without number matching, which left the user open to MFA fatigue
- External mail forwarding allowed by default

**Actions:**
- Held a lessons-learned review
- Closed the incident and handed it off to GRC to track notification requirements and the corrective action plan

## Recommendations
- Turn on number matching for MFA across the whole organization
- Block automatic external forwarding by default
- Alert on new inbox rules that forward mail or move it to hidden folders
- Train staff to report unexpected MFA prompts instead of approving them

## Skills Demonstrated
SIEM log analysis, alert triage, email security, evidence preservation and chain of custody, severity classification, incident response (NIST 800-61), change management, GRC handoff
