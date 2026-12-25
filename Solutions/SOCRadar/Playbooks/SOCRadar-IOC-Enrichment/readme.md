# SOCRadar IOC Enrichment

Looks up the IP, domain, URL and file hash entities of an incident in SOCRadar. It adds the result as an incident comment.

Every run adds a comment. If the incident has no entities yet, the playbook waits up to 6 minutes. If SOCRadar is still preparing an indicator, the playbook looks it up again after 3 minutes at no extra credit. An automation rule starts it.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-IOC-Enrichment%2Fazuredeploy.json)

## Prerequisites

- A Microsoft Sentinel workspace
- A SOCRadar API key that is entitled to IOC Enrichment
- Recommended: your Company ID. The playbook uses it to read the related entities of a SOCRadar alarm.

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `SOCRadarAPIKey`, `WorkspaceName` | required | Your account and workspace |
| `SOCRadarIoCAPIKey` | empty | A separate key for IOC Enrichment |
| `CompanyId` | empty | Recommended. Used to read the related entities of a SOCRadar alarm. |
| `WorkspaceResourceGroup` | this resource group | Resource group of your workspace |
| `RiskScoreThreshold` | `0` | Lowest risk score that gets its own comment. Lower scores are only listed in the summary comment. |
| `MaxIndicators` | `20` | Lookups per incident. Each answered lookup uses one API credit. |
| `SentinelServicePrincipalObjectId` | empty | Object ID of the **Azure Security Insights** service principal |

## Post-deployment steps

1. Give Microsoft Sentinel permission to run the playbook. Open **Settings** > **Settings** > **Playbook permissions** > **Configure permissions**, select the playbook's resource group and select **Apply**. Skip this step if you set `SentinelServicePrincipalObjectId`.
2. Create an automation rule with the trigger **When incident is created**.
3. Choose the action **Run playbook** and select this playbook.
4. Check the comments on the next new incident.

This command shows the object ID of **Azure Security Insights**:

```bash
az ad sp show --id 98785600-1bb7-4fb9-b9fa-19afe2c8a360 --query id -o tsv
```

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## Screenshots

The incident comments:

![SOCRadar IOC Enrichment comments on an incident](images/example-comment.png)
