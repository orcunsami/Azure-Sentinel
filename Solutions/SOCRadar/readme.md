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
    Inc --> IOC[SOCRadar-IOC-Enrichment]
```

The Import playbook writes each alarm to a table. Scheduled analytics rules then create one incident for each open or on-hold alarm. Closed alarms are only written to the table. This is the default `AlertBacked` mode. In `Direct` mode, the playbook creates the incidents itself.

## Before you start

- A Microsoft Sentinel workspace
- Permission to deploy resources and assign roles
- Your SOCRadar API key and Company ID

## Installation

1. In Microsoft Sentinel, open **Content Hub**.
2. Search for **SOCRadar** and select **Install**.
3. Open **Configuration** > **Automation** > **Playbook templates**.
4. Create the **SOCRadar-Alarm-Import** playbook. It also creates its tables, data collection resources and rules.
5. Optional: create **SOCRadar-Alarm-Sync** to send closed incidents back to SOCRadar.
6. Optional: create **SOCRadar-IOC-Enrichment**. Then add an automation rule that runs it on new incidents.

## What to expect after installation

- Incidents arrive about 20 to 30 minutes after an alarm is imported.
- The first Import run can fail while role assignments are still spreading. A later run succeeds.
- In a new workspace, check Microsoft Sentinel too. Some early incidents may appear only in Microsoft Sentinel.
- `Direct` mode incidents do not appear in Microsoft Defender.
- IOC enrichment uses SOCRadar API credits. It needs an API key that is entitled to IOC Enrichment.

## Upgrade from 3.0.2

1. Update the solution in **Content Hub**.
2. Create the Import and Sync playbooks again from the new templates. Use the same names and workspace.
3. Alarms from recent days may open a second incident once. Close the old ones.

To change a playbook, deploy over it. Do not delete it and create it again with the same name: the role assignment fails.

To keep the previous incident behaviour, set `IncidentMode` to `Direct`.

## Playbooks

| Playbook | What it does |
|----------|--------------|
| [SOCRadar-Alarm-Import](Playbooks/SOCRadar-Alarm-Import/readme.md) | Imports alarms and creates incidents |
| [SOCRadar-Alarm-Sync](Playbooks/SOCRadar-Alarm-Sync/readme.md) | Sends closed incidents back to SOCRadar |
| [SOCRadar-IOC-Enrichment](Playbooks/SOCRadar-IOC-Enrichment/readme.md) | Adds SOCRadar indicator details to incidents |

The solution also includes a workbook, 5 hunting queries and 3 analytics rule templates. In `AlertBacked` mode, leave **SOCRadar High or Critical Severity Alarm** disabled. Those alarms already have incidents.

## Support

- [Integration guide for SOCRadar customers](https://help.socradar.io/hc/en-us/articles/41316851769745-Microsoft-Azure-Sentinel-Integration-Bi-Directional)
- Email: integration@socradar.io
