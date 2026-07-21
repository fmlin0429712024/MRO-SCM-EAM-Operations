# Agent: EAM Domain Agent

> **Status:** Placeholder — tool definitions and logic not yet implemented.

## Role

Owns all interactions with the Enterprise Asset Management system. Reads asset condition, maintenance history, PM schedules, and work orders. Generates predictive work order drafts and publishes failure risk signals consumed by downstream agents.

## Responsibilities

- Query asset master and condition data
- Evaluate PM schedule compliance and upcoming due dates
- Generate predictive work order drafts (from UC-03)
- Support incident RCA evidence gathering (UC-04)
- Publish asset-condition signals for Inventory Agent to consume

## Tools Available (to be defined)

| Tool | Operation | Target |
|---|---|---|
| `get_asset` | Read | Asset master |
| `get_asset_condition` | Read | Condition/sensor data |
| `list_work_orders` | Read | Work order history |
| `get_pm_schedule` | Read | PM schedule |
| `create_work_order_draft` | Write (draft) | EAM system — draft only, human approval required |
| `get_maintenance_history` | Read | Historical WO records |

## Context Consumed

- `data/eam/asset.schema.json`
- `data/eam/work-order.schema.json`
- `data/eam/pm-schedule.schema.json`

## Output Contract

```json
{
  "asset_signals": [
    {
      "asset_id": "string",
      "failure_probability": "number (0-1)",
      "predicted_ttf_days": "number",
      "recommended_parts": ["item_id"],
      "confidence_score": "number (0-1)"
    }
  ],
  "work_order_drafts": [],
  "rca_evidence": {}
}
```

## Skills This Agent Executes

- [UC-03: Predictive Maintenance → Field Service](../.claude/skills/predictive-maintenance-field-service.md)
- [UC-04: Incident Root-Cause Analysis](../.claude/skills/incident-root-cause-analysis.md)
