# Project 4: Multi-Team Access Control with IAM (+ Linux Verification)

## 🎯 Key Takeaways (Quick Refresher)
- Implemented least-privilege access using IAM Groups, Users, Roles, and custom JSON policies for three simulated teams (Dev, Ops, Finance)
- Attached an IAM Role to an EC2 instance and used the Linux CLI to prove permissions actually worked (and were denied where they should be)
- Practiced the difference between identity-based policies (attached to users/groups) and roles (temporary, assumable access)
- Enforced account-wide password policy and MFA on at least one user
- Learned to read and write IAM policy JSON from scratch instead of relying only on AWS managed policies

---

## Business Scenario
A growing startup has three teams — Dev, Ops, and Finance — sharing a single AWS account. Everyone has been using one shared IAM user (or worse, the root account), which is a major security and audit risk. You've been brought in to redesign access using least-privilege IAM best practices, and to prove — not just claim — that the permissions work as intended.

## Problem
- No separation of duties between teams
- No audit trail (everyone looks like "the same user" in CloudTrail)
- Risk of accidental or malicious over-permissioned actions (e.g., Finance deleting an EC2 instance)
- No MFA, weak password policy

## Solution
Design and implement a proper IAM structure, then validate it end-to-end using an EC2 instance and the AWS CLI from Linux — so the proof isn't just "policy looks right in the console," it's "the terminal confirms it."

## AWS Services Used
- IAM (Users, Groups, Roles, Policies)
- EC2 (for CLI-based verification)
- (Optional) CloudTrail — to show who did what

## Architecture / Access Design

| Group | Represents | Permissions |
|---|---|---|
| `Developers` | App engineers | Manage EC2 + S3, no IAM or Billing access |
| `Ops` | Infra team | Broader EC2/VPC management, no IAM user management |
| `FinanceReadOnly` | Finance team | Read-only Cost Explorer / Billing access, nothing else |

**Role:** `EC2-S3-ReadRole` — attached to an EC2 instance so an app can read from S3 without hardcoded access keys.

## Build Steps
1. **Create the groups:** `Developers`, `Ops`, `FinanceReadOnly`
2. **Write custom JSON policies** for each group (not just AWS managed policies) — this is the part that actually teaches least privilege
3. **Create IAM users**, assign each to exactly one group (no standalone permissions attached directly to a user)
4. **Enable MFA** on at least one user account
5. **Tighten the account password policy** (minimum length, rotation, complexity)
6. **Create the IAM Role** (`EC2-S3-ReadRole`) with an S3 read-only policy, trust relationship set to EC2
7. **Launch an EC2 instance**, attach the role
8. **SSH into the instance** (Linux practice: connecting, basic navigation)
9. **Install/configure AWS CLI** on the instance
10. **Run verification commands:**
    - `aws s3 ls` → should succeed (role allows S3 read)
    - `aws iam list-users` → should fail with AccessDenied (proof of least privilege)
11. **Screenshot the allow/deny CLI output** — this is your best interview and IG content proof

## Problems You'll Likely Hit (document as you go)
- Trust policy misconfiguration on the role (EC2 can't assume it)
- Overly broad policy that "works" but isn't actually least-privilege
- CLI not picking up instance role credentials (usually a region or IMDS config issue)

## Skills Demonstrated
- IAM policy JSON authoring (not just clicking managed policies)
- Groups vs. Users vs. Roles — when to use each
- Principle of least privilege in practice, not just theory
- Linux CLI verification of cloud permissions
- MFA and account security hardening

## Interview Summary
"I redesigned IAM access for a simulated multi-team AWS environment, writing custom least-privilege policies for three teams, enforcing MFA, and validating the entire setup by SSHing into an EC2 instance and proving allowed vs. denied actions directly from the AWS CLI."

## 🏀 Basketball Analogy (for Sixth Man Renzo content)
IAM Groups are like position groups on a roster — guards run certain plays, bigs run others. A Role is like a "sixth man" badge: temporary, situational access that gets handed off for a specific job, not a permanent locker. Least privilege is just good roster management — nobody gets minutes they haven't earned, and nobody's running plays outside their position.

