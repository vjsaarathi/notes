---
tags: [az-900, compute, networking]
---

# Compute and Networking

## Compute choices

| Service/technology | What it is | Choose it when |
|---|---|---|
| Azure Virtual Machines | IaaS virtual servers | Need OS control, custom software, lift-and-shift. |
| Containers | Package app and dependencies; share host OS kernel | Portable, consistent app deployment; microservices. |
| Azure Functions | Event-driven serverless compute | Execute code in response to events/triggers. |
| Azure App Service | Managed platform for web apps/APIs | Host web applications without managing VMs. |
| Azure Virtual Desktop | Desktop and app virtualization service | Deliver Windows desktops/apps remotely. |
| VM Scale Sets | Group of VMs with centralized scaling/management | Repeated VM instances and autoscaling. |

### Virtual machines

A VM typically needs:
- a VM size (CPU/memory capabilities);
- an OS image;
- disks (OS disk and optional data disks);
- network interface and virtual network connectivity;
- identity, access and security configuration;
- optional public IP, load balancer and monitoring.

You manage the guest OS in IaaS, including patching and configuration, unless a separate managed capability changes part of that responsibility.

### Containers vs VMs

- A VM virtualizes hardware and runs its own guest OS.
- A container packages an application and dependencies while sharing the host OS kernel.
- Containers are generally lighter and start faster, but are not a replacement for every VM use case.
- Container orchestration manages deployment, scaling and lifecycle of many containers; know the concept even if the exam objective focuses on basic comparisons.

### Azure Functions

Functions execute code in response to triggers such as HTTP requests, timers, queues or events. They are useful for short-lived event-driven tasks and integration. Pricing and scaling depend on the hosting plan.

### App Service

A managed hosting platform for web apps, REST APIs and mobile backends. Microsoft manages the underlying infrastructure and platform; you manage application code and configuration.

## Virtual networking

### Azure Virtual Network (VNet)

A VNet is a logically isolated network in Azure. It enables Azure resources to communicate with each other, the internet and on-premises networks according to routing and security configuration.

### Subnets

A subnet divides a VNet address space into smaller segments. Resources are attached to subnets through network interfaces or service-specific integration. Subnets help organize address space and apply network controls.

### VNet peering

Connects two VNets over the Microsoft backbone so resources can communicate using private IP addresses. Peering is not the same as merging the VNets into one address space.

### Azure DNS

Provides DNS hosting and name resolution. Know the distinction between public DNS zones and private DNS zones.

### VPN Gateway

Provides encrypted connectivity over the internet between Azure VNets and other networks (such as on-premises). VPN is typically the option when connectivity over the public internet with encryption is acceptable.

### ExpressRoute

Provides private connectivity between on-premises infrastructure and Microsoft cloud services through a connectivity provider. It does not traverse the public internet in the same way as a typical site-to-site VPN.

### Public vs private endpoints

- **Public endpoint:** service is reachable through a public IP/DNS endpoint, subject to firewall and access controls.
- **Private Endpoint:** uses a private IP address in your VNet to privately connect to a supported Azure service through Private Link.

Private Endpoint does not mean “the service is now a VM inside my VNet”; it provides private network access to the service.

## Load balancing and global routing

| Service | Main role |
|---|---|
| Azure Load Balancer | Layer 4 TCP/UDP load balancing; distributes network traffic. |
| Azure Application Gateway | Layer 7 HTTP(S) load balancing, with web application firewall capability. |
| Azure Front Door | Global entry point for web applications; global HTTP(S) routing, acceleration/caching capabilities and WAF. |
| Azure Traffic Manager | DNS-based traffic distribution across endpoints; clients resolve to selected endpoint. |

Exam cues:
- Global web app acceleration and WAF → **Azure Front Door**.
- Regional HTTP(S) routing/WAF → **Application Gateway**.
- TCP/UDP load balancing → **Load Balancer**.
- DNS-based global endpoint selection → **Traffic Manager**.

## Network security

- Network Security Groups (NSGs) filter inbound/outbound traffic for network interfaces/subnets using rules.
- Azure Firewall is a managed network security service for centralized filtering and network protection.
- DDoS Protection helps protect public-facing resources against distributed denial-of-service attacks.

## Common traps

- VPN Gateway = encrypted tunnel over internet; ExpressRoute = private connectivity.
- Front Door is global HTTP(S); Application Gateway is regional Layer 7; Load Balancer is Layer 4.
- VNet peering connects VNets but does not combine their address spaces.
- A private endpoint uses a private IP in your VNet to reach a supported service.
