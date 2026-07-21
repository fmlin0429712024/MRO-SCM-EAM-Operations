# Skill: Inventory Replenishment Fusion (UC-01)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

Fuse inventory stock signals with predictive asset failure forecasts and supplier lead-time risk to generate a forward-looking replenishment recommendation that static min/max logic cannot produce alone.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Current stock balance | EAM/Inventory system | `data/inventory/stock-balance.schema.json` |
| Item master (criticality, UOM, commodity) | EAM/Inventory system | `data/inventory/item.schema.json` |
| Predicted parts demand (next N days) | Predictive maintenance model | EAM asset condition + PM schedule |
| Supplier lead time + risk score | Supplier master | `data/inventory/supplier.schema.json` |
| Open purchase requisitions / on-order qty | EAM/SCM system | `data/inventory/purchase-requisition.schema.json` |

## Decision Logic (to be implemented)

1. For each item flagged below reorder point OR predicted demand > on-hand + on-order:
   a. Compute net shortfall = predicted demand (30-day) − (on-hand + on-order)
   b. Adjust urgency by supplier lead time: shortfall_urgency = shortfall / (lead_time_days / 30)
   c. Assign confidence score based on prediction model certainty
2. Items with shortfall_urgency > threshold AND confidence > min_confidence → generate PR recommendation
3. Items with low confidence → flag for human review (do not auto-recommend)

## Outputs

```json
{
  "recommendations": [
    {
      "item_id": "string",
      "item_description": "string",
      "current_on_hand": "number",
      "predicted_demand_30d": "number",
      "net_shortfall": "number",
      "recommended_qty": "number",
      "urgency_score": "number (0-1)",
      "confidence_score": "number (0-1)",
      "rationale": "string",
      "escalate_to_human": "boolean",
      "escalation_reason": "string | null"
    }
  ]
}
```

## Escalation Rules

- `recommended_qty * unit_cost > $APPROVAL_THRESHOLD` → route to procurement manager
- `confidence_score < 0.6` → flag for human review
- Cross-site transfer required → route to regional ops lead

## Related

- Agent: [agents/inventory-agent.md](../../agents/inventory-agent.md)
- Data: [data/inventory/](../../data/inventory/)
- Upstream: UC-03 (predictive maintenance signal feeds demand forecast)
