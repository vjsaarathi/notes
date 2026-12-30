---
tags: [az-900, cloud]
---

# Cloud Concepts

## What cloud computing means

Cloud computing is the delivery of computing services—such as compute, storage, networking, databases and software—over a network, typically with on-demand provisioning and usage-based billing.

Instead of purchasing and operating all physical infrastructure yourself, you consume services from a cloud provider.

### Consumption-based model

You pay according to the resources consumed, subject to the service's pricing model. This can reduce upfront capital expenditure, but it does **not** mean cloud is automatically cheaper. Poor sizing, idle resources, data transfer, premium tiers and unmanaged growth can create substantial costs.

- **CapEx:** upfront investment in physical assets (servers, storage, datacenter facilities).
- **OpEx:** ongoing operating expense (consumed services, subscriptions, support, operations).

Cloud often shifts spending toward OpEx, but organizations still have planning and commitment decisions.

## Cloud deployment models

| Model | Meaning | Typical use |
|---|---|---|
| Public cloud | Provider-owned infrastructure shared across customers with logical isolation. | Rapid provisioning, elastic capacity, global reach. |
| Private cloud | Cloud environment dedicated to one organization, on-premises or hosted. | Specific control, regulatory or legacy requirements. |
| Hybrid cloud | Integrated use of private/on-premises and public cloud. | Keep some systems local while extending to Azure. |

A hybrid model is not merely “having a VPN to Azure”; it is an operating model in which workloads/data span or integrate across environments.

## Cloud service models

The key exam distinction is **who manages what**.

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical datacenter, physical network, host | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| OS | Customer | Provider | Provider |
| Runtime/middleware | Customer | Provider | Provider |
| Application | Customer | Customer (deploy/configure) | Provider |
| Data and access configuration | Customer responsibility remains | Customer responsibility remains | Customer responsibility remains |

This is a conceptual comparison; exact responsibility depends on the service.

### IaaS — Infrastructure as a Service

You rent infrastructure such as virtual machines, disks and virtual networks. You manage the guest OS, patches, runtime and applications.

Use when you need OS-level control, custom software, or a lift-and-shift migration.

### PaaS — Platform as a Service

The provider manages the underlying OS/platform/runtime infrastructure. You focus on application code, configuration and data.

Use when you want to deploy applications without managing servers or patching the underlying platform.

### SaaS — Software as a Service

The provider delivers a complete application. You configure and use it; the provider operates the application and infrastructure.

Use when the business needs a ready-to-use product rather than building/operating the application.

## Serverless

Serverless means the cloud provider abstracts server provisioning and much of infrastructure management. It does **not** mean there are literally no servers.

Common characteristics:
- event-driven or request-driven execution;
- automatic scaling, often including scale-to-zero;
- consumption-based billing;
- less infrastructure administration.

Azure examples include Azure Functions and Logic Apps. Serverless is a hosting/consumption approach, not a synonym for SaaS.

## Cloud benefits — distinguish the terms

- **High availability:** service remains accessible for a high percentage of time.
- **Reliability:** system consistently performs as expected, including recovery from failures.
- **Scalability:** capacity can be increased or decreased to meet demand.
- **Elasticity:** capacity can expand and contract dynamically as demand changes.
- **Agility:** resources can be provisioned quickly to respond to changing needs.
- **Fault tolerance:** system continues operating despite component failures.
- **Disaster recovery:** restore service after a major outage/disaster.
- **Predictability:** ability to forecast performance and costs using controls, architecture and monitoring.
- **Manageability:** tools and automation simplify administration and operations.
- **Security/governance:** cloud platforms provide security capabilities and policy controls, but customers still have responsibilities.

### Scalability vs elasticity

A system that can be upgraded from 2 to 8 instances is scalable. A system that automatically adds instances during a traffic spike and removes them when demand falls demonstrates elasticity.

## Shared responsibility model

The provider is always responsible for the physical cloud infrastructure. Customer responsibility varies by service model.

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical datacenter | Microsoft | Microsoft | Microsoft |
| Physical network/hosts | Microsoft | Microsoft | Microsoft |
| Guest OS | Customer | Microsoft | Microsoft |
| Application | Customer | Customer | Microsoft (for the SaaS product) |
| Customer data, identities, access configuration | Customer | Customer | Customer |

Important nuance: even when using SaaS, the customer remains responsible for data governance, user access, endpoint security and correct configuration of available controls.

## Common traps

- “Cloud is always cheaper” — false. Cost depends on usage, architecture and governance.
- “Serverless means no servers exist” — false. Server management is abstracted.
- “PaaS means the provider manages my application code” — false. You still own your application and data.
- “Microsoft handles all security in SaaS” — false. Customer identity, data and configuration responsibilities remain.
- “Scalability and elasticity are identical” — related, but not identical.

## Check yourself

1. You need full control over Windows Server patching and custom drivers. Which model? **IaaS.**
2. You want to deploy application code without managing the OS. Which model? **PaaS.**
3. You need a finished email/collaboration application. Which model? **SaaS.**
4. Traffic varies sharply and compute should scale down when idle. Which concept? **Elastic/serverless design.**
