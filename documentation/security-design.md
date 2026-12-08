# Security Design: Logging and Threat Detection for SecureCloud Financial Services

## 1. Scenario

SecureCloud Financial Services is a fictional company running its workloads in AWS. In an earlier project I built its access-control design. That design could prevent the wrong people from reaching data, but it also showed gaps: an administrator can still switch off the audit trail, and nothing tells the company when something suspicious happens. This project adds the detective controls.

## 2. Business problem

The company cannot answer two questions quickly: "What happened in our AWS account?" and "Did anything dangerous just happen?" Without protected logs, there is no reliable evidence for an investigation or an auditor. Without alerting, a problem can sit unnoticed for days.

## 3. Risks addressed

| Risk | Control |
|---|---|
| No record of activity, or logs that can be altered or lost | Multi-Region CloudTrail with log file validation, delivered to a protected archive bucket |
| Logs readable or writable by the wrong parties | Archive bucket with Block Public Access, a policy that lets only this trail write, and TLS required |
| Logs stored unencrypted | KMS encryption of log files (customer managed key created for the trail) and default bucket encryption |
| Logs kept forever or deleted too early | Lifecycle rules for retention and for cleaning up old versions and failed uploads |
| Threats nobody notices | GuardDuty with an alert rule for severity 7 and above |
| Someone disables or changes the audit trail | An alert on `StopLogging`, `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors` |
| Privileged or unexpected sign-ins | Alerts on console sign-ins, and a root sign-in alert |
| Alerts that never reach a person | SNS email subscriptions, with delivery tested end to end |

## 4. Architecture overview

CloudTrail records account activity across all Regions and delivers log files to an S3 archive bucket in us-east-1. GuardDuty analyzes activity and produces findings. Both CloudTrail events and GuardDuty findings flow to the EventBridge default bus. Rules on the bus match the events that matter and publish them to an SNS topic, which emails a security mailbox. A second set of resources in us-east-2 handles root sign-ins, because those events were recorded there. The diagram is in `architecture/detection-architecture.png`.

## 5. Components

| Component | Configuration |
|---|---|
| Log archive bucket | `securecloud-log-archive-731905`: ACLs disabled, Block Public Access on, versioning on, default encryption SSE-S3 |
| Bucket policy | Allows the CloudTrail service to read the bucket ACL and write only under this account's `AWSLogs/` path, only for this trail's ARN; denies any request not using TLS |
| Lifecycle rules | `log-retention`: expire current versions after 365 days, delete noncurrent versions after 30 days. `abort-incomplete-uploads`: stop incomplete multipart uploads after 7 days |
| Trail | `securecloud-detection-trail`: multi-Region, management events (read and write), log file validation on, log files encrypted with a new KMS key |
| GuardDuty | Enabled in us-east-1 |
| SNS topics | `securecloud-security-alerts` (us-east-1) and `root-signin-alert-useast2` (us-east-2), each with an email subscription |
| EventBridge rules | `guardduty-high-severity-to-sns`, `cloudtrail-tampering-to-sns`, `console-signin-to-sns`, `root-signin-to-sns` (us-east-1, never matched), a root sign-in rule in us-east-2 (named `forward-consolelogin-to-useast1` after my first plan, but its target is the local SNS topic), and a rule for IAM user sign-ins (configured, not tested) |

Rule patterns are in the `eventbridge-rules` folder, and the bucket policy is in `policies/log-bucket-policy.json`.

## 6. Design decisions

1. **A dedicated archive bucket, hardened before the trail was created.** The bucket policy names the exact trail, so only that trail can write logs.
2. **Policy conditions on the trail's ARN.** Without a source condition, a service principal can be abused by other accounts' trails (a confused-deputy risk). The condition limits writes to this trail.
3. **Log file validation turned on.** It produces digest files that let an investigator prove logs were not modified.
4. **A KMS key for the trail's log files,** created by CloudTrail with the right key policy, instead of a hand-written one.
5. **Severity 7 and above for GuardDuty alerts.** That range covers both High and Critical findings.
6. **A detective control for the gap the access project left open.** An administrator can stop the audit trail, so a dedicated rule alerts when anyone tries.
7. **Sample findings for GuardDuty testing, one at a time.** A fresh account has no real threats, and generating all sample findings would flood the inbox.
8. **The SNS topics are not encrypted.** Encrypting them with the default AWS managed key would block EventBridge from publishing. A customer managed key with an EventBridge-friendly key policy is the real-environment answer.
9. **A rule in the Region where the event is recorded.** Root sign-ins were recorded in us-east-2, so the working alert needed a rule and topic there.
10. **Object Lock was left off** so the lab could be cleaned up. In production it would be used in compliance mode to make logs tamper-proof.

## 7. Testing approach

I caused each event on purpose and checked for the alert: a sample GuardDuty finding, a `StopLogging` call (with immediate restore), console sign-ins, and root sign-ins. Seven tests were run, and the one failure (the root sign-in rule in us-east-1) led to the Region finding. Results are in `detection-test-results.md`.

## 8. Limitations

- Single account. The trail, the archive bucket, and the person who can stop the trail all live in the same account, so an administrator can still disable logging. The alert detects this but does not prevent it.
- Detection covers us-east-1 and us-east-2 only. Events recorded in other Regions would be missed by these rules.
- No triage or response procedure. An alert lands in one mailbox, and nothing assigns, tracks, or escalates it.
- The console sign-in rule fires on every sign-in, which would cause alert fatigue in a real environment.
- `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors` alerts were not tested, and the IAM user sign-in rule was configured but not tested.
- GuardDuty was tested with a sample finding only.
- The SNS topics are unencrypted, and the log bucket's default encryption is SSE-S3, with KMS applied to the log files by the trail.
- GuardDuty and some other services have usage-based costs after any free trial. I did not verify the trial terms.

## 9. Recommendations for a real environment

1. Send logs to a separate log-archive account, with an organization-wide trail and service control policies that prevent anyone from disabling it.
2. Cover every Region: either create the rules in each Region, or forward events to one central event bus. Alternatively, send CloudTrail logs to CloudWatch Logs in one place and use metric filters and alarms there.
3. Route alerts into a ticketing or on-call tool, with severity levels, owners, and response times.
4. Narrow the console sign-in alert to privileged identities and sign-ins without MFA.
5. Encrypt the SNS topics with a customer managed key whose policy allows EventBridge.
6. Turn on Object Lock in compliance mode on the archive bucket and tighten the KMS key policies.
7. Add automated response, such as isolating a compromised credential, once alerting is trusted.
8. Define the whole environment as infrastructure as code so it is repeatable and reviewable.
9. Test the alerts on a schedule, so a silent failure is caught.
