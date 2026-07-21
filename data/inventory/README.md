# Inventory Data Model

Simplified, Maximo-inspired schemas for the MRO Inventory / SCM domain.

## Maximo Object Mapping

| Schema file | Maximo object(s) | Notes |
|---|---|---|
| `item.schema.json` | ITEM, INVMASTER | Item master with criticality and AI demand extension |
| `stock-balance.schema.json` | INVBALANCES | Per-storeroom stock balance with min/max/reorder |
| `purchase-requisition.schema.json` | PR, PRLINE | Purchase requisition header + line |
| `supplier.schema.json` | COMPANIES, COMPANYMASTER | Supplier/vendor master with risk score extension |

## Key Relationships

```
ITEM (1) ──── (n) INVBALANCES (per storeroom)
ITEM (1) ──── (n) PRLINE
PR   (1) ──── (n) PRLINE
COMPANIES (1) ── (n) PRLINE (as vendor)
```

## AI Extension Fields

- `item.demand_forecast_30d`: AI-predicted consumption over next 30 days (from UC-01 fusion)
- `supplier.risk_score`: AI-scored supplier reliability/disruption risk (0-100, 100 = no risk)
- `stock_balance.ai_reorder_recommended`: Flag set by AI replenishment skill (UC-01)
