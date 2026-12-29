---
name: luscii-iam-policy-permission-boundary
description: Creates an AWS IAM policy that is used as a permissions boundary, the upper limit of what a role can do, with built-in denies against removing the boundary, creating users with a password or access key, and managing the AWS organization. Use it when a Terraform configuration needs a permissions boundary for deploy, workload or preview roles at Luscii, when choosing between an allow list and a deny list, when a role with such a boundary gets "explicit deny in a permissions boundary", or when reviewing a boundary. It only makes the policy and doesn't attach it to a role. Not for boundaries with conditions, NotAction or limits per resource.
---

# Using the permissions boundary module

A boundary **gives no permissions**. A role can only do what both its own policies and
its boundary allow, and a deny in the boundary always wins. One exception: a resource's
own policy, such as a bucket policy, that names the role's session (not the role) can
still allow something that the boundary doesn't mention.

The module makes one IAM policy, at the path `/boundaries/`. You attach it to roles
yourself.

## Minimal example

```hcl
# This module takes the context of CloudPosse's label.
module "label" {
  source  = "cloudposse/label/null"
  version = "0.25.0"

  namespace = "luscii"
  stage     = "tst"
  name      = "workload"
}

module "boundary" {
  source  = "registry.connectstudios.com/luscii/iam-policy-permission-boundary/aws"
  version = "~> 0.1.1"

  name    = module.label.name
  context = module.label.context

  # Everything is allowed, except the built-in denies and these.
  allow_all      = true
  denied_actions = ["ec2:RunInstances"]
}

# Who may use the role. Here an ECS task, as an example.
data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "service" {
  name                 = "${module.label.id}-service"
  assume_role_policy   = data.aws_iam_policy_document.trust.json
  permissions_boundary = module.boundary.policy_arn
}
```

It needs Terraform 1.3 and version 4.9 of the AWS provider, or later.

## Choose one of two shapes

| Shape | Set | Use it for |
|---|---|---|
| Deny list | `allow_all = true`, and `denied_actions` if you want more denies | Most roles. Their own policies say what they may do, and the boundary takes away what is dangerous. |
| Allow list | `allowed_actions = ["s3:*", "kms:Decrypt"]` | Roles that must stay within a few services, whatever policy they get. |

Setting both fails at plan. Setting **neither** is accepted, but then the boundary allows
nothing, so the role's own policies have no effect.

## Inputs

| Input | What it does |
|---|---|
| `name` (required) | Last part of the policy's name. |
| `context` | From CloudPosse's label: `module.label.context`. |
| `allow_all` | `false` by default. |
| `allowed_actions` | Actions such as `s3:*` or `iam:Get*`. |
| `denied_actions` | More denies, on top of the built-in ones. It can't remove one. |
| `permit_policy_mutation` | See the next table. |
| `permit_human_user_actions` | See the next table. |
| `permit_org_governance` | See the next table. |

Outputs: `policy_arn` for `permissions_boundary`, `policy_document_json` for tests, and
`label_context`.

## What is always denied

| Denied | Allowed again with |
|---|---|
| Changing or removing the boundary of a role or user | Never |
| Creating, changing, tagging or deleting any policy at `/boundaries/` | Never |
| `iam:UpdateAssumeRolePolicy`, `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion` | `permit_policy_mutation = true` |
| `iam:CreateUser`, and creating or changing a user's password or access key | `permit_human_user_actions = true` |
| `organizations:*` and `account:*` | `permit_org_governance = true` |

A `permit_…` input only removes the deny. The role still needs an allow, in the boundary
and in its own policy.

## Mistakes to look for

1. **Neither `allow_all` nor `allowed_actions`.** See above.
2. **The policy isn't attached to anything.** Look for `permissions_boundary` on the
   role.
3. **A role that may create roles can escape its boundary.** The module doesn't deny
   `iam:CreateRole`. In the role's own policy, only allow it with a condition, so that
   every new role gets a boundary too:

   ```hcl
   statement {
     actions   = ["iam:CreateRole"]
     resources = ["arn:aws:iam::${var.account_id}:role/my-service-*"]

     condition {
       test     = "StringEquals"
       variable = "iam:PermissionsBoundary"
       values   = [module.boundary.policy_arn]
     }
   }
   ```
4. **A deploy role without `permit_policy_mutation = true`.** It can create roles and
   policies, but fails when it changes a trust policy or an existing managed policy.
5. **A role with this boundary has to deploy this module.** That can't work, because
   policies at `/boundaries/` are always denied. Deploy boundaries with another role.
6. **A wildcard for a whole service in `allowed_actions`.** `*`, `iam:*`, `sts:*`,
   `organizations:*` and `account:*` fail at plan, and so do spellings such as `iam:?*`.
   But `iam:Create*` is accepted, and includes `iam:CreateRole` (point 3).
7. **A `permit_…` input set to `true` without a reason next to it.** Each one opens a way
   to get around the boundary, or to change the organization. Ask why it's needed.
8. **A new `name` or context for a boundary in use.** That makes a new policy with
   another ARN. Whatever uses `module.boundary.policy_arn` in the same configuration
   follows. Roles and conditions elsewhere, or with the ARN written out, still have the
   old one.
9. **The context comes from the OMRON label module.** This module takes CloudPosse's
   context. With the other one, the plan fails with "Unsupported attribute".
10. **The boundary needs conditions, `NotAction` or limits per resource.** The module
    can't do that. Write the policy yourself, and copy the built-in denies.
