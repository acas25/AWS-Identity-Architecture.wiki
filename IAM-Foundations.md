1. What IAM Actually Is

AWS Identity and Access Management (IAM) governs authorization for AWS API actions across every service.

IAM answers one question:

“Is this principal allowed to perform this action on this resource?”

IAM does not authenticate users directly — authentication is handled by:

AWS Management Console

AWS Identity Center (SSO)

External IdPs (Okta, Entra, Google, Ping)

STS (Security Token Service) for CLI/service access

Once authenticated, the caller receives temporary credentials, and IAM evaluates whether the requested action should be allowed.

IAM is built on four key components:

Identity-based policies — permissions attached to IAM users, groups, roles

Resource-based policies — permissions attached directly to resources

Permission boundaries — optional maximum permissions for identities

Role trust policies — define who is allowed to assume a role

These flow together through the IAM evaluation engine.

2. IAM Never Grants Access — It Allows or Denies

IAM is not an allowlist OR denylist system.
It is a policy evaluation engine.

Final access is:

Explicit Deny? → Always No
Otherwise:
    Allowed by IAM?
    Allowed by Resource Policy?
    Allowed by Boundaries?
    Allowed by SCPs?
→ Yes or No


Every AWS request must pass through this unified decision path.

3. IAM Identities

IAM provides three identity types:

IAM Users

Long-lived passwords and access keys

High risk

Should not be used for humans

Should not be used for automation

SSO has replaced IAM users for almost all human access.

IAM Groups

Only apply to IAM users

Used to bundle permissions

Legacy pattern

Becoming rare due to Identity Center adoption

IAM Roles

Roles are temporary identities assumed via STS.

Roles have two policies:

Trust policy — defines who may assume the role

Permissions policy — defines what actions the role can take

Roles are assumed by:

People via SSO

AWS services (Lambda, EC2, ECS)

Containers via IRSA

CI/CD pipelines via OIDC

Other AWS accounts (cross-account)

Roles are the core identity mechanism for AWS.

4. IAM Evaluation Visualized
flowchart TD
    A[Principal Identity] --> B[Temporary Credentials via STS]
    B --> C[Identity-Based Policies]
    C --> D[Resource-Based Policies]
    D --> E[Permissions Boundaries]
    E --> F[SCP Org Guardrails]
    F --> G{Allowed?}

5. Why Temporary Credentials Are the Standard

All modern AWS identity methods rely on STS temporary credentials because they:

Expire automatically

Cannot be reused

Reduce long-term compromise risk

Are audited per session

Prevent key leakage disaster scenarios

Permanent IAM keys are a last-resort exception, not a design choice.

6. IAM and Zero Trust

IAM is the policy enforcement layer for Zero Trust in AWS.

Zero Trust = Verify every request based on:

Identity

Context (IP, VPC endpoint, condition keys)

Resource

Session permissions

Organizational guardrails

IAM implements this philosophy natively.