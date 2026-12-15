# Cloud Security Fundamentals

> **Platform:** TryHackMe · **Phase:** 3 (Cloud) · **Path:** Jr Penetration Tester, Specialized Domains
> **Date completed:** 2026-12-15 · **Time spent:** ~1h
> **Status:** ✅ Complete

---

## 1. Objective
Follow a full cloud attack chain against a deliberately misconfigured, AWS-like
environment: from a public storage bucket, through a server-side request forgery
(SSRF) bug, to stealing an IAM role's credentials from the instance metadata
service and using them to reach data the role should never have touched. Then
look at the same chain from the defender's side.

---

## 2. Core Concepts

### IAM policies: three fields that decide everything
An IAM policy is a JSON document. Three fields carry the weight:

| Field | Meaning |
|---|---|
| `Effect` | `Allow` or `Deny` |
| `Action` | The API operations covered, e.g. `s3:GetObject` |
| `Resource` | The specific resources those actions apply to |

The most dangerous combination is `"Effect": "Allow"`, `"Action": "*"` **and**
`"Resource": "*"`: any action on any resource. `Action: *` scoped to a single
bucket is bad but contained; with `Resource: *` it is full control of the account.

### The instance metadata service (IMDS)
Every EC2 instance can query a local HTTP endpoint at `169.254.169.254` to learn
about itself. If an **IAM role is attached** to the instance, IMDS also hands out
that role's **temporary credentials** (access key, secret key, session token) to
anything on the instance that asks.

The address is link-local: it can't be reached from the internet, only from
inside the instance. That is exactly why SSRF is so dangerous in the cloud.

### SSRF: making the server ask for you
Server-side request forgery is a bug where an application fetches a URL supplied
by the user — here, an image fetcher at `/fetch?url=`. If the attacker supplies
`http://169.254.169.254/...`, the **server** makes the request from inside the
instance, receives its own credentials, and returns them to the attacker.

### IMDSv1 vs IMDSv2
- **IMDSv1** answers a plain HTTP `GET` with no token, header or authentication.
- **IMDSv2** first requires a `PUT` request with a special header to obtain a
  session token, which must then be sent as a header on every metadata request.

A typical SSRF bug can only make the server send a simple `GET` to a URL. It
cannot send the `PUT` with a custom header, or attach the token afterwards, so
the attack fails at its first step. Enforcing IMDSv2 is the standard mitigation.

---

## 3. Commands & Tools

| Command | What it does | When to use it |
|---|---|---|
| nmap MACHINE_IP | It shows the open ports for the specified IP address | It is mostly used for initial reconnaissance of the target IP. |
| curl http://MACHINE_IP:9000/ | Sends an HTTP GET request to port 9000 of the target machine and displays the server's response | Used to check whether a web service is running and inspect the content it returns. |
| curl http://MACHINE_IP:9000/dev-assets/ | Sends an HTTP GET request to the /dev-assets/ directory on port 9000 and displays the response | Used to inspect publicly accessible development assets or check whether directory listing is enabled. |
| curl http://MACHINE_IP:9000/dev-assets/dev-notes.txt | Sends an HTTP GET request to retrieve the dev-notes.txt file from the server|Used to inspect exposed development notes that may contain sensitive information, configuration details, or clues about the application.|
| curl "http://MACHINE_IP:8080/fetch?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role" | Exploits a potential Server-Side Request Forgery (SSRF) vulnerability to make the web server access AWS EC2 Instance Metadata and attempt to retrieve temporary IAM role credentials| Used in authorized security testing to identify metadata exposure and overly permissive IAM access.|
| curl -H "X-Simulated-Token: AKIATHM1234FAKEKEY0" http://MACHINE_IP:9000/admin/policy.json | Sends an HTTP GET request with a custom X-Simulated-Token header containing a simulated access token | Used to test whether an admin endpoint validates supplied tokens and reveals IAM policy configuration. |

---

## 4. Walkthrough Notes
1. First, we did network reconnaissance by scanning the network using nmap command. The results of the nmap command showed the open ports and the object storage port which was port 9000.
   Fix: only expose services that really need to be public.

2. After that using the curl command on that port two buckets were listed 'dev-assets' and 'prod-assets'. The dev assets bucket was listable so we checked it and a dev-notes.txt file was present. The .txt tells us about the ImageFetcher app on port 8080 and mentions it has a URL-fetch feature at /fetch?url=. It also mentions the role name attached to the instance: web-app-role.
   Fix: block public access on the bucket. My CSPM scanner checks for this.

3. The ImageFetcher app fetches any URL we give it and it returns the URL body. So using this we reach the metadata service at 169.254.169.254. The response gave us the temporary credentials of web-app-role, which are the access key ID, secret access key and session token.
   Fix: enforce IMDSv2 and only let the app fetch URLs from an allowlist.

