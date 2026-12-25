# SOCRadar Alarm Import

Imports SOCRadar alarms into Microsoft Sentinel. By default, analytics rules create one incident for each open or on-hold alarm. Closed alarms are only written to the table.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-Alarm-Import%2Fazuredeploy.json)

## Prerequisites

- A Microsoft Sentinel workspace
- **Owner**, or **Contributor** plus **User Access Administrator**, on the resource group
- SOCRadar **Company** API key (**API & Integrations** > **API Management**)
- Company ID (after `/company/` in the **API References** URLs)

Runs every 5 minutes by default.

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `SOCRadarAPIKey`, `CompanyId` | required | Your SOCRadar account |
| `WorkspaceName`, `WorkspaceLocation` | required | Your workspace |
| `WorkspaceResourceGroup` | this resource group | Resource group of your workspace |
| `IncidentMode` | `AlertBacked` | `AlertBacked` or `Direct`. If the workspace is in another resource group, use `Direct` and set `WorkspaceResourceGroup`. |
| `ImportAllStatuses` | `true` | Set `false` to use `ImportOpen`, `ImportOnHold` and `ImportClosed` |
| `PollingIntervalMinutes` | `5` | How often the playbook runs |
| `ImportDailyHour` | `Keep` | An hour (`0` to `23`) imports only in that hour, every 5 minutes. `Keep` keeps an existing daily schedule, else polls. `Off` polls. `ImportTimeZone` sets the zone. |
| `InitialLookbackMinutes` | `600` | How far back the first run reads. 600 is 10 hours. The maximum is 10080 (7 days). |
| `EnableIoCEnrichment` | `true` | Adds IP, domain and URL entities to incidents |
| `SentinelRoleLevel` | `Responder` | Used when `EnableIoCEnrichment` is `false` |
| `EnableCredentialRule` | `true` | Creates incidents for credential and botnet alarms |
| `DeploySampleAutomationRules` | `false` | Adds two example automation rules |
| `TableRetentionDays` | `365` | How long alarm data is kept |

## Post-deployment steps

1. Wait for the next run, or run the playbook once.
2. Check that the run succeeded. The first run can fail while role assignments are spreading. If it does, wait for the next run.
3. In **Logs**, run `SOCRadar_Alarms_CL | take 10`: one row per imported alarm. No rows means no alarms in the lookback period. Incidents for open alarms follow in 20 to 30 minutes. Azure can cut very long text; `ContentTruncated` marks those rows.

The playbook identity gets **Microsoft Sentinel Contributor** while `EnableIoCEnrichment` is `true`. It needs this role to write bookmarks. The **Responder** role cannot write them.

The playbook rescans the last 5 days once a day, after 09:00 UTC. This picks up alarms that were missed. After a switch from `Direct`, some alarms may get a second incident once. Add the tag `Synced` to the old incident, then close it. Without the tag, Sync also closes the alarm in SOCRadar.

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## Troubleshooting

If a run failed, open it and then **Pagination_Loop**. `Unauthorized` on **Get_SOCRadar_Page** means the API key does not belong to this Company ID.

## Screenshots

An incident:

![SOCRadar incident in Microsoft Sentinel](images/example-incident.png)

Alert fields in Logs:

![SOCRadar alert fields in Logs](images/example-alert-fields.png)
