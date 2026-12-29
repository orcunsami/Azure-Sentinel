<img src="logo/socradar.svg" alt="SOCRadar" width="75px" height="75px">

# SOCRadar for Microsoft Sentinel

This solution brings SOCRadar alarms into Microsoft Sentinel as incidents. When you close an incident, it can update the alarm in SOCRadar.

## How it works

```mermaid
flowchart LR
    API[SOCRadar alarms] --> Import[SOCRadar-Alarm-Import]
    Import --> Table[(SOCRadar_Alarms_CL)]
    Table --> Rules[5 analytics rules]
    Rules --> Inc[Incidents]
    Inc --> Sync[SOCRadar-Alarm-Sync]
    Sync --> API
    Inc -.optional.-> IOC[SOCRadar-IOC-Enrichment]
```

The Import playbook writes each alarm to a table. Scheduled analytics rules then create one incident for each open or on-hold alarm. Closed alarms are only written to the table. This is the default `AlertBacked` mode. In `Direct` mode, the playbook creates the incidents itself.

## Before you start

- A Microsoft Sentinel workspace
- **Owner**, or **Contributor** plus **User Access Administrator**, on the resource group
- SOCRadar **Company** API key (**API & Integrations** > **API Management**)
- Company ID (after `/company/` in the **API References** URLs)

## Installation

1. In Microsoft Sentinel, open **Content hub**.
2. Search for **SOCRadar** and select **Install**.
3. Open **Configuration** > **Automation** and select the **Playbook templates** tab. In the Defender portal, **Configuration** is under **Microsoft Sentinel**.
4. Create the **SOCRadar-Alarm-Import** playbook in the resource group of your workspace. Enter your API key, Company ID, workspace name and workspace location. It also creates a storage account, tables, data collection resources and rules. To add IOC Enrichment, set `DeployIocEnrichment` to `true` on the same page.
5. Optional: create **SOCRadar-Alarm-Sync** to send closed incidents back to SOCRadar.

## What to expect after installation

- Incidents arrive about 20 to 30 minutes after an alarm is imported.
- The first Import run can fail while role assignments are still spreading. A later run succeeds.
- In a new workspace, check Microsoft Sentinel too. Some early incidents may appear only in Microsoft Sentinel.
- `Direct` mode incidents do not appear in Microsoft Defender.
- IOC Enrichment is off by default. It uses SOCRadar API credits and needs an API key that is entitled to IOC Enrichment.

## What the alarm table keeps

`SOCRadar_Alarms_CL` stores `alarm_text` in `AlarmText`. `AlarmPayload` and `AlarmDetails` omit it. If your query used `AlarmPayload.alarm_text`, use `AlarmText` instead.

- A row is sent whole only while the alarm without `alarm_text` is at most 300,000 bytes and the row plus its second copy of those fields is at most 750,000 bytes. A larger alarm is shortened and marked `ContentTruncated=true`. Some alarm details can be lost; open the alarm in SOCRadar for the full data.
- In a shortened row, large lists and objects are JSON text; use `parse_json()` to read inside them.
- An alert description shows only the first 200 entries of a large list and the first 200 keys of a large object.
- Azure clips any one value above 262,144 bytes.
- In `AlertBacked` mode, each run writes up to 16 new alarms, then stops paging and keeps its checkpoint window for the next run. `Direct` mode has no 16-alarm cap. A large first backlog may take several runs.
- The first run after 09:00 UTC each day scans at least five days. This picks up alarms that were missed. Capped windows can grow up to 365 days.
- The pagination loop can run for up to four hours.

## Upgrade from 3.0.2

1. Update the solution in **Content hub**.
2. Create the Import and Sync playbooks again from the new templates. Use the same names and workspace.
3. Alarms from recent days may open a second incident once. Add the tag `Synced` to the old incident, then close it. Without the tag, Sync also closes the alarm in SOCRadar.

To change a playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

To keep the previous incident behaviour, set `IncidentMode` to `Direct` and `ImportAllStatuses` to `false`.

## Playbooks

| Playbook | What it does |
|----------|--------------|
| [SOCRadar-Alarm-Import](Playbooks/SOCRadar-Alarm-Import/readme.md) | Imports alarms and creates incidents. Can also install IOC Enrichment. |
| [SOCRadar-Alarm-Sync](Playbooks/SOCRadar-Alarm-Sync/readme.md) | Sends closed incidents back to SOCRadar |

The solution also includes a workbook, 5 hunting queries and 3 analytics rule templates. The templates are separate from the 5 rules that Import creates. In `AlertBacked` mode, do not create a rule from **SOCRadar High or Critical Severity Alarm**. Those alarms already have incidents.

## Support

- [Integration guide for SOCRadar customers](https://help.socradar.io/hc/en-us/articles/41316851769745-Microsoft-Azure-Sentinel-Integration-Bi-Directional)
- Email: integration@socradar.io
