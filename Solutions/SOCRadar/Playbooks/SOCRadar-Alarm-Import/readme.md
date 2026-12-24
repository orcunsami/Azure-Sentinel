# SOCRadar Alarm Import

Imports SOCRadar XTI platform alarms into Microsoft Sentinel as incidents. By default (`IncidentMode` `AlertBacked`) it writes each alarm to `SOCRadar_Alarms_CL` and five scheduled analytics rules raise the incidents, so they also appear in the Microsoft Defender portal; `Direct` creates them through the Microsoft Sentinel API.

Deploying this playbook also provisions the Data Collection Endpoint, the `SOCRadar_Alarms_CL` and `SOCRadarAuditLog_CL` custom log tables, the associated Data Collection Rules, and the role assignments required by the Logic App's managed identity. No separate infrastructure deployment is needed.

## Features

- Paginated alarm fetching (100 per page)
- Duplicate detection: a checkpoint table in `AlertBacked`, the Microsoft Sentinel API in `Direct`
- Severity and status mapping
- All alarm statuses are imported by default; set `ImportAllStatuses` to `false` to choose with `ImportOpen`, `ImportOnHold`, `ImportClosed`
- Alarm content and alarm text in full; the incident description ends with a Log Analytics query for the alarm record
- Optional fixed daily import hour (`ImportDailyHour`, `ImportTimeZone`)
- Automatic tagging (SOCRadar, alarm type, sub type)
- Daily rescan: the first run after 09:00 UTC reads 5 days back; an alarm that `Direct` imported earlier gets one second, rule-created incident in `AlertBacked`
- Field truncation for large alarms
- Audit logging (on by default)
- `EnableCredentialRule` and `DeploySampleAutomationRules` parameters (`AlertBacked` only)

## Prerequisites

- SOCRadar XTI Platform API Key
- Microsoft Sentinel workspace
- Managed Identity: the Import playbook gets Microsoft Sentinel Contributor while `EnableIoCEnrichment` is `true` (the default) so it can add entities; with `false` it gets the `SentinelRoleLevel` role (Responder by default)

## Deployment

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSOCRadar%2FPlaybooks%2FSOCRadar-Alarm-Import%2Fazuredeploy.json)

You can also install this playbook via **Microsoft Sentinel Content Hub**.
