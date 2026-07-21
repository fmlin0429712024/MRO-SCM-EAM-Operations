# Skill: Field Service Intelligent Dispatch & SLA Risk (UC-06)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

For open service requests, match the best available technician considering skills, proximity, current workload, and parts availability. Continuously monitor active jobs for SLA breach risk and surface alerts with response options to the dispatcher.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Open service requests | FS system | `data/field-services/service-request.schema.json` |
| Technician roster (availability, skills, location) | FS system | `data/field-services/technician.schema.json` |
| Active dispatch records (in-progress jobs) | FS system | `data/field-services/dispatch.schema.json` |
| Parts availability for required repair | Inventory system | `data/inventory/stock-balance.schema.json` |
| Historical job duration (by asset class + fault type) | FS history | (derived) |

## Decision Logic (to be implemented)

### Dispatch Matching
1. Filter technicians: certification match for asset class + fault type
2. Score candidates:
   - Proximity score: travel time estimate to asset location
   - Workload score: current open jobs, estimated completion
   - Skills match score: exact certification vs. general qualification
   - Parts score: required parts available at technician's home storeroom or nearby
3. Rank candidates and generate dispatch recommendation with confidence score

### SLA Risk Monitoring
1. For each active job, compute: `sla_remaining = sla_deadline - now - estimated_remaining_work_time`
2. If sla_remaining < breach_warning_threshold:
   - Alert dispatcher with breach probability and time-to-breach
   - Suggest response options: priority escalation, reassign, part expedite
3. Categorize: `on_track | at_risk | breached`

## Outputs

```json
{
  "dispatch_recommendation": {
    "service_request_id": "string",
    "recommended_technician_id": "string",
    "match_score": "number (0-1)",
    "estimated_eta_hours": "number",
    "parts_reserved": ["item_id"],
    "parts_availability": "full | partial | unavailable",
    "confidence_score": "number (0-1)",
    "alternatives": ["technician_id"]
  },
  "sla_risk_alerts": [
    {
      "dispatch_id": "string",
      "service_request_id": "string",
      "sla_status": "on_track | at_risk | breached",
      "hours_to_breach": "number",
      "breach_probability": "number (0-1)",
      "suggested_actions": ["string"]
    }
  ]
}
```

## Related

- Agent: [agents/field-service-agent.md](../../agents/field-service-agent.md)
- Upstream: UC-03 (predictive PM generates service requests fed into dispatch)
- Data: [data/field-services/](../../data/field-services/), [data/inventory/](../../data/inventory/)
