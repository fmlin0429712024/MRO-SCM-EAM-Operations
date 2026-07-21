# Skill: Supplier Disruption Copilot (UC-02)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

When a supplier disruption is detected (delay alert, risk score spike, force-majeure event), synthesize the blast radius across affected parts, open work orders, and active field service jobs — then surface a ranked set of response options with cost/risk tradeoffs for a human planner to review and select.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Supplier disruption signal | External risk feed / manual entry | `data/inventory/supplier.schema.json` |
| Affected items (sourced from disrupted supplier) | Inventory system | `data/inventory/item.schema.json` |
| Stock balance for affected items | Inventory system | `data/inventory/stock-balance.schema.json` |
| Open work orders consuming affected parts | EAM system | `data/eam/work-order.schema.json` |
| Active field service jobs requiring affected parts | FS system | `data/field-services/dispatch.schema.json` |
| Alternative suppliers for affected items | Supplier master | `data/inventory/supplier.schema.json` |

## Decision Logic (to be implemented)

1. Identify all items sourced from the disrupted supplier
2. For each affected item, compute:
   - Days of supply remaining (on-hand / daily demand rate)
   - Work orders at risk (scheduled within days-of-supply window)
   - Field service jobs at risk (SLA breach if part unavailable)
3. Score alternative supplier options: lead time, price premium, quality rating, past performance
4. Generate ranked response options:
   - Option A: Expedite from alternative supplier (cost premium, faster)
   - Option B: Cross-site transfer from another storeroom (no cost premium, delay risk)
   - Option C: Defer non-critical work orders, protect critical/safety-flagged jobs
5. Present options with estimated cost, SLA risk reduction, and confidence to human planner

## Outputs

```json
{
  "disruption_summary": {
    "supplier_id": "string",
    "affected_item_count": "number",
    "work_orders_at_risk": "number",
    "field_service_jobs_at_risk": "number",
    "estimated_revenue_risk": "number | null"
  },
  "response_options": [
    {
      "option_id": "string",
      "label": "string",
      "description": "string",
      "estimated_cost_impact": "number",
      "sla_risk_reduction": "number (0-1)",
      "lead_time_days": "number",
      "confidence_score": "number (0-1)",
      "recommended": "boolean"
    }
  ],
  "requires_human_decision": true
}
```

## Notes

This is a **decision-support** skill, not an autonomous action skill. The agent always routes to a human planner — there is no auto-execute path. The output is a structured brief for human review.

## Related

- Agent: [agents/inventory-agent.md](../../agents/inventory-agent.md)
- Data: [data/inventory/](../../data/inventory/), [data/eam/](../../data/eam/)
