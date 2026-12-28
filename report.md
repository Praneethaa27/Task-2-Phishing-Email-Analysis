# Phishing Email Analysis Report
**Prepared by:** Praneetha  
**Task:** 2  
**Method:** Manual inspection of a synthetic training email

## Objective
Recognize suspicious sender identities, header discrepancies, deceptive links and social engineering.

## Procedure
1. Obtain the included fictional sample and open it in a text editor.
2. Compare From, Reply-To and Return-Path domains.
3. Inspect the simulated Authentication-Results header. For a real message, obtain original headers and optionally use a trusted header analyzer after removing sensitive information.
4. Compare displayed and actual link destinations without opening them.
5. Review urgency, grammar and attachment presence.

## Findings
| Indicator | Evidence | Interpretation |
|---|---|---|
| Sender identity | Account Security, account-alert.example | Generic authority claim; identity not verified |
| Reply-To mismatch | verification.example | Replies go to a different domain |
| Return-Path mismatch | verification.example | Envelope sender differs; not proof by itself |
| SPF | fail (simulated) | Sending host not authorized for envelope domain |
| DKIM | none (simulated) | No DKIM signature reported |
| DMARC | fail (simulated) | No passing aligned authentication reported |
| Link mismatch | account.example vs verification.example | Potential deceptive redirect to credential collection |
| Urgency | Suspension in 24 hours | Pressure to act without checking |
| Grammar | “will be suspend”, “your informations” | Unusual wording |
| Attachments | None | No attachment-related indicator observed |

## Risk assessment
High suspicion based on combined indicators. A likely objective is credential theft, but this is an inference, not a confirmed attack. Authentication failures and domain mismatches alone do not prove phishing.

## Mitigation
Do not click links, reply or disclose credentials. Visit the official service independently, report the email as phishing, and delete or quarantine it according to policy. If credentials were disclosed, change them through the official service and enable MFA.

## Conclusion
The exercise demonstrates sender verification, header interpretation, link inspection and recognition of social engineering. The sample uses reserved example domains and fabricated authentication results. No external analyzer was run and no screenshots are claimed.
