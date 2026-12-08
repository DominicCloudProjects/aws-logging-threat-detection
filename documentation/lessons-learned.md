# Lessons Learned

## What I set out to prove

That I could set up centralized logging and basic threat alerting in AWS, and show that it works: that activity is recorded and protected, and that a serious or suspicious event reaches a person by email within minutes.

## What worked well

- **Causing the events on purpose.** Configuration screenshots show that a rule exists. An email that arrives about a minute after I stopped the trail shows that it works.
- **Treating the access project's gap as a requirement.** In my earlier project, an administrator could still stop the audit trail. This project added the detective control for it.
- **Keeping the first design simple.** One archive bucket, one trail, one topic, and a few rules were enough to find the interesting problems.

## The finding I would not have predicted: root sign-ins were recorded in another Region

I created a rule for root sign-ins in us-east-1, because the documentation I read suggested root sign-ins are recorded there. I signed in as the root user twice, with MFA, and no email arrived. I checked CloudTrail Event history in us-east-1 and found the root user's other activity, but no root `ConsoleLogin`. Searching by event name, user name, and event source all pointed the same way. My administrator sign-ins, which go through the Identity Center portal, were recorded in us-east-1.

When I checked us-east-2, the root `ConsoleLogin` was there, even though the console I landed in showed N. Virginia. My first attempt at a fix was a rule in Ohio that forwards sign-in events to us-east-1. The alert only arrived after I created an SNS topic and an email subscription in us-east-2 and corrected the rule's JSON pattern there. After that, a root sign-in produced one email.

What I took from it:

- **Events are recorded in the Region where they happen,** and a rule only sees events in its own Region. A detection that works in one Region can silently miss events recorded in another.
- **Different sign-in paths landed in different Regions.** Root sign-ins and Identity Center sign-ins were recorded in different places.
- **Documentation describes the general case, and my account behaved differently.** Checking Event history instead of trusting my assumption is what found it.
- **I do not know why** the root sign-ins were recorded in us-east-2. My working explanation is that the sign-in is handled by a regional sign-in endpoint that is not necessarily the Region the console displays afterward. I did not confirm that.
- **A silent failure is the dangerous kind.** The rule looked fine, and it simply never fired. Alerts need to be tested on purpose, and tested again after changes.

## Problems I hit and how I solved them

| Problem | Cause | Fix and takeaway |
|---|---|---|
| The trail page I landed on had no storage options | It was the quick-create page, which hides advanced settings | Edited the trail afterward to use my archive bucket, KMS encryption, and log file validation, and checked for a leftover auto-created bucket. Look for the full workflow link before creating |
| The bucket policy editor reported an invalid action | A find-and-replace on the placeholder `BUCKET` also changed the word inside `GetBucketAcl` and inside `bucket-owner-full-control` | Used unique placeholders (`YOUR-BUCKET-NAME`) and turned on Match case. Placeholders must not appear inside real words |
| "Restrict access to service principal" security warnings | The account ID placeholder had not been filled in, so the source condition was not a valid ARN | Filled in the 12-digit account ID. A warning is worth reading, because it pointed at a real mistake |
| The bucket name in the policy did not match the real bucket | I had typed it without its dashes | Copied the name from the console instead of typing it |
| The lifecycle rule would not save | Deleting expired delete markers cannot be combined with expiring current versions in one rule | Created two rules: one for retention, one for cleaning up incomplete uploads |
| I misspelled a rule name and could not edit it | EventBridge rule names cannot be changed after creation | Created the rule again with the correct name and deleted the misnamed one. Check the spelling before you create |
| The `StartLogging` call produced no alert | The rule lists `StopLogging`, `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors` only | Expected behavior. I confirmed logging was back with `get-trail-status` instead |
| The first root sign-in rule never fired | The event was recorded in us-east-2, not the Region of the rule | Added a rule and an SNS topic in us-east-2, as described above |
| The working rule's name no longer matched what it does | I named it `forward-consolelogin-to-useast1` for my first plan, then pointed it at a local SNS topic, and EventBridge names cannot be changed | Documented what it really does. Name rules for their purpose, and recreate one if its purpose changes |
| An Event history search found nothing | The time range was short, and the search attribute matched different events than I expected | Widened the time range and tried event name, user name, and event source |

## Decisions I would explain in an interview

- **Why only one sample GuardDuty finding.** The console's "generate all samples" button creates dozens, many of them high severity, and would flood the alert mailbox.
- **Why the SNS topics are not encrypted.** Encrypting them with the default managed key stops EventBridge from publishing, and a customer managed key needs a policy that allows EventBridge.
- **Why the tampering test needed a restore step.** Stopping the trail leaves a gap in the audit log, so I restored it immediately and verified it.
- **Why Object Lock stayed off.** In compliance mode it would have prevented me from cleaning up the lab. In production it would be on.

## What surprised me

- All four alerts that worked arrived in about a minute.
- Where an event is recorded mattered more than how the rule was written.
- A sign-in through the Identity Center portal produced a sequence of events (credential checks, a sign-in token, then `ConsoleLogin`), and a rule had to match the right one.
- Most of the time went into finding out why something did not happen, and not into building it.

## What I would do differently in a real environment

1. Create the log archive in a separate account, with an organization-wide trail, and use service control policies so that no one can disable logging.
2. Cover every Region: put rules in each one, or forward events to a central bus, or send CloudTrail logs to CloudWatch Logs and use metric filters in one place.
3. Route alerts to a ticketing or on-call tool, with owners, severities, and response times, and not to one mailbox.
4. Narrow the console sign-in alert to privileged identities and to sign-ins without MFA, to avoid alert fatigue.
5. Use a customer managed key for the SNS topics, with a key policy that allows EventBridge.
6. Test alerts on a schedule, and again after any change, so that a silent failure is caught.
7. Define everything as infrastructure as code, so values are not copied by hand and the design is reviewable.
8. Keep a list of every Region I touched, so that cleanup and coverage checks are complete.

## How this maps to a real job

The work followed the loop of a detection engineer: decide what must be recorded and protected, define the events worth alerting on, build the pipeline, test it by causing the events, investigate the failure, and document the gaps.
