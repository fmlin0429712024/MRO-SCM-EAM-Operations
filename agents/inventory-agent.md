# Agent: Inventory Domain Agent

> **Status:** Placeholder — tool definitions and logic not yet implemented.

## Role

Owns all interactions with the MRO inventory / SCM system. Reads stock balances, item master, supplier data, and open PRs. Generates replenishment recommendations and cross-site transfer scenarios. Consumes asset condition signals from the EAM Agent to produce fused demand forecasts.

## Responsibilities

- Query stock balances and open purchase requisitions
- Consume EAM Agent's predicted parts demand signals
- Execute inventory replenishment fusion logic (UC-01)
- Run supplier disruption analysis (UC-02)
- Generate cross-site rebalancing scenarios (UC-05)
- Reserve parts for field service dispatch (UC-06, in coordination with FS Agent)

## Tools Available (to be defined)

| Tool | Operation | Target |
|---|---|---|
| `get_stock_balance` | Read | Inventory system |
| `get_item_master` | Read | Item master |
| `get_supplier` | Read | Supplier master |
| `list_open_prs` | Read | Purchase requisitions |
| `create_pr_draft` | Write (draft) | Inventory system — draft only, human approval required |
| `reserve_parts` | Write | Inventory reservation — for FS dispatch |
| `list_alternative_suppliers` | Read | Supplier master |

## Context Consumed

- `data/inventory/item.schema.json`
- `data/inventory/stock-balance.schema.json`
- `data/inventory/purchase-requisition.schema.json`
- `data/inventory/supplier.schema.json`
- EAM Agent output: `asset_signals[].recommended_parts` + demand forecast

## Output Contract

```json
{
  "replenishment_recommendations": [],
  "disruption_response_options": [],
  "rebalancing_scenarios": [],
  "parts_reservations": []
}
```

## Skills This Agent Executes

- [UC-01: Inventory Replenishment Fusion](../.claude/skills/inventory-replenishment-fusion.md)
- [UC-02: Supplier Disruption Copilot](../.claude/skills/supplier-disruption-copilot.md)
- [UC-05: Cross-Site Rebalancing](../.claude/skills/cross-site-rebalancing.md)
