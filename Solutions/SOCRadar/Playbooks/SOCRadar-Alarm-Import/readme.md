# SOCRadar Alarm Import

Imports SOCRadar alarms into Microsoft Sentinel. By default, analytics rules create one incident for each open or on-hold alarm. Closed alarms are only written to the table.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-Alarm-Import%2Fazuredeploy.json)

## Prerequisites

- A Microsoft Sentinel workspace
- Permission to deploy resources and assign roles
- Your SOCRadar API key and Company ID

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `SOCRadarAPIKey`, `CompanyId` | required | Your SOCRadar account |
| `WorkspaceName`, `WorkspaceLocation` | required | Your workspace |
| `IncidentMode` | `AlertBacked` | `AlertBacked` or `Direct`. Use `Direct` if the workspace is in another resource group. |
| `ImportAllStatuses` | `true` | Set `false` to use `ImportOpen`, `ImportOnHold` and `ImportClosed` |
| `PollingIntervalMinutes` | `5` | How often the playbook runs |
| `ImportDailyHour` | `Keep` | Set an hour to import once a day. `ImportTimeZone` sets the time zone. |
| `InitialLookbackMinutes` | `600` | How far back the first run reads |
| `EnableIoCEnrichment` | `true` | Adds IP, domain and URL entities to incidents |
| `SentinelRoleLevel` | `Responder` | Used when `EnableIoCEnrichment` is `false` |
| `EnableCredentialRule` | `true` | Creates incidents for credential and botnet alarms |
| `DeploySampleAutomationRules` | `false` | Adds two example automation rules |
| `TableRetentionDays` | `365` | How long alarm data is kept |

## Post-deployment steps

1. Wait for the next run, or run the playbook once.
2. Check that the run succeeded. The first run can fail while role assignments are spreading.
3. Wait about 20 to 30 minutes for incidents.

The playbook identity gets **Microsoft Sentinel Contributor** while `EnableIoCEnrichment` is `true`. It needs this role to write bookmarks. The **Responder** role cannot write them.

The playbook rescans the last 5 days once a day, after 09:00 UTC. This picks up alarms that were missed. After a switch from `Direct`, some alarms may get a second incident once.

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## Screenshots

An incident:

![SOCRadar incident in Microsoft Sentinel](images/example-incident.png)

Alert fields in Logs:

![SOCRadar alert fields in Logs](images/example-alert-fields.png)
