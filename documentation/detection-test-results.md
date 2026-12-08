# Detection Test Results

**Environment:** SecureCloud Financial Services lab account, with detection in us-east-1 (N. Virginia) and us-east-2 (Ohio)
**Alert destination:** SNS email subscriptions on a dedicated alerts mailbox
**Run by:** Dominic Isley, signed in through IAM Identity Center as the administrator

## Objective

Prove that the logging and alerting pipeline works end to end: that account activity is recorded and protected, and that serious or suspicious events produce an email within minutes. Each detection was tested by causing the event on purpose and checking that the alert arrived.

## Results

| # | What was tested | How it was triggered | Expected | Result | Time to alert |
|---|---|---|---|---|---|
| 1 | Logs delivered and encrypted | Created the multi-Region trail and waited for delivery | `.json.gz` log files in the archive bucket, encrypted with the trail's KMS key | **Passed**: files delivered; an object showed SSE-KMS with the new key | n/a |
| 2 | SNS email delivery | Published a test message to the topic | Email arrives after the subscription is confirmed | **Passed** | n/a |
| 3 | High-severity threat finding | Created one GuardDuty sample finding (`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`) from CloudShell | Finding appears; rule matches severity 7 or higher; email arrives | **Passed** | about 1 minute |
| 4 | Audit trail tampering | Ran `stop-logging` on the trail, then `start-logging` right after | Alert email for `StopLogging`; trail restored | **Passed**: alert received; `IsLogging` returned `true` afterward | about 1 minute |
| 5 | Console sign-in | Signed in to the console as the administrator through the portal | Alert email | **Passed** | about 1 minute |
| 6 | Root sign-in, rule in us-east-1 | Signed in as the root user (with MFA), twice | Alert email | **Failed**: no email, and no root `ConsoleLogin` appeared in us-east-1 Event history | n/a |
| 7 | Root sign-in, rule and SNS topic in us-east-2 | Signed in as the root user | Alert email | **Passed**: one email; the root `ConsoleLogin` was recorded in us-east-2 | about 1 minute |

Result: 6 of 7 tests passed on the first design. Test 6 failed because of where the event was recorded, and test 7 shows the fix.

## The root sign-in finding

The documentation I read suggested root sign-ins would be recorded in us-east-1, and I created the rule there. It never fired. I checked CloudTrail Event history in us-east-1 and found the root user's API activity (so the sign-ins had happened) but no root `ConsoleLogin` event. The administrator's sign-ins, which go through the Identity Center portal, were recorded in us-east-1.

Searching in us-east-2 showed the root `ConsoleLogin` there, even though the console I landed in displayed N. Virginia. I then set up a rule and an SNS topic with an email subscription in us-east-2, and the alert arrived. The rule is still named `forward-consolelogin-to-useast1`, from my first plan to forward sign-in events to us-east-1. Its target is the Ohio SNS topic `root-signin-alert-useast2`, so it does not forward anything, and EventBridge does not allow a rule to be renamed. A rule only sees events recorded in its own Region, so a detection in one Region can miss events that were recorded in another.

I did not determine why root sign-ins were recorded in us-east-2. My working explanation is that sign-ins are handled by a regional sign-in endpoint that is not necessarily the Region shown in the console afterward. That is a hypothesis and was not confirmed.

## Commands used

```bash
# 3. One sample finding only (the console button creates dozens)
aws guardduty list-detectors
aws guardduty create-sample-findings --detector-id <DETECTOR_ID> --finding-types "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS"

# 4. Trail tampering, then immediate restore and check
aws cloudtrail stop-logging --name securecloud-detection-trail
aws cloudtrail start-logging --name securecloud-detection-trail
aws cloudtrail get-trail-status --name securecloud-detection-trail --query IsLogging
```

Rule patterns are in the `eventbridge-rules` folder.

## Evidence

- Log archive and trail: `evidence/log-bucket-block-public-access.png`, `evidence/log-bucket-encryption.png`, `evidence/log-bucket-versioning.png`, `evidence/log-bucket-policy.png`, `evidence/log-bucket-lifecycle.png`, `evidence/cloudtrail-trail-settings.png`, `evidence/cloudtrail-kms-key.png`
- Log delivery and encryption: `evidence/log-object-kms-encryption.png`
- SNS: `evidence/sns-topic.png`, `evidence/sns-subscription-confirmed.png`, `evidence/sns-subscription-confirmed-us-east2.png`, `evidence/sns-topic-us-east-2.png`, `evidence/sns-test-email.png`
- GuardDuty: `evidence/guardduty-enabled.png`, `evidence/guardduty-sample-finding.png`, `evidence/guardduty-alert-email.png`, `evidence/eventbridge-rule-guardduty.png`
- Trail tampering: `evidence/eventbridge-rule-trail-tampering.png`, `evidence/alert-email-trail-tampering.png`
- Console sign-in: `evidence/eventbridge-rule-console-signin.png`, `evidence/alert-email-console-signin.png`
- Root sign-in: `evidence/alert-email-root-sign-in.png`, `evidence/cloudtrail-event-history-root-consolelogin.png` (us-east-2 Event history showing the root `ConsoleLogin`), `evidence/eventbridge-rule-root-signin-us-east-2.png` (the us-east-2 rule and its SNS target), and `evidence/eventbridge-rule-root-signin.png` (the us-east-1 rule that never fired)
- IAM user sign-in rule (configured, not tested): `evidence/eventbridge-rule-iam-signin.png`

Account identifiers, IP addresses, and email addresses are redacted in all screenshots.

## Observations

1. **Detection latency was about a minute** for all four alerts that worked (GuardDuty, trail tampering, console sign-in, and root sign-in in us-east-2), which is fast enough to be useful for investigation.
2. **The tampering test needed a safe procedure.** Stopping the trail creates a short gap in the audit log, so I restored logging immediately and confirmed it with `get-trail-status`.
3. **Sample findings are a legitimate way to test a detection pipeline,** but only one was created. The console's "generate all sample findings" button would flood the inbox.
4. **Three of the four tampering actions in the rule were not tested:** `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors`. They share the rule with `StopLogging`.
5. **The console sign-in rule matches every sign-in,** including legitimate ones. In a real environment it would be narrowed to privileged identities or to sign-ins without MFA.

## Limitations

- Single account, and one person acting as both administrator and responder.
- A rule for IAM user sign-ins was configured but not tested, so it is not counted among the seven tests.
- Alerts go to one mailbox, with no triage procedure, ticketing, or on-call routing.
- The SNS topic is not encrypted with a customer managed key, which would require a key policy that allows EventBridge.
- Detection exists only in the two Regions where I found events. Other Regions are not covered.
- GuardDuty findings were produced from a sample, not from real malicious activity.
