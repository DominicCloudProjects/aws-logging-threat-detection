# SOC 2 Control Mapping

This is a learning project. The mapping shows which SOC 2 Trust Services Criteria each control is designed to support. It is not an audit, and the environment is not SOC 2 compliant or attested.

Scope: security logging, monitoring, and alerting (Common Criteria CC6 and CC7) for a single AWS account.

## Mapping

| Criterion | What it addresses | Control implemented | Evidence |
|---|---|---|---|
| CC6.1 | Logical access security and protection of information assets | Log archive bucket with Block Public Access and a policy that lets only this trail write; log files encrypted with a KMS key | `log-bucket-block-public-access.png`, `log-bucket-encryption.png`, `log-bucket-versioning.png`, `log-bucket-policy.png`, `log-object-kms-encryption.png`, `cloudtrail-kms-key.png` |
| CC6.7 | Protecting information in transit | Bucket policy denies any request that does not use TLS | `policies/log-bucket-policy.json` |
| CC7.1 | Detection of changes and vulnerabilities | GuardDuty enabled for continuous threat detection; alert on trail configuration changes | `guardduty-enabled.png`, `eventbridge-rule-trail-tampering.png` |
| CC7.2 | Monitoring for anomalies and security events | Multi-Region CloudTrail with log file validation; GuardDuty findings, tampering, console sign-in, and root sign-in rules, each tested | `cloudtrail-trail-settings.png`, `cloudtrail-event-history-root-consolelogin.png`, `eventbridge-rule-root-signin-us-east-2.png`, `detection-test-results.md` and the alert email screenshots |
| CC7.3 | Evaluating security events | Alerts deliver the event details to a mailbox within about a minute so that someone can assess them | `alert-email-trail-tampering.png`, `guardduty-alert-email.png`, `alert-email-console-signin.png`, `alert-email-root-sign-in.png` |
| Records retention (supporting CC7.2) | Keeping evidence available for the period needed | Lifecycle rules: 365 days for current logs, 30 days for old versions | `log-bucket-lifecycle.png` |

## Test traceability

| Control | Test | Result | Documented in |
|---|---|---|---|
| Log delivery and encryption | Files delivered; object shows SSE-KMS | Passed | `detection-test-results.md`, test 1 |
| Alert delivery path | SNS test message | Passed | test 2 |
| Threat detection and alerting | GuardDuty sample finding | Passed, about 1 minute | test 3 |
| Detective control for audit trail tampering | `StopLogging` call | Passed, about 1 minute | test 4 |
| Privileged activity monitoring | Console sign-in alert | Passed, about 1 minute | test 5 |
| Root activity monitoring, rule in us-east-1 | Two root sign-ins | Failed: event was recorded in us-east-2 | test 6 |
| Root activity monitoring, rule in us-east-2 | Root sign-in | Passed, about 1 minute | test 7 |

## Gaps not covered by this project

A real SOC 2 program would also need evidence for items this lab does not address:

- Incident response procedures, escalation, and post-incident review (CC7.4 and CC7.5)
- Documented triage of alerts, including who reviews them and how quickly
- Monitoring coverage in every Region and every account
- Alert tuning to avoid fatigue, and periodic tests that the alerts still work
- Protection that prevents, and not only detects, disabling the audit trail
- Log retention periods tied to a documented policy
- Policies, training, and vendor management, which are outside the technical scope here
