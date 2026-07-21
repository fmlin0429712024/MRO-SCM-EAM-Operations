# Skill: Incident Root-Cause Analysis (UC-04)

> **Status:** Placeholder — logic not yet implemented.

## Purpose

When a safety or operational incident is reported, correlate the event against asset maintenance history, prior similar incidents, and component batch/lot information to distinguish an isolated incident from a systemic pattern (e.g., defective component batch). Output a structured RCA brief for human safety-lead review.

## Inputs

| Input | Source | Schema |
|---|---|---|
| Incident report | Safety/EHS system or manual entry | (to be defined) |
| Asset maintenance history | EAM system | `data/eam/work-order.schema.json` |
| Asset details (age, class, location) | EAM system | `data/eam/asset.schema.json` |
| Prior incidents on same asset class | EAM/Safety system | (historical) |
| Parts installed at time of incident (lot/batch) | Inventory system | `data/inventory/item.schema.json` |
| PM compliance record | EAM system | `data/eam/pm-schedule.schema.json` |

## Decision Logic (to be implemented)

1. Extract incident metadata: asset, failure mode, timestamp, location
2. Query maintenance history for the affected asset: last PM, last repair, parts replaced
3. Search for similar incidents in the past N months on the same asset class or part
4. Check if same lot/batch of parts appears in multiple incidents → flag potential systemic issue
5. Compute similarity score across incidents (failure mode, part, asset class, geography)
6. Classify: isolated incident vs. potential pattern vs. confirmed systemic issue
7. Generate RCA brief with evidence, confidence, and recommended follow-up actions

## Outputs

```json
{
  "incident_id": "string",
  "classification": "isolated | potential_pattern | systemic",
  "confidence_score": "number (0-1)",
  "evidence_summary": "string",
  "similar_incidents": [
    {
      "incident_id": "string",
      "similarity_score": "number (0-1)",
      "shared_factors": ["string"]
    }
  ],
  "recommended_actions": [
    {
      "action": "string",
      "priority": "immediate | within_7d | monitor",
      "owner": "string"
    }
  ],
  "requires_safety_lead_review": true
}
```

## Notes

This skill always routes to human safety lead. There is no autonomous action path. The AI provides evidence synthesis; the human makes the regulatory and remediation decision.

## Related

- Agent: [agents/eam-agent.md](../../agents/eam-agent.md)
- Data: [data/eam/](../../data/eam/), [data/inventory/](../../data/inventory/)
