# Secure AWS Account Setup: Access Control, Audit Logging and Cost Alerts

A security baseline for a new AWS account: a protected root login, least-privilege IAM users, a permanent audit log of every action, and email alerts before spending gets out of hand.

**Region:** Europe (Ireland) `eu-west-1` · **Services:** IAM, MFA, AWS CloudTrail, Amazon S3, AWS Budgets, Amazon SNS

## Architecture

```mermaid
flowchart LR
    Root["Root user<br/>MFA on, no access keys<br/>not used day to day"]
    subgraph IAM["IAM"]
        Admins["Admins group<br/>AdministratorAccess"] --> AdminUser["shubham-admin<br/>MFA on"]
        ReadOnly["ReadOnly group<br/>ReadOnlyAccess +<br/>AWSBillingReadOnlyAccess"] --> ROUser["shubham-readonly"]
    end
    AdminUser -- "every API call" --> CT["CloudTrail<br/>multi-region trail"]
    ROUser -- "every API call" --> CT
    CT --> S3["S3 bucket<br/>private, SSE-S3 encrypted<br/>log file validation"]
    Budget["AWS Budgets<br/>$10 / month"] --> SNS["SNS topic<br/>billing-alerts"]
    SNS --> Email["Email alert"]
```

## What I set up

### 1. Root user
- MFA enabled with an authenticator app
- No access keys
- IAM access to billing activated, so IAM users can view costs and create budgets
- Used only for account-level tasks

![Root user: MFA assigned, no access keys](screenshots/08-root-user-mfa-no-keys.png)

### 2. IAM groups and users (least privilege)

| Group | Policies | User | Used for |
| --- | --- | --- | --- |
| `Admins` | AdministratorAccess | `shubham-admin` | Building and changing resources |
| `ReadOnly` | ReadOnlyAccess, AWSBillingReadOnlyAccess | `shubham-readonly` | Daily checks and cost monitoring |

- Permissions are given through groups, not attached to users directly
- `shubham-admin` has MFA and no access keys

![IAM groups](screenshots/03-iam-groups.png)
![IAM users](screenshots/02-iam-users.png)
![Admin user: MFA assigned, no access keys](screenshots/01-admin-user-mfa-no-keys.png)

### 3. CloudTrail audit logging
- Trail `account-audit-trail`, **multi-region**, recording management events (read and write)
- Logs delivered to a dedicated S3 bucket with **Block all public access** on and default SSE-S3 encryption
- **Log file validation** enabled, so I can prove a log file wasn't changed after delivery
- Recursive logging left on (default); no data events or Insights, to keep cost near zero

![CloudTrail trail details](screenshots/06-cloudtrail-trail.png)
![CloudTrail log bucket: Block all public access on](screenshots/07-cloudtrail-bucket-private.png)

### 4. Cost alerts with Budgets and SNS
- Monthly cost budget `monthly-10-usd` with three alerts:

| Alert | Measured against | Threshold |
| --- | --- | --- |
| Early warning | Actual costs | 50% ($5) |
| Limit reached | Actual costs | 100% ($10) |
| Heading over | Forecasted costs | 100% ($10) |

- Credits and refunds excluded through the Charge type filter, so the budget tracks real usage
- Alerts go to SNS topic `billing-alerts`, which has a confirmed email subscription
- The topic's access policy lets **only AWS Budgets, from this account**, publish to it: least privilege applied to a service ([policy](policies/sns-budgets-policy.json))

![Budget alert configuration](screenshots/04-budget-alerts.png)
![SNS email subscription confirmed](screenshots/05-sns-subscription-confirmed.png)

## How I tested it

| # | Test | Result |
| --- | --- | --- |
| 1 | Sign in as root | AWS asks for the MFA code |
| 2 | As `shubham-readonly`, try to create an S3 bucket | **Access Denied** |
| 3 | As `shubham-admin`, search CloudTrail Event history for `shubham-readonly` | The blocked `CreateBucket` call appears with error code `AccessDenied`, the time and the source IP |
| 4 | Publish a test message to the `billing-alerts` SNS topic | The email arrives |

<!-- Add screenshots: screenshots/09-access-denied.png and screenshots/10-cloudtrail-denied-event.png -->

## Problems I hit

- **The Budgets console had changed.** The setting to exclude credits was no longer under Advanced options. It's now under Scope options → Filter specific AWS cost dimensions → Charge type. Without excluding credits, the free credits cancel out spending and the alerts would never fire.
- **My least-privilege test looked like it had failed.** The read-only user could open the Create bucket page. AWS checks permissions when the action is actually submitted, not when the page loads. Clicking Create returned Access Denied, as expected. Lesson: test the action itself, not whether the page opens.
- **A setting I didn't recognise.** CloudTrail now shows a Recursive logging option. I read the API documentation, which says turning it off makes CloudTrail suppress the events it generates when delivering logs. I kept it on so the record stays complete.
- **Screenshots exposed account details.** My first screenshots showed the account ID, root email address and MFA ARN. I covered them before publishing.

## Cost

Under $1 a month. IAM, MFA and the first CloudTrail trail of management events are free. The only costs are a few cents of S3 storage for the log files. SNS email and one cost budget are free at this volume.

## What I'd do in a company setup

- Use **IAM Identity Center** with single sign-on instead of IAM users
- Use an **organization trail** in AWS Organizations, sending logs to a separate log-archive account
- Encrypt logs with a **KMS key** and turn on S3 versioning or Object Lock to protect the evidence
