---
tags: [az-900, exam, revision]
---

# Exam Strategy and Personal Gap Log

## Your diagnostic history

| Attempt | Result | Observations |
|---|---:|---|
| Mock 1 | 7/10 | Missed Defender for Cloud vs Advisor; RBAC vs Conditional Access; support plan distinction. |
| Targeted mock 2 | 10/10 | Correctly answered targeted security, identity, governance, cost and shared responsibility questions. |
| Mock 3 follow-up | 1 question graded | Q1: selected Contributor for VM-only management; correct was Virtual Machine Contributor. Q2: Defender for Cloud correct. |

The latest mock's Q3 was not submitted before you changed direction. Do not count it.

## Priority revision matrix

| Topic | What to be able to do |
|---|---|
| RBAC role selection | Choose a least-privilege role and scope. Distinguish Contributor from specialized roles. |
| Conditional Access | Recognize sign-in conditions: MFA, device compliance, location, risk. |
| Defender for Cloud vs Advisor | Identify security posture/threat protection vs broad optimization recommendations. |
| Azure Policy vs RBAC | Identify configuration compliance vs user authorization. |
| Cost Management vs Pricing Calculator | Actual/historical spend vs pre-deployment estimate. |
| Budget alerts | Remember a budget does not inherently shut down resources. |
| Support plans | Read the exact wording and distinguish initial response target, severity and plan tier. Verify current plan details from Microsoft before exam. |

## A repeatable method for scenario questions

1. Underline the action: sign in, create, deny, audit, monitor, estimate, optimize, protect, connect.
2. Identify the object: identity, Azure resource, configuration, application telemetry, cost, platform incident.
3. Identify scope: one resource, resource group, subscription, management group, organization.
4. Eliminate services that solve a neighboring problem rather than the stated problem.
5. Choose the narrowest permission or simplest service that satisfies all constraints.
6. For multi-select, evaluate each option independently. Do not select an option merely because it sounds related.

## Service-selection decision tree

```mermaid
flowchart TD
  A[Read the requirement] --> B{What is being controlled?}
  B -->|Sign-in conditions| C[Entra Conditional Access]
  B -->|User actions on Azure resources| D[Azure RBAC]
  B -->|Allowed resource configuration| E[Azure Policy]
  B -->|Prevent accidental changes/deletion| F[Resource locks]
  B -->|Security posture and threats| G[Defender for Cloud]
  B -->|Optimization recommendations| H[Azure Advisor]
  B -->|Telemetry and application health| I[Azure Monitor]
  B -->|Azure platform incidents| J[Azure Service Health]
```

## Suggested preparation sequence

A practical 10-session sequence (adjust pace to your schedule):

1. Cloud concepts and shared responsibility.
2. Azure regions, zones, subscriptions and resource groups.
3. Compute choices and hosting.
4. Networking and connectivity.
5. Storage, redundancy, tiers and migration.
6. Entra ID, Conditional Access, RBAC and security.
7. Policy, locks, tags, Purview and governance.
8. Cost management, management tools, ARM, Arc and monitoring.
9. Official practice assessment; review every incorrect or guessed answer.
10. Exam sandbox, final revision and exam booking.

## Readiness criteria

Do not book based only on a single high practice score. A stronger readiness signal is:
- you can explain every objective without relying on memorized answer wording;
- you can consistently score well across multiple fresh practice sessions;
- you understand why distractors are wrong;
- you have used the official exam sandbox;
- your weak-area log has no repeated unresolved mistakes.

Microsoft's practice assessment is useful, but Microsoft explicitly says it is not a replacement for training and hands-on experience and may not represent the full length or complexity of the exam.
