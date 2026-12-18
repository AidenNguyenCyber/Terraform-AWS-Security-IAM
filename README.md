# AWS Security and Identity Management with Terraform

**S3 access protection · IAM users and policies · policy attachments · Secrets Manager**  
KodeKloud: Nautilus DevOps hands-on Terraform labs

![Capybara-themed AWS Security and IAM with Terraform cover](images/security-iam-capybara-cover.jpg)

## Overview

I completed **five independent Terraform labs** focused on AWS security and identity administration. The exercises covered keeping an S3 bucket private, creating an IAM user, defining a custom EC2 viewing policy, storing an application secret, and attaching an existing policy to an existing IAM user.

Each lab used its own Terraform configuration and resources. The users and policies were not shared between exercises.

**Tools:** Terraform · AWS provider · Amazon S3 · AWS IAM · AWS Secrets Manager · HCL · `jsonencode`

### Lab Summary

| Lab | Exercise | Verified Terraform result |
|---|---|---|
| 13 | Create an S3 bucket with Block Public Access | 2 added, 0 changed, 0 destroyed |
| 14 | Provision an IAM user | 1 added, 0 changed, 0 destroyed |
| 16 | Create a custom IAM viewing policy | 1 added, 0 changed, 0 destroyed |
| 24 | Create a Secrets Manager secret and version | 2 added, 0 changed, 0 destroyed |
| 27 | Attach an existing IAM policy to an existing user | 1 added, 0 changed, 0 destroyed |

![Conceptual overview of five separate Terraform AWS security and IAM exercises](images/security-iam-five-lab-overview.png)

*The diagram groups the five exercises. Each section below includes its Terraform deployment output.*

## Deployment Approach

For new configurations, I initialized the working directory before reviewing and applying the plan:

```bash
terraform init
terraform plan
terraform apply
```

`init` prepared the working directory and provider, `plan` showed the proposed changes, and `apply` executed the configuration after approval. I checked the completion output after each apply. Lab 27 used an existing configuration; its recorded steps were `plan` and `apply`.

## 1. Protect an S3 Bucket from Public Access: Lab 13

**Scenario:** The Nautilus team needed private storage for internal files and wanted to reduce the risk of accidentally exposing an S3 bucket to the public.

I created a bucket named `datacenter-s3-178518402` and applied all four S3 Block Public Access settings through Terraform:

```hcl
resource "aws_s3_bucket" "datacenter" {
  bucket = "datacenter-s3-178518402"
}

resource "aws_s3_bucket_public_access_block" "datacenter" {
  bucket = aws_s3_bucket.datacenter.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

The `bucket` reference connects the public access settings to the newly created bucket, so I did not need to copy its identifier into the second resource. Together, the four controls cover public ACLs and public bucket policies. For example, `block_public_acls` prevents new public ACLs, while `ignore_public_acls` prevents public ACLs from granting access. The policy-related settings similarly help prevent or restrict public bucket policies. Private access still needs its own permissions and testing.

![Terraform confirms the S3 bucket and public access block resources were created](images/01-s3-public-access-block.png)

**Result:** Terraform reported **2 resources added**: the S3 bucket and its Block Public Access configuration. All four settings were defined as `true`. I did not test anonymous access or inspect the bucket contents.

## 2. Provision an IAM User: Lab 14

**Scenario:** The DevOps team needed a repeatable way to create AWS identities as its cloud environment expanded.

I used `aws_iam_user` to provision `iamuser_jim`:

```hcl
resource "aws_iam_user" "jim" {
  name = "iamuser_jim"
}
```

The `jim` label identifies the resource inside Terraform; `iamuser_jim` is its AWS username. The resource created the identity; credentials and permissions would require additional configuration.

![Terraform apply confirms creation of iamuser_jim](images/02-iam-user-creation.png)

**Result:** Terraform reported **1 resource added**, creating the IAM user. The exercise did not configure a console password, access keys, or permissions. The user could not sign in or use AWS APIs at this stage.

## 3. Define a Custom IAM Viewing Policy: Lab 16

**Scenario:** Some users need to inspect EC2 resources for operational work without being able to launch, change, or delete instances.

I created `iampolicy_james` with a small set of EC2 `Describe` actions:

```hcl
resource "aws_iam_policy" "james" {
  name = "iampolicy_james"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeSnapshots",
        "ec2:DescribeTags"
      ]
      Resource = "*"
    }]
  })
}
```

`jsonencode` converts the Terraform expression into the JSON IAM policy document AWS expects. Specifying individual `Describe` actions is more limited than granting broad EC2 management permissions. The `Resource = "*"` scope applies those viewing actions to the resources those APIs support. It does not mean the policy grants every EC2 action; the `Action` list controls which API operations this statement permits. Even so, the effective access of an IAM identity depends on all policies and applicable permission boundaries, so policy creation is not a substitute for testing access.

![Terraform confirms successful creation of the custom IAM policy](images/03-iam-read-only-policy.png)

**Result:** Terraform reported **1 resource added** for `iampolicy_james`. The policy was **created but not attached** to a user, group, or role in this lab, and I did not test effective permissions.

## 4. Store a Secret in AWS Secrets Manager: Lab 24

**Scenario:** Application credentials should have a dedicated storage location instead of being kept in ordinary application configuration files.

The exercise created the secret `datacenter-secret` and a corresponding secret version containing a username/password pair:

```hcl
resource "aws_secretsmanager_secret" "datacenter" {
  name = "datacenter-secret"
}

