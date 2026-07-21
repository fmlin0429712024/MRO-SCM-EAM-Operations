# Agent: Field Service Agent

> **Status:** Placeholder — tool definitions and logic not yet implemented.

## Role

Owns all interactions with the Field Services system. Manages service request intake, technician dispatch matching, SLA monitoring, and job completion feedback. Coordinates with the Inventory Agent for parts availability and reservation.

## Responsibilities

- Ingest open service requests and classify by priority and SLA class
- Match technicians to jobs (UC-06): skills, proximity, workload, parts
- Monitor active dispatches for SLA breach risk
- Surface alerts and response options to dispatcher
- Ingest job completion data and write back to asset maintenance history (EAM)
- Coordinate with Inventory Agent for parts reservation pre-dispatch

## Tools Available (to be defined)

| Tool | Operation | Target |
|---|---|---|
| `list_service_requests` | Read | FS system |
| `get_technician_roster` | Read | Technician master |
| `get_dispatch_status` | Read | Active dispatches |
| `create_dispatch_draft` | Write (draft) | FS system — draft, dispatcher confirms |
| `update_dispatch_status` | Write | FS system |
| `get_job_history` | Read | Completed job records |
| `write_asset_history` | Write | EAM system (post-close feedback) |

## Context Consumed

- `data/field-services/service-request.schema.json`
- `data/field-services/technician.schema.json`
- `data/field-services/dispatch.schema.json`
- Inventory Agent output: parts availability + reservation confirmation

## Output Contract

```json
{
  "dispatch_recommendations": [],
  "sla_risk_alerts": [],
  "job_completion_feedback": []
}
```

## Skills This Agent Executes

- [UC-06: Field Service Intelligent Dispatch & SLA Risk](../.claude/skills/field-service-dispatch.md)
- Downstream consumer of: [UC-03: Predictive Maintenance → Field Service](../.claude/skills/predictive-maintenance-field-service.md)
