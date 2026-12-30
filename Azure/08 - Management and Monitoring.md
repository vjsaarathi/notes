---
tags: [az-900, management, monitoring]
---

# Management, Deployment and Monitoring

## Azure portal

A browser-based graphical interface for creating, configuring, managing and monitoring Azure resources. Useful for interactive administration and exploration.

## Azure Cloud Shell

A browser-accessible shell environment for managing Azure. It supports Azure CLI and Azure PowerShell and provides an authenticated environment with a selected shell.

## Azure CLI vs Azure PowerShell

- **Azure CLI:** cross-platform command-line interface; commands generally use `az ...`.
- **Azure PowerShell:** PowerShell modules/cmdlets; commands generally use `Get-Az...`, `New-Az...`, etc.

Both can automate and manage Azure resources. Choose based on shell, language and automation preferences.

## Infrastructure as Code (IaC)

IaC defines infrastructure in declarative or imperative files/scripts so environments can be deployed consistently and repeatably. Benefits include version control, review, repeatability, automation and reduced configuration drift.

### Azure Resource Manager (ARM)

ARM is Azure's deployment and management service. It provides a consistent management layer for creating, updating and deleting resources.

ARM templates are declarative JSON files that describe the resources to deploy and their configuration. They support repeatable deployments.

Distinguish:
- ARM = management/deployment layer.
- ARM template = declarative deployment definition.
- IaC = broader practice/category; ARM templates are one implementation.

## Azure Arc

Azure Arc extends Azure management capabilities to resources outside Azure, such as on-premises and multicloud servers, Kubernetes clusters and certain data services. It helps provide a consistent control plane/governance approach across environments.

Arc does not magically move every external resource into Azure or mean the workload is physically hosted in an Azure region.

## Monitoring tools

### Azure Monitor

The overarching monitoring service for collecting, analyzing and acting on telemetry from Azure and other environments. It can work with metrics, logs, traces and alerts.

### Log Analytics

A tool/workspace capability for querying and analyzing log data using Kusto Query Language (KQL). Use it when you need to investigate log records and perform queries.

### Azure Monitor alerts

Alert rules evaluate metrics or logs and trigger notifications/actions when conditions are met. Alerts are for detecting conditions that require attention.

### Application Insights

Application performance monitoring (APM) capability for applications. Helps collect telemetry such as requests, dependencies, exceptions, traces and performance information to diagnose application behavior.

### Azure Service Health

Personalized information about Azure service issues, planned maintenance and health advisories that may affect the services/regions you use.

Distinguish from Azure Monitor:
- Service Health: Azure platform/service incidents and planned maintenance relevant to you.
- Azure Monitor: telemetry and health/performance of your resources and applications.

### Azure Advisor

Provides best-practice recommendations for improving Azure resources. It is not the same as monitoring raw logs or service incidents.

## Quick comparison

| Need | Service |
|---|---|
| Query and analyze collected logs | Log Analytics |
| Application requests, dependencies, exceptions and performance | Application Insights |
| Trigger notification when a metric/log condition occurs | Azure Monitor alerts |
| Azure platform outage/planned maintenance affecting your resources | Azure Service Health |
| Optimization recommendations | Azure Advisor |
| Overall telemetry and monitoring platform | Azure Monitor |

## Common traps

- Azure Service Health is not the same as monitoring your application's CPU or response time.
- Application Insights focuses on application telemetry.
- Log Analytics is for querying logs; it is not the same as a general dashboard.
- Azure Arc extends management to external environments; it is not a migration service.
