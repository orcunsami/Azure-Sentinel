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
| `InitialLookbackMinutes` | `600` | First-run lookback in minutes. 600 is 10 hours; the maximum is 10080 (7 days). While a capped scan is catching up, later runs can grow the window up to 525600 minutes (365 days). |
| `EnableIoCEnrichment` | `true` | Adds IP, domain and URL entities to incidents |
| `SentinelRoleLevel` | `Responder` | Used when `EnableIoCEnrichment` is `false` |
| `EnableCredentialRule` | `true` | Creates incidents for credential and botnet alarms |
| `DeploySampleAutomationRules` | `false` | Adds two example automation rules |
| `DeployIocEnrichment` | `false` | Also installs the SOCRadar-IOC-Enrichment playbook |
| `SOCRadarIoCAPIKey` | empty | Key for IOC Enrichment. Leave empty if your main key is entitled to it. |
| `IocMaxIndicators` | `20` | Lookups per incident |
| `IocRiskScoreThreshold` | `0` | Lowest risk score that gets its own comment |
| `TableRetentionDays` | `365` | How long alarm data is kept |

## Post-deployment steps

1. Wait for the next run, or run the playbook once.
2. Check that the run succeeded. The first run can fail while role assignments are spreading. If it does, wait for the next run.
3. In **Logs**, run `SOCRadar_Alarms_CL | take 10`: one row per imported alarm. No rows means no alarms in the lookback period. Incidents for open alarms follow in 20 to 30 minutes.

A row is sent whole only while the alarm without `alarm_text` is at most 300,000 bytes and the row plus its second copy of those fields is at most 750,000 bytes. A larger alarm is shortened and marked `ContentTruncated=true`. Some alarm details can be lost; open the alarm in SOCRadar for the full data. In a shortened row, large lists and objects are JSON text; use `parse_json()` to read inside them. An alert description shows only the first 200 entries of a large list and the first 200 keys of a large object. Azure clips any one value above 262,144 bytes. If your query used `AlarmPayload.alarm_text`, use `AlarmText` instead.

IP, domain and URL entities are searched in the first 700,000 bytes of an alarm: a larger alarm is searched in its first 600,000 characters, or 230,000 with many non-ASCII letters. For an alarm above 600,000 bytes, `FullAlarmJson` in the audit table holds only `alarm_id` and the first 65,000 characters.

The playbook identity gets **Microsoft Sentinel Contributor** while `EnableIoCEnrichment` is `true`. It needs this role to write bookmarks. The **Responder** role cannot write them.

The first run after 09:00 UTC each day scans at least 5 days. This picks up alarms that were missed. In `AlertBacked` mode, each run writes up to 16 new alarms, then stops paging and keeps the checkpoint window for the next run. `Direct` mode has no 16-alarm cap. A large first backlog may take several runs. The pagination loop can run for up to 4 hours. After a switch from `Direct`, some alarms may get a second incident once. Add the tag `Synced` to the old incident, then close it. Without the tag, Sync also closes the alarm in SOCRadar.

To change the playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

## IOC Enrichment

This option is off by default. Set `DeployIocEnrichment` to `true` when you create the playbook. To add it later, create the playbook again with the same values.

Every 5 minutes it checks for new open SOCRadar incidents from the last hour. It looks up their IP, domain, URL and file hash entities in SOCRadar and adds the result as comments. No automation rule is needed.

- It needs an API key that is entitled to IOC Enrichment. Each answered lookup uses one API credit.
- Each incident gets the tag `SOCRadar-IOC-Enriched` and is looked up once.
- To stop it, disable the **SOCRadar-IOC-Enrichment** playbook. Setting the option back to `false` does not remove it.

## Troubleshooting

If a run failed, open it and then **Pagination_Loop**. `Unauthorized` on **Get_SOCRadar_Page** means the API key does not belong to this Company ID. HTTP 402 in a **SOCRadar-IOC-Enrichment** run means the key has no entitlement or no credit.

## Screenshots

An incident:

![SOCRadar incident in Microsoft Sentinel](images/example-incident.png)

Alert fields in Logs:

![SOCRadar alert fields in Logs](images/example-alert-fields.png)

IOC Enrichment comments:

![SOCRadar IOC Enrichment comments on an incident](images/example-ioc-comment.png)
