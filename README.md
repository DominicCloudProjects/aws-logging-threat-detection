# AWS Security Logging and Threat Detection

Designed and implemented centralized security logging and alerting in AWS using CloudTrail, a hardened S3 log archive, GuardDuty, EventBridge, and SNS, then tested each detection by causing the event on purpose and recording the alert, to support SOC 2-aligned monitoring requirements.

**Author:** Dominic Isley | AWS Certified Cloud Practitioner | BCR Cyber SOC Operations Analyst I
**GitHub:** [DominicCloudProjects](https://github.com/DominicCloudProjects)

## About this project

This is a hands-on cloud security lab. I played the cloud security architect for a fictional company, built the logging and alerting pipeline, and then tested it by triggering real events, including stopping the audit trail and signing in as the root user. One of the tests failed, and finding out why is the most useful part of the project.

It is a learning project aligned with SOC 2 monitoring criteria. It is not an audited environment and is not SOC 2 compliant.

![Architecture diagram](architecture/detection-architecture.png)

---

## 1. The scenario

**SecureCloud Financial Services** is a fictional company that runs its workloads in AWS. In my earlier access-governance project, I built its access controls, and testing showed that an administrator could still stop the audit trail. The company also had no way to know when something suspicious happened.

## 2. The business problem

The company cannot quickly answer "What happened in our account?" or "Did something dangerous just happen?" Without protected logs there is no reliable evidence for an investigation or an auditor, and without alerting a problem can go unnoticed for days.

## 3. The access risk

| Risk | Control |
|---|---|
| No reliable record of activity, or logs that can be altered | Multi-Region CloudTrail with log file validation |
| Logs exposed or writable by the wrong parties | Archive bucket with Block Public Access, a policy limited to this trail, and TLS required |
| Unencrypted logs | KMS-encrypted log files |
| Threats that nobody notices | GuardDuty with an alert for severity 7 and above |
| Someone disables or changes the audit trail | An alert on `StopLogging`, `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors` |
| Privileged or unexpected sign-ins | Console sign-in and root sign-in alerts |
| Alerts that never reach a person | SNS email delivery, tested end to end |

## 4. What I built

- **A hardened log archive bucket:** Block Public Access, versioning, default encryption, a bucket policy that lets only one named trail write, TLS required, and lifecycle retention rules.
- **A multi-Region CloudTrail trail** with log file validation and KMS-encrypted log files.
- **GuardDuty** with an EventBridge rule that emails findings of severity 7 and above.
- **Alert rules** for trail tampering and console sign-ins, delivered through an SNS email subscription, plus an IAM user sign-in rule that I configured but did not test.
- **A second Region of detection:** a rule and SNS topic in us-east-2 for root sign-ins, which turned out to be recorded there.

Rule patterns are in [`eventbridge-rules/`](eventbridge-rules) and the bucket policy is in [`policies/`](policies).

## 5. The evidence

I ran **7 detection tests**. Six passed on the first design, and one failed and was fixed. The IAM user sign-in rule was configured but not tested, so it is not counted.

| # | What was tested | Result | Time to alert |
|---|---|---|---|
| 1 | Logs delivered to the archive, encrypted with the trail's KMS key | Passed | n/a |
| 2 | SNS email delivery | Passed | n/a |
| 3 | GuardDuty sample finding (severity 7 or higher) | Passed | about 1 minute |
| 4 | Audit trail tampering (`StopLogging`, then restored) | Passed | about 1 minute |
| 5 | Console sign-in by the administrator | Passed | about 1 minute |
| 6 | Root sign-in, rule in us-east-1 | **Failed**: the event was not recorded in that Region | n/a |
| 7 | Root sign-in, rule and SNS topic in us-east-2 | Passed | about 1 minute |

**The failed test.** I created the root sign-in rule in us-east-1. It never fired. CloudTrail Event history in us-east-1 showed the root user's other activity but no root sign-in event, while the administrator's sign-ins were recorded there. The root sign-in was recorded in us-east-2 (Ohio). Adding a rule and an SNS topic in that Region fixed it. A rule only sees events recorded in its own Region, so a detection in one Region can miss events recorded in another.

Screenshots are in [`evidence/`](evidence), with account identifiers, IP addresses, and email addresses redacted. Full results are in [`documentation/detection-test-results.md`](documentation/detection-test-results.md).

## 6. My recommendation

For a real environment I would:

1. Send logs to a separate log-archive account with an organization-wide trail, and use service control policies so that no one can disable it.
2. Cover every Region, with rules in each one, a central event bus, or CloudTrail logs in CloudWatch Logs with metric filters in one place.
3. Route alerts to a ticketing or on-call tool, with owners and response times.
4. Narrow the console sign-in alert to privileged identities and sign-ins without MFA.
5. Encrypt the SNS topics with a customer managed key, and turn on Object Lock for the archive.
6. Test the alerts on a schedule, and add automated response once alerting is trusted.
7. Define everything as infrastructure as code.

Full rationale and limitations are in [`documentation/security-design.md`](documentation/security-design.md).

## 7. What I learned and what I would do differently

- **Where an event is recorded matters.** My root sign-in rule looked correct and silently never fired, because the event was recorded in another Region.
- **Test the alerts, don't just configure them.** An email that arrives a minute after you stop the trail is evidence. A rule on a screen is not.
- **A passing test can hide a gap.** In my earlier project, every test passed while an administrator could still stop the audit trail. This project added the alert for that.
- **Most of the time went into finding out why something did not happen,** which is also most of what detection work is.
- **I do not know why** root sign-ins were recorded in us-east-2. I have a hypothesis, and I recorded it as unconfirmed.

In a real environment I would define everything as code, use a separate log account, cover every Region, and send alerts into a response process. More detail, including the problems I hit and how I solved them, is in [`documentation/lessons-learned.md`](documentation/lessons-learned.md).

---

## SOC 2 alignment

| Criterion | Supported by |
|---|---|
| CC6.1 Logical access security | Archive bucket policy, Block Public Access, KMS-encrypted logs |
| CC6.7 Data in transit | TLS-only bucket policy |
| CC7.1 Detection | GuardDuty, trail tampering alert |
| CC7.2 Monitoring | CloudTrail with log file validation, tested alert rules |
| CC7.3 Evaluating security events | Alerts delivered within about a minute |

See [`documentation/soc2-control-mapping.md`](documentation/soc2-control-mapping.md) for the full mapping and the gaps this project does not cover.

## Repository structure

```
aws-logging-threat-detection/
├── README.md
├── architecture/
│   ├── detection-architecture.png
│   └── detection-architecture.svg
├── policies/
│   └── log-bucket-policy.json
├── eventbridge-rules/
│   ├── guardduty-high-severity-to-sns.json
│   ├── cloudtrail-tampering-to-sns.json
│   ├── console-signin-to-sns.json
│   ├── iam-user-signin-to-sns.json        (configured, not tested)
│   ├── root-signin-us-east-1-no-match.json
│   └── root-signin-us-east-2.json
├── evidence/                     screenshots with identifiers redacted
└── documentation/
    ├── security-design.md
    ├── soc2-control-mapping.md
    ├── detection-test-results.md
    └── lessons-learned.md
```

## Notes

- The company and all data are fictional.
- AWS account IDs are replaced with placeholders in the policy files and redacted in screenshots.
- The billable resources (trail, log bucket, KMS key, GuardDuty, and the SNS topics and rules in both Regions) were removed or disabled after testing.
