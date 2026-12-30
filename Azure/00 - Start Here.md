---
tags: [az-900, index]
---

# AZ-900 — Azure Fundamentals

This vault is a structured study guide for Microsoft Azure Fundamentals (AZ-900). It is designed to teach the concepts, not just provide flashcards.

> **Version note:** Microsoft’s current AZ-900 study guide in this vault was checked on **28 December 2026**. Its listed skills are measured as of **20 July 2026**. Always re-open the official study guide before booking because Microsoft can revise exam objectives.

## How to use this vault

1. Read [[01 - Exam Blueprint]] first. Treat the official objective list as the contract.
2. Work through [[02 - Cloud Concepts]].
3. Study [[03 - Azure Architecture]] and [[04 - Compute and Networking]].
4. Study [[05 - Storage and Migration]] and [[06 - Identity and Security]].
5. Finish with [[07 - Cost, Governance and Compliance]] and [[08 - Management and Monitoring]].
6. Use [[09 - Exam Strategy and Personal Gap Log]] to track weak areas.
7. Take Microsoft’s official practice assessment and exam sandbox. Details and links are in [[10 - Official Resources and Exam Booking]].

## Exam weighting

| Domain | Weight |
|---|---:|
| Describe cloud concepts | 25–30% |
| Describe Azure architecture and services | 35–40% |
| Describe Azure management and governance | 30–35% |

The largest domain is Azure architecture and services. Do not spend all your preparation time on cloud terminology.

## Your current diagnostic

From your recorded mock attempts:
- First mock: **7/10**. Missed Defender for Cloud vs Azure Advisor, Azure RBAC vs Conditional Access, and support-plan wording.
- Targeted mock 2: **10/10**. You correctly distinguished Conditional Access, Defender for Cloud, RBAC, Policy, resource locks, management groups, Pricing Calculator and Cost Management, and shared responsibility.
- Latest one-question follow-up: Q1 was answered **Contributor** for a scenario requiring VM-only management. Correct concept: use a narrowly scoped role such as **Virtual Machine Contributor**, and scope it to the VM/resource group as appropriate. Q2 Defender for Cloud was correct.

This means the priority is not simply memorizing definitions. You need to reliably select the *least-privileged service or feature that matches the scenario*.

## Core mental model

- **Identity** answers: who is signing in, and under what conditions? Microsoft Entra ID and Conditional Access.
- **Authorization** answers: what can that identity do to which Azure resources? Azure RBAC.
- **Governance** answers: what configurations are allowed or required? Azure Policy.
- **Resource protection** answers: how do we prevent accidental modification/deletion? Resource locks.
- **Security posture/threat protection** answers: how secure are workloads and what risks should be remediated? Microsoft Defender for Cloud.
- **Optimization advice** answers: how can resources be improved for cost, reliability, performance, operational excellence, or security? Azure Advisor.
- **Monitoring/diagnostics** answers: what is happening in applications and infrastructure? Azure Monitor and its tools.

## Study principles

- Explain each service in one sentence without looking.
- For every pair of similar services, write the differentiating question each answers.
- Practice scenario questions, especially “best service” and “choose two/three”.
- Do not treat a practice score as a guarantee. Microsoft says practice assessments are not the full length or complexity of the exam.
