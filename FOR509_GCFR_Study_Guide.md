# FOR509 / GCFR Study Guide

**Course:** SANS FOR509 — Enterprise Cloud Forensics and Incident Response
**Certification:** GIAC Cloud Forensics Responder (GCFR)
**Exam format:** Proctored, open-book (printed/bound index allowed, no digital devices) — question count/time/passing score follow the standard GIAC pattern (~75-115 questions, 3 hours, ~70%+ pass mark) but **verify current numbers on giac.org before test day**, GIAC updates these periodically.

> This guide is built from general FOR509/GCFR course structure and public cloud IR/DFIR knowledge. It is **not** a substitute for the official SANS courseware — cross-check against your actual books/labs since GIAC updates exam blueprints and SANS updates course content between releases. Use this as a scaffold for your own index, not the index itself.

---

## 1. How to Use This Guide + Index-Building Strategy

- Like GCFA, GCFR is open-book — your real deliverable is a **tabbed, alphabetized personal index**, organized by *cloud provider* first, then by *log source / service* within each provider. Cloud content is naturally siloed (AWS vs. Azure vs. M365 vs. GCP), so a provider-first index structure beats a pure alphabetical dump.
- For each service/log source, index as: `Provider — Service/Log — Book#/Page# — what it shows / retention / how to query it`.
- Prioritize indexing: exact CLI query syntax (`aws cloudtrail lookup-events`, KQL for Sentinel/Azure, PowerShell for M365), log retention defaults per service, and the specific field names that answer "who did what, from where, when."
- This course leans harder on **log analysis and identity/access reconstruction** than on disk/memory imaging — cloud IR is mostly "which API call log has the answer," so index by *question you're trying to answer* as much as by tool name.
- Do labs twice: once following the book, once from memory/cheatsheet only. The exam tests applied recognition (pick the right log source for a given attack pattern), not rote recall.
- Timebox exam questions — flag and move on.

---

## 2. Section 1 — Cloud Fundamentals for Forensics & IR

