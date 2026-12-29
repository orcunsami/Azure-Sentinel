# SOCRadar Alarm Sync

Sends closed Microsoft Sentinel incidents back to SOCRadar. It sets the alarm status from the closing classification.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-Alarm-Sync%2Fazuredeploy.json)

## Prerequisites

- A Microsoft Sentinel workspace with SOCRadar incidents
- **Owner**, or **Contributor** plus **User Access Administrator**, on the resource group
- SOCRadar **Company** API key (**API & Integrations** > **API Management**)
- Company ID (after `/company/` in the **API References** URLs)

Runs every 5 minutes by default.

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `SOCRadarAPIKey`, `CompanyId` | required | Your SOCRadar account |
| `WorkspaceName` | required | Your workspace |
| `WorkspaceResourceGroup` | this resource group | Resource group of your workspace |
| `PollingIntervalMinutes` | `5` | How often the playbook runs |
| `SyncSeverity` | `true` | When an incident is closed, sends its severity to SOCRadar if it is higher. It never lowers severity. |
| `SentinelRoleLevel` | `Responder` | Role of the playbook identity |

## Post-deployment steps

1. Close a SOCRadar incident with a classification. This changes the real alarm in SOCRadar, so pick one that is ready to close.
2. Wait for the next run.
3. Check the alarm status in SOCRadar. The incident gets a `Synced` tag.

| Classification | SOCRadar status |
|----------------|-----------------|
| True Positive | RESOLVED |
| False Positive | FALSE_POSITIVE |
| Benign Positive | MITIGATED |
| Undetermined | RESOLVED |

Each run looks at incidents closed in the last 24 hours. A failed update is tried again during that time.

If Microsoft Defender merges two incidents, Sync updates only one of the alarms.

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## Screenshots

A synced incident:

![Closed incident with the Synced tag](images/example-synced.png)
