# 🧹 Full AWS Account Reset from Scratch with `cloud-nuke`

A step-by-step runbook for wiping an entire **sandbox/lab** AWS account across all enabled regions using **[`cloud-nuke`](https://github.com/gruntwork-io/cloud-nuke)** inside **AWS CloudShell**, then restoring a clean Default VPC so the account is ready for new labs at (near) `$0.00` ongoing cost.

> **⚠️ Permanent deletion.** `cloud-nuke aws --force` irreversibly deletes resources (EC2, VPCs, S3 buckets and their objects, EBS volumes/snapshots, RDS, DynamoDB, IAM users/roles, key pairs, and more) in **every enabled region**. Use it **only on personal sandbox/lab accounts**, never on production, shared, or AWS Organizations-managed accounts. Always back up code/data and run `--dry-run` first.

---

## 📋 Table of Contents
1. [What This Process Resets](#-what-this-process-resets)
2. [Before You Start (Read This!)](#-before-you-start-read-this)
3. [Step 1: Open AWS CloudShell](#-step-1-open-aws-cloudshell)
4. [Step 2: Install `cloud-nuke`](#-step-2-install-cloud-nuke)
5. [Step 3: Preview with `--dry-run`](#-step-3-preview-with---dry-run)
6. [Step 4: Wipe the Account (Two Passes)](#-step-4-wipe-the-account-two-passes)
7. [Step 5: Restore a Clean Default VPC](#-step-5-restore-a-clean-default-vpc)
8. [Step 6: Verify Zero Spend & Clean Up](#-step-6-verify-zero-spend--clean-up)
9. [Troubleshooting](#-troubleshooting)
10. [Limitations & FAQ](#-limitations--faq)

---

## 🎯 What This Process Resets

Running `cloud-nuke aws` **without** a `--region` flag scans every enabled region (typically 17–18; opt-in regions you haven't enabled are skipped) and deletes the resource types it supports:

| Category | Examples |
| :--- | :--- |
| **Compute & Containers** | EC2 instances, Auto Scaling groups, ECS/EKS clusters, Lambda functions |
| **Networking** | Custom VPCs, subnets, NAT Gateways, Internet Gateways, route tables, Elastic IPs, security groups, NACLs, load balancers |
| **Storage & Databases** | S3 buckets, EBS volumes/snapshots, RDS databases, DynamoDB tables |
| **Access & Keys** | IAM users, roles, groups, policies, OIDC providers, EC2 key pairs |

*(The exact list depends on your `cloud-nuke` version. Run `cloud-nuke aws --list-resource-types` to see it.)*

**Why do this?** Hands-on Terraform, Docker, and networking labs leave behind:
* Orphaned subnets, detached Internet Gateways, and broken route tables.
* Forgotten resources in unused regions that quietly bill you (e.g. NAT Gateways ≈ `$0.045–0.056/hr` ≈ `$35–40/month`, or public IPv4/Elastic IPs ≈ `$0.005/hr` each).
* `DependencyViolation` errors when deleting things manually in the Console.

`cloud-nuke` calls the official AWS delete APIs in dependency order, so the whole cleanup takes minutes with nothing installed locally.

**What stays behind:**
* AWS-managed **Service-Linked Roles** (e.g. `AWSServiceRoleForSupport`, `AWSServiceRoleForTrustedAdvisor`). They exist in every new account and cost `$0.00`.
* **Default VPC shells** in some regions. In my run, `cloud-nuke aws` removed the subnets/IGWs but left an empty Default VPC (see Step 5). Behavior can vary by version: `cloud-nuke` also has a separate `defaults-aws` command that deletes Default VPCs, and your `--dry-run` output shows what your version will touch.
* Anything `cloud-nuke` doesn't support, and account-level settings (billing, budgets, account alias, root user config). See [Limitations](#-limitations--faq).

---

## 🚨 Before You Start (Read This!)

1. **Sandbox accounts only.** Confirm you're in the right account: run `aws sts get-caller-identity` in CloudShell and check the Account ID.
2. **You may delete your own login.** `cloud-nuke` deletes IAM users and roles, which can include the identity you're signed in with (an IAM user, or a role used for SSO / federation such as `AWSReservedSSO_*`).
   * Safest setup: sign in as the **root user** or a dedicated admin you're happy to recreate.
   * If you use IAM Identity Center/SSO or must keep a specific user, **exclude IAM resource types** (see below) and delete IAM items manually.
3. **List supported resource types** to decide what to exclude:
   ```bash
   cloud-nuke aws --list-resource-types
   ```
   Then exclude every IAM-related type you want to keep (IAM covers users, roles, groups, policies, service-linked roles, OIDC providers, and more), for example:
   ```bash
   cloud-nuke aws --exclude-resource-type iam --exclude-resource-type iam-role --dry-run
   ```
   * Resource type names **change between versions** (recent releases standardized some of them), so copy the exact names from the `--list-resource-types` output (or run `cloud-nuke --help` / `cloud-nuke inspect` if your version has them) instead of trusting the example above.
   * `--exclude-resource-type` and `--resource-type` cannot be used together.
   * Always add `--dry-run` first and confirm the IAM items are no longer listed before running with `--force`.
4. **Back up** anything you want to keep: S3 data, RDS snapshots (note: snapshots are deleted too), Terraform state, code.
5. **Optional safety net:** create a **Zero-Spend / $1 Budget** under *Billing and Cost Management → Budgets* so AWS emails you if anything starts charging.

---

## 🚀 Step 1: Open AWS CloudShell

1. Sign in to the **AWS Management Console**.
2. Click the **CloudShell icon (`>_`)** in the top navigation bar.
3. Wait 10–20 seconds for the terminal to initialize.

**✅ Expected output:**
```text
~ $
```

---

## 📦 Step 2: Install `cloud-nuke`

### 2.1 Disable anonymous telemetry (optional)
```bash
export DISABLE_TELEMETRY=1
```
**✅ Expected:** a fresh `~ $` prompt, no errors.

### 2.2 Download, make executable, move onto your PATH
```bash
wget https://github.com/gruntwork-io/cloud-nuke/releases/latest/download/cloud-nuke_linux_amd64
chmod +x cloud-nuke_linux_amd64
sudo mv cloud-nuke_linux_amd64 /usr/local/bin/cloud-nuke
```
**✅ Expected:** a line similar to `'cloud-nuke_linux_amd64' saved [...]`.

> **Note:** If your CloudShell is ARM-based (Graviton), download `cloud-nuke_linux_arm64` instead. Check with `uname -m` (`x86_64` = amd64, `aarch64` = arm64).

### 2.3 Verify
```bash
cloud-nuke --version
```
**✅ Expected:** e.g. `cloud-nuke version v0.53.0` (yours may be newer).

---

## 🔍 Step 3: Preview with `--dry-run`

```bash
cloud-nuke aws --dry-run
```

**✅ Expected:**
* Scans all enabled regions.
* Prints a **Found Resources** table (EC2, VPCs, subnets, security groups, key pairs, S3, IAM, …).
* **Nothing is deleted.**

**Review the list carefully.** If anything shouldn't be deleted, stop and use `--exclude-resource-type` (see above).

> **💡 Tip:** To limit the scope to specific regions (e.g. Mumbai and N. Virginia):
> ```bash
> cloud-nuke aws --region ap-south-1 --region us-east-1 --dry-run
> ```

---

## 💥 Step 4: Wipe the Account (Two Passes)

### 4.1 Pass 1: delete everything discovered
```bash
cloud-nuke aws --force
```

**What happens:**
1. A **10-second countdown**: your last chance to press `CTRL+C`.
2. Resources are deleted in batches with a live progress bar.
3. A summary table shows `✅` for deleted resources.

### 4.2 Pass 2: clear dependency leftovers
When Pass 1 returns to `~ $`, run the same command again:
```bash
cloud-nuke aws --force
```

**✅ Expected:**
* Finishes in roughly 30–60 seconds.
* Subnets and security groups that were blocked in Pass 1 now show `✅`.
* Only protected AWS system roles remain with `❌`. This is normal.

### 4.3 Confirm nothing is left
```bash
cloud-nuke aws --dry-run
```
Remaining items should be limited to service-linked roles and default VPC shells.

---

## 🌐 Step 5: Restore a Clean Default VPC

Many beginner services (e.g. the EC2 launch wizard) expect a Default VPC. Restore one in your working region. The example uses **Mumbai (`ap-south-1`)**, so replace it with yours.

### 5.1 Inspect current state
```bash
aws ec2 describe-vpcs --region ap-south-1 \
  --filters "Name=is-default,Values=true" \
  --query "Vpcs[0].{VpcId:VpcId,CidrBlock:CidrBlock}"

aws ec2 describe-subnets --region ap-south-1 \
  --filters "Name=default-for-az,Values=true" \
  --query "Subnets[*].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock}"

aws ec2 describe-internet-gateways --region ap-south-1 \
  --query "InternetGateways[*].{IGW:InternetGatewayId,AttachedVpc:Attachments[0].VpcId}"
```

### 5.2 Delete the empty shell VPC (only if subnets and IGWs are `[]`)
If a `VpcId` exists but subnets and IGWs are empty, `create-default-vpc` would fail with `DefaultVpcAlreadyExists`. Delete the shell first:

```bash
# Replace <empty-vpc-id> with the VpcId from Step 5.1
aws ec2 delete-vpc --vpc-id <empty-vpc-id> --region ap-south-1
```

If the VPC delete fails with `DependencyViolation`, a leftover security group, route table, or ENI is still attached; remove it, then retry.

### 5.3 Create a fresh Default VPC
```bash
aws ec2 create-default-vpc --region ap-south-1
```
**✅ Expected:**
```json
{
    "Vpc": {
        "CidrBlock": "172.31.0.0/16",
        "IsDefault": true,
        "VpcId": "vpc-xxxxxxxxxxxxxxxxx"
    }
}
```

### 5.4 Verify subnets and Internet Gateway
Re-run the `describe-subnets` and `describe-internet-gateways` commands from 5.1.

**✅ Expected:**
* **3 public subnets** (`ap-south-1a/b/c`) with `/20` CIDRs. *(Region AZ count varies.)*
* **1 Internet Gateway** attached to the new VPC.
* **1 main route table** with `0.0.0.0/0 → igw-…` and **1 default security group**.

### 5.5 (Optional) Restore Default VPCs in other regions
```bash
for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  echo "== $r =="
  aws ec2 create-default-vpc --region "$r" 2>&1 | grep -E "VpcId|DefaultVpcAlreadyExists" || true
done
```
Regions where the shell VPC still exists will print `DefaultVpcAlreadyExists`; handle them as in 5.2.

---

## 🧼 Step 6: Verify Zero Spend & Clean Up

### 6.1 Remove the binary
```bash
sudo rm -f /usr/local/bin/cloud-nuke
```

### 6.2 Cost check
| Resource | Cost |
| :--- | :--- |
| Default VPC, subnets, IGW, route tables, security groups | **$0.00** |
| NAT Gateways, Elastic IPs, EC2, EBS, RDS, load balancers | **Deleted**, so no ongoing charges |
| Service-Linked Roles | **$0.00** |

Also confirm in the Console:
* **Billing and Cost Management → Cost Explorer** (give it up to 24 hours to reflect changes).
* **Resource Groups & Tag Editor → Tag Editor**: search *All regions* and *All resource types* to spot stragglers.

---

## 🛠️ Troubleshooting

| Message / Issue | Meaning | Action |
| :--- | :--- | :--- |
| `WARNING: DependencyViolation (non-fatal, will retry next run)` | A subnet or security group is waiting for an instance/ENI to finish terminating. | Run `cloud-nuke aws --force` again. |
| `ERROR: NoSuchEntity` / `NoSuchBucket (404)` | A parent resource's cleanup already removed it. | Ignore. |
| `iam-service-linked-role … FAILED` | AWS-protected roles (`Support`, `TrustedAdvisor`, `Organizations`, …). | Ignore; present in every new account at `$0.00`. |
| `DefaultVpcAlreadyExists` | An empty shell Default VPC remains. | `aws ec2 delete-vpc --vpc-id <id> --region <region>`, then re-run `create-default-vpc`. |
| EC2 launch wizard says **"No subnets found"** | Console region differs from where you restored the Default VPC. | Switch the top-right region dropdown (e.g. to `ap-south-1`). |
| `AccessDenied` on many resources | Your identity lacks permissions, or an SCP blocks deletion. | Use an admin identity; check Organizations SCPs. |
| Locked out after the wipe | Your IAM user/role was deleted. | Sign in as root and recreate admin access; next time exclude IAM types. |
| S3 bucket deletion is slow or fails | Very large or versioned buckets, or object lock enabled. | Re-run, or empty the bucket manually and delete it. |

---

## ❓ Limitations & FAQ

**Is this a true "factory reset"?**
Not exactly. `cloud-nuke` only deletes resource types it supports, and it can't change account-level settings. Treat it as a very thorough cleanup, then verify with Tag Editor and Cost Explorer. If you need a guaranteed-pristine account, closing it and opening a new one is the only absolute reset.

**Does it work on AWS Organizations member accounts?**
It runs, but SCPs and org-level resources can interfere, and you could delete things your organization depends on. Don't use it there.

**Can I run it from my laptop instead?**
Yes. Install the binary and configure credentials with `aws configure` or SSO. CloudShell just avoids local setup.

**Can I keep certain resources?**
Yes. Use `--exclude-resource-type`, or a [config file](https://github.com/gruntwork-io/cloud-nuke#config-file) to filter by name, tags, or age (`--config`). Always confirm with `--dry-run`.

---

## 📚 References
* [`cloud-nuke` on GitHub](https://github.com/gruntwork-io/cloud-nuke)
* [AWS CloudShell docs](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)
* [Default VPCs in AWS](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html)

---

*Use at your own risk. Deletions are permanent.*