4. Using these credentials we read admin/policy.json. It showed the role had admin level permissions on the production secrets, which is way more than an image fetching app needs. So we could get to the data.
   Fix: give the role least privilege, so stolen credentials can't reach much.

---

## 5. Interview Q&A — Two Layers

### Q: Walk me through how an SSRF bug can lead to a full AWS compromise.

**A:**

SSRF allows an attacker to make a server send requests on their behalf. In AWS, this becomes dangerous when the attacker can trick the application into contacting the EC2 Instance Metadata Service at `169.254.169.254`.
If the application can access the metadata service, the attacker may be able to retrieve temporary credentials associated with the EC2 instance's IAM role. They can then use those credentials to make AWS API calls.
How much damage they can cause depends on the permissions attached to that IAM role. If the role has excessive permissions, the attacker could access sensitive S3 data, modify resources, or potentially move further into the AWS environment. So, an SSRF vulnerability can become a much bigger cloud security issue.

> **↳ Likely follow-up: Why does IMDSv2 stop this attack?**

**A:**

IMDSv2 adds an extra layer of protection by requiring a session token before allowing access to instance metadata. The application must first make a PUT request to obtain the token and then include it in subsequent requests.
A basic SSRF vulnerability that only allows simple GET requests usually cannot complete this process. However, IMDSv2 is not a guaranteed fix if the SSRF vulnerability allows the attacker to control HTTP methods and headers. That's why it should be combined with proper access controls and secure application design.

---

### Q: You're the SOC analyst. Where could you have caught this?

**A:**

I would start by checking the web server and application logs. I would look for unusual requests where someone is trying to make the application access internal IP addresses, especially `169.254.169.254`.
I would also check WAF logs for suspicious URL parameters and use host-level monitoring to look for unexpected connections from the web application to the metadata service.
Finally, I would investigate CloudTrail and GuardDuty for unusual AWS API activity, such as unexpected access to S3 or attempts to modify cloud resources using the EC2 instance's IAM role.
The idea is to catch the attack at the application level as early as possible, and then look for signs that the attacker has moved on to using AWS credentials.

> **↳ Likely follow-up: Why can't CloudTrail see the SSRF itself?**

**A:**

CloudTrail mainly records activity involving AWS API calls. The SSRF request itself is just an HTTP request going through the vulnerable application to the metadata service. It isn't an AWS API call that CloudTrail is designed to record.
However, once an attacker obtains the IAM credentials and starts using them to interact with AWS services, those API calls can appear in CloudTrail. That's why application logs and CloudTrail need to be examined together.

---

## 6. Security Relevance — By Role

- **Cloud Security:** this chain is why IMDSv2 enforcement, least-privilege
  instance roles and blocking public buckets are baseline controls. Each one
  breaks a different link, so any single control stops the whole attack.
- **SOC:** detection happens at three points — the SSRF request in web server
  logs, the stolen role credentials being used from an unexpected IP in
  CloudTrail, and GuardDuty's finding for instance credentials used outside AWS.
- **AppSec:** SSRF is a web bug whose impact depends entirely on where the
  server runs. On a cloud instance with a role attached, it becomes credential
  theft. This is the bridge to the PortSwigger SSRF path.
- **My CSPM scanner:** the public-bucket check would have prevented step 2, and
  the wildcard-IAM check would have limited step 4. IMDSv2 enforcement is a
  natural sixth check to consider.

---

## 7. Gotchas & Things I Got Wrong
- First time through, I left the SSRF step out of the chain entirely — but it is
  the step that turns a leaked note into stolen credentials.
- I thought the secret access key came from reading the IAM policy. It comes
  from IMDS, as part of the role's temporary credentials.
- I assumed CloudTrail would log requests to IMDS. It doesn't: IMDS is local to
  the instance, and a request to it is not an AWS API call.

---

## 8. One-Line Summary (for resume/LinkedIn)

Traced an SSRF-to-IMDS credential theft chain in an AWS-style lab and mapped the controls and detections that stop it.

> I can trace a cloud attack chain from a public bucket and an SSRF bug to stolen
> IAM role credentials via the instance metadata service, and explain which
> control breaks each step and where a SOC would detect it.

---

## 9. MITRE ATT&CK Mapping

| Stage | Tactic | Technique |
|---|---|---|
| SSRF in the image fetcher | Initial Access | T1190 — Exploit Public-Facing Application |
| Reading credentials from IMDS | Credential Access | T1552.005 — Unsecured Credentials: Cloud Instance Metadata API |
| Using the stolen role credentials | Defense Evasion / Persistence | T1078.004 — Valid Accounts: Cloud Accounts |
| Reading data from the bucket | Collection | T1530 — Data from Cloud Storage |
