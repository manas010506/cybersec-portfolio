# Cloud Security Fundamentals

> From TryHackMe: Intro to Cloud Security · Cloud Security Pitfalls

---

## 1. Shared Responsibility Model

**AWS secures (security *of* the cloud):** the physical data centres, hardware, network infrastructure and the virtualisation layer (hypervisor).

**The customer secures (security *in* the cloud):**

| Model | Example | Provider manages | Customer manages |
|-------|---------|-------------|------------------|
| IaaS | EC2 | AWS manages the underlying physical infrastructure and virtualization layer | The customer manages the guest operating system, applications, data, and instance-level security configurations |
| PaaS | RDS, Elastic Beanstalk | AWS takes over managing the OS, middleware and runtime   | The customer is responsible for the application code, data and service configurations |
| SaaS | Microsoft 365, Google Docs | AWS manages the entire physical infrastructure stack ranging from middleware, VMs etc | The customer is responsible for data, user access and application level settings |

**The customer secures (security *in* the cloud):** everything they build and configure on top — identities and access (IAM), network rules (security groups), data and its encryption, and, on IaaS, the operating system and applications.

---

## 2. Why the Cloud Is Easy to Misconfigure

- Everything is in an API call: One click or one line of code makes a resource public with no team to verify it
- Also developers can create resources on their own without any security team to verify it. 
- Many resources and VMs are created across different regions and accounts. Sometimes a resource or a VM if it is not patched or forgotten the attacker can access it
- IAM permissions decide everything in the cloud. IAM is difficult to configure. Also managing policies in IAM is also a very big task.

---

## 3. Common Pitfalls

| Pitfall | What an attacker can do | Scanner check? |
|---|---|---|
| Public S3 bucket | An attacker can extract confidential data or files from the S3 bucket if the S3 bucket has public access | ✅ Block Public Access settings, bucket policy and ACLs |
| Wildcard IAM policy | A policy with `"Action": "*"` and `"Resource": "*"` gives whoever holds it permission to do anything to any resource. If that identity's credentials leak, the attacker gets full control: reading or deleting data, creating new admin accounts, and disabling logging | ✅ Policies with `"Action": "*"` and `"Resource": "*"` |
| Security group open to `0.0.0.0/0` | It allows any IP to reach a sensitive port like port 22 so anyone can access and exploit any service on the cloud | ✅ Inbound rules from 0.0.0.0/0 on sensitive ports (22, 3389, databases) |
| Logging (CloudTrail) disabled | If logging is disabled the attacker can misconfigure anything without any evidence or trace | ✅ No trail, or a trail that isn't logging |
| Unencrypted data (e.g. EBS) | Unencrypted data can be easily readable if it is incase leaked  | ✅ EBS volumes without encryption |
| Exposed or long-lived access keys | Long lived keys can be leaked via Github and can give instant access to the cloud environment without any MFA | — Not in scope; covered by tools like gitleaks and IAM key-age checks |

---

## 4. Why CloudTrail Matters Most

- What it records: It records all the API calls made from the source to the destination. This includes details such as who performed an action, what action was performed, when it happened, and where the request originated.
- Why its absence undermines every other control: Due to its absence security teams lose visibilty across AWS environments. It becomes difficult for evidence and investigation after a cloud misconfiguration has happened.
- Why `StopLogging` is a detection signal: StopLogging is an AWS API action used to stop a CloudTrail trail from recording events. If someone disables logging unexpectedly, it may indicate an attempt to hide malicious activity or interfere with an investigation. It should therefore be treated as a high-priority alert and investigated immediately.