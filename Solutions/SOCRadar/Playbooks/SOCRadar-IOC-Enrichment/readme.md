# SOCRadar IOC Enrichment

Looks up the IP, domain, URL and file hash entities of an incident in SOCRadar. It adds the result as an incident comment.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-IOC-Enrichment%2Fazuredeploy.json)

## Prerequisites

- A Microsoft Sentinel workspace
- A SOCRadar API key that is entitled to IOC Enrichment
- Your Company ID, for SOCRadar incidents that have no entities

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `SOCRadarAPIKey`, `WorkspaceName` | required | Your account and workspace |
| `SOCRadarIoCAPIKey` | empty | A separate key for IOC Enrichment |
| `CompanyId` | empty | Reads related entities of a SOCRadar alarm |
| `RiskScoreThreshold` | `0` | Lowest risk score that gets a comment |
| `MaxIndicators` | `20` | Lookups per incident. Each lookup uses one API credit. |
| `SentinelServicePrincipalObjectId` | empty | Object ID of the **Azure Security Insights** service principal |

## Post-deployment steps

1. Create an automation rule with the trigger **When incident is created**.
2. Choose the action **Run playbook** and select this playbook.

Microsoft Sentinel needs **Microsoft Sentinel Automation Contributor** on the playbook's resource group. You can set `SentinelServicePrincipalObjectId` during deployment. You can also use **Settings** > **Settings** > **Playbook permissions** in Microsoft Sentinel.

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## Screenshots

The incident comments:

![SOCRadar IOC Enrichment comments on an incident](images/example-comment.png)
