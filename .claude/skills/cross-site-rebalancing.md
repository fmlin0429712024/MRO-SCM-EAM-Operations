# Skill: Cross-Site Inventory Rebalancing — What-If Simulation (UC-05)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

Simulate inventory redistribution across multiple storeroom nodes (multi-echelon) to surface transfer opportunities that reduce total network shortfall without triggering new procurement. This is a what-if / scenario tool — it produces transfer recommendations for human approval, not autonomous transfers.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Stock balance per site/storeroom | Inventory system | `data/inventory/stock-balance.schema.json` |
| Item master (criticality, transferability flag) | Inventory system | `data/inventory/item.schema.json` |
| Predicted demand per site (next N days) | Predictive model / historical | Derived from UC-01/UC-03 signals |
| Transfer cost / lead time between sites | Configuration | (to be defined) |
| Item constraints (hazmat, shelf life, min transfer qty) | Item master | `data/inventory/item.schema.json` |

## Decision Logic (to be implemented)

1. For each item with network-level shortfall (some sites over, some under):
   a. Identify donor sites: on-hand > (max + buffer) after satisfying local demand
   b. Identify recipient sites: projected shortfall within N days
   c. Compute transfer qty: min(donor_surplus, recipient_shortfall, transfer_batch_size)
   d. Adjust for transfer cost and lead time — skip if transfer arrives after shortfall resolved
2. Rank transfer options by shortfall reduction / cost ratio
3. Generate scenario summary: total transfers, estimated cost savings vs. new POs, SLA impact

## Outputs

```json
{
  "scenario_summary": {
    "items_analyzed": "number",
    "transfer_opportunities": "number",
    "estimated_pr_avoidance_value": "number",
    "network_shortfall_reduction_pct": "number"
  },
  "recommended_transfers": [
    {
      "item_id": "string",
      "from_site": "string",
      "to_site": "string",
      "qty": "number",
      "transfer_cost_estimate": "number",
      "arrives_in_days": "number",
      "shortfall_reduction": "number",
      "requires_approval": "boolean"
    }
  ]
}
```

## Notes

Cross-site transfers always require human approval (regional ops or procurement). This skill is explicitly scoped as simulation/what-if; no writes to the system of record until human approval is captured.

## Related

- Agent: [agents/inventory-agent.md](../../agents/inventory-agent.md)
- Upstream: UC-01 (demand signals feed site-level shortfall)
- Data: [data/inventory/](../../data/inventory/)
