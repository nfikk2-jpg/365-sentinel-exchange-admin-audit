# Investigating Exchange Admin Activity with Microsoft Sentinel

## Objective
Use Microsoft 365 audit logs in Sentinel to identify which identity was associated with changes to Exchange transport and audit settings, and determine what the logs could verify.

## Method
I queried the `OfficeActivity` table in a Microsoft 365 evaluation environment. The initial review found 15 distinct Exchange administrative operation types. I narrowed the investigation to two operations affecting transport configuration and administrator auditing, then reviewed the recorded identity and available operation parameters.

```kusto
OfficeActivity
| where TimeGenerated >= ago(7d)
| where RecordType == "ExchangeAdmin"
| where Operation in ("Set-TransportConfig", "Install-AdminAuditLogConfig")
| project TimeGenerated, Operation, UserId, OfficeObjectId, Parameters, ResultStatus
| order by TimeGenerated desc
```

## Findings
- `Set-TransportConfig`: 8 events
- `Install-AdminAuditLogConfig`: 2 events
- The records pointed to a Microsoft Exchange service identity, not a named administrator. The `Parameters` field contained structured details for further review.

## Limits
The audit records identified the recorded identity and operations, but I did not independently verify whether the changes were authorized or what final configuration resulted. This was a focused investigation; no detection rule or incident was created. The findings are based on the original investigation notes; raw tenant data is not included.