resource "aws_secretsmanager_secret_version" "datacenter" {
  secret_id = aws_secretsmanager_secret.datacenter.id

  secret_string = jsonencode({
    username = "admin"
    password = "<REDACTED>"
  })
}
```

*The supplied lab password has been replaced with `<REDACTED>`.*

The `aws_secretsmanager_secret` resource establishes the named secret, while `aws_secretsmanager_secret_version` stores its value. The `secret_id` reference links them, and `jsonencode` produces the structured secret string.

![Terraform confirms creation of a Secrets Manager secret and its version](images/04-secrets-manager-deployment.png)

**Result:** Terraform reported **2 resources added**: the secret and secret version. The saved results do not confirm application retrieval, rotation, or the secret's IAM access policy.

**Protecting inputs and state:** Putting a password in Terraform configuration can still expose it through Terraform state, even when the destination is Secrets Manager. Sensitive state files and real credentials should not be committed to a public repository. A production workflow should use appropriately protected secret inputs, access controls, and state storage. Marking an input variable as `sensitive` may suppress its display in some Terraform output, but it does **not**, by itself, remove the value from Terraform state. Secret retrieval and rotation would need separate exercises.

## 5. Attach an IAM Policy to an Existing User: Lab 27

**Scenario:** An IAM user and a policy already existed, but the organization still needed to associate the policy with that user.

I added the attachment below to the existing Terraform configuration:

```hcl
resource "aws_iam_user_policy_attachment" "mariyam" {
  user       = aws_iam_user.user.name
  policy_arn = aws_iam_policy.policy.arn
}
```

In this lab, those references resolved to **`iamuser_mariyam`** and **`iampolicy_mariyam`**. The attachment used the existing resources' name and ARN. Terraform state linked those resource blocks to their AWS identifiers, and the references selected the correct user and policy. The plan added one association while retaining both identity resources.

![Terraform confirms an IAM policy attachment to the existing IAM user](images/05-policy-attachment.png)

**Result:** Terraform reported **1 resource added, 0 changed, 0 destroyed** for the attachment. This is a separate exercise from Lab 16: **`iampolicy_james` was not attached to `iamuser_mariyam`**.

The existing policy in this lab used `ec2:Read*`; that does not provide the usual `ec2:Describe*` permissions for reviewing EC2 resources. The attachment succeeded. I did not test the user's effective EC2 access.

---

## Access Checks and Follow-up

The resources were created successfully. When extending these configurations, I would check the following:

- **Identity setup.** Check credentials, permissions, and policy attachments separately. A created IAM user or policy may still be unusable.
- **Resource references.** Check that S3 settings, secret versions, and IAM attachments refer to the intended parent resources.
- **Access restrictions.** Test anonymous access to the bucket and review who can retrieve the secret. Successful provisioning alone does not confirm those restrictions.
- **Application access.** Test the intended user or application, including operations that should be denied.

### Checks still needed

The screenshots show the completed Terraform applies. The saved results do not include independent anonymous access checks, effective IAM permission tests, or secret retrieval and rotation. The exercises used separate configurations, and I did not measure risk reduction or administration time. Real passwords and Terraform state files are excluded from this repository.

## Applying this to another environment

I would reuse the resource patterns, then test them against the new environment's requirements: the IAM actions each user needs, who can retrieve a secret, how it is rotated, and which S3 access paths should work. Those operational checks go beyond the resource-creation tasks completed here.

**Technical areas:** Terraform · AWS S3 · Block Public Access · AWS IAM · IAM Policies · Policy Attachments · AWS Secrets Manager · `jsonencode` · Infrastructure as Code · AWS Resource Dependencies