### Core concepts
- **Shared Responsibility Model** — know exactly where the line sits for IaaS vs. PaaS vs. SaaS. In IaaS (EC2/Azure VMs) you own the guest OS and can do traditional forensics; in SaaS (M365, Google Workspace) you're entirely dependent on provider-exposed logs — there is no disk to image.
- **Cloud service models:** IaaS, PaaS, SaaS — and what forensic access each realistically gives you (full memory/disk access → API/config access → log-only access, roughly in that order of decreasing visibility).
- **Multi-tenancy implications** — evidence isolation, provider-side data you can subpoena/request vs. what you can pull yourself via API.
- **Why cloud IR differs from traditional IR:** no physical custody of media, evidence lives in provider logging services with **finite retention** (a huge scoping constraint — the clock is running the moment you suspect an incident), elasticity/ephemeral compute (an EC2 instance or container may not exist anymore by the time you're engaged), and API-driven everything (nearly every attacker and defender action is itself a loggable API call).
- **Volatility in cloud terms** — ephemeral compute/containers > in-memory data > logs with short retention > logs with long retention > snapshots/backups. Prioritize collection accordingly; an auto-scaling group can terminate your evidence instance in minutes.
- **Legal/jurisdictional considerations** — data residency, provider ToS on forensic acquisition, subpoena/preservation request process for provider-held data you can't pull yourself.

### Cloud IR readiness (preparation phase, why it matters for GCFR)
- Logging must be **enabled and centralized before** an incident (CloudTrail multi-region trail, Azure diagnostic settings, M365 Unified Audit Log) — the exam will test recognizing when a needed log source *wasn't* enabled and what that means for scope.
- Cross-account/cross-subscription logging strategy (centralized log account/subscription) as a maturity marker.
- Incident response roles shift in cloud: cloud provider support/TAM becomes a stakeholder, IAM/identity team is central to almost every cloud incident.

---

## 3. Section 2 — AWS Forensics & Incident Response

### Key log/evidence sources
| Source | What it shows | Retention/notes |
|---|---|---|
| **CloudTrail** | API call history (who, what action, source IP, user agent, timestamp) across nearly all AWS services | 90 days in event history by default; needs a trail + S3 bucket for long-term/complete retention; **management events vs. data events** — data events (e.g., S3 object-level) are opt-in and cost extra |
| **VPC Flow Logs** | Network flow metadata (src/dst IP, port, protocol, bytes, ACCEPT/REJECT) at ENI/subnet/VPC level | No payload — metadata only; must be explicitly enabled per VPC/subnet/ENI |
| **GuardDuty** | Managed threat detection findings (anomalous API calls, known-bad IPs, credential compromise indicators, crypto-mining) | Findings retained per GuardDuty settings; correlates CloudTrail + VPC Flow Logs + DNS logs internally |
| **S3 Access Logs / CloudTrail data events** | Object-level access (GetObject, PutObject, DeleteObject) | S3 server access logs are separate from CloudTrail data events — know both exist |
| **IAM Access Analyzer / Credential Report** | Over-permissioned roles/users, unused credentials, external trust relationships | Point-in-time — not a log, but critical for scoping blast radius |
| **CloudWatch Logs** | Application/service logs, Lambda execution logs, custom app logging | Retention configurable per log group (default: never expire unless set) |
| **Route 53 Query Logging / Resolver Query Logs** | DNS queries from within VPC | Must be explicitly enabled |
| **EBS Snapshots** | Point-in-time disk image of an EC2 instance's volume | Closest AWS analog to traditional disk forensics — snapshot first, analyze from a forensic/analysis account, never on the live instance |
| **Config / Config Rules** | Resource configuration history and drift over time | Useful for "when did this security group rule change" type questions |

### EC2 / compute forensics
- **Memory acquisition on EC2** is harder than on-prem — no direct hypervisor access as a customer; rely on **in-guest memory tools** (WinPmem, LiME) run before termination, or leverage instance snapshot + forensic boot in an isolated analysis VPC.
- **Isolation containment pattern:** detach from Auto Scaling Group → change security group to a fully-isolated "quarantine" SG (no inbound/outbound except analyst access) → snapshot EBS volumes → **do not terminate the instance** until acquisition is complete (termination can be irreversible depending on volume delete-on-termination settings).
- **Golden AMI / infrastructure-as-code comparison** — diff a suspect instance's configuration against the known-good AMI/Terraform baseline to spot drift (an efficient way to find what changed without full imaging).

### Identity & access abuse patterns (AWS)
- **IAM credential compromise** — leaked access keys (GitHub, client-side JS, misconfigured EC2 metadata service exposure via SSRF → IMDSv1 credential theft). Know **IMDSv2** as the mitigation (session-oriented, defeats simple SSRF credential theft).
- **AssumeRole abuse / privilege escalation chains** — `sts:AssumeRole`, trust policy misconfig allowing cross-account escalation; CloudTrail `AssumeRole` events show the pivot chain.
- **Console login without MFA, anomalous source IP/region for API calls, impossible travel** — classic CloudTrail-derived indicators.
- **Persistence mechanisms in AWS:** new IAM users/access keys, Lambda function backdoors, EC2 launch templates with malicious user-data scripts, modified security group rules opening broad ingress, GuardDuty/CloudTrail *disabling* (huge red flag — check `StopLogging`/`DeleteTrail` events).

---

## 4. Section 3 — Azure Forensics & Incident Response

### Key log/evidence sources
| Source | What it shows | Notes |
|---|---|---|
| **Azure AD / Entra ID Sign-in Logs** | Interactive/non-interactive sign-ins, conditional access results, MFA status, source IP/location, device info | Central to almost every Azure/M365 identity investigation |
| **Azure AD / Entra ID Audit Logs** | Directory changes — user/group/app creation, role assignments, app registrations, consent grants | Look here for persistence via new app registrations / service principals |
| **Azure Activity Log** | Subscription-level control-plane operations (resource create/modify/delete, RBAC changes) | Azure's rough equivalent of CloudTrail management events |
| **NSG Flow Logs** | Network flow metadata at the Network Security Group level | Azure's equivalent of VPC Flow Logs |
| **Microsoft Sentinel** | SIEM/SOAR layer correlating the above + KQL-based hunting | Know basic KQL query shape for the exam (`SigninLogs | where ...`) |
| **Defender for Cloud / Defender for Endpoint** | Threat detection findings across resources/endpoints | Azure's rough equivalent of GuardDuty + EDR combined |
| **Diagnostic Settings** | The mechanism that routes resource-level logs to a Log Analytics workspace/storage/Event Hub | If this wasn't configured before the incident, that log source may simply not exist — a common exam trap |

### Identity-centric attack patterns (Azure AD/Entra ID)
- **OAuth consent phishing / illicit consent grants** — malicious app registration tricks a user into granting delegated permissions (mail read, files read); check Entra ID audit logs for `Consent to application` events and unfamiliar app registrations.
- **Service principal / app registration abuse** — attacker creates a new app registration + client secret for persistent, MFA-independent access; hunt `Add service principal`, `Add application`, `Add service principal credentials` audit events.
- **Conditional Access bypass / legacy auth** — attackers targeting protocols that don't support modern auth/MFA (IMAP/POP/legacy SMTP) as a bypass path; sign-in logs show the client app/protocol used.
- **Golden SAML (ADFS)** analog to Golden Ticket for federated identity — forging SAML tokens with a stolen federation signing certificate.
- **Password spray / credential stuffing** — burst of failed sign-ins across many accounts from few IPs, visible in sign-in logs; distinguish from normal user error patterns.

---

## 5. Section 4 — Microsoft 365 (M365) Forensics & Incident Response

### Key log/evidence sources
| Source | What it shows | Notes |
|---|---|---|
| **Unified Audit Log (UAL)** | Cross-workload M365 activity — Exchange, SharePoint, OneDrive, Teams, Power Platform | Must be enabled (on by default in current tenants, but verify); default retention varies by license tier (90 days to 1 year+) — **license tier directly limits your investigation window**, a frequent exam theme |
| **Mailbox Audit Logging** | Per-mailbox actions — `MailItemsAccessed`, `Send`, `SoftDelete`, `HardDelete`, inbox rule creation | `MailItemsAccessed` is the key event for proving actual mail *access* (not just login) in BEC cases |
| **Exchange Online — mail flow / message trace** | Message delivery path, transport rules | Message trace has a much shorter retention window than UAL |
| **SharePoint/OneDrive audit events** | File access, sharing link creation, download, external sharing | Look for `SharingSet`, `AnonymousLinkCreated` in exfiltration scenarios |
| **Azure AD Sign-in Logs (shared with §4)** | Ties M365 access back to the identity/session that performed it | |

### Business Email Compromise (BEC) investigation pattern (heavily emphasized)
1. Confirm compromise: anomalous sign-in (impossible travel, new device/location, legacy auth) in sign-in logs.
2. Check for **inbox rule creation** — attacker rules that auto-forward or hide replies (e.g., rules moving messages matching "invoice"/"wire" to RSS Feeds/deleted items) are a near-universal BEC persistence/evasion technique.
3. Check `MailItemsAccessed` and search/export events to determine what was actually read/exfiltrated, not just what was logged in.
4. Check for **OAuth app grants** and **mail forwarding rule (transport rule) additions** at the tenant level, not just mailbox level.
5. Remediate: revoke sessions/tokens (not just password reset — token theft survives a password change unless sessions are explicitly revoked), remove malicious inbox rules and app registrations, re-enable/verify MFA and Conditional Access.

### Why "just reset the password" fails
- Stolen **refresh tokens / session cookies** (via AiTM phishing kits, e.g. Evilginx-style proxies) survive a password reset — investigation must include session/token revocation (`Revoke-AzureADUserAllRefreshToken` or equivalent) as a required containment step, and the exam expects you to know this distinction.

---

## 6. Section 5 — Google Workspace & GCP Forensics (lighter emphasis, know the parallels)

- **GCP Cloud Audit Logs** (Admin Activity, Data Access, System Event) — GCP's equivalent of CloudTrail/Azure Activity Log; Admin Activity logs are always on, Data Access logs are opt-in per service (parallel to AWS data events).
- **VPC Flow Logs (GCP)** — same concept as AWS/Azure network metadata logging.
- **Google Workspace Admin console / audit log (Alert Center, Login audit, Drive audit)** — Workspace's equivalent of the M365 Unified Audit Log; same investigative pattern (sign-in anomalies → OAuth app grants → sharing/exfil events).
- **Key exam takeaway:** the *pattern* is identical across all three major clouds/SaaS suites — identity log → authorization/consent log → data access log → network log. Map new terminology onto this pattern rather than memorizing each provider as unrelated.

---

## 7. Section 6 — Containers, Kubernetes & Serverless Forensics

- **Container ephemerality** — a compromised container may be destroyed/redeployed by the orchestrator before acquisition; prioritize **logging to a persistent, off-host destination** (centralized logging) over host-based acquisition, which may simply not be possible in time.
- **Kubernetes audit logs** — API server audit log is the CloudTrail-equivalent for a cluster (who did what `kubectl`/API action, from where).
- **Key K8s forensic artifacts:** pod logs (`kubectl logs`, but lost on pod deletion unless shipped elsewhere), etcd (cluster state store — high-value target, rarely directly exposed), container runtime logs, admission controller logs.
- **Common K8s attack patterns:** overly permissive RBAC bindings, exposed kubelet API, container escape to host, malicious/backdoored container images from untrusted registries, exposed Kubernetes dashboard.
- **Lambda/serverless forensics** — CloudWatch Logs is your primary (often only) evidence source; no underlying host to image; check function code/version history and execution role permissions for scope.

---

## 8. Section 7 — Cloud Incident Response Methodology, Containment & Scoping

### Cloud-adapted IR lifecycle
- Same PICERL backbone as FOR508 (Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned), but containment actions differ fundamentally:
  - **Network isolation** = security group/NSG change, not unplugging a cable.
  - **Account/credential containment** = disable IAM user/service principal, rotate access keys/secrets, revoke OAuth tokens/refresh tokens and active sessions.
  - **Compute containment** = snapshot before terminating; be aware auto-scaling/orchestration can "clean up" your evidence if not paused first.

### Scoping in cloud
- Enumerate **all** identities/roles the compromised credential could reach (`AssumeRole` chains, group memberships, app permission grants) — blast radius in cloud is a graph problem (identity → role → resource), not a physical network diagram.
- Check for **logging tampering** as an early scoping step — did the attacker disable CloudTrail, delete a trail, lower Azure diagnostic settings, or disable mailbox audit logging? Absence of expected logs is itself evidence.
- Cross-reference **billing/cost anomalies** as an underused detection/scoping signal (e.g., sudden EC2 spend spike = crypto-mining, unexpected data transfer costs = exfiltration).

### Evidence preservation specifics
- Export logs to immutable storage (e.g., S3 with Object Lock / write-once) before retention windows expire — this is often the single most time-critical action in a cloud IR engagement.
- Chain of custody in cloud still requires documenting who/what/when, but "acquisition" is frequently an **API export/log pull with a hash of the export**, not an imaged drive.

---

## 9. Consolidated Tool & Query Reference

| Category | Tools / Query Languages |
|---|---|
| AWS log query | `aws cloudtrail lookup-events`, Athena over CloudTrail S3 logs, GuardDuty console |
| Azure/M365 log query | KQL (Sentinel/Log Analytics), Azure AD PowerShell / Microsoft Graph, `Search-UnifiedAuditLog` (Exchange Online PowerShell) |
| GCP log query | Cloud Logging (`gcloud logging read`), Cloud Audit Logs Explorer |
| Memory (in-guest, cloud VM) | WinPmem, LiME (same tools as FOR508, run inside the guest before acquisition) |
| Open-source cloud IR frameworks | Cado, DFIR-focused Velociraptor artifacts for cloud, Prowler/ScoutSuite (config/posture, useful for scoping) |
| K8s forensics | `kubectl logs`/`describe`, Kubernetes audit log review, Falco (runtime detection, if deployed) |
| Threat intel/enrichment | MISP, TheHive, VirusTotal *(same as your existing home-soc-lab / FOR508 toolset)* |

*(See [README.md](README.md) for what you already have configured in this repo's home-dfir-lab/home-soc-lab — Volatility 3, MemProcFS, Wazuh, TheHive apply to the on-host/in-guest portions of cloud IR the same way they do to traditional IR.)*

---

## 10. Exam-Day Checklist

- [ ] Printed/bound index tabbed **by cloud provider/service** (AWS / Azure / M365 / GCP / K8s), not just alphabetical
- [ ] Quick-reference sheet: log source name → what it shows → default retention, for every major service across all providers
- [ ] KQL cheat sheet (Sentinel/Log Analytics common query patterns)
- [ ] CloudTrail/Azure AD/UAL event-name cheat sheet (the cloud equivalent of the FOR508 Event ID table)
- [ ] BEC investigation step-by-step flow memorized (sign-in → inbox rule → MailItemsAccessed → OAuth grant → token revocation)
- [ ] Shared Responsibility Model diagram (IaaS/PaaS/SaaS) redrawn from memory
- [ ] Practice exams completed (GIAC practice tests) with wrong answers reviewed and added to index gaps
- [ ] Confirm current GIAC exam logistics (question count, time, passing score) on giac.org — these are periodically revised

---

## 11. Suggested Study Sequence (adapt to your timeline)

1. Week 1: Section 1 (cloud fundamentals) + Section 7 (IR methodology) — the conceptual scaffolding everything else hangs on
2. Week 2: Section 2 (AWS) — deepest single-provider section, budget extra time on CloudTrail/IAM
3. Week 3: Section 3 (Azure) + Section 4 (M365) — pair these, identity concepts overlap heavily (Entra ID underlies both)
4. Week 4: Section 5 (Google Workspace/GCP) — lighter, mostly pattern-matching against what you learned in weeks 2-3
5. Week 5: Section 6 (containers/K8s/serverless) — narrower but tests a genuinely different acquisition mindset (ephemerality)
6. Week 6: Full practice exam + index gap-filling, focused especially on the BEC investigation flow and cross-provider log-source recall under time pressure

---

*Cross-reference: [FOR508_GCFA_Study_Guide.md](FOR508_GCFA_Study_Guide.md) for the on-host/memory/timeline forensics fundamentals this course builds on, and [Russia.md](Russia.md), [DPRK.md](DPRK.md), [Iran.md](Iran.md) for threat actor TTPs relevant to cloud/identity-based intrusions (e.g., APT29's use of OAuth consent phishing and cloud credential abuse).*
