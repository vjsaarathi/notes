---
tags: [az-900, cost, governance]
---

# Cost, Governance and Compliance

## What affects Azure cost?

Common cost drivers:
- resource type and SKU/size;
- region;
- usage duration and consumption;
- storage capacity, operations and redundancy;
- network egress/data transfer;
- licensing and software options;
- reservations/savings plans and commitment terms;
- support plans;
- idle or over-provisioned resources.

Always distinguish estimating cost before deployment from analyzing actual spending after deployment.

## Pricing Calculator vs Cost Management

| Tool | When to use it |
|---|---|
| Azure Pricing Calculator | Estimate expected costs before deployment; compare configurations and service choices. |
| Azure Cost Management | Analyze actual/historical spending, budgets, cost allocation and optimization. |

**Budget alert does not automatically stop resources.** Budgets help monitor spending and trigger notifications or supported automation through action groups/automation, but a budget itself is not an automatic shutdown switch.

## Tags

Tags are metadata name/value pairs attached to supported resources/resource groups. They help organize, classify, report and allocate costs (for example, `Department=Finance`, `Environment=Production`, `Owner=PlatformTeam`).

Important:
- Tags do not automatically grant permissions.
- Tags do not inherently enforce themselves; use Azure Policy to require or inherit/modify tags where supported.
- Tags are not a substitute for resource hierarchy.

## Azure Policy

Policy enforces organizational standards and assesses compliance. Common effects include:
- **Deny:** block a noncompliant request.
- **Audit:** record/report noncompliance without blocking.
- **Modify:** alter supported properties during request evaluation.
- **DeployIfNotExists:** deploy related configuration when required conditions are met (often with remediation).

A policy assignment has a scope. Policies can be grouped into initiatives (policy sets) to manage related requirements together.

## Resource locks

- `CanNotDelete`: prevent deletion, allow modification.
- `ReadOnly`: prevent modification and deletion.
- Locks can apply at subscription/resource-group/resource scope and inherit downward.
- A lock is separate from RBAC and Policy.

## Microsoft Purview

Microsoft Purview provides data governance, discovery, cataloging and compliance capabilities across data estates. At AZ-900 level, recognize its purpose: understand and govern organizational data, including discovering/classifying/cataloging data assets and supporting compliance.

Do not confuse Purview with Azure Policy:
- Purview: data governance and understanding data.
- Azure Policy: govern Azure resource configurations.

## Governance mental model

- Management groups and subscriptions provide hierarchy/scope.
- Azure Policy sets configuration guardrails.
- RBAC assigns permissions to principals.
- Locks protect against accidental modification/deletion.
- Tags provide metadata for organization and cost allocation.
- Purview supports data governance.

## Cost optimization cues

- Remove or resize idle/oversized resources.
- Choose appropriate storage tiers and redundancy.
- Use reservations/commitment discounts for predictable usage when terms fit.
- Monitor costs and configure budgets/alerts.
- Use tags and cost allocation views to identify owners and departments.
- Review network transfer and region choices.

Reservations can reduce cost for eligible predictable workloads, but they are a commitment. A reservation is not the same as a budget and does not automatically scale or stop workloads.
