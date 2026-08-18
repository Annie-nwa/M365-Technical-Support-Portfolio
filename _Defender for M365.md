# INVESTIGATION OF M365 MAILBOX COMPROMISE.

**Environment:** Platform: Microsoft 365 (Exchange Online, Azure AD, Defender for Office 365)
				 
				 Users: Corporate staff with Outlook desktop, mobile, and web access
				 
				 Security Controls: Conditional Access policies, Multi-Factor Authentication (MFA) (partially enforced)                     
				 Microsoft Defender for Office 365 (ATP), and Audit logging enabled.

**Tools used:**  Microsoft 365 Security & Compliance Center → Audit logs, mailbox investigation

                 Azure AD Sign-in Logs → Detect suspicious login locations/IPs
				 
                 Exchange Admin Center (EAC) → Check mailbox rules, forwarding settings
				 
                 Microsoft Purview (Compliance portal) → eDiscovery and preservation
				 
                 PowerShell (EXO modules) → Deep inspection and remediation scripts.

## Situation
A user reports missing emails and colleagues receive phishing emails sent from their account.

## Diagnosis
Audit Logs: This showed logins from Unknown locations within minutes (impossible travel).

Azure AD Sign-in Logs: This revealed successful login from an unfamiliar IP without MFA.

Mailbox Rules: There were numerous suspicious forwarding rules created (e.g., “forward all mail to external address”).

Defender Alerts: There were also flagged mass phishing attempts originating from the compromised mailbox.

The mailbox was compromised due to phishing credentials and lack of enforced MFA. The attacker established persistence by creating hidden inbox rules and forwarding sensitive mail externally.

## Resolution
Immediate Actions:

We first blocked the user account in Azure AD.

We forced a password reset with strong complexity.

We revoked active sessions and refresh tokens.

We disabled malicious mailbox rules and forwarding.

Remediation:

Enabled MFA for all accounts (conditional access enforcement).

Reviewed audit logs for data exfiltration.

Ran PowerShell scripts to check for hidden rules across the tenant.

Alerted affected recipients of phishing emails and purged malicious messages using Defender for Office 365 Threat Explorer.
 

Get-InboxRule -Mailbox user@domain.com | Format-Table Name, Description, Enabled

This lists all the inbox rules in the mailbox.

Get-Mailbox -Identity user@domain.com | Select-Object ForwardingSMTPAddress, ForwardingAddress, DeliverToMailboxAndForward

This revealed whether a forwarding setup to forward emails to an external mail address was configured.


## Outcome
The compromised mailbox was secured, and the attacker's access was removed.

No sensitive data confirmed was exfiltrated (based on audit/eDiscovery review).

Organization-wide MFA was enforced to prevent recurrence.

Security awareness training was rolled out to staff.

The incident was documented for compliance and future reference.


