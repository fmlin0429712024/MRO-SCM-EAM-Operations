# Skill: Predictive Maintenance → Field Service Lifecycle (UC-03)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

Extend failure prediction beyond work-order generation into the full field service lifecycle: parts reservation, technician dispatch, execution tracking, and post-close feedback back into asset maintenance history.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Asset condition / failure probability | Predictive model (IoT/sensor or ML) | `data/eam/asset.schema.json` |
| PM schedule | EAM system | `data/eam/pm-schedule.schema.json` |
| Parts required (from failure mode library) | EAM system | `data/inventory/item.schema.json` |
| Stock balance for required parts | Inventory system | `data/inventory/stock-balance.schema.json` |
| Technician availability & certifications | FS system | `data/field-services/technician.schema.json` |
| Open service requests | FS system | `data/field-services/service-request.schema.json` |

## Decision Logic (to be implemented)

1. Asset condition model outputs failure probability and predicted time-to-failure (TTF) per asset
2. For assets with TTF < configurable threshold:
   a. Check if PM work order already exists → skip if duplicate
   b. Generate predictive work order with recommended parts list
   c. Verify parts availability; flag shortfalls → trigger UC-01 if needed
   d. Score technician candidates: certification match, proximity, current workload
   e. Generate dispatch recommendation with ETA and parts reservation
3. Post-execution: ingest job completion data back into asset history

## Outputs

```json
{
  "asset_id": "string",
  "failure_probability": "number (0-1)",
  "predicted_ttf_days": "number",
  "recommended_action": "schedule_pm | expedite_pm | monitor",
  "work_order_draft": {
    "type": "PM | CM",
    "priority": "string",
    "parts": ["item_id"],
    "parts_availability": "full | partial | unavailable"
  },
  "dispatch_recommendation": {
    "technician_id": "string",
    "estimated_eta_hours": "number",
    "confidence_score": "number (0-1)"
  },
  "escalate_to_human": "boolean",
  "escalation_reason": "string | null"
}
```

## Related

- Agent: [agents/eam-agent.md](../../agents/eam-agent.md), [agents/field-service-agent.md](../../agents/field-service-agent.md)
- Downstream: UC-01 (parts shortfall triggers inventory replenishment), UC-06 (dispatch)
- Data: [data/eam/](../../data/eam/), [data/inventory/](../../data/inventory/), [data/field-services/](../../data/field-services/)
