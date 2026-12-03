# Executive Summary

During a routine Security Operations Center (SOC) investigation at FineGalo, suspicious authentication activities were detected targeting a Microsoft 365 user account. The investigation identified multiple failed login attempts followed by a successful authentication on February 11, 2026, at 6:16:53 PM, indicating a potential account compromise.

Using Microsoft Entra ID sign-in logs, Entra ID audit logs, and Microsoft 365 Unified Audit Logs, the investigation successfully reconstructed the sequence of activities associated with the suspected compromise. Following the initial successful authentication, the first identified application access beyond the Office home page was One Outlook Web, suggesting that the compromised account was subsequently accessed through Microsoft Outlook.

Further analysis revealed several suspicious post-authentication activities, including modifications to the account's authentication security information, a self-service password reset, and the creation of a new inbox rule within Microsoft Exchange. These activities indicate potential attempts by the attacker to maintain access, manipulate account recovery mechanisms, and control or conceal email communications.

The investigation also identified suspicious email activity involving a message titled "URGENT: Approval for new internal VPN Access", raising concerns that the compromised account may have been used to distribute phishing emails to other users within the organization.

The overall findings indicate a suspected Microsoft 365 account compromise involving unauthorized authentication, subsequent manipulation of account security settings, suspicious Exchange operations, and potential internal phishing activity. The incident highlights the security risks associated with compromised cloud identities, particularly in a cloud-first environment where Microsoft Entra ID serves as the primary identity and access management gateway to organizational resources.

Immediate response actions are recommended, including disabling or restricting the affected account, resetting its credentials, revoking active sessions and refresh tokens, reviewing and removing unauthorized authentication methods and inbox rules, and investigating potentially affected recipients of the suspicious email. Additional monitoring of Entra ID sign-in activities and Microsoft 365 audit events is also recommended to identify and prevent further unauthorized access and suspicious activity.
