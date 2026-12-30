---
tags: [az-900, architecture]
---

# Azure Architecture

## Global infrastructure

### Datacenters

Physical facilities that contain servers, storage, networking, power, cooling and security systems. Azure regions are built from one or more datacenters.

### Regions

A region is a geographic area containing one or more datacenters connected through a low-latency network. You choose regions when deploying many Azure resources.

Region selection can affect:
- latency to users and dependent systems;
- service availability and feature availability;
- data residency and regulatory requirements;
- pricing;
- resiliency architecture.

Not every Azure service or SKU is available in every region.

### Availability zones

Availability zones are physically separate locations within an Azure region. They have independent power, cooling and networking. They allow workloads to be distributed across datacenter-level failure domains.

Do not confuse:
- **Region:** geographic deployment area.
- **Availability zone:** isolated location within a region.
- **Region pair:** a designated pairing of regions used by certain Azure services and platform recovery processes.

A zone-redundant design distributes supported resources across zones. Merely selecting a region does not automatically make an application zone-resilient; the architecture must use supported zone-aware services and deploy appropriately.

### Region pairs

Some Azure regions are paired with another region in the same geography (subject to Microsoft's pairing model). Pairing can support platform update sequencing and certain recovery scenarios. Do not assume every service automatically replicates data to the paired region.

### Sovereign regions

Special Azure environments designed for government or other sovereignty requirements, with distinct compliance, operational and data-residency characteristics.

## Azure resource hierarchy

Memorize this hierarchy:

```mermaid
flowchart TD
  A[Management Group] --> B[Subscription]
  B --> C[Resource Group]
  C --> D[Azure Resource]
  C --> E[Azure Resource]
  B --> F[Resource Group]
```

- **Management group:** organizes multiple subscriptions and provides a higher-level governance scope.
- **Subscription:** boundary for billing, quotas and access/governance management.
- **Resource group:** logical container for resources that are managed together.
- **Resource:** an individual Azure service instance, such as a VM, storage account or virtual network.

Important facts:
- A resource group is associated with a location for its metadata, but its resources can be in different regions.
- A resource belongs to one resource group at a time.
- Resource groups are not physical datacenters or network boundaries.
- Management groups can contain subscriptions and nested management groups.
- Governance assignments at higher scopes can be inherited by lower scopes.

## Choosing a scope

Use the narrowest scope that satisfies the requirement:
- one resource: resource scope;
- a set of resources managed together: resource group;
- subscription-wide control: subscription;
- consistent policy across subscriptions: management group.

This scope concept appears in both Azure RBAC and Azure Policy, but the purpose of the assignment differs.

## Availability and resiliency design

- **Scale up (vertical):** increase resources on one instance (more CPU/RAM).
- **Scale out (horizontal):** add instances.
- **Availability set:** distributes VMs across fault domains and update domains within a datacenter/region design; it is not the same as availability zones.
- **Availability zones:** distribute supported resources across physically separate zones in a region.
- **VM Scale Sets:** manage and scale a group of load-balanced VMs.

A highly available application usually needs redundancy at more than one layer: compute, data, network entry point and dependencies.

## Architecture exam traps

- Resource group location does not force every contained resource into that region.
- Availability zones are within a region, not separate Azure regions.
- A region pair does not mean automatic application failover for every resource.
- Subscriptions are not the same as resource groups.
- Management groups sit above subscriptions.
