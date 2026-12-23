# AWS Login Monitoring

> From TryHackMe: Monitoring AWS Logins

## 1. Three Ways Into an AWS Account

| Method | What it looks like in CloudTrail |
|---|---|
| Console password | A `ConsoleLogin` event records when someone attempts to log in through the AWS web console. |
| Access keys | API calls made using access keys appear in CloudTrail, usually with an `accessKeyId` in the user identity details. |
| Assumed role | An `AssumeRole` event from AWS STS records when someone assumes an IAM role. Later activity appears under an assumed-role identity. |

## 2. ConsoleLogin Fields

| Question | Field |
|---|---|
| Who logged in? | `userIdentity` – identifies the IAM user or root account. |
| Was it root? | `userIdentity.type` – check whether the value is `Root`. |
| From where? | `sourceIPAddress` – shows the IP address used for the login. |
| Was MFA used? | `additionalEventData.MFAUsed` – indicates whether MFA was used. |
| Did it succeed? | `responseElements.ConsoleLogin` – shows `Success` or `Failure`. |

## 3. Access Key Prefixes

- `AKIA…`: Identifies a long-term IAM access key.
- `ASIA…`: Identifies temporary security credentials, generally issued through AWS STS.
- Why the difference matters: AKIA keys can remain valid until they are deactivated or deleted, whereas ASIA credentials are temporary and expire. Knowing the difference helps an analyst understand what type of credentials were used and investigate their possible source.

## 4. Suspicious Login Signs

| Sign | Why it matters |
|---|---|
| Login from an unfamiliar IP address | Could indicate that someone is accessing the account from an unexpected location. |
| Multiple failed login attempts | May indicate password guessing or a brute-force attempt. |
| Successful login after several failures | Could mean an attacker eventually guessed or obtained valid credentials. |
| Root account login | Root has extensive privileges, so unexpected root activity deserves immediate investigation. |
| Login without MFA | A compromised password may be enough to access an account if MFA is not enforced. |
| Login from an unusual geographic location | Could indicate stolen credentials or unexpected account access. |

## 5. Why Stolen Access Keys Are Hard to Spot

Stolen access keys are difficult to detect because attackers can use them to make API requests just like legitimate users. These requests may look completely normal in CloudTrail, and there may not even be a console login event.

Unlike a suspicious password login, API activity using valid access keys can go unnoticed unless we monitor things like source IP addresses, unusual API calls, unexpected regions and changes in normal user behaviour.

This is why monitoring API activity and regularly reviewing access keys is just as important as monitoring console logins.