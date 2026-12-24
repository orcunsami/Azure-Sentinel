# SOCRadar IOC Enrichment

Enriches the entities of new Microsoft Sentinel incidents (IP, domain, URL, file hash) with SOCRadar IOC Enrichment and posts the risk score, categorization and threat actors as an incident comment. For SOCRadar incidents without entities, it reads the related entities of the alarm from SOCRadar.

## Prerequisites

- SOCRadar API key with the IOC Enrichment entitlement
- Microsoft Sentinel workspace
- `SentinelServicePrincipalObjectId` (optional): the object id of the "Azure Security Insights" service principal, so the playbook can be attached to an automation rule

## After deployment

Create an automation rule (trigger: incident created, action: run playbook) and select this playbook.

Running the playbook by hand from an incident also requires Microsoft Sentinel to have the `Microsoft Sentinel Automation Contributor` role on the playbook's resource group. Set `SentinelServicePrincipalObjectId` at deployment, or in Microsoft Sentinel go to **Settings** > **Settings** > **Playbook permissions** and add that resource group.

## Deployment

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-IOC-Enrichment%2Fazuredeploy.json)

You can also install this playbook via **Microsoft Sentinel Content Hub**.
